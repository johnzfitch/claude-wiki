---
title: "See how many output tokens went to thinking"
source_url: https://claude.com/changelog/thinking-tokens-in-usage
description: "Messages API responses now break thinking tokens out of the output tokens you are billed for."
published: 2026-05-27
---

# See how many output tokens went to thinking

Messages API responses now break thinking tokens out of the output tokens you are billed for.

Messages API responses include `usage.output_tokens_details.thinking_tokens`, which tells you how many of the billed output tokens were thinking tokens. You can see what thinking costs on real traffic and tune your budget from that.

When you stream, the breakdown arrives only on the final `message_delta` event.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Feature:** Usage and billing, Extended thinking
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/extended-thinking.md#budget-rules-and-tuning), [Release notes](../../api-guides/release-notes/overview.md#may-27-2026)
