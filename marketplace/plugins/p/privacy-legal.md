---
title: "Privacy Legal"
source_url: https://claude.com/marketplace/plugins/privacy-legal
description: "Triages processing activities, generates PIAs, reviews DPAs as controller or processor, drafts DSAR responses within statutory timelines, and monitors policy drift against practice."
updated: 2026-12-28
---

# Privacy Legal

Triages processing activities, generates PIAs, reviews DPAs as controller or processor, drafts DSAR responses within statutory timelines, and monitors policy drift against practice.

[Add to Claude](https://claude.ai/plugins/id/4d394073-b7d5-46a0-ae1d-95cbd9db12c2%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Legal, Files and documents, Law, Reference docs, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/claude-for-legal/tree/HEAD/privacy-legal)
- **Listed:** May 2026

## What’s included

### Connectors

- **Google Drive**: Connects to drivemcp.googleapis.com
  - Plugin URL: `https://drivemcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `copy_file`, `create_file`, `download_file_content`, `get_file_metadata`, `get_file_permissions`, `list_recent_files`, `read_file_content`, `search_files`, `share_file`, `trash_file`, `update_file`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **cold-start-interview**: Run the cold-start interview — learns your privacy practice and writes CLAUDE.md from your policy, DPA template, and a reference PIA. Use on first run, when CLAUDE.md is missing or has placeholders, o…
- **customize**: Guided customization of your privacy practice profile — change one thing without re-running the whole cold-start interview. Adjust risk posture, escalation contacts, DPA playbook, privacy policy commi…
- **dpa-review**: Review a Data Processing Agreement against your DPA playbook — auto-detects whether you're processor or controller and applies the right half of the playbook. Use when the user says "review this DPA",…
- **dsar-response**: Walk through a Data Subject Access Request (or deletion, portability, correction request) and draft the response — verify identity, locate data system-by-system, assess exemptions, draft the acknowled…
- **matter-workspace**: Manage matter workspaces — create, list, switch, close, or detach (practice-level). Keeps one client or engagement's context separate from every other for multi-client practitioners. Use when the user…
- **pia-generation**: Generate a Privacy Impact Assessment in house format for a new feature, product, or processing activity, using the structure learned from your seed PIA. Use when the user says "write a PIA", "privacy…
- **policy-monitor**: Keep the privacy policy current with practice. Two modes: weekly sweep of saved PIAs, DPA reviews, and triage results to find policy drift; or direct query for a proposed new practice. Use when the us…
- **reg-gap-analysis**: Diff a new or changed regulation against current privacy policy and practice — outputs a gap list and a remediation plan with owners and dates. Use when a new reg drops, the user asks "does [regulatio…
- **use-case-triage**: Quickly determine whether a processing activity needs a PIA, a mandatory GDPR DPIA, or can proceed — surfaces privacy policy conflicts and routes to the right next step. Use when the user asks "does t…
