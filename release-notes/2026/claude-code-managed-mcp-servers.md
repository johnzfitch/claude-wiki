---
title: "Organizations can give every Claude Code user the same MCP servers"
source_url: https://claude.com/changelog/claude-code-managed-mcp-servers
description: "A new managed setting lets an organization provide HTTP or SSE MCP servers to every user."
published: 2026-09-02
---

# Organizations can give every Claude Code user the same MCP servers

A new managed setting lets an organization provide HTTP or SSE MCP servers to every user.

Organizations can now give every Claude Code user the same MCP servers from day one. The `managedMcpServers` managed setting provides HTTP or SSE servers using the same entry shape as `.mcp.json`. Entries that name a command to run are skipped.

`allowedMcpServers` governs only the servers users add themselves. To keep a managed server off, use `deniedMcpServers`.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Feature:** Plugins, Admin controls
- **Department:** IT and admins
- **Account type:** Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/managed-mcp.md)
