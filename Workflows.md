# Workflows

Practical recipes that combine the proxy tools. Each one lists the goal, the steps, and why the steps are ordered that way.

## 1. Import an asset and confirm it arrived

**Goal.** Bring a model into the project and check that it shows up.

Use one sequential `proxy_batch`:

```json
{
  "calls": [
    { "name": "asset-import", "arguments": { "sourcePaths": ["C:\\Downloads\\hero.fbx"], "directoryPath": "Assets/Models" } },
    { "name": "asset-refresh", "arguments": { "targets": ["Assets/Models"] } },
    { "name": "asset-list", "arguments": { "assetType": "mesh" } }
  ]
}
```

Why a batch: three dependent steps become one round trip. If the import fails, the batch stops and the refresh never runs.

## 2. Fix a script error

**Goal.** Find what is failing and fix it without closing the editor.

1. **You** play the map until the problem happens. The proxy cannot play the game.
2. Agent calls `proxy_diagnose`. It reports grouped errors and the source lines they point at.
3. Agent fixes the file with `proxy_write_asset`, preferably with `edits` for a small change.
4. Agent calls `proxy_diagnose` with `{ "build": "debug" }` to rebuild and read only that build's errors.
5. **You** play again to confirm, because an empty report does not prove the game works.

## 3. Pull changes from git

**Goal.** A teammate's changes arrived with `git pull`. Make the editor see them.

1. Run `git pull` in the project folder.
2. Agent calls `proxy_sync_assets` with `{ "dryRun": true }` to preview which files changed.
3. Agent calls `proxy_sync_assets` with no arguments to refresh them in one call.

If the project was untouched for a long time, pass `since` as minutes back or an ISO time.

## 4. Find where something is used

**Goal.** Before renaming a variable, event or asset reference, see everything that mentions it.

```json
{ "query": "OnPlayerEnter", "ext": "fcg", "limit": 100 }
```

Pass this to `proxy_search_assets`. Each hit comes back as `path:line` with the surrounding text. Then use `proxy_write_asset` with `edits` to change each file.

## 5. Undo a bad edit

**Goal.** An edit made things worse.

1. `proxy_restore_asset` with `{ "path": "Assets/ECA/WeaponPickup.fcg", "list": true }` to see the versions.
2. `proxy_restore_asset` with the path, and optionally a `version`, to put it back. The current file is backed up first, so you can reverse the restore too.

## 6. Give an agent a safer sandbox

**Goal.** Let an agent explore and edit, but not destroy.

Block the risky tools:

```text
CRAFTLAND_DENY=asset-delete,asset-entity-remove,fc-asset-registration-remove,definition-delete
```

Keep backups on (the default), and keep `.craftland-mcp/` out of version control. Combine this with regular commits so you have a second safety net. See [Safety and Limits](Safety-and-Limits).

## 7. Explore an unfamiliar project quickly

**Goal.** Learn what is available without flooding the agent's context.

1. `proxy_find_tools` with no arguments, to see the categories.
2. `proxy_find_tools` with `{ "category": "eca" }`, or a `query`, to narrow down.
3. A parallel `proxy_batch` of independent reads, for example several `eca-get-*` lookups. Repeats are served from the cache.

## 8. Edit an ECA graph efficiently

**Goal.** Change many blocks in one graph.

Prefer `eca-graph-apply-operations`. It applies many operations with a single load and save, which is the fastest way to edit a graph. Check the result with `eca-check-export`.

## Habits that save tokens

| Habit | Why it helps |
|---|---|
| Search tools instead of loading all schemas | `proxy_find_tools` returns only what matches |
| Batch dependent steps | One request instead of several |
| Use `edits` instead of `content` | You do not resend the whole file |
| Dry-run before syncing | See what will be refreshed first |
| Point agents at `llms.txt` | A compact reference in the repository, written for agents |

Next: [Architecture](Architecture)
