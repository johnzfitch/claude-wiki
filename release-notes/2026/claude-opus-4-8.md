---
title: "Claude Opus 4.8"
source_url: https://claude.com/changelog/claude-opus-4-8
description: "Claude Opus 4.8 improves on Opus 4.7 in coding, agentic work, reasoning, and knowledge work, at the same price."
published: 2026-05-28
---

# Claude Opus 4.8

Claude Opus 4.8 improves on Opus 4.7 in coding, agentic work, reasoning, and knowledge work, at the same price.

Claude Opus 4.8 (`claude-opus-4-8`) is a step up from Opus 4.7 in coding, reasoning, agentic skills, and practical knowledge work. Pricing is unchanged at $5 per million input tokens and $25 per million output tokens.

For developers:

- The context window is 1M tokens by default on the Claude API, Amazon Bedrock, and Google Cloud, and 200K on Microsoft Foundry. Output runs to 128K tokens.
- The effort parameter defaults to `high` on every surface, including Claude Code and the Messages API.
- The minimum cacheable prompt length drops to 1,024 tokens.
- As on Opus 4.7, a non-default `temperature`, `top_p`, or `top_k` gets a 400 error.

In claude.ai and Cowork, a new control next to the model selector lets you choose how much effort Claude puts into a response. It is available on all plans.

- **Launch stage:** Generally available
- **Product:** Claude, Claude Code, Claude Platform
- **Model:** Claude Opus
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Blog](../../news/2026/claude-opus-4-8.md), [Migration guide](../../api-guides/about-claude/models/migration-guide.md), [Release notes](../../api-guides/release-notes/overview.md#may-28-2026)
