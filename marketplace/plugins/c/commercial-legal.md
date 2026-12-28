---
title: "Commercial Legal"
source_url: https://claude.com/marketplace/plugins/commercial-legal
description: "Reviews vendor agreements, NDAs, and SaaS subscriptions against your sales-side or purchasing-side playbook, tracks renewals and cancel-by deadlines before they're missed, routes escalations to the right approver, and translates reviews into summaries business stakeholders will actually read."
updated: 2026-12-28
---

# Commercial Legal

Reviews vendor agreements, NDAs, and SaaS subscriptions against your sales-side or purchasing-side playbook, tracks renewals and cancel-by deadlines before they're missed, routes escalations to the right approver, and translates reviews into summaries business stakeholders will actually read.

[Add to Claude](https://claude.ai/plugins/id/c70dfbfc-e353-4036-9ba2-c7c6e3dc25b9%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Legal, Files and documents, Law, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/claude-for-legal/tree/HEAD/commercial-legal)
- **Listed:** May 2026

## What’s included

### Connectors

- **Definely**: Connects to mcp.uk.definely.com
  - Sign-in: Required
  - Tools: `get_document_table_of_contents`, `get_list_of_undefined_terms`, `get_list_of_defined_terms`, `get_containing_section`, `get_items_in_this_section`, `find_where_this_section_is_referenced`, `find_cross_references_in_this_section`, `find_undefined_terms_in_this_text`, `fetch_text_by_item_name`, `get_text_of_this_item`, `find_precedent_in_vault`, `find_similar_precedent_in_vault`, `find_document_in_vault_by_name`, `find_similar_items_in_vault`, `find_items_by_name_in_vault`, `get_proof_issues_in_this_section`, `get_proof_summary_for_document`, `definely_upload_document`, `definely_prepare_document`, `get_issues_list`
- **DocuSign**: Connects to mcp.docusign.com
  - Plugin URL: `https://mcp.docusign.com/mcp`
  - Sign-in: Required
  - Tools: `getUserInfo`, `getUser`, `getUsers`, `getAccount`, `getEnvelopes`, `getEnvelope`, `getTemplates`, `resolveEnvelopeSendMethod`, `createEnvelope`, `createEnvelopeWithDocuments`, `updateEnvelope`, `listEnvelopeDocuments`, `listRecipients`, `updateEnvelopeRecipients`, `updateEnvelopeTabs`, `sendReminder`, `getAllAgreements`, `getAgreementDetails`, `getAgreementFilterSkill`, `getEnvelopeVsAgreementSkill`, `getWorkflowsList`, `getWorkflowTriggerRequirements`, `triggerWorkflow`, `getWorkflowInstancesList`, `getWorkflowInstance`, `pauseNewWorkflowInstances`, `resumeWorkflow`, `cancelWorkflowInstance`, `getClmWorkflowDefinitions`, `startClmWorkflow`, `stopClmWorkflow`
- **Google Drive**: Connects to drivemcp.googleapis.com
  - Plugin URL: `https://drivemcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `copy_file`, `create_file`, `download_file_content`, `get_file_metadata`, `get_file_permissions`, `list_recent_files`, `read_file_content`, `search_files`, `share_file`, `trash_file`, `update_file`
- **Ironclad**: Connects to mcp.na1.ironcladapp.com
  - Plugin URL: North America `https://mcp.na1.ironcladapp.com/mcp`, Europe `https://mcp.eu1.ironcladapp.com/mcp`
  - Sign-in: Required
  - Tools: `conversational_search`, `create_obligation`, `get_obligation`, `list_obligations`, `list_obligation_types`, `update_obligation`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`
- **TopCounsel**: Connects to api.techgc.co
  - Plugin URL: `https://api.techgc.co/api/mcp/topcounsel`
  - Sign-in: Required
  - Tools: `find_outside_counsel`
- **iManage**: Connects to cloudimanage.com
  - Plugin URL: `https://cloudimanage.com/mcp/work`
  - Sign-in: Required
  - Tools: `download_document`, `fetch`, `get_container_children`, `get_document_profile`, `get_document_versions`, `get_libraries`, `get_recent_documents`, `get_recent_workspaces`, `get_rows_from_csv_document`, `get_user_information`, `get_workspace_profile`, `get_workspace_templates`, `search`, `search_workspaces`

### Skills

- **amendment-history**: Trace how a contract has changed across its base agreement and all amendments — either a summary of all changes over time, or a provision trace for a specific clause. Use when the user says "what chan…
- **cold-start-interview**: Run the cold-start interview to learn your commercial contracts practice and write your team practice profile. Use on first use of the plugin, when \`~/.claude/plugins/config/claude-for-legal/commercia…
- **customize**: Guided customization of your commercial contracts practice profile — change one thing without re-running the whole cold-start interview. Adjust risk posture, escalation contacts, playbook positions, N…
- **escalation-flagger**: Route a contract issue to the right approver per the escalation matrix in \`~/.claude/plugins/config/claude-for-legal/commercial-legal/CLAUDE.md\`, and draft the ask. Use when the user says "who needs t…
- **matter-workspace**: Manage matter workspaces — new, list, switch, close, or detach (practice-level). Use when a multi-client practitioner needs to create a matter, switch the active matter, list matters, archive a matter…
- **nda-review**: Reference: fast triage of inbound NDAs into GREEN / YELLOW / RED so the team only spends lawyer time on the ones that need it. Built for sales and BD to self-serve before pinging legal. Loaded by /com…
- **renewal-tracker**: Show contracts with cancel-by deadlines coming up and warn before notice windows close, working from a maintained renewal register. Use when the user asks "what's renewing soon", "what renewals are du…
- **review**: Review a vendor agreement, NDA, or SaaS subscription against your playbook. Identifies the agreement structure from titles, routes to the right review skill (vendor-agreement-review, nda-review, saas-…
- **review-proposals**: Review and approve (or reject) pending playbook update proposals from the playbook-monitor agent and apply approved changes to the practice profile. Use when the playbook-monitor agent has surfaced pr…
- **saas-msa-review**: Reference: review of SaaS subscription agreements with attention to the terms that matter most in subscription deals — auto-renewal mechanics, price escalation, data portability, uptime SLAs, and subp…
- **stakeholder-summary**: Translates a contract review into a summary the business stakeholder will actually read. Not a legal memo — a two-minute answer to "can I sign this and what do I need to know." Use when user says "sum…
- **vendor-agreement-review**: Reference: review of an inbound vendor agreement against the team playbook in \`~/.claude/plugins/config/claude-for-legal/commercial-legal/CLAUDE.md\`. Flags deviations, assesses risk, generates specifi…

### Agents

- **deal-debrief**: Weekly agent that surfaces recently signed agreements containing playbook deviations and prompts the attorney to log context while memory is fresh. Runs weekly by default (Monday morning). Also runs o…
- **playbook-monitor**: Data-triggered agent that watches the deviation log and proposes playbook updates when a clause position has been deviated from enough times to suggest the playbook is out of step with practice. Defau…
- **renewal-watcher**: Scheduled agent that checks the renewal register and posts what's coming up. Runs weekly by default. Posts to the channel named in \`~/.claude/plugins/config/claude-for-legal/commercial-legal/CLAUDE.md…
