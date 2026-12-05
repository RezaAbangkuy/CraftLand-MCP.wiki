# Troubleshooting

Start with `doctor`. It checks Node.js, the configuration, the connection and the project folder, and tells you which check failed.

```bash
CRAFTLAND_MCP_URL=http://localhost:PORT/mcp npm run doctor
```

Where to look for logs: the proxy writes to **stderr**. Check your client's MCP log for lines that start with `[craftland-mcp]`.

## Startup and connection

| Symptom | Cause | Fix |
|---|---|---|
| `Set CRAFTLAND_MCP_URL ...` and the proxy exits | No connection mode is configured | Set `CRAFTLAND_MCP_URL`, or `CRAFTLAND_MCP_COMMAND` with `CRAFTLAND_MCP_ARGS` |
| The proxy does not start at all | Node.js is older than 20, or the path in the client config is wrong | Run `node --version`. Use an absolute path to `src/index.js` |
| Configuration cannot be read | `CRAFTLAND_MCP_HEADERS` is not valid JSON | Fix the JSON. `doctor` names this problem |
| `streamable HTTP failed (...), trying SSE` in the log | The server does not speak Streamable HTTP at that URL | Usually harmless. The proxy falls back to SSE. If SSE also fails, check that Craftland is running and the URL and port are right |
| `cannot reach the Craftland MCP server` in `doctor` | Craftland Studio is not running, or the URL or command is wrong | Start Craftland. Compare with the original `craftland_studio` entry |
| Tools appear twice | The original `craftland_studio` entry is still registered next to the proxy | Remove the original entry |
| A call times out | The tool needs more than the timeout | Raise `CRAFTLAND_TIMEOUT_MS` |

## Missing tools

| Symptom | Cause | Fix |
|---|---|---|
| The file tools are not listed | `CRAFTLAND_PROJECT_DIR` is not set | Set it to the folder that contains `Assets/` |
| Warning: no `Assets` folder in `CRAFTLAND_PROJECT_DIR` | Wrong folder | Point it at the project root, not at `Assets/` itself |
| A mirrored tool is missing | It is on the deny list, or Craftland no longer provides it | Check `CRAFTLAND_DENY`. Use `proxy_find_tools` to see the live list |
| `Tool X is blocked by CRAFTLAND_DENY` | You blocked it | Remove it from `CRAFTLAND_DENY` if that was a mistake |

## File tool errors

| Message | Meaning | Fix |
|---|---|---|
| `path must start with Assets/` | The path is not inside `Assets/` | Use a project-relative path such as `Assets/ECA/File.fcg` |
| `path escapes the Assets folder` or `path resolves outside the project folder` | The path or a symlink leads outside the project | Use a real path inside the project |
| `give exactly one of content or edits` | Both or neither was passed | Pass one of them |
| `edit #N: old_str found X times, need exactly 1 (nothing was written)` | The text to replace is not unique, or not found | Make `old_str` longer so it matches once |
| `edits need an existing file` | `edits` was used on a missing file | Use `content` with `create: true` |
| `... does not exist; pass create=true with content` | The file is missing | Pass `create: true` and `content` |
| `binary file: only text assets can be edited` | The file contains binary data | Edit it in the editor instead |
| `file too large (limit 5 MB)` | The result would exceed 5 MB | Split the content |
| `editor refresh failed` | The file **is written to disk**, but the editor did not refresh | Check that Craftland is running, then call `proxy_sync_assets` |
| `more than 1000 changed files: narrow since` | Too many files changed | Pass a more recent `since` |
| `no backups for <path>` | Nothing was backed up for that file | Backups exist only for edits made with backup on |
| `unknown version ...` | The version string is wrong | Call `proxy_restore_asset` with `list: true` |

## `proxy_batch` errors

| Message | Fix |
|---|---|
| `calls must be an array of 1-50 items` | Send between 1 and 50 calls |
| `nested proxy_ tools are not allowed` | Call `proxy_` tools directly, not inside a batch |
| `stopped after an error; N call(s) skipped` | A sequential batch hit an error. Fix it, or set `stopOnError` to `false` |

## `proxy_diagnose` shows nothing

An empty report only means there are no new console entries. The console only holds code that has already run.

1. Play the map in the editor, then call `proxy_diagnose` again.
2. Pass `since: "all"` to read older entries.
3. Add `types: ["error", "warning"]` to include warnings.
4. Remove `category` or `keyword` filters that may hide entries.
5. To get source snippets, set `CRAFTLAND_PROJECT_DIR`.

## Results look out of date

Static lookups are cached for five minutes. Set `CRAFTLAND_CACHE_TTL_MS=0` to rule the cache out. See [Architecture](Architecture#read-cache).

## Still stuck?

Open an issue with:

- the output of `doctor`
- the relevant `[craftland-mcp]` lines from your client's MCP log, with any tokens removed
- your client, your operating system and your Node.js version
- whether Craftland starts through a URL or a command

Reports from real installs are especially welcome, in English or Bahasa Indonesia: https://github.com/RezaAbangkuy/CraftLand-MCP/issues

Next: [FAQ](FAQ)
