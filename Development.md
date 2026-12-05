# Development

For contributors. How the project is laid out, how to run the tests, and how to add something.

## Setup

```bash
git clone https://github.com/RezaAbangkuy/CraftLand-MCP.git
cd CraftLand-MCP
npm install
npm test
```

Requires Node.js 20 or newer. CI runs the tests on Node 20 and 22, on Ubuntu and Windows.

## Repository layout

```text
src/index.js     proxy server: upstream connection, request forwarding
src/extras.js    read cache, proxy_batch, proxy_find_tools
src/files.js     file tools: write, restore, sync and search assets
src/diagnose.js  proxy_diagnose
src/doctor.js    setup checks for the doctor command
src/brand.js     creator credit and its on/off switch
test/            mock upstream server and end-to-end proxy tests
docs/            configuration and tool catalog (English and Indonesian), short translations
assets/          banner, feature cards, diagrams, demo
llms.txt         compact reference for AI agents
```

## How tests work

The tests start the real proxy against a **mock Craftland server**, so they cover the proxy end to end without needing Craftland Studio. They include mirroring, call forwarding, the deny list, the cache, batching, tool search, console diagnosis, the file tools, unsafe paths, and starting through a symlink the way npm installs it.

Coverage gaps worth knowing:

- `proxy_search_assets` has no test in the suite yet. This is a good first contribution.
- Nothing has been verified against a live Craftland Studio install.

## The credit guard test

`test/brand.test.js` protects the creator credit. It fails if:

- a file in `src/` loses its creator header (the creator name must appear in the first six lines),
- the `LICENSE` or `NOTICE` file is missing or does not look right, or
- the on/off behavior of `CRAFTLAND_CREDIT` breaks.

**When you add a new file under `src/`, copy the header comment from an existing file.** Without it the test fails.

## Adding a proxy tool

1. Define the tool as an object with `name`, `description` and `inputSchema`, in the array of the module it belongs to (`EXTRA_TOOLS`, `DIAG_TOOLS` or `FILE_TOOLS`), or in a new module.
2. Export an `isYourTool(name)` check and a handler that returns an MCP result.
3. Wire it into `src/index.js`: add the tool list to `ownTools`, and route the call in the `CallToolRequestSchema` handler.
4. Never throw for expected failures. Return a result with `isError: true` and a clear message, as the existing tools do.
5. Call upstream through the passed-in `callTool`, so the deny list and the cache apply.
6. Do not allow the tool inside `proxy_batch` unless there is a good reason. Names starting with `proxy_` are rejected there.
7. Add tests against the mock server.
8. Update the documentation: `README.md`, `README.id.md`, `docs/configuration.md`, `docs/id/configuration.md`, `docs/tools.md` and `llms.txt`.

Credit signing is applied automatically to everything in `ownTools`.

## Principles

| Principle | What it means |
|---|---|
| Stay transparent | Mirrored tools and their results pass through untouched |
| Discover, do not hard-code | The Craftland tool list is read at runtime |
| Fail safe | Optional steps never break the main flow. Report them instead |
| Stay inside `Assets/` | File tools never leave the project folder |
| Stdout is for MCP | Log to stderr only |
| Be honest in docs | Do not claim features that are untested, or numbers that were never measured |

## Pull requests

1. Fork the repository and create a branch.
2. Make a focused change, with tests.
3. Run `npm test`.
4. Update the docs in both English and Indonesian where the behavior changed.
5. Open a pull request using the template.
6. Read `CONTRIBUTING.md` and the Code of Conduct first.

Note that the contribution is licensed under Apache 2.0.

## Reporting results from real installs

The most valuable contribution right now is a report from a real Craftland Studio install. Open an issue or a Discussion with:

- how Craftland is exposed (URL or command)
- your client, operating system and Node.js version
- the output of `doctor`
- what worked, and what did not

## Ideas and questions

Use GitHub Discussions. Ideas go in the Ideas category. Bugs go to Issues.
