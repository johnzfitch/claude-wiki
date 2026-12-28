---
title: "monday.com"
source_url: https://claude.com/marketplace/plugins/monday-com
description: "The official monday.com plugin for Claude Cowork. Manage boards, items, docs, and forms across work management, CRM, dev, service, and campaigns. Full read and write access via OAuth."
updated: 2026-12-28
---

# monday.com

The official monday.com plugin for Claude Cowork. Manage boards, items, docs, and forms across work management, CRM, dev, service, and campaigns. Full read and write access via OAuth.

[Add to Claude](https://claude.ai/plugins/id/d7a29441-d219-47b3-a6f0-6375e522c859%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Works with:** Claude
- **Categories:** Contacts and leads, Files and documents, Tickets and tasks
- **Source:** [GitHub](https://github.com/mondaycom/monday-claude-cowork-plugin)
- **Listed:** June 2026
- **More info:** [Developer website](https://monday.com/), [Privacy policy](https://monday.com/privacy)

Bring your monday.com work into every Cowork conversation. Manage tasks, surface project status, collaborate on docs with live data, and build forms - across work management, CRM, dev and service. All through natural language, secured with OAuth.

**How to use:** Ask in plain language. Try:

- "What's overdue on my sprint board - show a status breakdown and flag any blockers"
- "Create a project tracker for the product launch with groups for Planning, In Progress, Review, and Done"
- "Add a high-priority task to the tracker, assign it to me, and move it to In Progress"
- "Summarize this week's activity on the Product board and flag anything that's stuck"
- "Build a request form for the design team - project name, deadline, and type of asset needed"

## What’s included

### Connectors

- **Monday** (Auto-connect): Connects to mcp.monday.com
  - Plugin URL: `https://mcp.monday.com/mcp`
  - Sign-in: Required
  - Tools: `create_items_and_tasks`, `create_workflows_and_approvals`, `create_dashboards_and_portfolios`, `create_notifications_and_updates`, `create_forms_and_intake`, `get_board_and_project_status_insights`, `update_items_owners_and_status`, `create_boards_and_projects`, `get_board_items`, `list_users_and_teams`, `get_updates`, `create_update`, `list_automations`, `move_object`, `create_workspace`, `create_folder`, `list_workspaces`, `get_user_context`, `search`, `create-sequence`, `get-timeline-items`, `create-timeline-item`, `manage_agent`, `get_monday_knowledge`, `get_assets`, `create_doc`, `update_doc`, `read_docs`, `all_api_read`, `all_api_write`, `search_meetings_content`, `send_feedback`, `vibe_create`

### Skills

- **board-setup**: Creates and configures monday.com boards with proper structure including groups, columns, and initial items. monday.com boards are flexible enough to manage any workflow - project trackers, CRM pipeli…
- **docs-collaborator**: Creates, reads, edits, and comments on monday.com docs - the rich-content surface inside monday for meeting notes, RFCs, runbooks, weekly updates, postmortems, and any work-adjacent writing. Goes beyo…
- **forms-builder**: Creates and edits monday.com WorkForms - public intake forms that capture responses as new items on a backing board. Useful for request intake, bug reports, lead capture, event signups, internal submi…
- **onboard-to-monday**: First-run onboarding for people who just connected monday.com and have not set anything up yet. Builds a ready-to-use board tailored to the user's work in a few minutes, using what you already know ab…
- **project-status-report**: Generates structured project status reports from monday.com - a customizable AI work platform with dedicated products for work management, CRM, dev, service, and campaigns. Surfaces overdue items, blo…
- **task-management**: Creates, updates, assigns, and manages items across monday.com boards. monday.com is a customizable AI work platform with dedicated products for work management, CRM, dev, service, and campaigns. Hand…
