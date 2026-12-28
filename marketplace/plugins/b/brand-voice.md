---
title: "Brand Voice"
source_url: https://claude.com/marketplace/plugins/brand-voice
description: "Discover your brand voice from existing documents and conversations, generate enforceable guidelines, and validate AI-generated content against your established tone and positioning."
updated: 2026-12-28
---

# Brand Voice

Discover your brand voice from existing documents and conversations, generate enforceable guidelines, and validate AI-generated content against your established tone and positioning.

[Add to Claude](https://claude.ai/plugins/id/301d540d-a7f6-44b1-9ae9-d07a255fbe7c%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=brand-voice)
- **Categories:** Marketing, Files and documents, Notes and memory
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/partner-built/brand-voice)
- **Listed:** February 2026

Brand Voice transforms scattered brand materials into enforceable AI guardrails — automatically. It searches across Notion, Google Drive, Confluence, Gong, Slack, and meeting transcripts to distill your strongest brand signals into a single source of truth, then applies them to every piece of AI-generated content. The more your team creates with Claude, the more consistent your brand becomes.

**Consistent AI-Generated Content Across Teams:**  
A marketing or sales team is using Claude to generate emails, proposals, and posts — but without shared guidelines, every person's output sounds different. Brand Voice gives everyone on the team the same guardrails so AI-generated content is consistent regardless of who's prompting.

**New Hire Onboarding:**  
A new sales or marketing hire needs to start producing content immediately. Instead of shadowing senior teammates for weeks to absorb brand voice, they use Brand Voice to generate on-brand content from day one — Claude already knows how the company sounds.

**Getting Brand Guidelines Out of People's Heads:**  
Brand knowledge lives with a few senior people and scattered documents, not somewhere Claude can use it. Brand Voice pulls it all together into guidelines Claude can actually act on — so institutional knowledge stops being a bottleneck.

## What’s included

### Connectors

- **Atlassian** (Auto-connect): Connects to mcp.atlassian.com
  - Plugin URL: `https://mcp.atlassian.com/v2/mcp`
  - Sign-in: Required
  - Tools: `atlassianUserInfo`, `getAccessibleAtlassianResources`, `discover`, `executeRead`, `executeWrite`, `executeDestructive`, `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment`, `searchJiraIssuesUsingJql`, `getConfluenceContent`, `createConfluenceContent`, `updateConfluenceContent`, `searchConfluence`, `getTeamworkGraphContext`, `getTeamworkGraphObject`, `addTeamworkGraphContext`, `search`, `getLoomVideo`
- **Box**: Connects to mcp.box.com
  - Plugin URL: `https://mcp.box.com/`
  - Sign-in: Required
  - Tools: `who_am_i`, `search_folders_by_name`, `list_folder_content_by_folder_id`, `search_files_keyword`, `search_files_metadata`, `ai_qa_single_file`, `ai_qa_multi_file`, `ai_qa_hub`, `ai_extract_freeform`, `ai_extract_structured`, `get_file_content`, `upload_file`, `upload_file_version`, `create_folder`, `list_tasks`, `list_hubs`, `get_hub_details`, `get_hub_items`, `get_file_details`, `get_folder_details`
- **Figma** (Auto-connect): Connects to mcp.figma.com
  - Plugin URL: `https://mcp.figma.com/mcp`
  - Sign-in: Required
  - Tools: `generate_diagram`, `get_design_context`, `get_screenshot`, `get_metadata`, `create_design_system_rules`, `get_variable_defs`, `get_code_connect_map`, `get_figjam`, `whoami`
- **Gong**: Connects to mcp.gong.io
  - Plugin URL: `https://mcp.gong.io/mcp`
  - Sign-in: Required
  - Tools: `ask_account`, `ask_deal`, `generate_brief`
- **Granola** (Auto-connect): Connects to mcp.granola.ai
  - Plugin URL: `https://mcp.granola.ai/mcp`
  - Sign-in: Required
  - Tools: `search_meetings`, `search_transcripts`, `get_meetings`, `get_meeting_transcript`, `get_agent_brief`, `get_meeting_attachment`, `list_meeting_folders`, `create_meeting_note_from_transcript`, `query_granola_meetings`, `generate_summary`, `create_folder`, `update_folder`, `add_note_to_folder`, `remove_note_from_folder`, `list_templates`, `update_private_notes`, `update_meeting_title`, `update_summary`, `get_account_info`, `give_feedback`, `sign_out`, `switch_workspace`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`

### Skills

- **brand-voice-enforcement**: This skill applies brand guidelines to content creation. It should be used when the user asks to "write an email", "draft a proposal", "create a pitch deck", "write a LinkedIn post", "draft a presenta…
- **discover-brand**: This skill orchestrates autonomous discovery of brand materials across enterprise platforms (Notion, Confluence, Google Drive, Box, SharePoint, Figma, Gong, Granola, Slack). It should be used when the…
- **guideline-generation**: This skill generates, creates, or builds brand voice guidelines from source materials. It should be used when the user asks to "generate brand guidelines", "create a style guide", "extract brand voice…

### Commands

- **/discover-brand**: Search connected platforms for brand materials and produce a discovery report
- **/enforce-voice**: Apply brand guidelines to content creation
- **/generate-guidelines**: Generate brand voice guidelines from documents, transcripts, discovery reports, or any combination

### Agents

- **content-generation**: Generates brand-aligned sales and marketing content by applying brand guidelines to specific content requests. Use this agent for long-form content, batch generation, or when multiple brand constraint…
- **conversation-analysis**: Analyzes sales call transcripts to extract brand voice patterns, messaging effectiveness, and tone variations. Use this agent when processing multiple transcripts or performing deep pattern recognitio…
- **discover-brand**: Autonomously searches enterprise platforms to discover brand-related documents, transcripts, and design assets. Use when the user wants to build brand guidelines but doesn't know where materials are,…
- **document-analysis**: Analyzes brand documents to extract voice attributes, messaging, terminology, and examples. Use this agent when processing multiple brand documents or performing cross-document pattern recognition. \<e…
- **quality-assurance**: Validates content and brand guidelines against brand standards. Use this agent to check compliance, consistency, completeness, and open question coverage before finalizing output. \<example> Context: T…
