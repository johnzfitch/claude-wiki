---
title: "Ask about your VS Code terminal"
source_url: https://claude.com/changelog/vs-code-reads-terminal-and-tabs
description: "You can now ask Claude why a build failed in VS Code without copying the terminal output into your prompt."
published: 2026-12-13
---

# Ask about your VS Code terminal

You can now ask Claude why a build failed in VS Code without copying the terminal output into your prompt.

In the [VS Code extension](../../claude-code/vs-code-guide.md), you can now ask Claude about recent commands you ran in the integrated terminal, along with their output, and about which files you have open in tabs. Ask "why did my build fail?" in the chat panel, and you can skip copying the error into the prompt.

In Auto (the default), Plan, or Bypass permissions mode, Claude might not ask before a lookup. In Manual or Accept edits mode, it asks first.

With [permission rules](../../claude-code/permissions.md), you can have Claude ask for your approval before each lookup in any mode, or turn off access to your recent terminal commands, your open tabs, or both.

Not available in some setups, including third-party providers or with telemetry turned off.

- **Product:** Claude Code
- **Surface:** IDE
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise
- **Related links:** [Docs](../../claude-code/vs-code-guide.md#let-claude-read-your-terminal-commands-and-open-tabs), [Release notes docs](../../claude-code/changelog.md#21345)
