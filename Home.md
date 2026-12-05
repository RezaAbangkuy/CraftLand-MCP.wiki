# CraftLand MCP Wiki

A transparent MCP proxy for Craftland Studio. It sits between your AI agent and the `craftland_studio` MCP server, mirrors every tool, and adds batching, tool search, a read cache, live file editing with backup, and console diagnosis.

> [!NOTE]
> CraftLand MCP is a community project. It is not an official Garena product and is not affiliated with or endorsed by Garena.

> [!IMPORTANT]
> **Status.** The proxy is covered by automated tests that run against a mock Craftland server. It has **not yet been verified end to end** on a live Craftland Studio installation. Reports from real installs are the most valuable contribution right now. See [Troubleshooting](Troubleshooting) and [Development](Development) for how to report them.

This wiki describes the `main` branch as of December 2026. The latest released version in the changelog is 0.5.0.

---

## How it fits together

```mermaid
flowchart LR
    A["AI agent<br/>Claude Code, Codex CLI, Cursor"] -- stdio --> P["CraftLand MCP proxy"]
    P -- "URL or command" --> C["Craftland Studio<br/>MCP server"]
    P -. "file tools, optional" .-> F[("Project folder<br/>Assets/")]
```

Your agent talks to the proxy exactly as it would talk to Craftland. The proxy forwards everything upstream, so nothing is lost, and adds a small set of its own tools on top.

## At a glance

| Capability | What it gives you | Page |
|---|---|---|
| Full mirror | All 104 Craftland tools, plus resources and prompts, discovered at startup | [Tool Catalog](Tool-Catalog) |
| Batch calls | Up to 50 tool calls in one request | [Proxy Tools](Proxy-Tools) |
| Tool search | Find the right tool without loading every schema | [Proxy Tools](Proxy-Tools) |
| Read cache | Static lookups answered from memory for five minutes | [Architecture](Architecture) |
| Live file editing | Edit scripts on disk while the editor stays open, with backup and restore | [File Tools](File-Tools) |
| Sync | Refresh files changed outside the editor, such as after `git pull` | [File Tools](File-Tools) |
| Diagnosis | Map console errors to the file and line they point at | [Proxy Tools](Proxy-Tools) |
| Deny list | Hide and block tools you never want an agent to use | [Safety and Limits](Safety-and-Limits) |

## Start here

| I want to... | Go to |
|---|---|
| Install and run it for the first time | [Getting Started](Getting-Started) |
| Register it in my MCP client | [Client Setup](Client-Setup) |
| Look up an environment variable or flag | [Configuration](Configuration) |
| Understand `proxy_batch`, `proxy_find_tools`, `proxy_diagnose` | [Proxy Tools](Proxy-Tools) |
| Edit files safely while Craftland is open | [File Tools](File-Tools) |
| See ready-made workflows | [Workflows](Workflows) |
| Understand how it works internally | [Architecture](Architecture) |
| Restrict what an agent can do | [Safety and Limits](Safety-and-Limits) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Quick answers | [FAQ](FAQ) |
| Know what the license requires, or hide the credit | [License and Credit](License-and-Credit) |
| Contribute code or tests | [Development](Development) |

## Glossary

| Term | Meaning |
|---|---|
| **MCP** | Model Context Protocol, the standard way AI agents call tools |
| **Upstream** | The real Craftland Studio MCP server that the proxy connects to |
| **Mirrored tool** | A tool that exists upstream and is passed through unchanged |
| **Proxy tool** | A tool added by CraftLand MCP, named `proxy_...` |
| **File tool** | A proxy tool that works on files in your project folder. Only listed when `CRAFTLAND_PROJECT_DIR` is set |
| **Project folder** | The Craftland project directory, the one that contains `Assets/` |

## Project links

- Repository: https://github.com/RezaAbangkuy/CraftLand-MCP
- Issues: https://github.com/RezaAbangkuy/CraftLand-MCP/issues
- In the repository: `README.md`, `docs/configuration.md`, `docs/tools.md`, `CHANGELOG.md`, `SECURITY.md`, `llms.txt`

---

Created by RezaResduy. Licensed under Apache 2.0.
