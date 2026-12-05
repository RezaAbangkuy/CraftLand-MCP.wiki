# Configuration

The proxy is configured with environment variables. Five options can also be passed as command-line flags, and a flag always overrides its environment variable.

## Quick reference

| Variable | Flag | Default | Purpose |
|---|---|---|---|
| `CRAFTLAND_MCP_URL` | `--url` | none | URL of the Craftland MCP server |
| `CRAFTLAND_MCP_COMMAND` | `--command` | none | Executable that starts a stdio Craftland MCP server |
| `CRAFTLAND_MCP_ARGS` | `--args` | none | Arguments for the command |
| `CRAFTLAND_MCP_HEADERS` | | none | Extra HTTP headers as JSON. URL mode only |
| `CRAFTLAND_DENY` | `--deny` | none | Tools to hide and block |
| `CRAFTLAND_TIMEOUT_MS` | | `600000` | Per-call timeout |
| `CRAFTLAND_CACHE_TTL_MS` | | `300000` | Read cache lifetime. `0` turns it off |
| `CRAFTLAND_PROJECT_DIR` | `--project` | none | Project folder. Turns on the file tools |
| `CRAFTLAND_LOG_DELAY_MS` | | `1000` | Wait before reading editor errors |
| `CRAFTLAND_CREDIT` | | `on` | Set to `off` to hide the runtime creator credit |

## Connecting to Craftland

Set **one** of the two modes.

| Variable | Description |
|---|---|
| `CRAFTLAND_MCP_URL` | URL of the Craftland MCP server. Streamable HTTP is tried first. If that fails, the proxy falls back to SSE and logs the reason |
| `CRAFTLAND_MCP_COMMAND` | Executable that starts a stdio Craftland MCP server |
| `CRAFTLAND_MCP_ARGS` | Arguments for the command. Either a JSON array such as `["a","b"]`, or a string separated by spaces |
| `CRAFTLAND_MCP_HEADERS` | A JSON object of extra HTTP headers, for example an auth token. Only used in URL mode |

Rules:

- If both a command and a URL are set, **the command wins**.
- If neither is set, the proxy exits with `Set CRAFTLAND_MCP_URL ...`.
- If `CRAFTLAND_MCP_HEADERS` is not valid JSON, the configuration cannot be read. `doctor` reports this clearly.

> [!WARNING]
> `CRAFTLAND_MCP_HEADERS` may hold a secret such as a token. Keep it in your client's private config, never in a repository.

## Behavior

### `CRAFTLAND_DENY`

A comma-separated list of tool names to hide and block, for example:

```text
CRAFTLAND_DENY=asset-delete,fc-asset-registration-remove
```

Denied tools disappear from the tool list, calls to them fail with a clear message, and they also fail inside `proxy_batch`. `doctor` warns about names that do not match any upstream tool. See [Safety and Limits](Safety-and-Limits).

### `CRAFTLAND_TIMEOUT_MS`

Per-call timeout in milliseconds. Default `600000` (10 minutes), so slow tools such as `game-build` can finish. The timer resets whenever the server reports progress. Raise it if a legitimate call times out.

### `CRAFTLAND_CACHE_TTL_MS`

How long cached read results live, in milliseconds. Default `300000` (five minutes). `0` turns the cache off. See [Architecture](Architecture#read-cache) for what is cached and when it is cleared.

## File tools

Setting `CRAFTLAND_PROJECT_DIR` turns on the file tools. Without it they are not listed at all.

| Variable | Description |
|---|---|
| `CRAFTLAND_PROJECT_DIR` | Absolute path of the Craftland project folder, the one that contains `Assets/` |
| `CRAFTLAND_LOG_DELAY_MS` | How long `proxy_write_asset` waits after a refresh before reading editor errors, and how long `proxy_diagnose` waits after a build, so the compile step can report. Default `1000`. `0` means no wait |

Everything the file tools touch stays inside `<project>/Assets`. Backups and temporary files go to `<project>/.craftland-mcp/`, so add that folder to your `.gitignore`. See [File Tools](File-Tools).

## Creator credit

| Variable | Description |
|---|---|
| `CRAFTLAND_CREDIT` | On by default. Set to `off` (also `0`, `false`, `no` or `hide`) to hide the runtime credit |

The runtime credit appears in three places: one line in the startup log, the last line of `doctor`, and a short note at the end of the description of every `proxy_*` tool. It is never added to the result of a Craftland tool. The `LICENSE` and `NOTICE` files and the notices in the source headers are not affected by this setting. See [License and Credit](License-and-Credit).

## Notes on number values

`CRAFTLAND_TIMEOUT_MS` and `CRAFTLAND_CACHE_TTL_MS` fall back to their defaults if the value is not a valid number. `CRAFTLAND_LOG_DELAY_MS` falls back to `0` for an invalid value, and uses `1000` only when it is not set at all.

## Example configurations

**Minimal, URL mode**

```text
CRAFTLAND_MCP_URL=http://localhost:PORT/mcp
```

**Editing enabled, destructive tools blocked**

```text
CRAFTLAND_MCP_URL=http://localhost:PORT/mcp
CRAFTLAND_PROJECT_DIR=/absolute/path/to/project
CRAFTLAND_DENY=asset-delete,fc-asset-registration-remove
```

**Always-fresh lookups, long-running builds**

```text
CRAFTLAND_MCP_URL=http://localhost:PORT/mcp
CRAFTLAND_CACHE_TTL_MS=0
CRAFTLAND_TIMEOUT_MS=1800000
```

**URL mode with an authentication header**

```text
CRAFTLAND_MCP_URL=https://example.invalid/mcp
CRAFTLAND_MCP_HEADERS={"Authorization":"Bearer <your-token>"}
```

Next: [Proxy Tools](Proxy-Tools)
