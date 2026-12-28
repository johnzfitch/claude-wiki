---
title: "IP Legal"
source_url: https://claude.com/marketplace/plugins/ip-legal
description: "Runs first-pass trademark clearance and freedom-to-operate triage, screens invention disclosures for initial patentability, drafts and triages cease-and-desist letters and DMCA takedowns (send and respond), checks open source compliance, reviews IP clauses, and tracks registrations and renewal deadlines."
updated: 2026-12-28
---

# IP Legal

Runs first-pass trademark clearance and freedom-to-operate triage, screens invention disclosures for initial patentability, drafts and triages cease-and-desist letters and DMCA takedowns (send and respond), checks open source compliance, reviews IP clauses, and tracks registrations and renewal deadlines.

[Add to Claude](https://claude.ai/plugins/id/a0936bf8-7c87-454a-996d-19a4c6d693dd%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Legal, Legal, APIs, Dependencies and packages, Files and documents, Law
- **Source:** [GitHub](https://github.com/anthropics/claude-for-legal/tree/HEAD/ip-legal)
- **Listed:** May 2026

## What’s included

### Connectors

- **CourtListener**: Connects to mcp.courtlistener.com
  - Plugin URL: `https://mcp.courtlistener.com/`
  - Sign-in: Required
  - Tools: `search`, `get_endpoint_schema`, `call_endpoint`, `get_endpoint_item`, `get_choices`, `get_counts`, `get_more_results`, `extract_citations`, `analyze_citations`, `resume_citation_analysis`, `create_search_alert`, `delete_search_alert`, `subscribe_to_docket_alert`, `unsubscribe_from_docket_alert`
- **Descrybe**: Connects to mcp.descrybe.com
  - Plugin URL: `https://mcp.descrybe.com/mcp`
  - Sign-in: Required
  - Tools: `analyze_legal_question`, `search_cases_by_concept`, `search_case_text`, `find_case_from_reference`, `extract_case_references`, `get_case_details`, `get_case_pdf`, `get_case_passages`, `get_case_summary`, `search_laws_and_rules`, `check_case_status`, `find_cases_that_cite`, `verify_quote`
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

### Skills

- **cease-desist**: Draft a cease-and-desist letter (send mode) or triage one you received (receive mode). Use when asserting your rights against an infringer with a demand letter calibrated to your enforcement posture,…
- **clearance**: Trademark clearance first pass — knockout + similar-marks check producing a flag list, not a clearance opinion. Use when a new mark is proposed, when asked whether a mark is available or to run a knoc…
- **cold-start-interview**: Run the cold-start interview to learn your IP practice and write your practice profile. Use on first install when the practice profile is missing or still contains placeholders, when re-onboarding wit…
- **customize**: Guided customization of your IP practice profile — change one thing without re-running the whole cold-start interview. Adjust risk posture, escalation contacts, portfolio scope, brand protection strat…
- **fto-triage**: Freedom-to-operate triage — a structured first look at potentially blocking patents, not an FTO opinion. Use when a product, process, or feature is being evaluated for blocking patents, when asked whe…
- **infringement-triage**: Infringement triage across trademark, copyright, patent, and trade secret — a flag list with the factors cutting each way, not a finding. Use when assessing whether someone is infringing your IP or wh…
- **invention-intake**: Invention disclosure first-pass screen — novelty, obviousness, §101 eligibility, bar dates, detectability, and strategic value. Use when an invention disclosure comes in and needs triage on whether to…
- **ip-clause-review**: Review the IP clauses in an agreement — assignment, ownership, license grants, warranties, indemnities. Use when reviewing IP terms in employment, consulting, SOW, vendor, or licensing agreements, whe…
- **matter-workspace**: Manage matter workspaces — create, list, switch, close, or detach the active matter. Use in multi-client private practice to keep one client's context separate from another, or when a substantive skil…
- **oss-review**: Open source license compliance check for a dependency list, a single library, or outbound code. Use when reviewing a manifest, SBOM, or repo for copyleft obligations and license compatibility, when as…
- **portfolio**: Track the IP portfolio — registrations, renewals, maintenance fees, and use declarations. Use when checking what's renewing, adding or updating an asset, recording a maintenance filing, or auditing th…
- **takedown**: Draft a DMCA takedown notice, triage one you received, or draft a §512(g) counter-notice. Use when asserting copyright through a §512(c)(3) takedown with the fair-use and perjury gates, when an incomi…

### Agents

- **ip-renewal-watcher**: Scheduled agent that reads the IP portfolio register, computes what's due, and posts a ranked deadline report. Runs weekly by default. Posts to the channel named in \`~/.claude/plugins/config/claude-fo…
