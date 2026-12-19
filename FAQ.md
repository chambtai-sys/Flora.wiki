# FAQ

## Is Flora on npm?

No. Flora is **not published on npm** — do not `npm install flora` expecting this project. Clone the repository and run `npm link` instead; see [Getting Started](Getting-Started).

## Does Flora really have zero dependencies?

Yes. Flora itself and every project it generates use only the Node.js standard library (`node:http`, `node:fs`, `node:test`, and friends). There is no `npm install` step for Flora or for generated projects, and nothing to audit in `node_modules` — there is no `node_modules`.

## Which Node.js version do I need?

Node.js 20 or newer.

## Will Flora overwrite my files?

Not by default. If the target directory already exists and is non-empty, Flora refuses to write into it. Pass `--force` only when you deliberately want to overwrite:

```bash
flora create api my-api --force
```

Use `--dry-run` to preview exactly which files Flora would create before writing anything:

```bash
flora create api my-api --dry-run
```

## What do generated projects include?

Every template generates a runnable, zero-dependency project with:

- `package.json` with `start` and `test` scripts (plus your `--description` and `--author` if provided)
- A README with run/test instructions
- A `.gitignore`
- A `node:test` test suite — run it with `npm test`

See [Templates](Templates) for the contents of each template.

## Is the `api` template production-ready?

No — it is a starting point. Items are stored in memory (data is lost on restart), and there is no authentication, rate limiting, or database. Add those before exposing it to real traffic.

## Is the `mcp` template a full MCP implementation?

No. It is a minimal skeleton that speaks newline-delimited JSON-RPC over stdio and implements `initialize`, `tools/list`, and `tools/call` with one example `echo` tool. It is meant to show the protocol's shape so you can extend it.

## Why was my project name rejected?

Names must start with a lowercase letter or a number, contain only lowercase letters, numbers, hyphens, and underscores, and be at most 100 characters. Path traversal (for example `../api`) is always rejected. See [Getting Started](Getting-Started#project-name-rules).

## Who made Flora?

Flora was originally created by **Jules**. Flora 2.0 is part of Project P.J, a rescue effort by PawOps to revive and modernize the project. See the credits on the [Home](Home) page.

## What license is Flora under?

MIT.
