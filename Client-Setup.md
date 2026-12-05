# Client Setup

How to register the proxy in common MCP clients. In every case, use **absolute paths**, and **replace** the existing `craftland_studio` entry so the tools do not appear twice.

## Claude Code

```bash
claude mcp add craftland -e CRAFTLAND_MCP_URL=http://localhost:PORT/mcp -- node /absolute/path/to/CraftLand-MCP/src/index.js
```

To also enable the file tools, add the project folder:

```bash
claude mcp add craftland \
  -e CRAFTLAND_MCP_URL=http://localhost:PORT/mcp \
  -e CRAFTLAND_PROJECT_DIR=/absolute/path/to/your/craftland/project \
  -- node /absolute/path/to/CraftLand-MCP/src/index.js
```

## Codex CLI

Edit `~/.codex/config.toml`:

```toml
[mcp_servers.craftland]
command = "node"
args = ["/absolute/path/to/CraftLand-MCP/src/index.js"]
env = { CRAFTLAND_MCP_URL = "http://localhost:PORT/mcp" }
```

## Cursor, Claude Desktop and other JSON clients

```json
{
  "mcpServers": {
    "craftland": {
      "command": "node",
      "args": ["/absolute/path/to/CraftLand-MCP/src/index.js"],
      "env": {
        "CRAFTLAND_MCP_URL": "http://localhost:PORT/mcp",
        "CRAFTLAND_PROJECT_DIR": "/absolute/path/to/your/craftland/project"
      }
    }
  }
}
```

`CRAFTLAND_PROJECT_DIR` is optional. Leave it out if you do not want the file tools.

## When Craftland starts through a command (stdio upstream)

If your original `craftland_studio` entry used a command instead of a URL, give the proxy the same command and arguments:

```json
{
  "mcpServers": {
    "craftland": {
      "command": "node",
      "args": ["/absolute/path/to/CraftLand-MCP/src/index.js"],
      "env": {
        "CRAFTLAND_MCP_COMMAND": "path/to/craftland-mcp-server",
        "CRAFTLAND_MCP_ARGS": "[\"--flag\"]"
      }
    }
  }
}
```

`CRAFTLAND_MCP_ARGS` accepts a JSON array, or a plain string separated by spaces. The child process inherits the proxy's environment.

## Using command-line flags instead of environment variables

Some options can be passed as flags. The format is `--name value`. A flag overrides the matching environment variable.

```json
{
  "mcpServers": {
    "craftland": {
      "command": "node",
      "args": [
        "/absolute/path/to/CraftLand-MCP/src/index.js",
        "--url", "http://localhost:PORT/mcp",
        "--project", "/absolute/path/to/your/craftland/project",
        "--deny", "asset-delete,fc-asset-registration-remove"
      ]
    }
  }
}
```

Available flags: `--url`, `--command`, `--args`, `--deny`, `--project`. See [Configuration](Configuration).

## Windows

Use forward slashes in paths, for example `C:/Users/you/CraftLand-MCP/src/index.js`. The proxy starts correctly on Windows, in paths that contain spaces, and when launched through an npm bin symlink.

## Verify the registration

1. Restart the client.
2. Check the client's MCP log for `[craftland-mcp] proxying N tools`.
3. Ask the agent to call `proxy_find_tools` with no arguments.

If the Craftland tools appear twice, the original `craftland_studio` entry is still registered next to the proxy. Remove it.

Next: [Configuration](Configuration)
