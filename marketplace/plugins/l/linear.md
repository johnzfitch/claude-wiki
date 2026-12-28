---
title: "Linear"
source_url: https://claude.com/marketplace/plugins/linear
description: "Linear issue tracking integration. Create issues, manage projects, update statuses, search across workspaces, and streamline your software development workflow with Linear's modern issue tracker."
updated: 2026-12-28
---

# Linear

Linear issue tracking integration. Create issues, manage projects, update statuses, search across workspaces, and streamline your software development workflow with Linear's modern issue tracker.

[Add to Claude](https://claude.ai/plugins/id/bb62d70c-11cc-495c-9689-69d9c25eee5b%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install linear@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Automation and workflows, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/external_plugins/linear)
- **Listed:** November 2025

Connect Claude Code to Linear's modern issue tracking platform. This plugin lets you create and manage issues, update statuses, search across your workspaces, and keep your development workflow in sync—all without leaving your terminal.

With the Linear plugin, you can quickly file bugs, track feature requests, update project statuses, and query your issue backlog directly from Claude Code. It integrates seamlessly with Linear's fast, streamlined interface designed for product teams.

**How to use:** Ask Claude to interact with your Linear workspace naturally. Try prompts like "create a Linear issue for this bug", "what are my assigned Linear issues?", "update the status of issue ABC-123 to In Progress", or "search Linear for authentication issues".

## What’s included

### Connectors

- **Linear** (Auto-connect): Connects to mcp.linear.app
  - Plugin URL: `https://mcp.linear.app/mcp`
  - Sign-in: Required
  - Tools: `list_comments`, `create_comment`, `list_cycles`, `get_document`, `list_documents`, `get_issue`, `list_issues`, `create_issue`, `update_issue`, `list_issue_statuses`, `get_issue_status`, `list_my_issues`, `list_issue_labels`, `list_projects`, `get_project`, `create_project`, `update_project`, `list_teams`, `get_team`, `list_users`, `get_user`, `search_documentation`
