---
title: "AI Governance Legal"
source_url: https://claude.com/marketplace/plugins/ai-governance-legal
description: "Triages proposed AI use cases against your registry, runs impact assessments across the regimes in scope, reviews vendor AI terms for training-on-data and liability gaps, and keeps your AI policy current with practice."
updated: 2026-12-28
---

# AI Governance Legal

Triages proposed AI use cases against your registry, runs impact assessments across the regimes in scope, reviews vendor AI terms for training-on-data and liability gaps, and keeps your AI policy current with practice.

[Add to Claude](https://claude.ai/plugins/id/74bd8a7e-b0ab-4af0-8320-872d84daa233%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Legal, Legal, AI models and agents, APIs, Reference docs
- **Source:** [GitHub](https://github.com/anthropics/claude-for-legal/tree/HEAD/ai-governance-legal)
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

- **ai-inventory**: EU AI Act per-system inventory — track each AI system's role (provider, deployer, importer, distributor, authorized representative, product manufacturer) and risk tier (prohibited, high-risk, limited,…
- **aia-generation**: Run an AI impact assessment — structured intake, risk analysis, regulatory classification per regime in scope, policy consistency diff, and recommendation with conditions. Uses the house-style structu…
- **cold-start-interview**: Run the cold-start interview — learns your AI governance practice and writes \`~/.claude/plugins/config/claude-for-legal/ai-governance-legal/CLAUDE.md\` from your AI policy, a reference impact assessmen…
- **customize**: Guided customization of your AI governance practice profile — change one thing without re-running the whole cold-start interview. Adjust risk posture, escalation contacts, use-case registry entries, v…
- **matter-workspace**: Manage matter workspaces — new, list, switch, close, or detach (practice-level). File-management logic for keeping one client or engagement's context separate from every other. Use when working across…
- **policy-monitor**: Keep the AI policy current with practice — weekly sweep of saved AIAs, triage results, and vendor reviews to find policy drift, or direct query for a proposed new AI practice. Use when user says "poli…
- **policy-starter**: Draft a firm AI usage policy from published model policies, adapted to your practice profile — a research-and-synthesis tool whose output is a draft for attorney review and adoption, not a finished po…
- **reg-gap-analysis**: Diff a new AI regulation or guidance against your current governance posture — surfaces gaps, priorities, and a remediation plan with owners and deadlines. Use when an AI regulation moves (or you lear…
- **use-case-triage**: Classify a proposed AI use case against your registry — approved, conditional, or not approved — and produce required conditions and next steps. Flags cross-plugin handoffs to privacy or product couns…
- **vendor-ai-review**: Review vendor AI terms — agreement, addendum, or ToS AI provisions — against your governance positions; flag training-on-data, liability, model changes, and AI policy consistency. Use when user says "…
