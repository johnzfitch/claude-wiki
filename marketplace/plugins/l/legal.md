---
title: "Legal"
source_url: https://claude.com/marketplace/plugins/legal
description: "Speed up contract review, NDA triage, and compliance workflows for in-house legal teams. Draft legal briefs, organize precedent research, and manage institutional knowledge."
updated: 2026-12-28
---

# Legal

Speed up contract review, NDA triage, and compliance workflows for in-house legal teams. Draft legal briefs, organize precedent research, and manage institutional knowledge.

[Add to Claude](https://claude.ai/plugins/id/113d9de1-9423-4897-bc97-40c269f80b02%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=legal)
- **Categories:** Legal, Files and documents, Law, Reference docs
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/legal)
- **Listed:** January 2026

Legal automates contract review, NDA triage, compliance workflows, legal briefings, and templated responses — all configurable to your organization's playbook and risk tolerances. Built for commercial counsel, product counsel, privacy/compliance, and litigation support teams.

Use `/review-contract` to review contracts clause-by-clause against your configured negotiation playbook, with GREEN/YELLOW/RED flags and specific redline suggestions. Use `/triage-nda` for rapid NDA pre-screening that categorizes incoming NDAs for standard approval, counsel review, or full review.

Check vendor agreement status with `/vendor-check`, generate contextual briefings with `/brief` (daily briefs, topic research, or incident response), and create templated responses for common inquiries like data subject requests and discovery holds with `/respond`.

Configure your playbook in a local settings file to define standard positions, acceptable ranges, and escalation triggers. Connect your document management, chat, and project tracking tools via MCP for richer context. All outputs should be reviewed by licensed attorneys.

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
- **DocuSign**: Connects to mcp.docusign.com
  - Plugin URL: `https://mcp.docusign.com/mcp`
  - Sign-in: Required
  - Tools: `getUserInfo`, `getUser`, `getUsers`, `getAccount`, `getEnvelopes`, `getEnvelope`, `getTemplates`, `resolveEnvelopeSendMethod`, `createEnvelope`, `createEnvelopeWithDocuments`, `updateEnvelope`, `listEnvelopeDocuments`, `listRecipients`, `updateEnvelopeRecipients`, `updateEnvelopeTabs`, `sendReminder`, `getAllAgreements`, `getAgreementDetails`, `getAgreementFilterSkill`, `getEnvelopeVsAgreementSkill`, `getWorkflowsList`, `getWorkflowTriggerRequirements`, `triggerWorkflow`, `getWorkflowInstancesList`, `getWorkflowInstance`, `pauseNewWorkflowInstances`, `resumeWorkflow`, `cancelWorkflowInstance`, `getClmWorkflowDefinitions`, `startClmWorkflow`, `stopClmWorkflow`
- **Egnyte**: Connects to mcp-server.egnyte.com
  - Plugin URL: `https://mcp-server.egnyte.com/mcp`
  - Sign-in: Required
  - Tools: `advanced_search`, `ask_agent`, `ask_ai_assistant`, `ask_document`, `create_comment`, `create_folder`, `create_link`, `fetch`, `get_agent_ask_status`, `get_comment`, `get_download_url`, `get_file_content`, `get_link_details`, `get_upload_url`, `list_agents`, `list_comments`, `list_filesystem_by_path`, `list_links`, `list_metadata_namespaces`, `list_projects`, `search`, `set_file_metadata`, `summarize_document`, `upload_file`, `whoami`
- **Gmail**: Sends data to another service
  - Plugin URL: `https://gmailmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `create_draft`, `create_filter`, `create_label`, `delete_label`, `forward`, `get_message`, `get_thread`, `label_message`, `label_thread`, `list_drafts`, `list_filters`, `list_labels`, `mark_message_spam`, `mark_thread_spam`, `reply`, `search_threads`, `send_message`, `trash_message`, `trash_thread`, `unlabel_message`, `unlabel_thread`, `unmark_message_spam`, `unmark_thread_spam`, `untrash_message`, `untrash_thread`, `update_draft`, `update_label`
- **Google Calendar**: Sends data to another service
  - Plugin URL: `https://calendarmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `create_event`, `delete_event`, `get_event`, `list_calendars`, `list_events`, `respond_to_event`, `search_events`, `suggest_time`, `update_event`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **brief**: Generate contextual briefings for legal work — daily summary, topic research, or incident response. Use when starting your day and need a scan of legal-relevant items across email, calendar, and contr…
- **compliance-check**: Run a compliance check on a proposed action, product feature, or business initiative, surfacing applicable regulations, required approvals, and risk areas. Use when launching a feature that touches pe…
- **legal-response**: Generate a response to a common legal inquiry using configured templates, with built-in escalation checks for situations that shouldn't use a templated reply. Use when responding to data subject reque…
- **legal-risk-assessment**: Assess and classify legal risks using a severity-by-likelihood framework with escalation criteria. Use when evaluating contract risk, assessing deal exposure, classifying issues by severity, or determ…
- **meeting-briefing**: Prepare structured briefings for meetings with legal relevance and track resulting action items. Use when preparing for contract negotiations, board meetings, compliance reviews, or any meeting where…
- **review-contract**: Review a contract against your organization's negotiation playbook — flag deviations, generate redlines, provide business impact analysis. Use when reviewing vendor or customer agreements, when you ne…
- **signature-request**: Prepare and route a document for e-signature — run a pre-signature checklist, configure signing order, and send for execution. Use when a contract is finalized and ready to sign, when verifying entity…
- **triage-nda**: Rapidly triage an incoming NDA and classify it as GREEN (standard approval), YELLOW (counsel review), or RED (full legal review). Use when a new NDA arrives from sales or business development, when sc…
- **vendor-check**: Check the status of existing agreements with a vendor across all connected systems — CLM, CRM, email, and document storage — with gap analysis and upcoming deadlines. Use when onboarding or renewing a…
