# Proxy Tools

Three tools are always available: `proxy_batch`, `proxy_find_tools` and `proxy_diagnose`. They are added by the proxy on top of the mirrored Craftland tools. Their descriptions end with a short creator credit unless `CRAFTLAND_CREDIT=off`.

| Tool | One line |
|---|---|
| [`proxy_batch`](#proxy_batch) | Run up to 50 tool calls in one request |
| [`proxy_find_tools`](#proxy_find_tools) | Search the tool catalog without loading every schema |
| [`proxy_diagnose`](#proxy_diagnose) | Read the console and point each error at a file and line |

---

## `proxy_batch`

Runs several tool calls in one request. This is the main way to cut round trips.

### Arguments

| Argument | Type | Description |
|---|---|---|
| `calls` | array, 1 to 50 items | Each item is `{ "name": string, "arguments": object }` |
| `parallel` | boolean | Run all calls at once. Only for independent calls. `stopOnError` is ignored |
| `stopOnError` | boolean | Sequential mode only. Default `true` |

### Behavior

- **Sequential** (default): calls run in order and stop at the first error unless `stopOnError` is `false`.
- **Parallel**: all calls start together. Use it only when no call depends on another.
- Each call is reported as `[i/n] tool-name ok` or `[i/n] tool-name ERROR`, followed by that call's own content. Images and structured output are preserved.
- If the batch stopped early, a final line says how many calls were skipped.
- If any call failed, the whole result is marked as an error.
- Nested `proxy_` tools, including the file tools, are rejected.
- Tools on the deny list fail individually.
- Calls go through the same cache as normal calls, and a write inside a batch clears the cache.

### Example

```json
{
  "calls": [
    { "name": "asset-import", "arguments": { "sourcePaths": ["C:\\Downloads\\hero.fbx"], "directoryPath": "Assets/Models" } },
    { "name": "asset-refresh", "arguments": { "targets": ["Assets/Models"] } },
    { "name": "asset-list", "arguments": { "assetType": "mesh" } }
  ],
  "stopOnError": true
}
```

> [!TIP]
> Put dependent steps in a sequential batch (import, then refresh, then list). Put independent reads in a parallel batch (several `eca-get-*` lookups).

---

## `proxy_find_tools`

Searches the Craftland tool catalog by keyword and category. It searches only the mirrored upstream tools.

### Arguments

| Argument | Type | Description |
|---|---|---|
| `query` | string | Words that must **all** appear in the tool name or description. Case-insensitive |
| `category` | string | The part of the tool name before the first `-`, for example `asset`, `eca`, `timeline` |
| `limit` | number | Maximum results. Default `15` |

### Behavior

- With **no arguments**, it returns the number of tools and the categories with their counts.
- Otherwise it returns `N match(es)` and one line per tool: the name, a short description (up to 140 characters), and the required arguments.
- Categories are **name prefixes**. They are not the same as the grouping used in the [Tool Catalog](Tool-Catalog), so a tool such as `read-raw-asset` has the category `read`.

### Examples

Discover what exists:

```json
{}
```

Search by words:

```json
{ "query": "entity update" }
```

Narrow to a category:

```json
{ "category": "eca", "query": "graph block", "limit": 30 }
```

---

## `proxy_diagnose`

Finds out what is wrong in the project and points at the file to fix.

> [!IMPORTANT]
> `proxy_diagnose` does **not** run the game. The Craftland MCP server has no playtest tool. Play the map in the editor first, then call `proxy_diagnose` to read what the console collected.

### What it does

1. Optionally runs `game-build` (debug or release) and waits `CRAFTLAND_LOG_DELAY_MS`.
2. Reads the editor console with `game-console-get-logs`, one call per severity.
3. Keeps entries inside the time window.
4. Groups identical messages and counts them.
5. Looks in each message for an `Assets/...` path with a line number, and shows the source around that line. This needs `CRAFTLAND_PROJECT_DIR`.
6. Optionally captures `camera-screenshot` and `ui-snapshot`.

A step that fails is noted in the report instead of failing the whole call.

### Arguments

| Argument | Type | Description |
|---|---|---|
| `build` | `"debug"` or `"release"` | Run `game-build` first. Omit to only read the console |
| `since` | number or string | `"last"` (default), `"all"`, minutes back as a number, or an ISO time. With `build`, the default is only entries from that build |
| `types` | array | `"error"` and/or `"warning"`. Default `["error"]` |
| `category` | string | One log source: `editor`, `client`, `server`, `ai`, `system`, `build`, `resource`, `release` |
| `keyword` | string | Only entries that contain this text |
| `context` | number | Source lines shown above and below the error line. Default `3`, maximum `20` |
| `maxIssues` | number | Default `20`, maximum `100` |
| `screenshot` | boolean | Also capture `camera-screenshot` (the editor 3D view, not a playtest) |
| `ui` | boolean | Also capture `ui-snapshot` |

`"last"` means since the previous `proxy_diagnose` call, or since the proxy started.

### Illustrative report

The exact text can differ, but the report follows this shape:

```text
build (debug): ok
console since 14:02:11: 2 distinct issue(s) from 4 entries (2 error, 0 warning)

1. [error x3] client: attempt to index nil value
   first 14:02:11, last 14:02:15
   file: Assets/ECA/WeaponPickup.fcg:12
       9 | ...
      10 | ...
   >  12 | ...

Next: fix the files with proxy_write_asset, then call proxy_diagnose again with build to check.
```

### An empty report does not mean the game works

An empty report only means the console has no new entries. The console only shows code that has already run, so untested paths stay invisible. Play the map, then call it again, or pass `since: "all"` to read older entries.

### The standard loop

```mermaid
flowchart LR
    A[Play the map in the editor] --> B[proxy_diagnose]
    B --> C[Fix the file with proxy_write_asset]
    C --> D["proxy_diagnose with build: debug"]
    D -- errors remain --> C
    D -- clean --> E[Play again to confirm]
```

Next: [File Tools](File-Tools)
