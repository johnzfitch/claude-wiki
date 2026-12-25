---
title: "Thinking is always on in Claude Sonnet 5.6"
source_url: https://claude.com/changelog/claude-sonnet-5-6-thinking-always-on
description: "Claude Sonnet 5.6 always has thinking on, so update any requests that skip up-front thinking before you switch."
published: 2026-12-21
---

# Thinking is always on in Claude Sonnet 5.6

Claude Sonnet 5.6 always has thinking on, so update any requests that skip up-front thinking before you switch.

[Thinking](../../api-guides/build-with-claude/thinking.md) can't be turned off on Claude Sonnet 5.6, which is a breaking change from Claude Sonnet 5.5. Requests that set `thinking.type` to `between_tools` return a 400 error on Sonnet 5.6.

If your app uses that setting, set `thinking.type` to `adaptive` before you switch to Sonnet 5.6. Claude then decides how much to reason before it answers. Thinking is billed as output tokens, so choose a lower [effort level](../../api-guides/build-with-claude/effort.md) with `output_config.effort` if you want to use fewer.

- **Product:** Claude Platform
- **Model:** Claude Sonnet
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/thinking.md)
