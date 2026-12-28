---
title: "Law Student"
source_url: https://claude.com/marketplace/plugins/law-student
description: "Drills Socratically, briefs cases, builds outlines, runs bar prep sessions tuned to your jurisdiction, grades IRAC practice, and plans the study schedule — without ever writing it for you."
updated: 2026-12-28
---

# Law Student

Drills Socratically, briefs cases, builds outlines, runs bar prep sessions tuned to your jurisdiction, grades IRAC practice, and plans the study schedule — without ever writing it for you.

[Add to Claude](https://claude.ai/plugins/id/188e06a8-cb77-48a2-ab33-371a9a5f460c%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Learning, Legal, Law, Notes and memory, Papers and articles, Reference docs
- **Source:** [GitHub](https://github.com/anthropics/claude-for-legal/tree/HEAD/law-student)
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

### Skills

- **bar-prep-questions**: Bar prep questions — MBE or essay, targeted at your weak subjects and bar jurisdiction. Tracks misses and comes back to patterns. Use when the user says "bar prep", "MBE questions", "practice essay",…
- **case-brief**: Brief a case in your preferred format. In drill-me mode, makes the student state the holding first. Use when the user says "brief [case]", "what's the holding in", "case brief", or pastes a case.
- **cold-call-prep**: Prep for a cold-call — predict the professor's likely questions and drill them Socratically, flagging where you're shaky so you know what to re-read before class. Use when the user says "prep for clas…
- **cold-start-interview**: About-you interview and materials intake — classes, bar jurisdiction, learning style (drill-me vs explain-to-me), past outlines, graded essays, old exams, MBE sets, syllabi, papers. Use on a fresh ins…
- **customize**: Guided customization of your law-student study profile — change one thing without re-running the whole cold-start interview. Adjust current classes, learning style, outline preferences, bar prep subje…
- **exam-forecast**: Analyze past exams from the same professor to surface patterns — subject weighting, recurring issue-spot traps, favored hypo types, policy-vs-doctrine mix — and forecast likely emphases for the upcomi…
- **flashcards**: Generate or drill flashcards for black-letter memorization — Leitner-style buckets, per-subject markdown storage, drill mode with self-assessment. Use when the user says "drill flashcards", "make flas…
- **irac-practice**: Grade an IRAC essay for structure, issue-spotting, rule accuracy, analysis depth, and organization. Does NOT rewrite the essay or show a model answer; tracks patterns across sessions. Use when the use…
- **legal-writing**: Structural feedback on a legal writing draft (memo, brief, paper, exam essay) — organization, analysis depth, clarity, citation form. NEVER rewrites the draft. Use when the user says "feedback on my m…
- **outline-builder**: Build or extend a course outline in your format, from class notes and casebook. Scaffolds — it does not write the outline for you. Use when the user says "outline [subject]", "add to my outline", "bui…
- **session**: Run a focused N-question study session on a subject — MBE, essay, or flashcards. Tracks performance and updates the study plan. Use when the user says "run me 10 questions on [subject]", "do a session…
- **socratic-drill**: Socratic drilling — it asks, you answer, it pushes back. Does NOT give you the answer until you've earned it. Use when the user says "drill me on", "quiz me", "socratic", "test me on [subject]", or wa…
- **study-plan**: Build or update a long-term bar prep (or exam prep) study plan — phases, subjects weighted by weakness, daily session schedule, adaptive to session history in study-plan.yaml. Use when the user says "…
