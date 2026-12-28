---
title: "Customer.io"
source_url: https://claude.com/marketplace/plugins/customer-io-connector
description: "Create automations, segments, and emails, analyze campaign performance, and manage customer data in your Customer.io workspace. New to Customer.io? Create your…"
updated: 2026-12-28
---

# Customer.io

Create automations, segments, and emails, analyze campaign performance, and manage customer data in your Customer.io workspace. New to Customer.io? Create your account while you connect.

[Add to Claude](https://claude.ai/directory/e46d22da-f472-465a-ae46-52f6ac61a97f)

- **Developer tier:** Verified
- **Categories:** Marketing, Contacts and leads, Email and messages, Automation and workflows
- **Made by:** [Customer.io](https://customer.io/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.customer.io/mcp`
- **Listed:** February 2026
- **More info:** [Documentation](https://docs.customer.io/ai/mcp/claude/), [Support](mailto:win@customer.io), [Privacy policy](https://customer.io/legal/privacy-policy)

Connect Claude to your Customer.io accounts and workspaces with read, write, and delete access through OAuth.

New to Customer.io? Create your account while you connect.

What Claude can do today:

• Build and edit automations (campaigns), broadcasts, and newsletters

• Create segments from plain-English audience definitions

• Inspect and update customer profiles and attributes

• Draft, QA, and publish emails in Design Studio

• Analyze deliveries, opens, clicks, and conversions; diagnose deliverability

• Set up integrations with your data warehouse, CRM, and other tools

• Add the SDKs to your apps

Reads, writes, and deletes go through separate tools (cio_read_api, cio_write_api, cio_delete_api), so you can approve each kind on its own. Skills kept current on the server (cio_skills_list / cio_skills_read) and schema lookup (cio_schema) guide Claude through complex work like automation wiring, segment conditions, and email design, scoped to your account's plan.

Safety is built in: before any write or delete, Claude names the account and workspace it will change and waits for your yes, and the server refuses a call whose names don't match. Writes can be previewed with a dry run first. In Claude's apps, every delete needs your approval, and that approval can't be set to always allow. Your Customer.io password never passes through Claude. You sign in with OAuth and choose accounts, workspaces, and permission scopes when you connect.

Try: "Analyze last month's welcome automation performance." "Build a segment of users inactive for 90 days." "Draft a re-engagement email and QA it." "Why did deliveries drop this week?"

## Tools

`cio_auth_status`, `cio_delete_api`, `cio_feedback`, `cio_prime`, `cio_read_api`, `cio_schema`, `cio_skills_list`, `cio_skills_read`, `cio_write_api`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
