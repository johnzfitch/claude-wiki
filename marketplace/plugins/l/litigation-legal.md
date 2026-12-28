---
title: "Litigation Legal"
source_url: https://claude.com/marketplace/plugins/litigation-legal
description: "Manages the litigation portfolio — matters, deadlines, holds, demands, outside counsel — and does the work: claim charts (patent and civil), chronologies, depo prep, privilege logs, brief drafting. Adapts to how you work litigation: in-house, firm, or solo."
updated: 2026-12-28
---

# Litigation Legal

Manages the litigation portfolio — matters, deadlines, holds, demands, outside counsel — and does the work: claim charts (patent and civil), chronologies, depo prep, privilege logs, brief drafting. Adapts to how you work litigation: in-house, firm, or solo.

[Add to Claude](https://claude.ai/plugins/id/c9ef9ade-009b-4d5f-b71b-21f70743e6fb%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Legal, Legal, Files and documents, Law, Reference docs, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/claude-for-legal/tree/HEAD/litigation-legal)
- **Listed:** May 2026

## What’s included

### Connectors

- **Aurora**: Connects to mcp.ai.consilio.com
  - Plugin URL: `https://mcp.ai.consilio.com/`
  - Sign-in: Required
  - Tools: `searchMatters`, `searchWorkspaces`, `searchDocuments`, `searchTickets`
- **CourtListener**: Connects to mcp.courtlistener.com
  - Plugin URL: `https://mcp.courtlistener.com/`
  - Sign-in: Required
  - Tools: `search`, `get_endpoint_schema`, `call_endpoint`, `get_endpoint_item`, `get_choices`, `get_counts`, `get_more_results`, `extract_citations`, `analyze_citations`, `resume_citation_analysis`, `create_search_alert`, `delete_search_alert`, `subscribe_to_docket_alert`, `unsubscribe_from_docket_alert`
- **Everlaw**: Connects to api.everlaw.com
  - Plugin URL: United States `https://api.everlaw.com/v1/mcp`, Canada `https://api.everlaw.ca/v1/mcp`, European Union `https://api.everlaw.eu/v1/mcp`, United Kingdom `https://api.everlaw.co.uk/v1/mcp`, Australia `https://api.everlaw.com.au/v1/mcp`
  - Sign-in: Required
  - Tools: `GetProjectSearchResult`, `PostProjectSearch`, `GetProjectBinders`
- **Google Drive**: Connects to drivemcp.googleapis.com
  - Plugin URL: `https://drivemcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `copy_file`, `create_file`, `download_file_content`, `get_file_metadata`, `get_file_permissions`, `list_recent_files`, `read_file_content`, `search_files`, `share_file`, `trash_file`, `update_file`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`
- **TopCounsel**: Connects to api.techgc.co
  - Plugin URL: `https://api.techgc.co/api/mcp/topcounsel`
  - Sign-in: Required
  - Tools: `find_outside_counsel`
- **Trellis**: Connects to mcp.trellis.law
  - Plugin URL: `https://mcp.trellis.law/anthropic`
  - Sign-in: Required
  - Tools: `get_server_instructions`, `list_skills`, `get_skill`, `Search-get_server_instructions`, `Analytics-get_server_instructions`, `Search-search_cases`, `Search-get_case`, `Search-get_case_complaints`, `Search-search_documents`, `Search-get_document`, `Search-search_rulings`, `Search-get_ruling`, `Search-search_verdicts`, `Search-search_judges`, `Search-get_judge_profile`, `Search-search_experts`, `Search-get_specialties`, `Search-get_matter_types`, `Search-search_parties`, `Search-search_attorneys`, `Analytics-get_judge_analytics`, `Analytics-get_lawfirm_analytics`, `Analytics-get_verdict_stats`, `Analytics-get_verdict_stats_by_attorney`

### Skills

- **brief-section-drafter**: Draft a brief section in house style, consistent with the case theory — every fact cited, every case checked, every argument tied to the theory. Use when the user says "draft the [section]", "write th…
- **chronology**: Build or update a chronology from declared document sources and uploads — dated events extracted, de-duped, and tagged by significance per the matter theory. Use when the user asks to build a chronolo…
- **claim-chart**: Build or review an element chart — a patent claim chart (infringement, invalidity, or review) or a civil element chart for any cause of action or defense — with every cell pin-cited and gap detection…
- **cold-start-interview**: House cold-start for the litigation plugin — branches by role (in-house, firm associate, solo) and side (plaintiff, defense, both), captures risk calibration, landscape, and house style, and writes th…
- **customize**: Guided customization of your litigation practice profile — change one thing without re-running the whole cold-start interview. Adjust practice role, side (plaintiff / defense / mixed), risk calibratio…
- **demand-draft**: Draft a demand letter from a completed intake, gated on a privilege / FRE 408 / waiver / admission checklist, with a .docx output, post-send checklist, and an offer to create a matter. Use when the us…
- **demand-intake**: Pre-drafting context gathering for a demand letter — parties, facts, basis, leverage, BATNA, and privilege filters — written to a structured intake.md the demand-draft skill reads. Use when the user w…
- **demand-received**: Triage an inbound demand letter — extract fields, cross-check the portfolio, assess merit, present response options with a recommendation, and hand off to matter-intake or demand-intake if escalation…
- **deposition-prep**: Build a deposition outline for a witness — pull their documents from the eDiscovery platform, organize topics around the case theory, and surface impeachment material. Use when the user says "depo pre…
- **legal-hold**: Issue, refresh, release, or report on legal holds — drafts the hold notice as .docx, updates legal_hold fields in \_log.yaml, and calendars the next refresh. Use when the user says "issue a hold", "ref…
- **matter-briefing**: Deep briefing on one matter — current posture, what's changed, next deadline, open questions, and a risk re-assessment check, ready before a GC update or outside counsel call. Use when the user says "…
- **matter-close**: Close a matter — capture outcome, final exposure, and lessons, then archive it out of the active portfolio without deleting the record. Use when the user wants to close a matter, says "[matter] is don…
- **matter-intake**: Intake a new matter — uniform questions covering identification, conflicts, source, risk triage, materiality, outside counsel, owners, legal hold, and key dates; writes matter.md and history.md and ap…
- **matter-update**: Append a dated event to a matter's history file and refresh the log row — captures new developments, status changes, risk re-assessments, deadline shifts, and settlement authority changes. Use when th…
- **matter-workspace**: Manage matter workspaces for multi-client practices — create, list, switch, close, or detach the active matter. Use when the user wants to create a new matter workspace, switch the active matter, list…
- **oc-status**: Generate weekly status-request email drafts to outside counsel across the active portfolio — markdown per matter, plus Gmail drafts when the MCP is available. Use when the user asks for OC status requ…
- **portfolio-status**: Roll up the portfolio from \_log.yaml — risk distribution, upcoming deadlines, stale matters, materiality totals, stage distribution, and flagged anomalies. Use when the user asks "where do we stand",…
- **privilege-log-review**: First-pass privilege log review — make the obvious privilege calls and flag the hard ones for attorney review without making close calls. Use when the user says "review the privilege log", "priv log",…
- **subpoena-triage**: Triage a subpoena served on the company — classify it, analyze scope/burden/privilege, cross-check the portfolio, and produce an objections framework, compliance plan, and deadline calendar. Use when…

### Agents

- **docket-watcher**: Scheduled agent that watches court dockets for matters in the active portfolio. Pulls new filings, computes candidate deadlines, cross-references against each matter's history and deliverables, and wr…
