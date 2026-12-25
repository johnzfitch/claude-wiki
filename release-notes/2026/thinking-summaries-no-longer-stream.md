---
title: "Thinking summaries no longer stream on Claude Opus 5.6 and Claude Sonnet 5.6"
source_url: https://claude.com/changelog/thinking-summaries-no-longer-stream
description: "On Claude Opus 5.6 and Claude Sonnet 5.6, each summary of Claude's thinking now arrives all at once."
published: 2026-12-21
---

# Thinking summaries no longer stream on Claude Opus 5.6 and Claude Sonnet 5.6

On Claude Opus 5.6 and Claude Sonnet 5.6, each summary of Claude's thinking now arrives all at once.

[Thinking summaries](../../api-guides/build-with-claude/thinking.md#summarized-thinking) are no longer streamed on Claude Opus 5.6 and Claude Sonnet 5.6. Each summary arrives when its thinking block finishes, and response text still streams.

If your app streams thinking to show progress, you can show a streamed token count (beta) instead. Earlier models don't change.

- **Product:** Claude Platform
- **Model:** Claude Opus, Claude Sonnet
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/thinking.md#streaming-thinking)
