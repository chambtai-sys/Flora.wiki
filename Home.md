# Flora 🌸

**Create perfect APIs and tools in just one CLI.**

Flora is a zero-dependency Node.js scaffolding CLI that generates runnable starter projects — no `npm install` needed for the generated code. Everything it produces runs on the Node.js standard library alone (Node.js 20+).

## Flora 2.0 highlights

- **Four templates** — `api`, `tool`, `mcp`, and `web`
- **Zero dependencies** — Flora and every generated project run on the Node.js standard library alone
- **`flora list`** — see the available templates
- **`--dry-run`** — preview the files Flora would create without writing anything
- **`--description` / `--author`** — personalize the generated `package.json` and README
- **`--force`** — overwrite a non-empty target directory (without it, Flora refuses)
- **Safer generation** — project names are validated, path traversal is rejected, and Flora refuses to overwrite non-empty directories unless you pass `--force`
- **Tests everywhere** — Flora ships with a `node:test` suite, and every generated project includes its own tests

## Templates

| Template | What you get |
| --- | --- |
| `api` | A REST API on `node:http` with in-memory CRUD for items, a health check, JSON error responses, and tests |
| `tool` | A command-line tool with subcommands (`greet`, `version`, `help`), argument parsing, and tests |
| `mcp` | A minimal Model Context Protocol server skeleton speaking newline-delimited JSON-RPC over stdio, with `initialize`, `tools/list`, and `tools/call` |
| `web` | A static web app — HTML, CSS, and JavaScript with a small interactive demo — served by a zero-dependency static file server |

See [Templates](Templates) for what each template contains and how to run and test it.

## Quick start

Flora is not published on npm. Clone the repository and link the CLI:

```bash
git clone https://github.com/chambtai-sys/Flora.git
cd Flora
npm link
flora list
flora create api my-api
cd my-api
npm start
```

See [Getting Started](Getting-Started) for installation details, every flag, and project-name rules. Common questions are answered in the [FAQ](FAQ).

## Credits

- **Jules** — original author of Flora. The Flora 2.0 rescue in Project P.J builds on Jules' work; thank you, Jules! 🌸
- **PawOps** — Project P.J rescue team, responsible for the Flora 2.0 revival.

## License

MIT — see the [LICENSE](https://github.com/chambtai-sys/Flora/blob/main/LICENSE) file in the repository.
