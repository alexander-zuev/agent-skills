---
name: cloudflare-backend
description: "DDD and CQRS backends on Cloudflare Workers: thin entrypoints, message bus, unit of work, outbox, idempotency, and rules for D1, Postgres, Queues, Workflows, and Durable Objects. Use for server code, bindings, or `wrangler.jsonc`."
license: Apache-2.0
---

# Backend Architecture — Clean Backends on Cloudflare Workers

Projects preserve clean dependency direction, explicit boundaries, testability, and one composition root, but may use DDD or hexagonal architecture. Detect and follow the existing architecture; do not force DDD terminology onto ports-and-adapters code. Sections marked `[detect: …]` name evidence to read before editing. Select reference code by its contract and responsibility, not repository age. Existing RPC envelopes are compatibility cases, not the default for a bare-value server function.

When Effect is present, treat `Context.Tag` services as ports, Layers as adapter constructors and dependency composition, and Effects as typed programs. Keep pure domain logic pure, provide Layers at the composition root, and run Effects only at entrypoint/runtime boundaries. Do not create hidden global runtimes or duplicate error logging.

Backends live inside the TanStack Start app: `apps/<app>/src/server/`. No separate worker app.

## Layering

- **Domain** — entities, value objects, pure business logic. Zero dependencies on other layers, framework-agnostic.
- **Application** — use cases and handlers. Orchestrates domain models and outbound ports. Depends on Domain and application-owned port contracts.
- **Infrastructure** — DB, external APIs, queues, storage, and subprocess adapters. Implements outbound ports without owning use-case sequences.
- **Entrypoints** — receive external input or control across the system boundary and translate it into application calls.

```
server/
├── entrypoints/        # functions/ (server fns), queue/, scheduled/, middleware/ — transport only
├── application/        # ports/, <context>/ (same names as domain/), registry.ts
├── domain/             # <context>/ (one per domain), repositories/, messages.ts — framework-free
└── infrastructure/     # folders only: <vendor>/, <binding type>/ (workflows, queues, r2…), <technology>/ (postgres, http, csv…), our services, composition-root/
```

Dependencies flow inward. Domain imports nothing from other layers — including `Db*` row types from persistence schemas and vendor SDK types (`stripe`, `telnyx`, `resend`).

Port and repository placement (one canonical home):
- `domain/repositories/` — Aggregate Root repository interfaces only (child tables stay inside the parent aggregate repository; avoid repository-per-table).
- `application/ports/` — all other outbound port interfaces (external APIs, email, workflows, Durable Objects, R2, cache, crypto, multi-table feature stores, and 1-method operational ports).
- `infrastructure/<vendor>/` — one folder per vendor or platform (`stripe/`, `telnyx/`, `resend/`, `web-crypto/`). See "Adapters".
- `application/<context>/` — handlers (`*.handler.ts`, `*.handlers.ts`), DTO mappers (`*.dto.ts`), and shared steps. Handlers never import other `*.handler*.ts` files; share orchestration via a plain module in `application/<context>/`.

### Domain files

The application folders repeat the domain folder names. Each domain file is one of five kinds:

| Suffix | Holds |
|---|---|
| `.model.ts` | One aggregate: a class that extends an entity base, or a plain readonly record type with its functions. |
| `.types.ts` | Value types: branded IDs, Zod schemas, unions, and their constants. No functions and no classes. |
| `.service.ts` | Pure synchronous domain functions, or a stateless class, plus the types they take and return. Never async I/O ports or DI services. |
| `.messages.ts` | The domain's commands, events, and queries. |
| `.errors.ts` | Tagged `AppError` subclasses, and nothing else. An error class never lives in another file. |

- A domain folder is flat, or one level deep. Never deeper.
- A subfolder holds one aggregate and is named after its model: `<aggregate>/<aggregate>.model.ts`, with that aggregate's types, errors, and services beside it.
- Files for the whole domain stay at its root: messages, shared errors, and services across aggregates.

### DTO mappers

- A DTO is the contract shape that crosses a boundary. Its schema lives in the shared contracts package, derived from the domain, never the reverse.
- A function that maps a domain model or a read row to a DTO is named `to<Dto>` and lives in `application/<context>/<model>.dto.ts`. A handler only calls it, even when one handler uses it.

## Domain boundaries

A domain (bounded context) is the area where one model and one vocabulary apply. Decide boundaries before you place code, and get the domain map approved.

### Method

1. **Discover:** list the domain's commands, events and terms. In existing code, read them from the message files and the registry.
2. **Decompose:** group them with the heuristics below. Weigh several heuristics, never one.
3. **Define:** write one canvas per domain. The canvases are the domain map.
4. **Connect:** trace 3 to 5 important scenarios end to end (for example "a user calls and is charged") as message flows. Each step has one clear owner. A scenario that jumps back and forth between two domains shows a wrong boundary.

### Heuristics

- **Language:** a term has one meaning inside a domain. A term with two meanings shows two domains. Terms used together belong together.
- **Source of change:** group what changes for the same business reason, at the same rate, at the request of the same people.
- **Business decisions:** a domain owns its rules. A model or message belongs to the domain that makes the decision.
- **Transactions:** what must change atomically stays in one domain. An aggregate never spans domains.
- **Strategic type:** classify each domain as core (our advantage), supporting (needed, simple) or generic (solved elsewhere). A generic capability is an adapter for a provider, not a domain.
- **Private internals:** domains work together through messages and IDs, never through each other's models.

### Canvas (one per domain)

- **Name:** a noun from product language.
- **Purpose:** one sentence in business language.
- **Type:** core, supporting or generic.
- **Language:** the key terms and what they mean here.
- **Models and decisions:** the aggregates, the rules and the invariants.
- **Inbound:** the commands, queries and events it handles, with their sources.
- **Outbound:** the events it publishes, with their subscribers.

### Signs of a wrong boundary

- The purpose needs "and" between unrelated topics.
- The name is a technology, a vendor, a delivery channel, a screen, or a technical concern.
- A message file holds messages whose decisions belong to another domain.
- A domain imports another domain's model internals.
- Two domains share most terms and messages and always change together.
- A domain has no model, no rule and no decision, only a few messages.

### Domain map

The domain map is generated from code. To change a boundary, copy the map, edit the copy, and get the diff between the two approved before you move code.

Sources: [DDD Crew Bounded Context Canvas](https://github.com/ddd-crew/bounded-context-canvas), [DDD Starter Modelling Process](https://github.com/ddd-crew/ddd-starter-modelling-process), [Virtual DDD heuristics](https://virtualddd.com/heuristics/).

## Identify System Entrypoints

An entrypoint is where external input or control crosses a defined system boundary.

Name the boundary, the external caller or runtime, and the receiving operation.
Derive entrypoints from that invocation contract; use code to locate them.

Examples: Worker `fetch` → API routes/server functions, `scheduled`, and `queue`; Durable Object RPC, `fetch`, and `alarm`; Workflow `run` and external events; local CLI input.

A webhook uses an API route.
Internal SDK callbacks and Workflow step callbacks do not create another system entrypoint.

## Bootstrap Dependencies

Code entrypoints initialize or register the system, such as `server.ts` or a class constructor.
Operational entrypoints receive external invocations.

Build dependencies at the scope that owns their lifetime: invocation, instance, or transaction.
Pass them through context or explicit arguments.

For example, `src/server.ts` calls `createAppDeps(env, ctx)` for each HTTP, queue, and scheduled invocation.
`infrastructure/composition-root/app-deps.ts` owns the dependency graph. Vendor settings are specs in `<vendor>/<vendor>.config.ts`; the composition root parses them.

Keep construction separate from application policy.
Inner services receive dependencies; they do not construct providers or retrieve runtime bindings.

## DI — Composition Root and Narrow Handler Ports

Keep concrete adapter wiring in `infrastructure/composition-root/app-deps.ts` (or per-runtime container files). Bootstrap code supplies runtime inputs; inner layers never import the composition root.

- **Narrow consumer-owned ports:** Every handler declares its own narrow `*Deps` type in `application/` using ports from `domain/repositories/` or `application/ports/`. Never import `AppDeps` from `infrastructure/` into `application/` or pass a shared mega-bag to handlers. TypeScript structural typing wires the concrete container at the composition root.
- **No raw platform values on handler deps:** Never expose `env: Env`, `ExecutionContext`, or raw bindings on handler deps. Parse configuration once into a typed `ApplicationConfig` object at the composition root.
- **One container per runtime scope:** Never put Durable Object-only dependencies (such as DO storage repositories or socket state) onto the Worker's shared container as throwing getters. Give each stateful Durable Object its own scoped container and bus.
- **One repository set** `[detect better-ship ≥ 0.83, Postgres]`: build `Repositories` once per database and expose it as `deps.persistence.repos()`. Inside `uow.run(...)` it uses the open transaction. Outside, it only reads; a write panics before it sends SQL. Never split it into read and write sets. Never include a raw database handle (`db`) on `Repositories`.
- **Same database object:** build the repositories, the `PostgresTransaction`, and the `PostgresMessageStore` on the same `db` object. A repository built on another database panics inside `run`, and the typechecker does not catch it. This also applies to test fixtures.
- **Lazy memoization:** `once()`-memoized adapters must not capture a transaction handle — they outlive any transaction.
- **Every injected port wraps an external boundary:** database, queue, Durable Object, Workflow, external API, or clock (`now`). Domain services are the only injected deps without I/O. Never inject raw binding types.
- **Domain services are deps; plain rules are not:** A domain service (`CallAdmissionService`, `CallChargeService`) is pure domain code. The composition root builds it with its rules and injects it in `deps.services`. Never inject a bare rule table or rule constant (`ADMISSION_RULES`, `RateTable`); the domain service holds it. Never name a capability after a message kind (`commands()`).

The application returns a bare value, and a failure throws.

```typescript
// The shared function middleware owns error conversion.
export const createProduct = createServerFn({ method: 'POST' })
  .middleware([depsMiddleware, requireAuth])
  .validator(createProductSchema)
  .handler(async ({ data, context }) => {
    const result = await context.deps.services.messageBus().handle(
      createCommand('CreateProduct', { ...data, userId: context.user.id }),
    )
    return result
  })
```

## Error Handling

This skill owns transport contracts, error conversion, logging ownership, and external retries.
Use [typescript-standards](../typescript-standards/SKILL.md) for types, schemas, and general module design.

Before editing a server function or stub:

1. Read its caller, shared contracts, and a comparable existing function.
2. Read `src/start.ts` and the registered error, authentication, and CSRF middleware.
3. Read the error payload module and any installed helper used by that middleware.
4. Confirm the success type, failure channel, and logging owner.
5. State material differences between the specification, reference code, and current project.

Read [transport contracts](references/transport-contracts.md) for server functions, HTTP, Durable Object RPC, or WebSockets.
Read [error paths and retries](references/error-paths.md) when changing failure behavior or an external client.

Current server functions return bare values. Shared middleware converts thrown failures to plain tagged payloads once.
Reuse global middleware registration. Do not install a second error boundary in each function.
Preserve Router redirects and not-found control flow through the existing middleware.

For a stub, use the project's unimplemented helper and declare the intended return type.
Keep required validation and authentication. Do not fake success or add production behavior outside the requested scope.

## Entrypoints and Application Orchestration

For every task that writes or reviews an entrypoint, application handler, use case, or service adapter, read [references/entrypoints-and-application.md](references/entrypoints-and-application.md) before proposing or editing code.

Inspect layers in any useful order. Before accepting the design, trace the complete flow across the entrypoint, application, domain, and infrastructure boundaries.

The application flow must be visible at a glance. A typical handler loads data, prepares or decides, calls a capability, persists, and returns. This is a shape, not a required action count. One-step reads are valid. Deep nesting, repeated branches, or a handler that forwards everything to one broad service are warnings that ownership is unclear.

### Entrypoint rule

An operational entrypoint owns boundary work only. Apply the boundary test above before assigning that role.

- **Message-bus architecture:** validate and authorize when required, build or parse a `Command | Query | Event`, await `bus.handle(message)`, then convert the result.
- **Direct-handler architecture:** validate and authorize when required, build typed input, await one application handler, then convert the result.
- Each platform boundary owns its delivery semantics: HTTP responses, queue acknowledgement, or scheduled invocation failures. Workflow orchestration owns durable step configuration.

### Application rule

The application handler is the main orchestrator. It owns use-case policy, plans, ordering, port coordination, transaction boundaries, cleanup or compensation, and useful error behavior.

It does not own transport conversion, framework code, provider commands, SQL, SDK calls, or domain invariants.

Use the forwarding-wrapper test: if removing the handler leaves the same broad service call and result, inspect that service. If it coordinates multiple external capabilities, split those capabilities into ports and move the sequence into the handler. Do not invent steps for a genuine one-port read.

## Business Logic Placement

| Layer | Business logic? |
|---|---|
| Entrypoint | ❌ parse, authorize, dispatch, respond |
| Handler | Orchestration policy only |
| Domain model | ✅ invariants, state transitions |
| Domain service | ✅ cross-entity algorithms |
| Repository | ❌ persistence only |

**Escape hatch ("two gates"):** an entrypoint may call a dedicated service client directly when the operation is transport coordination. The client must expose one narrow capability. Inline use-case logic in entrypoints is never allowed.

---

## Server Mental Model — Every Entrypoint Has the Same Role

```
Message bus:    Entrypoint → Command | Query | Event → Bus → Handler → Domain + Ports
Direct handler: Entrypoint → Typed input → Handler → Domain + Ports
```

An identified operational entrypoint dispatches into the application and converts the result for its external contract. The transport is incidental.

**Rules:**
1. Entrypoints are thin: validate when required → authorize when required → dispatch → convert.
2. Messages are pure data. No methods.
3. Handlers orchestrate. Zero business logic in handlers.
4. Domain is pure. No framework or infrastructure imports.
5. Dependencies flow inward — never the reverse.
6. Repository pattern: interface in domain, implementation in infrastructure.

## Messages — Command / Event / Query

| Type | Handlers | Idempotency | Semantics |
|---|---|---|---|
| **Command** | exactly 1 | `id` claimed in UoW | mutation |
| **Event** | 0..N subscribers | per-subscriber claim | domain fact, fan-out |
| **Query** | exactly 1 | none — no `id` | read, bypasses UoW |

Base message facts:
- `type: 'command' | 'event' | 'query'` discriminant + `name` literal + optional `userId` (observability).
- `id` is `uuid | externalMessageId`. External ids are namespaced provider keys — `stripe:event:evt_123` — giving provider-keyed idempotency for webhooks. Factories (`createCommand(...)`) default the uuid. `[detect base.messages.ts]`: current generation uses `z.uuidv7()` (time-ordered); older uses `z.uuidv4()`.
- `[detect defineMessages]` keyed commands: when the message definition supports `{ schema, key: (payload) => [...] }`, every command with an idempotency need declares its key there. The factory derives the ID from the payload. Callers never build an ID, such as ``createCommand(name, payload, `prefix:${key}`)``. The key lists the payload values that make one intent: a natural key when a repeat is the same intent, or a client idempotency key in the payload when the same payload can be a new intent, such as pause, resume, pause.
- `[detect]` message location: shared with client → `packages/core/src/domain/**`; server-only → `apps/<app>/src/server/domain/messages/`.
- Payload IDs use branded schemas (`UserIdSchema`, `ProductIdSchema`); Zod v4 helpers (`z.uuid()`, `z.uuidv7()`, `z.iso.datetime()`).

```typescript
export const createProductSchema = baseCommandSchema.extend({
  name: z.literal('CreateProduct'),
  productName: z.string(),
  userId: UserIdSchema,
})
```

## Registry

One registry file (`application/registry/registry.ts` or `application/handlers/registry.ts`) wires names to handlers; `satisfies CommandRegistry / QueryRegistry` makes the compiler prove exhaustiveness. If the compiler doesn't error when you add a message, it isn't wired.

`[detect better-ship registry]`: each event maps to a record of subscriptions keyed by subscription ID. The bus scopes each subscription's receipt to `${event.id}:${subscriptionId}`, so a subscription ID is permanent: renaming it re-runs the subscriber for redelivered events.

```typescript
export const registry = {
  commands: { CreateProduct: createProduct },
  queries: { GetProduct: getProduct },
  events: {
    ProductCreated: { projectProductView, startOnboarding, trackProductCreated },
  },
} satisfies MessageRegistry<typeof messages, RegistryDeps, QueryDeps>
```

### Subscriber roles (guidance)

Use these three roles as a mental model, not a registry field or a strict rule. Aim for one role per subscriber. Standard DDD separates projections and policies; `effect` is informal shorthand for an external call.

| Role | Transaction | Idempotency | Typical work |
|---|---|---|---|
| `projection` | its own `deps.uow.run` | the bus-scoped receipt | DB writes to read tables, projections, or an aggregate reacting to the event |
| `policy` | none | the keyed command it sends | reacts to a domain fact by sending a follow-up command or starting a Workflow |
| `effect` | none | an idempotency key on the target system | analytics, email, cache purge, or other external API calls |

A failing `projection` rolls back only its own transaction. An `effect` subscriber must be safe to re-run; rely on an idempotency key at the provider rather than a DB receipt alone. Never hold a transaction open across an external call. When a subscriber both writes Postgres and calls an external API, follow **Intent, effect, outcome** below. Split it via a queued command or follow-up event when a step needs its own retry or second transaction.

## Message Bus

Single choke point from typed message to handler; the bus **routes**, it does not open transactions. Event subscriptions run one after another so one transaction finishes before the next starts. Every subscription still runs when one fails; one failure rethrows as is, and two or more throw one `AggregateError`. `UnitOfWork` handles duplicates (see below), not the bus.

## Unit of Work

`[detect better-ship ≥ 0.67]`: the composition root holds an `IRootUnitOfWork`. `new MessageBus(deps, rootUow, registry)` scopes it to each message and passes the scoped `deps.uow` to the handler. `deps` never holds `uow` itself.

- The receipt key is `command.id` for a command and `${event.id}:${subscriptionId}` for a subscription. The handler never passes a key: `deps.uow.run(async () => { const repos = deps.persistence.repos(); … })`.
- A read before `run` holds no lock after it returns. Load the model again inside `run` before you change it.
- **One transaction per handler.** A second `run` in one invocation throws `UnitOfWorkAlreadyUsedError`. Application code never imports `IRootUnitOfWork` or `UnitOfWork`; enforce it with a lint rule.
- A duplicate receipt skips the work and resolves the stored value.

One transaction does, in order:

1. **Claim receipt** — insert the scoped key into the receipts table.
2. **Handler writes.**
3. **Persist emitted events to the outbox** — state change and events commit or roll back together. With `subscribedEvents`, the outbox keeps only events that have a subscriber.
4. **Commit.**

`[detect unit-of-work implementation]`:
- **D1**: no interactive transactions — receipt + writes + outbox staged into one `db.batch()`, committed with retry.
- **Postgres**: real tx; a thrown error rolls it back. Repositories find the open transaction, and events are collected, via AsyncLocalStorage.

### Intent, effect, outcome

A handler with an external effect has one of three shapes:

1. **One write.** Load, decide, save in one `run`.
2. **Effect, then one write.** Call the provider with an idempotency key, then record the outcome in one `run`. A retry repeats the call; the provider returns the same result. Guard the outcome write by entity state, not by the receipt, so a late message cannot overwrite a later result.
3. **More steps.** A further step that needs its own transaction becomes a keyed command sent through the queue. The handler never opens a second transaction for it.

When the handler must not claim its own receipt yet (for example, the outcome is not final and a replay must run again), it writes nothing and returns, or sends the command that owns the other work.

Transaction rules:
- **No cross-boundary I/O inside a tx** — no fetch/queue/R2 while holding a connection (Hyperdrive pool exhaustion).
- **One aggregate per tx by default.** Retry the whole UoW at the caller boundary. Never nest UoWs. A multi-aggregate transaction (such as atomic balance + call-charge updates) requires an explicit ADR documenting the lock order.
- **No ambient `new Date()` in handlers or domain.** Read time from the injected clock (`deps.now()` / `clock.now()`) and pass explicit `at: Date` arguments into domain methods.
- **Postgres: one connection per invocation.** Parallel units of work wait for each other's transaction. A read outside the transaction (`readDb`) inside a unit of work waits on its own connection; the adapter throws instead of hanging.
- Queries bypass UoW entirely; the read path may skip repositories — query handlers can do inline Drizzle `select({...})` → DTO. The DTO is a product resource, not a row. Do not leak a storage accident. Keep expensive associations off unless the caller asks.

### Outbox relay

Events in `message_outbox` are delivered by a relay, not by the request: a sweep (cron `*/1 * * * *`, or a relay DO alarm draining into Queues — `[detect wrangler.jsonc]`). Post-commit `deps.hooks.onEventsCommitted()` wakes the relay via `waitUntil` as a **latency optimization only** — the sweep is the source of truth; a lost wake loses no events.

## Idempotency

Everything that mutates must be idempotent. Three layers:

1. **Message receipts** — automatic via the bus-scoped unit of work (above). Safe to retry commands and redeliver events. A command without a stable ID gets no deduplication, so every command with an idempotency need is keyed.
2. **External side effects** — pass idempotency keys derived from stable operation properties:
   ```typescript
   await stripe.charges.create({ amount }, { idempotencyKey: `${runId}-${nodeId}` })
   ```
   Webhook-driven messages reuse the provider's key as the message id (`stripe:event:evt_123`).
3. **DB level** — atomic insert, not check-then-insert: `.onConflictDoNothing()` / `.onConflictDoUpdate()`. No TOCTOU window.

## Adapters

An adapter is the anti-corruption layer (Evans) between a vendor and the application: it implements a port and translates the vendor's shapes into ours. Sources: Cockburn (hexagonal ports by purpose), Evans (anti-corruption layer = adapter + translator), Freeman & Pryce (a thin adapter layer over third-party APIs).

| Kind | File | Name |
|---|---|---|
| Port | `application/ports/<capability>.ts` | `I<Capability>`, named by what the application needs from the outside system, never by vendor or technology (`ICheckout`, `IProviderBilling`, `IAdsReports`, not `IStripe…`, `IGoogle…`, or `I…Api`) |
| Adapter | `infrastructure/<vendor>/<vendor>-<capability>.ts` | `<Vendor><Capability> implements I<Capability>`, one adapter per file |
| Webhook verifier | `infrastructure/<vendor>/<vendor>-webhook-verifier.ts` | `<Vendor>WebhookVerifier`: the inbound adapter; the API route calls it to verify a webhook and map it into our command |
| API client | `infrastructure/<vendor>/<vendor>-api-client.ts` | `<Vendor>ApiClient`, only when the vendor has no SDK |
| Mapper | `infrastructure/<vendor>/<vendor>-<topic>.mapper.ts` | `to<Type>`, both directions; a private function in the adapter when one adapter uses it |
| Wire schema | `infrastructure/<vendor>/<vendor>-<topic>.schema.ts` | Zod schemas for vendor payloads without SDK types (webhooks) |
| Errors | `infrastructure/<vendor>/<vendor>.errors.ts` | `<Vendor><Problem>Error` |
| Config | `infrastructure/<vendor>/<vendor>.config.ts` | per-environment vendor values |

- **A port speaks only our types**: domain types, or types the port file defines in our terms. Never SDK types, vendor field names (snake_case), or raw metadata bags. The adapter maps once; handlers and the domain never parse vendor data.
- **What, who, how:** the method names what is fetched (`findCallCostsBetween`); the port names the outside system asked (`IProviderBilling`); the adapter and API client hold how (HTTP, SDK). "Api" names how, so it never ends a port name. "Client" ends a port name only for our own Cloudflare binding, such as a Workflow or Durable Object client.
- Every adapter method: build the vendor request from our arguments → call the SDK or API client → map the answer with a mapper and turn vendor failures into our errors.
- A vendor may implement several ports; a port may have several vendors (`GoogleContactsProvider`, `MicrosoftContactsProvider`). The SDK client is built once at the composition root and injected.
- An adapter that wraps another of our ports, not a vendor, has no vendor in its name (`RateFileReader`).
- An adapter never imports another adapter. Inbound webhooks: the API route calls `<Vendor>WebhookVerifier`, which verifies and maps the payload into our command.
- Outbound DTO mappers (`*.dto.ts`, application) and inbound mappers (`*.mapper.ts`, infrastructure) are the only mapping homes.

## Repositories

Writes and entity reads go through repositories.

- **A repository persists one model** (an aggregate class or a plain type) and only loads or stores it. Method names start with `find`, `get`, `list`, `count`, `sum`, `has`, `insert`, `save`, or `delete`. No generic `update(id, fields)` and no business rules or state transitions in SQL: load the model, decide in the domain, then `save`.
- **One interface per model:** `I<Model>Repository` holds its reads and writes. Handlers depend on a `Pick` of the repositories they use.
- **Every statement goes through the base class** `[detect BasePostgresRepository]`: `this.read(operation, (db) => …)` for reads, `this.write((tx) => …)` for writes. Use only the handle that the callback receives.
- **Concurrency guard required:** `insert` fails on existing (`AlreadyExists`). Every stateful aggregate repository guards `save` with either optimistic `version` (`RevisionConflictError` on stale version) or pessimistic `SELECT ... FOR UPDATE` on `find`. Blind `UPDATE ... WHERE id = $1` on a stateful aggregate is forbidden. Every repository that persists an aggregate dispatches its raised events on `insert`, `save`, and `delete`.
- Choose the insert type for each aggregate before you write the handler. Never check, then insert: two concurrent requests both pass the check.
  - **Created once:** a repeat is a mistake. `insert` fails with `AlreadyExists`, and the caller reports it.
  - **Natural key, repeatable arrival:** the same input must return the same aggregate, such as a file identified by its hash. `insert` runs `ON CONFLICT (key) DO NOTHING RETURNING id`, then reads the existing ID. It returns the ID and dispatches events only for a new row. The handler returns the ID and does not report "new" or "existing".
- Each repository defines one `toDomain(row: DbRow): Entity` mapper for persisted entities.
- `toDomain` builds the entity's plain data and passes it to `Entity.restore(data)`.
- `toDomain` maps field names and flat database rows to nested plain data. It does not validate or parse values.
- When flat database nullability conflicts with a domain union, use a narrow cast before `restore`; the constructor enforces domain invariants.
- Writes map `entity.toPlainObject()` to the database insert or update shape inside the repository.
- Migrate old database values. Do not keep old-value conversion in `toDomain` after the migration.
- **Drizzle, never raw SQL in handlers.** Raw SQL only when Drizzle can't express the query — documented in the repo.

```typescript
export class ProductRepository extends PostgresRepository implements IProductRepository {
  async find(id: ProductId, userId: UserId): Promise<Product | null> {
    const row = await this.read('find product', (db) =>
      db.query.product.findFirst({
        where: and(eq(product.id, id), eq(product.userId, userId)),
      }),
    )
    return row === undefined ? null : this.toDomain(row)
  }

  private toDomain(row: DbProduct): Product {
    return Product.restore({
      id: row.id,
      state: { status: row.status, name: row.name },
    })
  }
}
```

Drizzle table definitions use the **array** return for indexes:

```typescript
sqliteTable('t', { ... }, (t) => [index('idx').on(t.col)])
```

## Domain Entities

Choose the model kind by behavior:

| Behavior | Kind |
|---|---|
| Commands change its state after creation | `EntityV2` aggregate |
| Written once, or replaced whole; no command, no event | plain readonly type |

An `EntityV2` aggregate declares an initial state, such as `"new"`, that lives only in memory, and a closing state, such as `"deleted"`, when it can be deleted. These are real states, not fake statuses. Never emit an event that no subscriber reads.

Rules for both kinds:
- Do not repeat Zod validation from HTTP or I/O boundaries, or database type, nullability, or constraint checks. Domain rules cover only what types and the schema cannot express.
- No database types, `fromPersistence`, or `toPersistence` in the domain.
- Time comes in as an argument (`at: Date`), never `new Date()`.

### EntityV2 aggregate

`[detect better-ship EntityV2]`. State-stored: the repository saves the data, never an event log. Nothing replays events.

1. **Data** is `{ id, state }` and nothing else (better-ship ≥ 0.73: `EntityV2<TId, TState, TCommand, TEvent>`). Every fact that a command sets lives in `state`, including a fact set at creation, so an event writes it. `state` is one tagged union on `status` with one member per status; each member writes out all its fields, and repeating shared fields is fine. Never merge statuses into one member (`status: 'a' | 'b'`) or split the union into group types.
2. **Entity command** is plain data with a `name`, local to the model file, not a bus message. It carries its time, such as `at`. All commands form one union, each member written inline with one literal `name`; no separate named command types.
3. **The model file owns its types.** Write the state, the command union, and value types such as a source out in full. Never derive them from a message (`Event['field']`) or with `Exclude` / `Extract`. A helper is a private static method of the class, never a top-level function.
4. **Command method.** A public method calls `this.execute({ name, … })`. It returns `void`, or a named reply only when a caller reads one. It never returns events.
5. **`decide`** maps each command name to `(data, command) => events`. It is pure. `[]` means nothing changes; a repeat or a race returns `[]`. A refusal throws a tagged `AppError` subclass for what a caller can cause, such as a business rule. Annotate with `satisfies Decide<Id, State, Command, Event>`.
6. **`evolve`** maps each event name to `(state, event) => state`. It is the only writer of state and cannot refuse. Annotate with `satisfies Evolve<State, Event>`.
7. **`invariants()`** returns named rules that hold in every state. Override it only for a rule that spans fields or statuses. `execute` and the constructor check it; a broken rule is a defect that only a bug or a bad row causes.
8. **Creation** is one static call, such as `CallerId.add(id, …, at)`. It builds the initial state, such as `{ status: 'new' }`, runs the creation command, and returns the model; the command's event's `evolve` writes the whole first state. The handler passes in the new id (`XId.create()`), the time, and any data a rule needs, such as the provider's other caller IDs; the model decides from them. The handler then calls `repo.insert(model)`, which fails with `AlreadyExists` on a race. No repository stores the initial state.
9. **Change.** The handler calls `repo.find(id)`, throws `NotFound` on `null`, calls the method, then calls `repo.save(model)`. A rule whose status check already narrows `state` needs nothing more. A getter or `evolve` handler that reads a created field narrows with one private static method that panics on the initial or closing state: only a code bug reaches it. The repository maps rows to `state` and back, and panics on the initial state in `toRow`.
10. **Deletion.** `model.delete(at)` raises the event and moves `state` to the closing state, such as `{ status: 'deleted' }`. The handler then calls `repo.delete(model)`, which removes the row. Policy such as "deleting a missing row is fine" stays in the handler.
11. **`restore(data)`** accepts exactly what `toPlainObject()` returns. The constructor is private.
12. **Events** have an explicit schema in the messages file. The repository dispatches raised events after `insert`, `save`, and `delete`.
13. **Tests.** Unit-test each command in memory: start from the creation call or `restore(data)`, run the command, assert the events (or the typed refusal) and the new state. Also assert that a saved model loads back the same, and that loading raises no event: `restore(model.toPlainObject())` equals the model and `collectEvents()` is empty. A load that raised events would send old events again on the next `save`.
14. **Lint.** `anti-slop` checks rules 1 to 3 in every file with an `EntityV2` class: `entity-state-one-status-per-variant`, `entity-command-one-name-per-variant`, `entity-model-no-derived-types`, and `entity-model-no-top-level-functions`.

```typescript
type ProfileState =
  | { readonly status: 'new' }
  | { readonly status: 'registered'; readonly credentialId: CredentialId; readonly maxCallSeconds: MaxCallSeconds }
type ProfileCommand =
  | { readonly name: 'Register'; readonly credentialId: CredentialId; readonly maxCallSeconds: MaxCallSeconds; readonly at: Date }
  | { readonly name: 'SetMaxCallLength'; readonly seconds: MaxCallSeconds; readonly at: Date }
type ProfileEvent = ProfileRegistered | MaxCallLengthChanged

export class CallingProfile extends EntityV2<UserId, ProfileState, ProfileCommand, ProfileEvent> {
  private constructor(data: EntityV2Data<UserId, ProfileState>) {
    super(data)
  }
  static register(id: UserId, credentialId: CredentialId, maxCallSeconds: MaxCallSeconds, at: Date): CallingProfile {
    const profile = new CallingProfile({ id, state: { status: 'new' } })
    profile.execute({ name: 'Register', credentialId, maxCallSeconds, at })
    return profile
  }
  static restore(data: EntityV2Data<UserId, ProfileState>): CallingProfile {
    return new CallingProfile(data)
  }

  // Only a code bug runs a change on a profile that was never registered.
  private static registered(state: ProfileState) {
    if (state.status !== 'registered') return panic(`A ${state.status} profile has no settings`)
    return state
  }

  setMaxCallLength(seconds: MaxCallSeconds, at: Date): void {
    this.execute({ name: 'SetMaxCallLength', seconds, at })
  }

  protected readonly decide = {
    Register: (data, command) => [messages.events.ProfileRegistered({ userId: data.id, credentialId: command.credentialId, maxCallSeconds: command.maxCallSeconds, occurredAt: toTimestamptz(command.at) })],
    SetMaxCallLength: (data, command) => {
      if (command.seconds === CallingProfile.registered(data.state).maxCallSeconds) return []
      return [messages.events.MaxCallLengthChanged({ userId: data.id, maxCallSeconds: command.seconds, occurredAt: toTimestamptz(command.at) })]
    },
  } satisfies Decide<UserId, ProfileState, ProfileCommand, ProfileEvent>

  protected readonly evolve = {
    ProfileRegistered: (_, event) => ({ status: 'registered', credentialId: event.credentialId, maxCallSeconds: event.maxCallSeconds }),
    MaxCallLengthChanged: (state, event) => ({ ...CallingProfile.registered(state), maxCallSeconds: event.maxCallSeconds }),
  } satisfies Evolve<ProfileState, ProfileEvent>
}

// handler: creation
const profile = CallingProfile.register(command.userId, command.credentialId, command.maxCallSeconds, deps.now())
await repos.callingProfiles.insert(profile)
```

### Plain readonly type

For a record with no behavior after creation, such as setup data or a provider rate.

1. **Model:** `export type X = { readonly … }`. No class, getters, `restore`, or `toPlainObject`.
2. **Creation:** a pure domain function (such as `toX(input, at)`) only when it derives a field or checks a rule. Otherwise the handler builds the object literal.
3. **Rules:** pure functions in the same domain file.
4. **Repository:** `insert` and `find` take and return the type. No `toDomain` class, no `dispatchEvents`.
5. **Events:** the model raises none. If a subscriber needs the fact, the handler emits it with `deps.events.emit` inside its transaction.

Data owned by an aggregate but never changed with it, such as one call's setup text, stays a separate plain record when no rule spans both. Merging it would load and lock it on every aggregate read.

### Legacy entities

`Entity` and a local `EvolvingEntity` are deprecated. Migrate a model to EntityV2 or a plain type when you change its commands; do not add a command to a legacy class. Mark each remaining use with `// oxlint-disable-next-line typescript/no-deprecated -- migrating to EntityV2`.

## `/core` Package Boundary

`packages/core` has two entry points — `index.ts` (full, server) and `client.ts` (browser-safe). Browser code imports `@<scope>/core/client` ONLY; the subpath is the firewall against pulling server-only modules into the bundle.

Core contains browser-safe contracts and domain types, plus explicitly separated server infrastructure where the project uses it. A wire-envelope module is required only by an existing envelope contract. **DB schema and migrations live in the app** (`apps/<app>/src/server/infrastructure/{db|persistence}/`), not in core.

## Published contracts

Classify the surface before you change a shape.

| Surface | Examples | Break rule |
|---|---|---|
| Internal | TanStack server functions that ship with the web client | Coordinated break allowed in the same deploy |
| Published | MCP tool input/output, extension contract, HTTP `/api`, outbound webhook payload, `@<scope>/core/client` schemas other clients import | Overlap, warn, then remove |

A published shape may change. It may not vanish in the same change that replaces it.

1. Ship the new field, tool, or shape next to the old one.
2. Mark the old one deprecated where a machine can see it: `Deprecation` + `Sunset` on HTTP, `deprecated: true` on an MCP tool or argument, `@deprecated` on an exported symbol.
3. State when it goes away (date, release, or no traffic for N days).
4. After that window, delete the old one in its own change.

Keep one business core. Fill both shapes from the same handler. Do not fork `/v1/` handlers. Do not keep dual fields forever.

A silent rename is forbidden. Keep the old path only if a client you cannot reach still depends on it.

Published rules:

- Consumers must ignore unknown fields.
- The DTO hides storage accidents. Do not publish a persistence shape.
- Expensive associations are off by default. The caller opts in.
- Any operation exposed to code (MCP, HTTP, extension) needs a rate limit. Tighter limits on expensive work. Return `Retry-After` on 429. Keep a per-customer kill switch.

### Pagination

- Small user-scoped lists: `?page=1&limit=20` (max 100) → `{ items, page, limit, total, hasNextPage, hasPrevPage }`.
- Unbounded collections (job history, audit, MCP list tools): cursor + `next` token. Query is `WHERE id > cursor ORDER BY id LIMIT n`. Never offset those lists.

---

## Platform Patterns

### Queue consumers

Class-based consumer in `entrypoints/queue/`:
- Per-message Sentry isolation scope.
- `classifyForRetry` — typed errors decide retry vs park; explicit exponential backoff with caps.
- `max_retries` + DLQ configured in wrangler.jsonc; poison messages parked; duplicates acked as skip.

### Cron / scheduled

- Cron registry (`entrypoints/scheduled/cron-registry.ts`) maps expressions → handlers; includes the outbox relay sweep.
- **Cron does not retry.** Each unit of work catches its own errors; one bad item must not kill the sweep.
- Local trigger: `curl "http://localhost:8787/cdn-cgi/handler/scheduled"`.

### Cloudflare Workflows

- One unit of work per step — steps are the retry boundary.
- Build dependencies inside each `step.do()`, never in the constructor: a Hyperdrive connection must not cross steps, and the engine can hibernate between them.
- **Fetch-then-record**: external call in one step, outcome recorded in the next; a retried step must never redo a committed effect.
- Intent → effect → outcome: mint durable intent (DB row) before the external effect.
- Map non-retryable typed errors to `NonRetryableError`; internal vs external step configs carry the retry policies.

### Durable Objects

In use: rate limiting (`RateLimiterDO`), outbox relay, agents/gates (Agents SDK), container supervisors. Wrap with `Sentry.instrumentDurableObjectWithSentry(...)`.

The constructor runs once per object in memory and serves many requests and alarms. Build dependencies per method or alarm, not in the constructor, and close the database at the end: Hyperdrive cleans up a Durable Object's socket only at hibernation or eviction, and an open socket blocks hibernation.

Migrations: each change = new migration, unique tag, append-only — never edit or remove shipped entries. **Default `new_sqlite_classes`** for new DOs; `new_classes` only with a documented reason (legacy DOs exist — don't migrate them unprompted). Use the new class name in code after rename; never manually create destination classes for rename/transfer.

```jsonc
"migrations": [
  { "tag": "v1", "new_sqlite_classes": ["SessionDO"] },
  { "tag": "v2", "renamed_classes": [{"from": "OldDO", "to": "NewDO"}] }
]
```

### Workers KV

Before adding, reviewing, or tuning a KV key, read [workers KV](references/workers-kv.md): long `cacheTtl` on keys that never change, versioned keys, shared keys, one read per request, write at publish time.

### Platform and CLI notes

For Containers, remote bindings, `wrangler types` / `cf-typegen`, Local Explorer API, and MCP server config, read [platform notes](references/platform-notes.md).
Read the `cloudflare`, `durable-objects`, `wrangler`, or `workers-best-practices` skill for platform changes in its scope.

### Deployment

**Workers, never Pages.** TanStack Start apps use `@cloudflare/vite-plugin`: `CLOUDFLARE_ENV=<env> vite build` resolves the env from `wrangler.jsonc` and generates a flattened `dist/server/wrangler.json` with computed `main`/`assets` — those fields are not hand-written.

Env names and deploy scripts are per-project — read `wrangler.jsonc` + `package.json` (e.g. `dev/preview/prod`, `dev/staging/test/prod`; `pnpm deploy` targets the pre-prod env, `pnpm deploy:prod` targets prod, both run migrations first).

---

## Database Workflow

Before a schema change, migration, or database query, read [database workflow](references/database-workflow.md). It covers D1 and Postgres detection, migration commands, migration rules, and constraint ownership.

## Testing

Before you write, review, or speed up a Worker, binding, or database test, read [Workers testing](references/testing.md).

## Security and operations

For Turnstile setup, repair, or CAPTCHA migration, use the official [Turnstile Spin skill](https://github.com/cloudflare/skills/tree/main/skills/turnstile-spin) first.
Start with its agent workflow, not manual setup or the dashboard.

For authentication, authorization, public inputs, uploads, or secret handling, read [security](references/security.md).
For backend performance, logging, metrics, or alerts, read [operations](references/operations.md).
To measure the speed or failures of a deployed Worker, read [measure a Worker](references/measure-worker.md).

### Secrets — dotenvx

- Encrypted `.env` files are committed; private keys (`.env.keys`) are gitignored. Scripts run under `dotenvx run --`.
- wrangler `secrets.required` manifests declare what prod needs.
- This is the secrets mechanism for these projects — it supersedes `.dev.vars`.

---

## Standards Not Yet Practiced (apply to new code; don't churn existing)

- **List pagination** on new list endpoints. Use the Published contracts rule: offset envelope for small user-scoped lists; cursor + `next` for unbounded collections.
- Branded IDs on every message payload (legacy payloads have plain strings).
