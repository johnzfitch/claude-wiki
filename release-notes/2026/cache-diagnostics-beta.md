---
title: "Cache diagnostics tells you why a prompt cache missed"
source_url: https://claude.com/changelog/cache-diagnostics-beta
description: "A new public beta reports where your prompt diverged from the previous turn, so a cache miss is no longer a guess."
published: 2026-05-13
---

# Cache diagnostics tells you why a prompt cache missed

A new public beta reports where your prompt diverged from the previous turn, so a cache miss is no longer a guess.

When a request misses the prompt cache, you can now ask why.

Pass `diagnostics.previous_message_id` on a Messages request and the API reports a `cache_miss_reason` that shows whether the model, system prompt, tools, or messages changed from the previous turn. It also reports how many tokens missed the cache, so finding the cause in a long prompt isn't guesswork.

It's in public beta. Send the `cache-diagnosis-2026-04-07` header.

- **Launch stage:** Beta
- **Product:** Claude Platform
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/cache-diagnostics.md), [Prompt caching docs](../../api-guides/build-with-claude/prompt-caching.md), [Release notes](../../api-guides/release-notes/overview.md#may-13-2026)
