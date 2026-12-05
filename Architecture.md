# Architecture

How CraftLand MCP works internally. Useful if you want to trust it, debug it or contribute to it.

## The big picture

```mermaid
flowchart TB
    subgraph Client["MCP client"]
        A[AI agent]
    end
    subgraph Proxy["CraftLand MCP, one Node.js process"]
        S["Server side<br/>stdio"]
        R[Request router]
        K[(Read cache)]
        D[Deny list]
        E["Proxy tools<br/>batch, find, diagnose"]
        F[File tools]
        U[Upstream client]
    end
    subgraph Craftland["Craftland Studio"]
        M["craftland_studio<br/>MCP server"]
    end
    A -- stdio --> S --> R
    R --> D
    R --> E
    R --> F
    R --> K --> U
    D --> U
    E --> U
    F --> U
    U -- "URL or command" --> M
```

The proxy is both a **server** (to your agent, over stdio) and a **client** (to Craftland). It opens no network port of its own.

## Startup sequence

1. Read configuration from flags and environment variables.
2. Connect upstream. For a URL, Streamable HTTP is tried first and SSE is the fallback. For a command, the proxy starts the process and talks over stdio.
3. Log the creator credit (unless hidden) and the upstream server name and version.
4. Create the proxy server. It copies the upstream **name, version and instructions**, and advertises resources and prompts only if upstream has them.
5. Register the request handlers and the change notifications.
6. Start serving over stdio, then log `proxying N tools`.

Nothing about the Craftland tools is hard-coded. The list is read from upstream every time it is requested.

## How a request is handled

| Request | What happens |
|---|---|
| List tools | Fetches upstream tools, removes denied ones, and on the first page appends the proxy's own tools |
| Call a proxy tool | Handled locally. Batch, find, diagnose and the file tools call upstream tools through the same internal path |
| Call a mirrored tool | Deny check, then cache lookup for cacheable tools, then forwarded upstream |
| Resources and prompts | Forwarded unchanged, when upstream supports them |

Results from mirrored tools are passed through **untouched**, including images from `camera-screenshot` and `ui-snapshot`. The proxy does not validate or rewrite them.

### Why own tools appear on the first page only

Tool lists can be paginated. The proxy appends its own tools to the first page only, so they are not repeated on every page.

## Read cache

The cache avoids asking Craftland the same static question twice.

| Aspect | Behavior |
|---|---|
| What is cached | Schemas, catalogs and project metadata. The exact list is in [Tool Catalog](Tool-Catalog#cached-lookups) |
| Key | Tool name plus arguments |
| What is stored | Successful results only |
| Lifetime | `CRAFTLAND_CACHE_TTL_MS`, default five minutes. `0` turns it off |
| Never cached | State-dependent tools such as `asset-get`, `asset-list`, `asset-entity-get` |

The cache is cleared when:

- a tool whose name contains any of these words succeeds: `create`, `update`, `upsert`, `delete`, `remove`, `import`, `refresh`, `set-`, `add-`, `clone`, `instantiate`, `detach`, `save`, `build`, `paste`, `connect`, `apply`, `recommend`, or
- Craftland sends a `tools/list_changed` notification.

> [!NOTE]
> The cache only learns about changes that pass through the proxy or that Craftland announces. If you change something by hand in the editor and a cached schema looks stale, wait for the TTL, or set `CRAFTLAND_CACHE_TTL_MS=0` to rule the cache out.

## Notifications

When Craftland says its tool, resource or prompt list changed, the proxy forwards that notification so clients refresh on their own. A tool list change also clears the cache.

## Reconnecting

If the upstream connection closes during a call, the proxy reconnects **once** and retries the call. Notification handlers are wired up again after reconnecting. A second failure is reported to the caller.

## Timeouts

Each upstream call has a timeout (default 10 minutes) that resets whenever the server reports progress. This lets slow tools such as `game-build` finish.

## The deny list

Denied tools are removed from the tool list and rejected at call time with an `Invalid params` style error that names `CRAFTLAND_DENY`. Because `proxy_batch` and the file tools call through the same internal path, the block also holds inside them.

## Logging

All logs go to **stderr**, prefixed with `[craftland-mcp]`. Standard output belongs to the MCP stream, so logs can never corrupt it.

## Shutdown

On `SIGINT`, `SIGTERM` or when standard input closes, the proxy closes the upstream connection and exits.

## Creator credit signing

Proxy tool definitions are passed through a signing step that appends a short credit to the description, unless `CRAFTLAND_CREDIT` is off. Signing the same tool twice changes nothing. Mirrored tools and every tool result are never touched.

## Source map

| File | Responsibility |
|---|---|
| `src/index.js` | Upstream connection, request forwarding, notifications, startup |
| `src/extras.js` | Read cache, `proxy_batch`, `proxy_find_tools` |
| `src/files.js` | The four file tools and path safety |
| `src/diagnose.js` | `proxy_diagnose` |
| `src/doctor.js` | The `doctor` command |
| `src/brand.js` | The creator credit and its on/off switch |

Next: [Safety and Limits](Safety-and-Limits)
