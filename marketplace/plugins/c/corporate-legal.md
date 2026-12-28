---
title: "Corporate Legal"
source_url: https://claude.com/marketplace/plugins/corporate-legal
description: "Runs M&A diligence at scale with cited tabular review, builds disclosure schedules and closing checklists, drafts board consents and minutes in house format, and tracks entity compliance deadlines across jurisdictions."
updated: 2026-12-28
---

# Corporate Legal

Runs M&A diligence at scale with cited tabular review, builds disclosure schedules and closing checklists, drafts board consents and minutes in house format, and tracks entity compliance deadlines across jurisdictions.

[Add to Claude](https://claude.ai/plugins/id/66bb92cd-170f-496d-9665-e42a2b39ad2c%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Legal, Legal, Files and documents, Reference docs, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/claude-for-legal/tree/HEAD/corporate-legal)
- **Listed:** May 2026

## What’s included

### Connectors

- **Box**: Connects to mcp.box.com
  - Plugin URL: `https://mcp.box.com/`
  - Sign-in: Required
  - Tools: `who_am_i`, `search_folders_by_name`, `list_folder_content_by_folder_id`, `search_files_keyword`, `search_files_metadata`, `ai_qa_single_file`, `ai_qa_multi_file`, `ai_qa_hub`, `ai_extract_freeform`, `ai_extract_structured`, `get_file_content`, `upload_file`, `upload_file_version`, `create_folder`, `list_tasks`, `list_hubs`, `get_hub_details`, `get_hub_items`, `get_file_details`, `get_folder_details`
- **Definely**: Connects to mcp.uk.definely.com
  - Sign-in: Required
  - Tools: `get_document_table_of_contents`, `get_list_of_undefined_terms`, `get_list_of_defined_terms`, `get_containing_section`, `get_items_in_this_section`, `find_where_this_section_is_referenced`, `find_cross_references_in_this_section`, `find_undefined_terms_in_this_text`, `fetch_text_by_item_name`, `get_text_of_this_item`, `find_precedent_in_vault`, `find_similar_precedent_in_vault`, `find_document_in_vault_by_name`, `find_similar_items_in_vault`, `find_items_by_name_in_vault`, `get_proof_issues_in_this_section`, `get_proof_summary_for_document`, `definely_upload_document`, `definely_prepare_document`, `get_issues_list`
- **Google Drive**: Connects to drivemcp.googleapis.com
  - Plugin URL: `https://drivemcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `copy_file`, `create_file`, `download_file_content`, `get_file_metadata`, `get_file_permissions`, `list_recent_files`, `read_file_content`, `search_files`, `share_file`, `trash_file`, `update_file`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`
- **Solve Intelligence**: Connects to api.solveintelligence.com
  - Plugin URL: `https://api.solveintelligence.com/mcp/`
  - Sign-in: Required
  - Tools: `search_patents`, `get_patent_content`, `search_npl`, `lookup_patent_search_entities`, `list_patent_law_and_standards`, `read_patent_law_and_standard`, `search_patent_law_and_standards`, `grep_patent_law_and_standards`, `get_patent_search_guidance`
- **TopCounsel**: Connects to api.techgc.co
  - Plugin URL: `https://api.techgc.co/api/mcp/topcounsel`
  - Sign-in: Required
  - Tools: `find_outside_counsel`
- **iManage**: Connects to cloudimanage.com
  - Plugin URL: `https://cloudimanage.com/mcp/work`
  - Sign-in: Required
  - Tools: `download_document`, `fetch`, `get_container_children`, `get_document_profile`, `get_document_versions`, `get_libraries`, `get_recent_documents`, `get_recent_workspaces`, `get_rows_from_csv_document`, `get_user_information`, `get_workspace_profile`, `get_workspace_templates`, `search`, `search_workspaces`

### Skills

- **ai-tool-handoff**: Detects when Luminance, Kira, or a similar bulk-review tool is in use, hands off the high-volume clause extraction to it, and QAs its output per the trust level in \`~/.claude/plugins/config/claude-for…
- **board-minutes**: Drafts board or committee meeting minutes in your house format. Auto-detects upcoming board and committee meetings from your calendar, asks for the agenda and any slides or pre-read materials, and pro…
- **closing-checklist**: What's blocking close — maintain the closing checklist with status, critical path, and days to close. Self-updating: ingests new items from diligence findings and schedule builds, tracks status, surfa…
- **cold-start-interview**: House cold-start interview (request list + prior memo), or --new-deal for deal-specific context. Modular: identifies which practice areas apply (M&A, Board & Secretary, Public Company, Entity Manageme…
- **customize**: Guided customization of your corporate practice profile — change one thing without re-running the whole cold-start interview. Adjust risk posture, escalation contacts, active modules (M&A / Board / Pu…
- **deal-team-summary**: Aggregate diligence findings into a deal team briefing at the right altitude for the audience — exec summary for leadership, working summary for the team. Use when user says "brief the deal team", "wh…
- **diligence-issue-extraction**: Read VDR documents and extract issues per house categories and materiality thresholds, producing findings in house memo format. Use when user says "review the data room", "extract issues from [folder]…
- **entity-compliance**: Entity compliance tracker — initialize, report upcoming deadlines, update status, run health audit, export to CSV. Maintains a compliance-tracker.yaml built from the entity table, calculates filing de…
- **integration-management**: Post-closing M&A integration tracker — phased workplan, consent tracking, contract assignment at scale, weekly status reports. Initializes from whatever deal artifacts are available (purchase agreemen…
- **material-contract-schedule**: Build the material contracts disclosure schedule from diligence findings, applying the purchase agreement's Material Contract definition and formatting per the agreement's schedule format. Use when us…
- **matter-workspace**: Manage matter workspaces — create, list, switch, close, or detach the active matter so multi-client practitioners keep one client's context separate from every other. Read by any substantive skill tha…
- **tabular-review**: Tabular review — one row per document, one column per data point, every cell cited to source. Built for M&A diligence ("review these 200 target contracts for change-of-control, assignment, and MAC cla…
- **written-consent**: Draft a unanimous written consent of the board or a committee in house format, with precedent search from the consents repository. Handles multi-resolution consents, director conflict flags, state-law…

### Agents

- **dataroom-watcher**: Monitors the VDR for new document uploads and posts closing checklist status on schedule. Flags new uploads that match high-priority categories. Trigger: "what's new in the data room", "VDR updates",…
