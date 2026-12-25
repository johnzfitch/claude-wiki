---
title: "You can now send and save files with managed MCP servers"
source_url: https://claude.com/changelog/desktop-3p-mcp-file-transfers
description: "In Claude Desktop on third-party (3P), you can now send files to the HTTP servers among your managed Model Context Protocol (MCP) servers and save the files they return."
published: 2026-12-16
---

# You can now send and save files with managed MCP servers

In Claude Desktop on third-party (3P), you can now send files to the HTTP servers among your managed Model Context Protocol (MCP) servers and save the files they return.

In [Claude Desktop on third-party (3P)](../../claude-apps/third-party/claude-desktop/overview.md), you can now have Claude send a session's files to the `http` servers in `managedMcpServers` and save the files those servers send back, except in SSH and WSL sessions.

Sending files and saving files are each off by default, and `mcpFileUploadsEnabled` turns on sending while `mcpFileDownloadsEnabled` turns on saving. Each setting applies to every one of those servers at once, so turning on either setting is only for setups where admins trust each of those servers.

File transfers with managed MCP servers are available in [Claude Desktop version 19.28495.1](../../claude-apps/cowork/changelog.md#v19284951) and later.

- **Product:** Claude
- **Surface:** Desktop
- **Department:** IT and admins
- **Related links:** [Docs](../../claude-apps/third-party/claude-desktop/managed-mcp-servers.md#exchange-files-with-managed-servers), [Release notes docs](../../claude-apps/cowork/changelog.md#v19284951)
