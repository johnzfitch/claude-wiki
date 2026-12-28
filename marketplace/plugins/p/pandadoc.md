---
title: "PandaDoc"
source_url: https://claude.com/marketplace/plugins/pandadoc
description: "Create proposals, quotes, contracts and NDAs, send them for e-signature (eSign) and track who has signed, right from your AI assistant. Official PandaDoc MCP server plus ready-made skills for NDAs, quotes, approvals, follow-ups, renewals and contract registers."
updated: 2026-12-28
---

# PandaDoc

Create proposals, quotes, contracts and NDAs, send them for e-signature (eSign) and track who has signed, right from your AI assistant. Official PandaDoc MCP server plus ready-made skills for NDAs, quotes, approvals, follow-ups, renewals and contract registers.

[Add to Claude](https://claude.ai/plugins/id/2dcd6fa2-85b1-4cac-abea-d152e8643a85%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Sales, Files and documents, Tickets and tasks
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/pandadoc/mcp-server-guide)
- **Listed:** September 2026

## What’s included

### Connectors

- **Pandadoc**: Connects to mcp.pandadoc.com
  - Plugin URL: `https://mcp.pandadoc.com/v1/mcp`
  - Sign-in: Required
  - Tools: `pandadoc_documents_create`, `pandadoc_documents_create_from_markdown`, `pandadoc_documents_update`, `pandadoc_documents_send`, `pandadoc_documents_status_get`, `pandadoc_documents_status_change`, `pandadoc_documents_details_get`, `pandadoc_documents_summary_get`, `pandadoc_documents_content_get`, `pandadoc_documents_list`, `pandadoc_documents_search`

### Skills

- **pandadoc-contract-register**: Build a register of signed contracts with their key terms — counterparty, dates, value and negotiated provisions — from PandaDoc's extracted metadata, labelled with how confident each value is. Use wh…
- **pandadoc-documentation**: Answer PandaDoc product and developer questions from the current Help Center and developer documentation. Use when someone asks how a PandaDoc feature works, how to configure it, or how the API, SDK,…
- **pandadoc-engagement-tracker**: Track per-recipient signing progress across documents that are out — who has signed, who has not, in what order, and which documents have stalled — and, on request, remind or fix signers. Use when som…
- **pandadoc-followup-list**: Sweep documents that are still out for signature, rank them by how long they have been waiting and what they are worth, and draft a follow-up message for each, then send them as PandaDoc reminders onc…
- **pandadoc-html-design**: Design a PandaDoc document or template as HTML and check that it converts into editable content. Fix every error and warning that the check returns, then create the document or template from the clean…
- **pandadoc-renewal-radar**: Digest of signed contracts approaching renewal or expiry, with counterparty, value and days remaining. Reads the extracted renewal fields (renewal action deadline, term lengths, renewal type, opt-out…
- **pandadoc-signing-velocity**: Build a signing pipeline report — status counts, average time to sign, value in flight, and documents that are stuck. Computed client-side with the sample size and method stated. Use when someone want…

### Hooks

- **SessionStart**: Runs when a session starts
