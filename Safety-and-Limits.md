# Safety and Limits

What the proxy protects, what it does not, and how to give an agent only the access it needs.

## What the proxy does for safety

| Protection | How it works |
|---|---|
| No network port | The proxy talks to your client over stdio only. It does not listen on any port |
| Deny list | `CRAFTLAND_DENY` hides tools and blocks calls to them, also inside `proxy_batch` |
| File confinement | File tools only touch `<project>/Assets`. Paths that escape are rejected |
| Symlink guard | The nearest existing parent of a path must resolve inside the project folder |
| Atomic-style writes | A file is written to a temporary location outside `Assets/` and then moved into place, so the editor never sees a half-written file |
| Exact-match edits | With `edits`, if any `old_str` is not found exactly once, nothing is written |
| Automatic backups | Previous versions are saved before an overwrite, and the current file is backed up again before a restore |
| Size and type limits | Only text files up to 5 MB are edited |
| Clean logs | Logs go to stderr, so they cannot corrupt the MCP stream |

## What the proxy does not do

> [!WARNING]
> The proxy is a convenience and safety layer, not a security boundary. Anything you do not block, an agent can do.

- **It does not sandbox Craftland tools.** Mirrored tools run with full upstream permissions. Block the dangerous ones.
- **It does not replace version control.** Backups cover edits made through `proxy_write_asset` only. They do not cover `asset-delete`, entity edits or anything done outside the file tools. Commit regularly.
- **It cannot undo upstream changes.** For example, `asset-delete` cannot be undone, as Craftland itself states.
- **It does not play the game.** The Craftland MCP server has no playtest tool.
- **It has not been verified on a live Craftland Studio install yet.** Treat early use accordingly.

## Recommended setup for cautious use

1. **Block destructive tools.**

   ```text
   CRAFTLAND_DENY=asset-delete,asset-entity-remove,fc-asset-registration-remove,definition-delete
   ```

2. **Keep the project in git** and commit before long agent sessions.
3. **Add `.craftland-mcp/` to `.gitignore`.** Backups and temporary files should not be committed.
4. **Leave backups on.** `backup` defaults to `true`. Do not instruct agents to set it to `false` unless you have a reason.
5. **Run `doctor`** after changing configuration.
6. **Keep secrets out of config files you share.** `CRAFTLAND_MCP_HEADERS` can hold a token.

## Limits at a glance

| Limit | Value |
|---|---|
| Calls per `proxy_batch` | 1 to 50 |
| File size for file tools | 5 MB |
| Backups kept | 50 most recent, across the whole project |
| Changed files per `proxy_sync_assets` run | 1000 |
| Files refreshed per upstream call during sync | 100 |
| `proxy_search_assets` result lines | Default 50, maximum 500 |
| `proxy_diagnose` issues shown | Default 20, maximum 100 |
| `proxy_diagnose` source context | Default 3 lines, maximum 20 |
| Call timeout | 10 minutes by default, reset by progress |
| Cache lifetime | Five minutes by default |

## Reporting a security problem

Do not open a public issue for a vulnerability. Follow the repository's `SECURITY.md`.

Next: [Troubleshooting](Troubleshooting)
