---
title: "Choose which websites a Claude Managed Agents agent can read"
source_url: https://claude.com/changelog/managed-agents-web-domains
description: "Set allowed or blocked domains on an agent's web search and web fetch tools."
published: 2026-08-19
---

# Choose which websites a Claude Managed Agents agent can read

Set allowed or blocked domains on an agent's web search and web fetch tools.

You can now decide what a Claude Managed Agents agent reads on the web, by setting `allowed_domains` or `blocked_domains` on its `web_search` and `web_fetch` tools. Sessions in a self-hosted sandbox can attach memory stores too; the Python, TypeScript, and Go workers download each store into the sandbox and sync changes back.

To see where a session's time and money went, the [Console session viewer](https://platform.claude.com/sessions) has a timeline minimap, a transcript grouped by model request, and an **Inspector** panel for cost, raw events, per-tool statistics, and per-thread activity.

- **Product:** Claude Platform, Claude Managed Agents
- **Feature:** Security and compliance, Web search
- **Department:** Engineering, Security
- **Account type:** API
- **Related links:** [Open the session viewer](https://platform.claude.com/sessions), [Web domains docs](../../api-guides/managed-agents/tools.md#restricting-web-search-and-web-fetch), [Memory stores docs](../../api-guides/managed-agents/self-hosted-sandboxes.md#next-steps)
