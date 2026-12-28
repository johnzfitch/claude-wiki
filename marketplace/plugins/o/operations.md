---
title: "Operations"
source_url: https://claude.com/marketplace/plugins/operations
description: "Optimize business operations — vendor management, process documentation, change management, capacity planning, and compliance tracking. Keep your organization running efficiently."
updated: 2026-12-28
---

# Operations

Optimize business operations — vendor management, process documentation, change management, capacity planning, and compliance tracking. Keep your organization running efficiently.

[Add to Claude](https://claude.ai/plugins/id/096b896e-0dea-46a9-af31-2febe31f82ac%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=operations)
- **Categories:** Operations, Automation and workflows, Reference docs, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/operations)
- **Listed:** February 2026

Optimize business operations — vendor management, process documentation, change management, capacity planning, and compliance tracking.

You can use Operations to:

**Process Documentation:**  
"Document our end-to-end order fulfillment process with decision points and SLAs"

**Vendor Management:**  
"Compare proposals from three vendors and summarize trade-offs"

**Change Management:**  
"Draft a change management plan for our CRM migration"

**Capacity Planning:**  
"Analyze our current team utilization and forecast hiring needs for Q3"

## What’s included

### Connectors

- **Asana** (Auto-connect): Connects to mcp.asana.com
  - Plugin URL: `https://mcp.asana.com/v2/mcp`
  - Sign-in: Required
  - Tools: `create_project_preview`, `create_task_preview`, `search_tasks_preview`, `get_status_overview`, `get_items_for_portfolio`, `get_portfolio`, `get_portfolios`, `get_project`, `get_projects`, `get_task`, `get_tasks`, `get_user`, `get_workspace_users`, `search_objects`, `update_task`
- **Atlassian** (Auto-connect): Connects to mcp.atlassian.com
  - Plugin URL: `https://mcp.atlassian.com/v2/mcp`
  - Sign-in: Required
  - Tools: `atlassianUserInfo`, `getAccessibleAtlassianResources`, `discover`, `executeRead`, `executeWrite`, `executeDestructive`, `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment`, `searchJiraIssuesUsingJql`, `getConfluenceContent`, `createConfluenceContent`, `updateConfluenceContent`, `searchConfluence`, `getTeamworkGraphContext`, `getTeamworkGraphObject`, `addTeamworkGraphContext`, `search`, `getLoomVideo`
- **Gmail**: Sends data to another service
  - Plugin URL: `https://gmailmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `create_draft`, `create_filter`, `create_label`, `delete_label`, `forward`, `get_message`, `get_thread`, `label_message`, `label_thread`, `list_drafts`, `list_filters`, `list_labels`, `mark_message_spam`, `mark_thread_spam`, `reply`, `search_threads`, `send_message`, `trash_message`, `trash_thread`, `unlabel_message`, `unlabel_thread`, `unmark_message_spam`, `unmark_thread_spam`, `untrash_message`, `untrash_thread`, `update_draft`, `update_label`
- **Google Calendar**: Sends data to another service
  - Plugin URL: `https://calendarmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `create_event`, `delete_event`, `get_event`, `list_calendars`, `list_events`, `respond_to_event`, `search_events`, `suggest_time`, `update_event`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **capacity-plan**: Plan resource capacity — workload analysis and utilization forecasting. Use when heading into quarterly planning, the team feels overallocated and you need the numbers, deciding whether to hire or dep…
- **change-request**: Create a change management request with impact analysis and rollback plan. Use when proposing a system or process change that needs approval, preparing a change record for CAB review, documenting risk…
- **compliance-tracking**: Track compliance requirements and audit readiness. Trigger with "compliance", "audit prep", "SOC 2", "ISO 27001", "GDPR", "regulatory requirement", or when the user needs help tracking, preparing for,…
- **process-doc**: Document a business process — flowcharts, RACI, and SOPs. Use when formalizing a process that lives in someone's head, building a RACI to clarify who owns what, writing an SOP for a handoff or audit,…
- **process-optimization**: Analyze and improve business processes. Trigger with "this process is slow", "how can we improve", "streamline this workflow", "too many steps", "bottleneck", or when the user describes an inefficient…
- **risk-assessment**: Identify, assess, and mitigate operational risks. Trigger with "what are the risks", "risk assessment", "risk register", "what could go wrong", or when the user is evaluating risks associated with a p…
- **runbook**: Create or update an operational runbook for a recurring task or procedure. Use when documenting a task that on-call or ops needs to run repeatably, turning tribal knowledge into exact step-by-step com…
- **status-report**: Generate a status report with KPIs, risks, and action items. Use when writing a weekly or monthly update for leadership, summarizing project health with green/yellow/red status, surfacing risks and de…
- **vendor-review**: Evaluate a vendor — cost analysis, risk assessment, and recommendation. Use when reviewing a new vendor proposal, deciding whether to renew or replace a contract, comparing two vendors side-by-side, o…
