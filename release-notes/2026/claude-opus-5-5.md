---
title: "Claude Opus 5.5"
source_url: https://claude.com/changelog/claude-opus-5-5
description: "Claude Opus 5.5 performs at the level of Claude Fable 5.1 on most work and costs about 40% less to run than Opus 5."
published: 2026-09-22
---

# Claude Opus 5.5

Claude Opus 5.5 performs at the level of Claude Fable 5.1 on most work and costs about 40% less to run than Opus 5.

Claude Opus 5.5, the first model in the Claude 5.5 family, performs at the level of Claude Fable 5.1 on most work and costs about 40% less to run than Opus 5 on typical workloads.

Input and output are $4 and $20 per million tokens, 20% less than Opus 5, cache reads drop 60% to $0.20, and it generates output more than 30% faster.

It has a 1M token context window by default, 128K max output tokens, and always-on adaptive thinking, on the Claude API, Amazon Bedrock, Claude Platform on AWS, Google Cloud, and Microsoft Foundry.

Five-hour usage limits are now higher on Pro, Max, Team, and seat-based Enterprise plans, and fast mode (research preview) runs up to 2.5x faster in Claude Code and on the Claude Platform at $8 / $40 per million tokens.

- Thinking can't be turned off: omit the `thinking` field and set depth with effort
- `tool_choice` types `any` and `tool` return a 400 error; use `auto` with strict tool use
- On the Claude API and Google Cloud, computer use needs the `computer_toolset_20260801` toolset
- In Claude Code, Pro and Team Standard plans now default to Opus

- **Launch stage:** Generally available
- **Product:** Claude, Claude Platform, Claude Code
- **Model:** Claude Opus
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Blog](../../news/2026/claude-opus-5-5.md), [Docs](../../api-guides/models/opus-5-5/overview.md), [Release notes](../../api-guides/release-notes/overview.md#september-22-2026)
