---
title: "Claude Fable 5.1 and Claude Mythos 5.1"
source_url: https://claude.com/changelog/claude-fable-5-1-and-mythos-5-1
description: "Claude Fable 5.1 succeeds Claude Fable 5 for long-running agentic coding, knowledge work, and research."
published: 2026-09-01
---

# Claude Fable 5.1 and Claude Mythos 5.1

Claude Fable 5.1 succeeds Claude Fable 5 for long-running agentic coding, knowledge work, and research.

Claude Fable 5.1 succeeds Claude Fable 5 for long-running agentic coding, knowledge work, and research. Claude Mythos 5.1 ships alongside it for Project Glasswing participants.

Both models have a 1M token context window by default, 128K max output tokens, and always-on adaptive thinking, at $10 / $50 per million tokens, the same as Fable 5. Cache reads drop to $0.25 per million tokens. Fable 5.1 is on the Claude API, Amazon Bedrock, Google Cloud, and Microsoft Foundry.

- `tool_choice` types `any` and `tool` return a 400 on these models; use strict tool use or structured outputs instead
- Thinking blocks can be sent back only to the model that produced them or a newer one

- **Launch stage:** Generally available
- **Product:** Claude, Claude Code, Claude Platform
- **Model:** Claude Fable, Claude Mythos
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../api-guides/models/fable-5-1/overview.md), [Release notes](../../api-guides/release-notes/overview.md#september-1-2026)
