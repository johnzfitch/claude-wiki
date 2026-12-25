---
title: "Run Claude Managed Agents on a schedule"
source_url: https://claude.com/changelog/managed-agents-scheduled-deployments
description: "Scheduled deployments start a new agent session on a cron schedule, with no scheduler for you to build or host."
published: 2026-06-09
---

# Run Claude Managed Agents on a schedule

Scheduled deployments start a new agent session on a cron schedule, with no scheduler for you to build or host.

A scheduled deployment runs a Claude Managed Agents agent on a cron schedule. Each time it fires, the agent starts a new session and completes its task, so there is no scheduler for you to build or host.

Use it for recurring work such as a nightly data sync, a weekly compliance scan, or a daily digest.

You can pause, resume, or archive a deployment at any time, or trigger extra runs on demand. Scheduled deployments are in public beta.

In the same release, vaults can hold environment variable credentials, so agents can use CLIs, SDKs, and other services that authenticate through environment variables.

- **Launch stage:** Beta
- **Product:** Claude Platform, Claude Managed Agents
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Blog](../../blog/2026/whats-new-in-claude-managed-agents.md), [Deployments docs](../../api-guides/managed-agents/scheduled-deployments.md), [Vault credentials docs](../../api-guides/managed-agents/vaults.md#add-a-credential)
