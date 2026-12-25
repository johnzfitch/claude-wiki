---
title: "Claude Managed Agents can now run routine tool calls automatically"
source_url: https://claude.com/changelog/managed-agents-auto-permission-policy
description: "Permission policies now include an automatic option: the server evaluates each agent or MCP tool call and runs it, denies it, or pauses for your approval."
published: 2026-09-10
---

# Claude Managed Agents can now run routine tool calls automatically

Permission policies now include an automatic option: the server evaluates each agent or MCP tool call and runs it, denies it, or pauses for your approval.

Claude Managed Agents can now keep moving on routine work and pause when the server can't decide. With the `auto` permission policy, the server evaluates each agent or MCP tool call and runs it, denies it, or pauses for your approval, and tool use events report how each call was evaluated.

You can step in from your terminal too. Version 1.32.0 of the `ant` CLI adds `ant beta:sessions connect`, which follows a session live and lets you send messages and allow or deny waiting tool calls. Pass `--web` to open the Console's session viewer, served locally.

- **Product:** Claude Platform, Claude Managed Agents
- **Feature:** Security and compliance
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/managed-agents/permission-policies.md#let-the-server-evaluate-each-call-with-auto), [Terminal sessions docs](../../api-guides/cli-sdks-libraries/cli/sessions-connect.md), [Release notes](../../api-guides/release-notes/overview.md#september-10-2026)
