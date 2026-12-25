---
title: "Change instructions mid-conversation and keep your cache"
source_url: https://claude.com/changelog/mid-conversation-system-messages
description: "Send system messages after a user turn, so instructions can change in a long session without losing cache hits."
published: 2026-05-28
---

# Change instructions mid-conversation and keep your cache

Send system messages after a user turn, so instructions can change in a long session without losing cache hits.

Instructions sometimes change partway through a long session. You can send a `role: "system"` message inside the `messages` array, after a user turn, and keep your prompt cache hits, so an agent gets new instructions without paying to reprocess the conversation.

Placement rules apply. It's on Claude Opus 4.8, on the Claude API, Claude in Amazon Bedrock, and Google Cloud.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/mid-conversation-system-messages.md), [Release notes](../../api-guides/release-notes/overview.md#may-28-2026)
