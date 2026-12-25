---
title: "Claude Haiku 5.5"
source_url: https://claude.com/changelog/claude-haiku-5-5
description: "Our cheapest, fastest, and most capable small model costs around 75% less to run than Claude Haiku 4.5."
published: 2026-10-07
---

# Claude Haiku 5.5

Our cheapest, fastest, and most capable small model costs around 75% less to run than Claude Haiku 4.5.

Claude Haiku 5.5 (`claude-haiku-5-5`) is our new small model: cheaper, faster, and more capable than any small model we've shipped before. It is built for high-volume, cost-sensitive work such as summaries, classification, database queries, and subagent tasks.

It costs $0.10 per million input tokens and $0.50 per million output tokens for prompts under 100K tokens, and $0.50 and $2.50 for prompts over 100K tokens. On average it costs around 75% less to run than Claude Haiku 4.5.

The context window is 1M tokens, output runs to 128K tokens, and adaptive thinking works with the effort parameter. You can use it on the Claude API, Claude Platform on AWS, Claude in Amazon Bedrock, Claude on Google Cloud, and Claude in Microsoft Foundry.

Code written for Haiku 4.5 can break:

- Manual extended thinking (`budget_tokens`), `temperature`, `top_p`, `top_k`, and assistant message prefill can return a 400 error.
- `computer_20250124` returns a 400 error. Use `computer_toolset_20260801` on the Claude API and Google Cloud, or `computer_20251124` on Amazon Bedrock.
- Adaptive thinking is on by default, so a response can begin with `thinking` blocks.
- Expect the same text to use more tokens.

- **Launch stage:** Generally available
- **Product:** Claude Code, Claude Platform
- **Model:** Claude Haiku
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Blog](../../news/2026/claude-haiku-5-5.md), [Docs](../../api-guides/models/haiku-5-5/whats-new-haiku-5-5.md), [Release notes](../../api-guides/release-notes/overview.md#october-7-2026)
