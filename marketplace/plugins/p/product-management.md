---
title: "Product Management"
source_url: https://claude.com/marketplace/plugins/product-management
description: "Write feature specs, plan roadmaps, and synthesize user research faster. Keep stakeholders updated and stay ahead of the competitive landscape."
updated: 2026-12-28
---

# Product Management

Write feature specs, plan roadmaps, and synthesize user research faster. Keep stakeholders updated and stay ahead of the competitive landscape.

[Add to Claude](https://claude.ai/plugins/id/43a45b16-b826-4a54-8c7e-b307c83f50bd%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=product-management)
- **Categories:** Product, Automation and workflows, Reference docs, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/product-management)
- **Listed:** January 2026

Product Management covers the full PM workflow: writing feature specs, managing roadmaps, communicating with stakeholders, synthesizing user research, analyzing competitors, and tracking product metrics.

Use `/write-spec` to generate structured PRDs from a problem statement or feature idea, complete with user stories, requirements prioritization, and success metrics. Plan and reprioritize your roadmap with `/roadmap-update`, supporting Now/Next/Later, quarterly themes, and OKR-aligned formats.

Generate tailored stakeholder updates with `/stakeholder-update` — for executives, engineering, or customers. Turn interview notes and survey data into structured insights with `/synthesize-research`, create competitive analysis briefs with `/competitive-brief`, and review product metrics with `/metrics-review`.

Connect your project tracker, chat, knowledge base, design tools, analytics, and user feedback platforms via MCP for the richest experience.

## What’s included

### Connectors

- **Amplitude** (Auto-connect): Connects to mcp.amplitude.com
  - Plugin URL: United States `https://mcp.amplitude.com/mcp`, EU `https://mcp.eu.amplitude.com/mcp`
  - Sign-in: Required
  - Tools: `get_amp_session_replay_info`, `get_amp_taxonomy`, `get_amp_user_data`, `get_amplitude_agent_analytics_info`, `get_amplitude_charts`, `get_amplitude_context`, `get_data_warehouse_destinations`, `get_from_url`, `get_session_replay_timeline`, `manage_amp_entities`, `manage_amp_events`, `manage_amp_properties`, `query_amplitude_data`, `render_amplitude_chart`, `run_amp`, `search_amp_data_taxonomy`, `search_amp_entities`, `use_amp_ai_visibility`, `use_amp_dashboards`, `use_amp_experiments`, `use_amp_flags`, `use_amp_notebooks`, `use_amp_skill`, `use_amplitude_ai_feedback`, `use_amplitude_chart_monitors`, `use_amplitude_cohorts`, `use_amplitude_data_connections`, `use_amplitude_metrics`
- **Amplitude EU** (Auto-connect): Connects to mcp.eu.amplitude.com
  - Plugin URL: United States `https://mcp.amplitude.com/mcp`, EU `https://mcp.eu.amplitude.com/mcp`
  - Sign-in: Required
  - Tools: `get_amp_session_replay_info`, `get_amp_taxonomy`, `get_amp_user_data`, `get_amplitude_agent_analytics_info`, `get_amplitude_charts`, `get_amplitude_context`, `get_data_warehouse_destinations`, `get_from_url`, `get_session_replay_timeline`, `manage_amp_entities`, `manage_amp_events`, `manage_amp_properties`, `query_amplitude_data`, `render_amplitude_chart`, `run_amp`, `search_amp_data_taxonomy`, `search_amp_entities`, `use_amp_ai_visibility`, `use_amp_dashboards`, `use_amp_experiments`, `use_amp_flags`, `use_amp_notebooks`, `use_amp_skill`, `use_amplitude_ai_feedback`, `use_amplitude_chart_monitors`, `use_amplitude_cohorts`, `use_amplitude_data_connections`, `use_amplitude_metrics`
- **Asana** (Auto-connect): Connects to mcp.asana.com
  - Plugin URL: `https://mcp.asana.com/v2/mcp`
  - Sign-in: Required
  - Tools: `create_project_preview`, `create_task_preview`, `search_tasks_preview`, `get_status_overview`, `get_items_for_portfolio`, `get_portfolio`, `get_portfolios`, `get_project`, `get_projects`, `get_task`, `get_tasks`, `get_user`, `get_workspace_users`, `search_objects`, `update_task`
- **Atlassian** (Auto-connect): Connects to mcp.atlassian.com
  - Plugin URL: `https://mcp.atlassian.com/v2/mcp`
  - Sign-in: Required
  - Tools: `atlassianUserInfo`, `getAccessibleAtlassianResources`, `discover`, `executeRead`, `executeWrite`, `executeDestructive`, `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment`, `searchJiraIssuesUsingJql`, `getConfluenceContent`, `createConfluenceContent`, `updateConfluenceContent`, `searchConfluence`, `getTeamworkGraphContext`, `getTeamworkGraphObject`, `addTeamworkGraphContext`, `search`, `getLoomVideo`
- **ClickUp** (Auto-connect): Connects to mcp.clickup.com
  - Plugin URL: `https://mcp.clickup.com/mcp`
  - Sign-in: Required
  - Tools: `clickup_search`, `clickup_get_workspace_hierarchy`, `clickup_create_task`, `clickup_get_task`, `clickup_update_task`, `clickup_get_task_comments`, `clickup_create_task_comment`, `clickup_attach_task_file`, `clickup_create_bulk_tasks`, `clickup_update_bulk_tasks`, `clickup_get_workspace_tasks`, `clickup_get_task_time_entries`, `clickup_start_time_tracking`, `clickup_stop_time_tracking`, `clickup_add_time_entry`, `clickup_get_current_time_entry`, `clickup_create_list`, `clickup_create_list_in_folder`, `clickup_get_list`, `clickup_update_list`, `clickup_create_folder`, `clickup_get_folder`, `clickup_update_folder`, `clickup_add_tag_to_task`, `clickup_remove_tag_from_task`, `clickup_get_workspace_members`, `clickup_find_member_by_name`, `clickup_resolve_assignees`, `clickup_get_chat_channels`, `clickup_send_chat_message`, `clickup_create_document`, `clickup_list_document_pages`, `clickup_get_document_pages`, `clickup_create_document_page`, `clickup_update_document_page`
- **Figma** (Auto-connect): Connects to mcp.figma.com
  - Plugin URL: `https://mcp.figma.com/mcp`
  - Sign-in: Required
  - Tools: `generate_diagram`, `get_design_context`, `get_screenshot`, `get_metadata`, `create_design_system_rules`, `get_variable_defs`, `get_code_connect_map`, `get_figjam`, `whoami`
- **Fireflies**: Connects to api.fireflies.ai
  - Plugin URL: `https://api.fireflies.ai/mcp`
  - Sign-in: Required
  - Tools: `fireflies_get_transcript`, `fireflies_get_summary`, `fireflies_get_transcripts`, `fireflies_get_active_meetings`, `fireflies_get_user`, `fireflies_get_usergroups`, `fireflies_get_user_contacts`, `fireflies_share_meeting`, `fireflies_revoke_meeting_access`, `fireflies_move_meeting`, `fireflies_update_meeting_privacy`, `fireflies_list_channels`, `fireflies_get_channel`, `fireflies_get_analytics`, `fireflies_get_rule_executions`, `fireflies_create_soundbite`, `fireflies_update_meeting_title`, `fireflies_get_soundbites`, `fireflies_search`, `fireflies_fetch`, `fireflies_create_meeting_from_transcript`, `fireflies_add_transcript_part`, `fireflies_get_transcript_parts`, `fred_session_create`, `fred_session_interact`, `fred_session_search`, `fred_session_events`, `fred_session_gather`, `fred_session_attachments`, `fred_session_nest`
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
- **Monday** (Auto-connect): Connects to mcp.monday.com
  - Plugin URL: `https://mcp.monday.com/mcp`
  - Sign-in: Required
  - Tools: `create_items_and_tasks`, `create_workflows_and_approvals`, `create_dashboards_and_portfolios`, `create_notifications_and_updates`, `create_forms_and_intake`, `get_board_and_project_status_insights`, `update_items_owners_and_status`, `create_boards_and_projects`, `get_board_items`, `list_users_and_teams`, `get_updates`, `create_update`, `list_automations`, `move_object`, `create_workspace`, `create_folder`, `list_workspaces`, `get_user_context`, `search`, `create-sequence`, `get-timeline-items`, `create-timeline-item`, `manage_agent`, `get_monday_knowledge`, `get_assets`, `create_doc`, `update_doc`, `read_docs`, `all_api_read`, `all_api_write`, `search_meetings_content`, `send_feedback`, `vibe_create`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`
- **Pendo** (Auto-connect): Connects to app.pendo.io
  - Sign-in: Required
  - Tools: `accountMetadataSchema`, `accountQuery`, `activityQuery`, `guideMetrics`, `list_all_applications`, `pes`, `searchEntities`, `segmentList`, `sessionReplayList`, `visitorMetadataSchema`, `visitorQuery`
- **Similarweb**: Connects to mcp.similarweb.com
  - Plugin URL: `https://mcp.similarweb.com/`
  - Sign-in: Required
  - Tools: `get-websites-traffic-and-engagement`, `get-websites-traffic-sources`, `get-websites-website-rank`, `get-website-content-subdomains-agg`, `get-websites-similar-sites-agg`, `get-websites-referrals-agg`, `get-websites-audience-interests-agg`, `get-websites-audience-overlap-agg`, `get-websites-deduplicated-audience`, `get-pages-leading-folders-agg`, `get-pages-popular-pages-agg`, `get-websites-ppc-spend`, `get-segments-traffic-and-engagement`, `get-segments-traffic-sources`, `get-website-analysis-ad-networks-agg`, `get-websites-geography-agg`, `get-website-content-technologies-agg`, `get-websites-demographics-agg`, `get-websites-traffic-by-demographics-agg`, `get-websites-top-sites-by-category-agg`, `get-app-engagement-installs-penetration`, `get-app-app-store-rank`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **competitive-brief**: Create a competitive analysis brief for one or more competitors or a feature area. Use when informing product strategy or feature prioritization, building sales battle cards, prepping board or investo…
- **metrics-review**: Review and analyze product metrics with trend analysis and actionable insights. Use when running a weekly, monthly, or quarterly metrics review, investigating a sudden spike or drop, comparing perform…
- **product-brainstorming**: Brainstorm product ideas, explore problem spaces, and challenge assumptions as a thinking partner. Use when exploring a new opportunity, generating solutions to a product problem, stress-testing an id…
- **roadmap-update**: Update, create, or reprioritize your product roadmap. Use when adding a new initiative and deciding what moves to make room, shifting priorities after new information comes in, moving timelines due to…
- **sprint-planning**: Plan a sprint — scope work, estimate capacity, set goals, and draft a sprint plan. Use when kicking off a new sprint, sizing a backlog against team availability (accounting for PTO and meetings), deci…
- **stakeholder-update**: Generate a stakeholder update tailored to audience and cadence. Use when writing a weekly or monthly status for leadership, announcing a launch, escalating a risk or blocker, or translating the same p…
- **synthesize-research**: Synthesize user research from interviews, surveys, and feedback into structured insights. Use when you have a pile of interview notes, survey responses, or support tickets to make sense of, need to ex…
- **write-spec**: Write a feature spec or PRD from a problem statement or feature idea. Use when turning a vague idea or user request into a structured document, scoping a feature with goals and non-goals, defining suc…

### Commands

- **/brainstorm**: Brainstorm a product idea, problem space, or strategic question with a sharp thinking partner
