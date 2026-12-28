---
title: "Legal Clinic"
source_url: https://claude.com/marketplace/plugins/legal-clinic
description: "Sets up the clinic, onboards students, runs structured intake, tracks deadlines with malpractice-aware caution, and hands off cases at semester end — built within ABA Formal Op. 512."
updated: 2026-12-28
---

# Legal Clinic

Sets up the clinic, onboards students, runs structured intake, tracks deadlines with malpractice-aware caution, and hands off cases at semester end — built within ABA Formal Op. 512.

[Add to Claude](https://claude.ai/plugins/id/0ceb30b7-87bc-4bcc-b1c5-738a19c65e56%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Legal, Legal, Files and documents, Law, Notes and memory, Reference docs, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/claude-for-legal/tree/HEAD/legal-clinic)
- **Listed:** May 2026

## What’s included

### Connectors

- **CourtListener**: Connects to mcp.courtlistener.com
  - Plugin URL: `https://mcp.courtlistener.com/`
  - Sign-in: Required
  - Tools: `search`, `get_endpoint_schema`, `call_endpoint`, `get_endpoint_item`, `get_choices`, `get_counts`, `get_more_results`, `extract_citations`, `analyze_citations`, `resume_citation_analysis`, `create_search_alert`, `delete_search_alert`, `subscribe_to_docket_alert`, `unsubscribe_from_docket_alert`
- **Courtroom5**: Connects to mcp.courtroom5.com
  - Plugin URL: `https://mcp.courtroom5.com/v1`
  - Sign-in: Not required
  - Tools: `case_intake_assessment`, `deadline_calculator`, `next_step_guidance`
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

### Skills

- **build-guide**: Help a clinic supervisor author a practice-area guide that configures how student-facing skills behave — intake questions, pedagogy posture (assist / guide / teach), review gates, cross-plugin checks,…
- **client-comms-log**: Log a client communication — call, email, text, letter, in-person, voicemail. Append-only per-case record with dated entries, direction, medium, summary, action items. Works alongside /client-letter a…
- **client-intake**: Structured intake — practice-area templates, cross-area issue spotting, conflict flags, and triage classification. Produces a formatted case summary the student analyzes and the professor reviews. Doe…
- **client-letter**: Routine client correspondence from templates — appointment confirmations, document requests, brief "we filed it" updates. Plain language, required elements, supervision routing. NOT substantive advice…
- **cold-start-interview**: Professor's one-time clinic setup — practice areas, jurisdiction, supervision style (formal review queue / configurable flags / lighter-touch), and handbook/rules upload. Writes CLAUDE.md so every oth…
- **customize**: Guided customization of your legal clinic profile — change one thing without re-running the whole cold-start interview. Adjust clinic profile, jurisdiction, supervision style, practice-area templates,…
- **deadlines**: Track case deadlines — add, cross-case rollup report, update, complete, close. Warns at configurable thresholds (default 14/7/3/1 days); overdue items stay flagged until resolved. The operational reco…
- **draft**: First draft of a common clinic document — practice-area templates (asylum applications, eviction answers, protective order petitions, demand letters), jurisdiction-aware formatting, explicitly a start…
- **form-generation**: Reference: DEPRECATED — use \`/draft\` instead. This skill has been folded into the draft skill, which handles practice-area document generation including form population. Kept as a redirect for migrati…
- **memo**: IRAC-scaffolded case analysis memo with research gaps flagged — the scaffold, not the analysis. Rule blocks are RESEARCH NEEDED, Application is STUDENT ANALYSIS prompts, Conclusion is blank. Use when…
- **plain-language-letters**: Reference: DEPRECATED — use \`/client-letter\` for routine correspondence or \`/status client\` for substantive updates. Split into two more focused skills during the v2 rebuild. Kept as a redirect for mi…
- **ramp**: Student semester onboarding — clinic procedures, tool walkthrough, practice exercises before real cases. Reads the handbook the professor uploaded at setup and teaches it interactively. Use when a new…
- **research-start**: Research roadmap for a legal issue — statutes to check, case law areas to investigate, regulatory frameworks, Westlaw search terms. Leads and frameworks, NOT authoritative citations; students verify a…
- **semester-handoff**: End-of-semester case handoff memos — the mirror of /ramp. Produces per-case transition memos and a cohort summary so the departing cohort hands work to the incoming cohort cleanly. Reads deadlines, cl…
- **status**: Case status summary by audience — client-facing (plain language), internal (for the professor), or court-ready (formal caption format per local rules). Same facts, different framing and depth. Use whe…
- **supervisor-review-queue**: Professor's review queue — student output waits here for professor approval before going to clients or courts. Only active if "formal review queue" supervision style was chosen at setup; otherwise dor…
