# Platform and CLI Notes

Reference notes for Cloudflare Containers, remote bindings, typegen, Local Explorer, and MCP server configuration.

## Containers

Reference usage: a Python service (`uv`/`pyproject.toml`) in its own app directory. The TanStack Start app's `wrangler.jsonc` `containers` entry points at its Dockerfile with a supervising Durable Object (`class_name`), wrapped with Sentry instrumentation. Build Linux/amd64 images; Wrangler uploads them to Cloudflare Registry.

## Remote bindings

`"remote": true` on a binding connects local dev to deployed resources (billing applies).

- **Supported:** AI, D1, KV, R2, Queues, Vectorize, Workflows.
- **Local-only:** Durable Objects, Hyperdrive, Rate Limiting.
- Vitest always uses local simulations of bindings.

## Typegen

Run the project's `cf-typegen` script after configuration or binding changes. Never edit generated types.

- Plain `wrangler types` combines configured environments into strict unions and emits `Cloudflare.<EnvName>Env`.
- Use `--env` only when generating for one environment intentionally. Never hide differences with `--strict-vars=false`.
- For cross-Worker RPC, pass the caller and every bound Worker configuration with repeated `-c` flags.
- Keep required binding names in each environment so Wrangler resolves `Service<typeof Entrypoint>` without casts.

## Local Explorer API

Cloudflare Vite exposes local resources at `http://localhost:<project-port>/cdn-cgi/explorer/api`.
Discover the active project URL from configuration or process output. Never assume a shared port.
Fetch the OpenAPI schema from that API root before using it. Use only documented operations.

## MCP Server Config

MCP tool input and output schemas are published contracts. Change them with overlap, warn, then remove.

```bash
claude mcp add --transport http <name> <url> --header "Authorization: Bearer <token>"
```

Windows npx servers need the `cmd /c` wrapper:

```json
{ "command": "cmd", "args": ["/c", "npx", "-y", "@package/name"] }
```
