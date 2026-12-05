# FAQ

## General

### Does it replace the Craftland MCP server?
No. The proxy connects to it and re-exposes it, so Craftland Studio must still be running and reachable. Replace the original entry in your client config with the proxy so the tools do not appear twice.

### Is this an official Craftland or Garena product?
No. It is a community project and is not affiliated with or endorsed by Garena.

### Which clients does it work with?
Any MCP client that can start a stdio server, including Claude Code, Codex CLI, Cursor and Claude Desktop. See [Client Setup](Client-Setup).

### Does it open a network port?
No. It talks to your client over stdio only.

### What happens when Craftland adds or changes a tool?
Nothing to do. Tools are discovered at startup rather than hard-coded, and list change notifications are forwarded so clients refresh on their own.

### Has it been tested on a real Craftland Studio install?
Not yet end to end. Automated tests run against a mock Craftland server. Reports from real installs are the most useful contribution right now.

### How is it different from AI Smith, the AI built into Craftland Studio?
They are not competitors. AI Smith is a chat panel inside the editor. CraftLand MCP is for driving Craftland from your own agent, with fewer round trips and some safety nets. Both can work on the same project.

## Editing and files

### Can the agent edit a script while Craftland Studio is open?
Yes. Set `CRAFTLAND_PROJECT_DIR` and use `proxy_write_asset`. See [File Tools](File-Tools).

### Can I undo a bad edit?
Yes. The previous version is backed up before each overwrite. `proxy_restore_asset` puts it back. The 50 most recent backups across the project are kept.

### I changed files with `git pull`. How does the editor notice?
Call `proxy_sync_assets`. Use `dryRun` first if you want to see the list.

### Where do backups go, and should I commit them?
To `<project>/.craftland-mcp/`. Add that folder to `.gitignore`.

### Does it keep my line endings?
Yes. CRLF line endings and a UTF-8 byte order mark in an existing file are preserved.

## Playtesting and diagnosis

### Can the agent playtest the game?
Not yet. The Craftland MCP server has no tool to start a play session or send input, so the proxy cannot add one. You play the map, then the agent calls `proxy_diagnose`. If Craftland adds a playtest tool, the proxy mirrors it automatically.

### Why does `proxy_diagnose` say there are no errors when the game is broken?
The console only shows code that has already run. Play the map first, then call it again.

## Performance and cost

### Will it make my agent faster or cheaper?
It reduces round trips by design, since many calls become one request, and repeated lookups are answered from the cache. The size of the benefit depends on how many calls your agent makes per task. Latency and token savings have not been measured on a live install, so no figures are published.

### Is it worth the setup?
If your agent makes only a handful of single calls per session, the difference is small. The more a task needs, the more it pays off.

## Safety

### Can I stop an agent from deleting assets?
Yes. Set `CRAFTLAND_DENY=asset-delete`, comma-separated for more tools. See [Safety and Limits](Safety-and-Limits).

### Where do the logs go?
To stderr, prefixed with `[craftland-mcp]`, so they never mix with the MCP stream on stdout.

## License and credit

### Can I use it commercially, or for paid commissions?
Yes. The Apache License 2.0 allows commercial use, modification and distribution without asking permission or paying. See [License and Credit](License-and-Credit).

### Can I fork it or build on it?
Yes. Keep the `LICENSE` and `NOTICE` files and the copyright and creator notices in the source headers with any copy or derivative, and mark the files you changed.

### Can I hide the creator credit?
The runtime credit, yes: set `CRAFTLAND_CREDIT=off`. That hides the startup log line, the last line of `doctor`, and the note in `proxy_*` tool descriptions. The `LICENSE`, the `NOTICE` and the notices in the source headers stay, because the license requires them to travel with every copy.

### Can the license forbid harmful use?
Not as a condition. Apache 2.0 does not restrict fields of use. The project asks users not to use it to harm the Craftland community, but that is a request, not a license term.

## Contributing

### How do I contribute?
Fork the repository, make your change on a branch, and open a pull request. See [Development](Development) and `CONTRIBUTING.md`.

### Where do I put a feature idea?
In the Ideas category of GitHub Discussions. Bugs go to Issues.
