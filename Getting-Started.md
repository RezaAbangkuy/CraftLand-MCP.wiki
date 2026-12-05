# Getting Started

From zero to a working proxy in a few minutes. This page covers installation, a first check, and your first batch call.

## Requirements

| Requirement | Detail |
|---|---|
| Node.js | Version 20 or newer |
| Craftland Studio | Running and reachable, because the proxy connects to its MCP server |
| An MCP client | Claude Code, Codex CLI, Cursor, Claude Desktop, or any client that can start a stdio server |

## Step 1. Install

```bash
git clone https://github.com/RezaAbangkuy/CraftLand-MCP.git
cd CraftLand-MCP
npm install
```

## Step 2. Find how your client starts Craftland

Open your MCP client's config and look at the existing `craftland_studio` entry. It uses one of two forms, and the proxy needs the same information.

| Craftland entry | Proxy setting |
|---|---|
| A URL, for example `http://localhost:PORT/mcp` | `CRAFTLAND_MCP_URL` |
| A command with arguments | `CRAFTLAND_MCP_COMMAND` and `CRAFTLAND_MCP_ARGS` |
| Optional: your project folder (contains `Assets/`) | `CRAFTLAND_PROJECT_DIR` |

> [!NOTE]
> Set one connection mode. If both a command and a URL are set, the command wins. If neither is set, the proxy exits with an error.

## Step 3. Register the proxy

Replace the original `craftland_studio` entry with the proxy, so the tools do not appear twice. The fastest route for Claude Code:

```bash
claude mcp add craftland -e CRAFTLAND_MCP_URL=http://localhost:PORT/mcp -- node /absolute/path/to/CraftLand-MCP/src/index.js
```

Replace `PORT` with the port of your Craftland MCP server. Other clients are covered in [Client Setup](Client-Setup).

## Step 4. Check the setup with `doctor`

Run `doctor` with the same environment variables as your client config. It does not start the proxy. It checks:

- the Node.js version
- that the configuration can be read (for example, that `CRAFTLAND_MCP_HEADERS` is valid JSON)
- the connection to Craftland and how many tools it reports
- that every name in `CRAFTLAND_DENY` is a real tool (unknown names produce a warning)
- the project folder, including a warning if `.craftland-mcp/` is not in the project `.gitignore`

```bash
CRAFTLAND_MCP_URL=http://localhost:PORT/mcp npm run doctor
```

On Windows PowerShell:

```powershell
$env:CRAFTLAND_MCP_URL="http://localhost:PORT/mcp"
npm run doctor
```

Without cloning: `npx github:RezaAbangkuy/CraftLand-MCP doctor`

Lines start with `[ok]`, `[warn]` or `[fail]`. The command exits with code 1 when any check fails.

## Step 5. Restart your client

On start, the proxy writes to stderr. You should see lines like these in your client's MCP log:

```text
[craftland-mcp] connected to upstream <name> <version>
[craftland-mcp] proxying 104 tools
```

If a project folder is set you also see `file tools on, project dir: ...`.

Then ask your agent to call `proxy_find_tools` with no arguments. It returns the number of tools and the categories. If that works, the proxy is live.

## Step 6. Try a batch call

Ask your agent to run something like this through `proxy_batch`:

```json
{
  "calls": [
    { "name": "scene-map-list", "arguments": {} },
    { "name": "asset-supported-types", "arguments": {} }
  ]
}
```

Both calls run in one request. Each result is labelled with its position, for example `[1/2] scene-map-list ok`, followed by that call's own content.

## Step 7. Turn on the file tools (optional)

Set `CRAFTLAND_PROJECT_DIR` to your project folder to enable `proxy_write_asset`, `proxy_restore_asset`, `proxy_sync_assets` and `proxy_search_assets`. Then add `.craftland-mcp/` to the project `.gitignore`, because backups and temporary files are stored there. Details are in [File Tools](File-Tools).

## What next

- [Workflows](Workflows) for practical recipes
- [Configuration](Configuration) for every option
- [Troubleshooting](Troubleshooting) if something does not work
