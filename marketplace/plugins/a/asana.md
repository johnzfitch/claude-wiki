---
title: "Asana"
source_url: https://claude.com/marketplace/plugins/asana
description: "Asana project management integration. Connects Claude Code to Asana's V2 MCP server (https://mcp.asana.com/v2/mcp) to create and manage tasks, search projects, update assignments, and track progress. Requires a one-time setup of your own Asana OAuth app — run /asana-setup after installing."
updated: 2026-12-28
---

# Asana

Asana project management integration. Connects Claude Code to Asana's V2 MCP server (https://mcp.asana.com/v2/mcp) to create and manage tasks, search projects, update assignments, and track progress. Requires a one-time setup of your own Asana OAuth app — run /asana-setup after installing.

[Add to Claude](https://claude.ai/plugins/id/1bef4bef-d5af-4f79-a651-21553499aaee%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install asana@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Operations, Automation and workflows, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/external_plugins/asana)
- **Listed:** November 2025

Connect Claude Code to Asana's work management platform with 30+ powerful tools for project and task management. Create tasks, track project status, manage assignments, search across workspaces, and update goals—all through natural language commands directly in your development environment.

Key capabilities include task creation and management, project tracking and status updates, user and team organization, goal updates, typeahead search, and section management. The integration uses OAuth authentication with your Asana account for secure access to your workspace data.

**How to use:** After connecting your Asana account, interact naturally with your workspace. Try prompts like "Find all my incomplete tasks due this week", "Create a new task in the Marketing project assigned to me", "List all sections in the Product Launch project", or "Show me the status of the Q2 Planning project".

## What’s included

### Commands

- **/asana-setup**: Set up the Asana V2 MCP server connection (one-time OAuth app + claude mcp add)
