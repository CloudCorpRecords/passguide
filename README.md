# passguide

eSIMpass travel eSIM catalog: destinations, live plan prices, device checks, destination docs. passguide is a local forwarding client for the hosted MCP service at www.esimpass.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_destinations`** — Find the eSIMpass travel eSIM for a place: a country ("Japan"), a region ("Europe", "Asia", "Global") or a city ("Tokyo", which is covered by its country's plans). Required: `query`.
- **`get_plans`** — The plans on sale for one destination right now, with live prices, data, validity and the product page URL. Required: `destination`.
- **`check_device`** — Whether a phone model supports eSIM, from the models eSIMpass documents (Apple, Samsung, Google). Required: `device`.
- **`create_checkout_link`** — A checkout URL on esimpass.com with one plan already selected. Required: `destination`, `plan`.
- **`search`** — Search eSIMpass destinations by place name, in the shape ChatGPT connectors use. Required: `query`.
- **`fetch`** — One destination as a document: plans, live prices and a checkout link per plan. Required: `id`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/passguide mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "passguide": {
      "command": "npx",
      "args": ["-y", "@reneturcios/passguide", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/passguide
docker run --rm ghcr.io/cloudcorprecords/passguide search_destinations '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
passguide search_destinations '{"query":"test query"}'
passguide get_plans '{"destination":"test destination"}'
passguide --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `PASSGUIDE_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://www.esimpass.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so passguide sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `passguide error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 6 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
