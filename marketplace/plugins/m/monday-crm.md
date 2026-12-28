---
title: "monday CRM"
source_url: https://claude.com/marketplace/plugins/monday-crm
description: "Run your monday CRM in plain language. Build a pipeline from scratch, start the day with a ranked deal briefing, spin up a forecast dashboard, audit board health, clean up messy data in bulk, and turn meeting notes into deal updates. Every skill writes back into monday as a real update, doc, or dashboard. Built on the official monday MCP connector."
updated: 2026-12-28
---

# monday CRM

Run your monday CRM in plain language. Build a pipeline from scratch, start the day with a ranked deal briefing, spin up a forecast dashboard, audit board health, clean up messy data in bulk, and turn meeting notes into deal updates. Every skill writes back into monday as a real update, doc, or dashboard. Built on the official monday MCP connector.

[Add to Claude](https://claude.ai/plugins/id/f787f230-532f-4b7d-ae64-bff16d0c6afd%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install monday-crm@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Sales, Contacts and leads, Databases, Tickets and tasks
- **Source:** [GitHub](https://github.com/mondaycom/mcp/tree/HEAD/plugins/monday-crm)
- **Listed:** June 2026
- **More info:** [Developer website](https://github.com/mondaycom/mcp/tree/master/plugins/monday-crm), [Support](https://support.monday.com/), [Privacy policy](https://monday.com/l/privacy/privacy-policy/), [Terms of service](https://monday.com/l/legal/tos/)

Run your monday CRM in plain language. Build a pipeline from scratch, start the day with a ranked deal briefing, spin up a forecast dashboard, audit board health, clean up messy data in bulk, and turn meeting notes into deal updates. Every skill writes back into monday as a real update, doc, or dashboard. Built on the official monday MCP connector.

## What’s included

### Connectors

- **Monday** (Auto-connect): Connects to mcp.monday.com
  - Plugin URL: `https://mcp.monday.com/mcp`
  - Sign-in: Required
  - Tools: `create_items_and_tasks`, `create_workflows_and_approvals`, `create_dashboards_and_portfolios`, `create_notifications_and_updates`, `create_forms_and_intake`, `get_board_and_project_status_insights`, `update_items_owners_and_status`, `create_boards_and_projects`, `get_board_items`, `list_users_and_teams`, `get_updates`, `create_update`, `list_automations`, `move_object`, `create_workspace`, `create_folder`, `list_workspaces`, `get_user_context`, `search`, `create-sequence`, `get-timeline-items`, `create-timeline-item`, `manage_agent`, `get_monday_knowledge`, `get_assets`, `create_doc`, `update_doc`, `read_docs`, `all_api_read`, `all_api_write`, `search_meetings_content`, `send_feedback`, `vibe_create`

### Skills

- **activity-insights**: Analyze CRM activity data — rep performance, call and email volume, team activity breakdowns, and engagement stats. Use when someone says "how many calls did the team make", "show me rep activity", "w…
- **automate-crm**: Set up, view, and manage automations on monday CRM boards using natural language — no block IDs or technical knowledge required. Use when someone says "set up an automation", "automate this", "when a…
- **daily-briefing**: Prioritized CRM briefing for today — what needs attention now across deals, contacts, accounts or leads, with tasks due today, deals closing or slipping, contacts going cold, and a summary of recent m…
- **data-cleanup**: Check your CRM board's health and clean up messy data — run a scored health check (missing fields, stalled deals, abandoned columns, automation gaps) as a report, or fix data in bulk (phone formats, m…
- **forecast**: Build a forecast dashboard in monday — committed, best-case, and pipeline views by close month, rendered as real dashboard widgets. Use when someone says "build me a forecast", "show me Q2 pipeline",…
- **log-activity**: Log one call, meeting or note that the user describes onto a single CRM item's timeline, read that item's activity history, or add a correction. Use when someone says "log my call with", "add a note t…
- **meeting-to-deal**: Turn recorded monday Notetaker meetings (or a pasted transcript) into deal recaps — key points, commitments and next steps posted as updates on the matching CRM deals (confirmed per your mode), with o…
- **run-sequence**: Manage CRM sequences end-to-end — list, create, enroll contacts, activate/deactivate, duplicate, and track performance. Use when someone says "what sequences do I have", "create a welcome sequence", "…
- **win-loss-review**: Explain why a closed monday CRM deal was won or lost. Reads the deal's stage history, Emails & Activities timeline, notes and column changes, compares it with other closed deals on the same board, and…
- **workspace-builder**: Build a CRM workspace from scratch — describe your business and get boards, columns, and pipeline stages created in monday. Use when someone says "set up my CRM", "build me a CRM", "create CRM boards…
