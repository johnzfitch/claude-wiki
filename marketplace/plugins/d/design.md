---
title: "Design"
source_url: https://claude.com/marketplace/plugins/design
description: "Accelerate design workflows — critique, design system management, UX writing, accessibility audits, research synthesis, and dev handoff. From exploration to pixel-perfect specs."
updated: 2026-12-28
---

# Design

Accelerate design workflows — critique, design system management, UX writing, accessibility audits, research synthesis, and dev handoff. From exploration to pixel-perfect specs.

[Add to Claude](https://claude.ai/plugins/id/afe29730-8d0c-470c-801a-a52a510c0510%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=design)
- **Categories:** Design, Code, Designs and media
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/design)
- **Listed:** February 2026

Accelerate design workflows — critique, design system management, UX writing, accessibility audits, research synthesis, and dev handoff.

You can use Design to:

**Design Critique:**  
"Review this mockup for usability issues and consistency with our design system"

**UX Writing:**  
"Write microcopy for our checkout flow error states"

**Accessibility Audit:**  
"Audit this page design for WCAG 2.1 AA compliance issues"

**Research Synthesis:**  
"Synthesize findings from our last 5 user interviews into actionable insights"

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
- **Figma** (Auto-connect): Connects to mcp.figma.com
  - Plugin URL: `https://mcp.figma.com/mcp`
  - Sign-in: Required
  - Tools: `generate_diagram`, `get_design_context`, `get_screenshot`, `get_metadata`, `create_design_system_rules`, `get_variable_defs`, `get_code_connect_map`, `get_figjam`, `whoami`
- **Gmail**: Sends data to another service
  - Plugin URL: `https://gmailmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `create_draft`, `create_filter`, `create_label`, `delete_label`, `forward`, `get_message`, `get_thread`, `label_message`, `label_thread`, `list_drafts`, `list_filters`, `list_labels`, `mark_message_spam`, `mark_thread_spam`, `reply`, `search_threads`, `send_message`, `trash_message`, `trash_thread`, `unlabel_message`, `unlabel_thread`, `unmark_message_spam`, `unmark_thread_spam`, `untrash_message`, `untrash_thread`, `update_draft`, `update_label`
- **Google Calendar**: Sends data to another service
  - Plugin URL: `https://calendarmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `create_event`, `delete_event`, `get_event`, `list_calendars`, `list_events`, `respond_to_event`, `search_events`, `suggest_time`, `update_event`
- **Intercom**: Connects to mcp.intercom.com
  - Plugin URL: `https://mcp.intercom.com/mcp`
  - Sign-in: Required
  - Tools: `search`, `fetch`, `search_conversations`, `get_conversation`, `search_contacts`, `get_contact`
- **Linear** (Auto-connect): Connects to mcp.linear.app
  - Plugin URL: `https://mcp.linear.app/mcp`
  - Sign-in: Required
  - Tools: `list_comments`, `create_comment`, `list_cycles`, `get_document`, `list_documents`, `get_issue`, `list_issues`, `create_issue`, `update_issue`, `list_issue_statuses`, `get_issue_status`, `list_my_issues`, `list_issue_labels`, `list_projects`, `get_project`, `create_project`, `update_project`, `list_teams`, `get_team`, `list_users`, `get_user`, `search_documentation`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **accessibility-review**: Run a WCAG 2.1 AA accessibility audit on a design or page. Trigger with "audit accessibility", "check a11y", "is this accessible?", or when reviewing a design for color contrast, keyboard navigation,…
- **design-critique**: Get structured design feedback on usability, hierarchy, and consistency. Trigger with "review this design", "critique this mockup", "what do you think of this screen?", or when sharing a Figma link or…
- **design-handoff**: Generate developer handoff specs from a design. Use when a design is ready for engineering and needs a spec sheet covering layout, design tokens, component props, interaction states, responsive breakp…
- **design-system**: Audit, document, or extend your design system. Use when checking for naming inconsistencies or hardcoded values across components, writing documentation for a component's variants, states, and accessi…
- **research-synthesis**: Synthesize user research into themes, insights, and recommendations. Use when you have interview transcripts, survey results, usability test notes, support tickets, or NPS responses that need to be di…
- **user-research**: Plan, conduct, and synthesize user research. Trigger with "user research plan", "interview guide", "usability test", "survey design", "research questions", or when the user needs help with any aspect…
- **ux-copy**: Write or review UX copy — microcopy, error messages, empty states, CTAs. Trigger with "write copy for", "what should this button say?", "review this error message", or when naming a CTA, wording a con…
