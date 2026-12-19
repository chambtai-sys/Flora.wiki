# Templates

Flora 2.0 ships four templates. Run `flora list` to see them from the CLI. Every generated project is zero-dependency, includes a README and a `node:test` test suite, and needs no `npm install`.

## `api` — REST API

```bash
flora create api my-api
cd my-api
npm start   # listens on PORT (default 3000)
npm test
```

A REST API built on `node:http`:

- `GET /` — service info
- `GET /health` — health check
- `GET /items` — list items
- `POST /items` — create an item (`{ "name": "..." }`)
- `GET /items/:id` — fetch one item
- `PUT /items/:id` — replace an item
- `DELETE /items/:id` — delete an item
- JSON error responses, request-body size limits, and input validation

> Items are stored **in memory** — data is lost when the server restarts. There is no authentication, rate limiting, or database; this is a starting point, not a production service.

## `tool` — command-line tool

```bash
flora create tool my-tool
cd my-tool
npm start
node src/index.js greet Flora
npm test
```

A CLI with subcommands and argument parsing:

- `greet <name>` — greet someone
- `version` — print the version
- `help` — show usage

Unknown commands and missing arguments produce clear error messages. Add your own commands in `src/index.js`.

## `mcp` — Model Context Protocol server

```bash
flora create mcp my-mcp-server
cd my-mcp-server
npm start   # speaks JSON-RPC over stdio
npm test
```

A **minimal** [Model Context Protocol](https://modelcontextprotocol.io) server skeleton speaking newline-delimited JSON-RPC 2.0 over stdio:

- `initialize` — protocol handshake
- `tools/list` — lists the example `echo` tool
- `tools/call` — runs the `echo` tool
- JSON-RPC error responses for unknown methods and tools

> This is an honest, minimal skeleton — not a full MCP implementation. It covers the basic request/response flow so you can see how the protocol works and extend it with real tools, resources, and prompts.

## `web` — static web app

```bash
flora create web my-site
cd my-site
npm start   # serves on PORT (default 3000)
npm test
```

A static web app served by a zero-dependency static file server:

- `public/index.html` — page markup
- `public/styles.css` — styling
- `public/app.js` — a small interactive demo (a counter)
- Correct content types, a 404 page, and path-traversal protection in the server

Open <http://localhost:3000> after `npm start`.

## Shared by every template

- `package.json` with `start` and `test` scripts (your `--description` and `--author` are filled in)
- A README explaining how to run and test the project
- A `.gitignore`
- Tests using the built-in `node:test` runner — run them with `npm test`

See [Getting Started](Getting-Started) for creation flags and [FAQ](FAQ) for common questions.
