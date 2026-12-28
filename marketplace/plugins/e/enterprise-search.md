---
title: "Enterprise Search"
source_url: https://claude.com/marketplace/plugins/enterprise-search
description: "Search across all of your company's tools in one place. Find anything across email, chat, documents, and wikis without switching between apps."
updated: 2026-12-28
---

# Enterprise Search

Search across all of your company's tools in one place. Find anything across email, chat, documents, and wikis without switching between apps.

[Add to Claude](https://claude.ai/plugins/id/03520ac0-27fa-4fc6-a07d-3b4c645e4c0d%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=enterprise-search)
- **Categories:** Operations, Claude history, Email and messages, Files and documents, Notes and memory
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/enterprise-search)
- **Listed:** January 2026

Enterprise Search treats all your company's tools as one searchable knowledge base. One query searches chat, email, cloud storage, wikis, project management, CRM, and ticketing simultaneously — no more switching between apps to find the answer.

Claude decomposes your natural language question into targeted searches across every connected source, then synthesizes the results into a single coherent answer with source attribution and confidence scoring based on freshness and authority.

Use `/search` to query across all sources at once, with support for filters like `from:`, `in:`, `after:`, and `type:`. Use `/digest` to generate daily or weekly activity summaries grouped by topic with action items and decisions highlighted.

The more MCP sources you connect, the more complete your results. Start with chat, email, and cloud storage, then add your wiki, project tracker, and CRM as needed.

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
- **Guru**: Connects to mcp.api.getguru.com
  - Plugin URL: `https://mcp.api.getguru.com/mcp`
  - Sign-in: Required
  - Tools: `answer_generation`, `create_draft`, `search_documents`, `update_card`, `list_knowledge_agents`, `get_card_by_id`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **digest**: Generate a daily or weekly digest of activity across all connected sources. Use when catching up after time away, starting the day and wanting a summary of mentions and action items, or reviewing a we…
- **knowledge-synthesis**: Combines search results from multiple sources into coherent, deduplicated answers with source attribution. Handles confidence scoring based on freshness and authority, and summarizes large result sets…
- **search**: Search across all connected sources in one query. Trigger with "find that doc about...", "what did we decide on...", "where was the conversation about...", or when looking for a decision, document, or…
- **search-strategy**: Query decomposition and multi-source search orchestration. Breaks natural language questions into targeted searches per source, translates queries into source-specific syntax, ranks results by relevan…
- **source-management**: Manages connected MCP sources for enterprise search. Detects available sources, guides users to connect new ones, handles source priority ordering, and manages rate limiting awareness.
