# File Tools

Four tools that work on files in your project folder, so changes can be applied while Craftland Studio stays open.

> [!NOTE]
> The file tools are only listed when `CRAFTLAND_PROJECT_DIR` is set. They cannot be nested inside `proxy_batch`.

| Tool | One line |
|---|---|
| [`proxy_write_asset`](#proxy_write_asset) | Edit a text file on disk, with backup and verification |
| [`proxy_restore_asset`](#proxy_restore_asset) | Restore a file from its backup |
| [`proxy_sync_assets`](#proxy_sync_assets) | Refresh files changed on disk by something else |
| [`proxy_search_assets`](#proxy_search_assets) | Search text in files and return file and line |

## Rules that apply to every file tool

| Rule | Detail |
|---|---|
| Confined to `Assets/` | Paths must start with `Assets/`. An `asset://` prefix is accepted. Anything that escapes the folder is rejected |
| Symlink guard | The nearest existing parent must really live inside the project folder |
| Text only | Binary files are refused. Files over 5 MB are skipped or refused |
| State folder | Backups and temporary files live in `<project>/.craftland-mcp/`. Add it to `.gitignore` |

---

## `proxy_write_asset`

Edits a text asset on disk while the editor stays open. A typical target is an ECA script such as `Assets/ECA/WeaponPickup.fcg`.

### The flow

```mermaid
sequenceDiagram
    participant A as Agent
    participant P as CraftLand MCP
    participant D as Disk
    participant C as Craftland Studio
    A->>P: proxy_write_asset
    P->>C: asset-save (keep unsaved editor changes)
    P->>D: read current file
    P->>D: back up previous version
    P->>D: write new file (temp file, then rename)
    P->>C: asset-refresh
    P->>C: read-raw-asset (does the editor see the new text?)
    P->>C: game-console-get-logs (new errors?)
    P-->>A: report
```

### Arguments

| Argument | Type | Description |
|---|---|---|
| `path` | string | Project-relative path such as `Assets/ECA/WeaponPickup.fcg`. The `asset://` prefix is allowed |
| `content` | string | The whole new file. Use this **or** `edits`, never both |
| `edits` | array | Items of `{ "old_str": string, "new_str": string }` |
| `create` | boolean | Allow creating a missing file (with `content`). Default `false` |
| `backup` | boolean | Back up the previous version. Default `true` |
| `check` | boolean | After the refresh, compare the editor's content with the new file and report new editor errors. Default `true` |

### Choosing between `content` and `edits`

| Use | When |
|---|---|
| `edits` | Small, targeted changes. Cheaper, because you do not resend the whole file |
| `content` | A new file, or a rewrite of most of the file |

How `edits` works:

- Each `old_str` must match **exactly once**. If any edit matches zero or several times, **nothing is written**.
- Edits are applied in order, each one on the result of the previous one.
- `edits` needs an existing file. To create a file, use `content` with `create: true`.

Example:

```json
{
  "path": "Assets/ECA/WeaponPickup.fcg",
  "edits": [
    { "old_str": "\"respawnTime\": 5", "new_str": "\"respawnTime\": 10" }
  ]
}
```

### What is preserved

- CRLF line endings and a UTF-8 byte order mark in an existing file are kept, even when you send LF text.
- If the new content is identical to the file, the tool reports "no change" and writes nothing.

### Illustrative result

```text
Assets/ECA/WeaponPickup.fcg: written (2048 bytes)
editor refreshed
editor content: matches
new editor errors: none
backup: .craftland-mcp/backups/2026-12-06T10-15-30-123Z
```

| Line | Meaning |
|---|---|
| `editor refreshed` | The editor reloaded the asset. If the refresh failed, the line says the file **is written to disk** but the refresh failed, and the result is marked as an error |
| `editor content: matches` | The editor now shows the same text that was written. `not confirmed` means the editor returned different text, and `not checked` means it could not be read |
| `new editor errors` | Errors that appeared after the write. Up to five are listed |
| `backup` | The folder holding the previous version |

> [!TIP]
> If the editor refresh fails, the file stays written on disk. Check that Craftland is running, then call `proxy_sync_assets`.

---

## `proxy_restore_asset`

Undoes a `proxy_write_asset` by restoring a file from its backup and refreshing it in the editor.

| Argument | Type | Description |
|---|---|---|
| `path` | string | The file to restore |
| `version` | string | A version taken from `list`. Default: the latest |
| `list` | boolean | Only list the available versions |

Details:

- The **current file is backed up first**, so a restore can itself be undone.
- A version is the timestamped folder name, for example `2026-12-06T10-15-30-123Z`.
- Backups are pruned to the **50 most recent across the whole project**, not 50 per file. A busy session can therefore push older backups of a quiet file out.

---

## `proxy_sync_assets`

Tells the open editor about files changed on disk by something else, such as `git pull`, an external editor or another tool.

| Argument | Type | Description |
|---|---|---|
| `since` | number or string | Minutes back as a number, or an ISO time. Default: the previous sync, or proxy start |
| `dryRun` | boolean | Only list the files, change nothing |

Details:

- It finds files under `Assets/` modified since the last sync and runs `asset-refresh` on them in one call, in chunks of 100.
- `.meta` files and hidden folders are skipped.
- If more than 1000 files changed, it asks you to narrow `since`.
- `dryRun` does not move the "last sync" marker. A real run does, once it succeeds.
- The marker lives in memory, so it resets when the proxy restarts. After a restart the default is "since the proxy started".

---

## `proxy_search_assets`

Searches the text of files under `Assets/` on disk and returns `path:line` matches. It answers questions like "where is this variable, event or asset reference used?". Read-only.

| Argument | Type | Description |
|---|---|---|
| `query` | string | Required. Plain text, case-insensitive. Not a regular expression |
| `ext` | string | Limit to one extension, such as `fcg` |
| `limit` | number | Maximum matching lines. Default `50`, maximum `500` |

Details:

- Binary files, `.meta` files and files over 5 MB are skipped.
- Each hit shows the text around the match, because asset files can contain very long lines.
- The summary says how many matches exist in total, even when only `limit` are shown.

Illustrative output:

```text
12 match(es), showing 12:
Assets/ECA/WeaponPickup.fcg:41: ... "event": "OnPlayerEnter" ...
```

> [!NOTE]
> `proxy_search_assets` is the only proxy feature without a test in the automated suite yet.

Next: [Tool Catalog](Tool-Catalog)
