---
title: "Add connectors from your terminal"
source_url: https://claude.com/changelog/add-connectors-from-your-terminal
description: "On paid plans, you can now add a remote MCP server to your claude.ai account as a connector, right from your terminal in Claude Code."
published: 2026-12-03
---

# Add connectors from your terminal

On paid plans, you can now add a remote MCP server to your claude.ai account as a connector, right from your terminal in Claude Code.

You can now add a remote MCP server to your claude.ai account as a connector by running `claude mcp add --web` with a name and the server's `https://` address. Claude Code usually opens claude.ai in your browser, or prints a link, so you can finish there.

The connector lives on your account, so your Claude Code configuration stays the same, and it works in both claude.ai and Claude Code.

The `--web` option is available to people signed in with claude.ai on Pro, Max, Ultra, Team, and Enterprise plans, in [eligible setups](../../claude-code/mcp.md#add-a-connector-from-your-terminal). On Team and Enterprise plans, you connect servers your organization has added, and Owners can add others.

- **Product:** Claude, Claude Code
- **Feature:** Plugins
- **Surface:** CLI
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise
- **Related links:** [Read the docs](../../claude-code/mcp.md#add-a-connector-from-your-terminal)
