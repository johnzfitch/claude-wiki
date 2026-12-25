---
title: "Type ultrathink to run one turn at xhigh effort"
source_url: https://claude.com/changelog/claude-code-ultrathink
description: "In the terminal, ultrathink can raise that turn to xhigh effort on supported models without changing your session's setting."
published: 2026-10-26
---

# Type ultrathink to run one turn at xhigh effort

In the terminal, ultrathink can raise that turn to xhigh effort on supported models without changing your session's setting.

Typed in the terminal, `ultrathink` can now raise that turn to `xhigh` effort on Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, and Claude Fable 5.1 through the Claude API, without changing your session's effort setting.

Type it while Claude is working and it raises the rest of that turn. It requires Claude Code 2.1.311 or later.

The word shows in rainbow colors only where it can raise effort, so not when it's quoted, part of a file path, or held back by a lower effort limit. On a provider where it can't, such as Amazon Bedrock, set the effort level instead.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Feature:** Extended thinking
- **Surface:** CLI
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/model-config.md#use-ultrathink-for-one-off-deep-reasoning), [Release notes](../../claude-code/changelog.md#21311)
