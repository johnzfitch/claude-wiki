---
title: "Build self-improving agents with dreaming in Claude Managed Agents"
source_url: https://claude.com/changelog/managed-agents-dreaming-preview
description: "Claude Managed Agents can now use dreaming to review past sessions and saved memory, remove duplicates and outdated notes, and find patterns that help agents improve, in research preview."
published: 2026-05-06
---

# Build self-improving agents with dreaming in Claude Managed Agents

Claude Managed Agents can now use dreaming to review past sessions and saved memory, remove duplicates and outdated notes, and find patterns that help agents improve, in research preview.

Dreaming is now available in research preview for Claude Managed Agents, letting you build agents that improve themselves. It extends memory by reviewing an agent's past sessions alongside its memory store to find patterns, then produces a reorganized version of that memory.

Duplicate entries are merged and stale ones are replaced. Dreaming also surfaces patterns that a single session can't see, such as recurring mistakes or preferences shared across a team.

You choose how much control to keep: let dreaming update memory on its own, or review the changes before they're applied. Dreaming is a research preview behind the `dreaming-2026-04-21` beta header, and you need to request access.

- **Launch stage:** Beta
- **Product:** Claude Platform, Claude Managed Agents
- **Feature:** Memory
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Request access](https://claude.com/form/claude-managed-agents), [Blog](../../blog/2026/new-in-claude-managed-agents.md), [Docs](../../api-guides/managed-agents/dreams.md)
