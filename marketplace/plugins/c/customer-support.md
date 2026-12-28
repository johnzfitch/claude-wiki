---
title: "Customer Support"
source_url: https://claude.com/marketplace/plugins/customer-support
description: "Triage tickets, draft responses, escalate issues, and build your knowledge base. Research customer context and turn resolved issues into self-service content."
updated: 2026-12-28
---

# Customer Support

Triage tickets, draft responses, escalate issues, and build your knowledge base. Research customer context and turn resolved issues into self-service content.

[Add to Claude](https://claude.ai/plugins/id/db4cea73-cc30-4023-a716-7d0e31dd14d0%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=customer-support)
- **Categories:** Customer support, Reference docs, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/customer-support)
- **Listed:** January 2026

Customer Support turns Claude into a support co-pilot for your team. It triages incoming tickets with structured categorization and priority assessment, researches customer questions across multiple sources, and drafts professional responses tailored to the situation and channel.

When issues need engineering or product attention, the plugin packages escalations with full context, reproduction steps, and business impact. It can also turn resolved issues into knowledge base articles to reduce future ticket volume.

Use `/triage` to categorize and route tickets, `/research` to look up answers across your connected tools, `/draft-response` to write customer-facing replies, `/escalate` to build escalation briefs, and `/kb-article` to create self-service content from resolved cases.

Connect your support platform, CRM, knowledge base, and project tracker for the richest experience — or provide context manually and use the built-in frameworks.

## What’s included

### Connectors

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
- **HubSpot** (Auto-connect): Connects to mcp.hubspot.com
  - Plugin URL: `https://mcp.hubspot.com/anthropic`
  - Sign-in: Required
  - Tools: `get_crm_objects`, `manage_crm_objects`, `search_crm_objects`, `query_crm_data`, `search_owners`, `discover_hubspot_schema`, `get_properties`, `search_properties`, `manage_custom_properties`, `manage_custom_pipelines`, `manage_custom_object_types`, `manage_segment`, `query_segments`, `search_communications`, `search_conversations`, `get_conversation_channel_metadata`, `get_social_channels`, `read_social_posts`, `manage_social_posts`, `get_social_post_analytics`, `manage_marketing_email`, `get_marketing_email_analytics`, `manage_website_page`, `manage_landing_page`, `manage_blog_post`, `get_content_analytics_report`, `import-claude-design-from-url`, `manage_campaign_objects`, `read_campaign_data`, `get_campaign_attribution_reports`, `get_aeo_metrics`, `manage_aeo_prompts`, `manage_aeo_recommendations`, `manage_saved_reports`, `search_intent_signals`, `get_task`, `update_task`, `get_organization_details`, `get_user_details`, `manage_onboarding`, `tool_guidance`, `render_asset`, `render_hubspot_home`, `show_feedback_form`
- **Intercom**: Connects to mcp.intercom.com
  - Plugin URL: `https://mcp.intercom.com/mcp`
  - Sign-in: Required
  - Tools: `search`, `fetch`, `search_conversations`, `get_conversation`, `search_contacts`, `get_contact`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **customer-escalation**: Package an escalation for engineering, product, or leadership with full context. Use when a bug needs engineering attention beyond normal support, multiple customers report the same issue, a customer…
- **customer-research**: Multi-source research on a customer question or topic with source attribution. Use when a customer asks something you need to look up, investigating whether a bug has been reported before, checking wh…
- **draft-response**: Draft a professional customer-facing response tailored to the situation and relationship. Use when answering a product question, responding to an escalation or outage, delivering bad news like a delay…
- **kb-article**: Draft a knowledge base article from a resolved issue or common question. Use when a ticket resolution is worth documenting for self-service, the same question keeps coming up, a workaround needs to be…
- **ticket-triage**: Triage and prioritize a support ticket or customer issue. Use when a new ticket comes in and needs categorization, assigning P1-P4 priority, deciding which team should handle it, or checking whether i…
