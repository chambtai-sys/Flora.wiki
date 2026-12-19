# Getting Started

## Requirements

- Node.js 20 or newer
- Git (to clone the repository)

Flora has zero dependencies — there is nothing to `npm install`.

## Install

Flora is **not published on npm**. Install it from the repository:

```bash
git clone https://github.com/chambtai-sys/Flora.git
cd Flora
npm link
```

`npm link` puts the `flora` command on your PATH. Prefer not to link? Run it directly with `node bin/flora.js ...` from the cloned repository.

## First steps

List the available templates:

```bash
flora list
```

Create a project (choose `api`, `tool`, `mcp`, or `web`):

```bash
flora create api my-api
flora create tool my-tool
flora create mcp my-mcp-server
flora create web my-site
```

Then run it:

```bash
cd my-api
npm start
npm test
```

No `npm install` step is needed — generated projects use only the Node.js standard library.

## Options

| Flag | Description |
| --- | --- |
| `--dry-run` | Preview the files Flora would create, without writing anything. |
| `--force` | Overwrite a non-empty target directory. Without it, Flora refuses to write into a directory that already contains files. |
| `--description "..."` | Set the description in the generated `package.json` and README. |
| `--author "..."` | Set the author in the generated `package.json`. |

Examples:

```bash
# Preview first, write nothing
flora create api my-api --dry-run

# Personalize the generated project
flora create api my-api --description "My first API" --author "Your Name"

# Regenerate into a directory that already has files
flora create api my-api --force
```

> ⚠️ `--force` overwrites files in the target directory. Preview with `--dry-run` first if you are unsure.

## Project name rules

Project names must:

- start with a lowercase letter or a number;
- contain only lowercase letters, numbers, hyphens (`-`), and underscores (`_`);
- be at most 100 characters long.

Valid: `my-api`, `tool2`, `my_mcp_server`

Invalid: `MyAPI` (uppercase), `-api` (starts with a hyphen), `../api` (path traversal — always rejected)

## Running Flora's own tests

From the cloned Flora repository:

```bash
npm test
```

This runs Flora's `node:test` suite, which covers the CLI, template generation, name validation, and the generated projects.

## Next steps

- [Templates](Templates) — what each template contains
- [FAQ](FAQ) — common questions
- [Home](Home) — back to the wiki home
