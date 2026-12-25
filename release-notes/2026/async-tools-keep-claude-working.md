---
title: "Async tools let Claude keep working while tools run"
source_url: https://claude.com/changelog/async-tools-keep-claude-working
description: "Your app can now tell Claude a tool is still running and send the result later, so Claude can keep working while it waits."
published: 2026-12-09
---

# Async tools let Claude keep working while tools run

Your app can now tell Claude a tool is still running and send the result later, so Claude can keep working while it waits.

Claude can now keep working while it waits for tools, instead of stopping for each one. On the Messages API, when Claude calls a tool you define, your app can reply with a tool result marked `"status": "running"`, then send the final result in a later message.

On the Messages API, add the `wait_20261101` tool to `tools`, so Claude can wait when it has nothing else to do.

Async tools are generally available on the Messages API, and in public beta on Claude Managed Agents, with Claude Opus 4.8 and newer models. They aren't available in batch requests, or to some organizations and platforms.

- **Launch stage:** Generally available
- **Product:** Claude Platform, Claude Managed Agents
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Async tools docs](../../api-guides/agents-and-tools/tool-use/async-tools.md), [Managed Agents docs](../../api-guides/managed-agents/async-tools.md)
