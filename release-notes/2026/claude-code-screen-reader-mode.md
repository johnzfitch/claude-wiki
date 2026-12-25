---
title: "Screen reader mode for Claude Code"
source_url: https://claude.com/changelog/claude-code-screen-reader-mode
description: "Opt in to plain-text rendering built for screen reader users, with a flag, an environment variable, or a setting."
published: 2026-07-14
---

# Screen reader mode for Claude Code

Opt in to plain-text rendering built for screen reader users, with a flag, an environment variable, or a setting.

If you use a screen reader, Claude Code has an opt-in mode that renders the interface as plain text, so you can now follow what Claude is doing without a terminal layout in the way.

Turn it on with `claude --ax-screen-reader`, by setting `CLAUDE_AX_SCREEN_READER=1`, or by adding `"axScreenReader": true` to your settings.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Surface:** CLI
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/accessibility.md), [Help Center](../../help/claude-code/use-claude-code-cli-with-a-screen-reader.md)
