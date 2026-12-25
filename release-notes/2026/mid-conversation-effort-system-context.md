---
title: "Change effort and instructions partway through a long conversation"
source_url: https://claude.com/changelog/mid-conversation-effort-and-system-context
description: "Three betas for long conversations: per-message effort, turn-scoped system messages, and progress notes from thinking."
published: 2026-09-01
---

# Change effort and instructions partway through a long conversation

Three betas for long conversations: per-message effort, turn-scoped system messages, and progress notes from thinking.

Three betas now give long conversations more control:

- Add a system message with `output_config.effort` inside messages to change effort for later turns while preserving the prompt cache.
- Set `clear_at` to `next_user_message` and a system message renders for the current turn only, then stays in history at no token cost.
- Set `thinking.display` to `updates` to get the short progress notes Claude writes between tool calls, so your users have something to read while an agent works.

The headers are `mid-conversation-output-config-2026-07-01`, `mid-conversation-system-clear-at-2026-08-21`, and `thinking-display-updates-2026-08-18`. Per-message effort works on Claude Fable 5.1, Claude Mythos 5.1, and Claude Opus 5 on the Claude API.

- **Launch stage:** Beta
- **Product:** Claude Platform
- **Feature:** Extended thinking
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/effort.md#per-message-effort), [Release notes](../../api-guides/release-notes/overview.md#september-1-2026)
