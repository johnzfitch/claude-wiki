---
title: "Code Mode trims tool output in Claude Code"
source_url: https://claude.com/changelog/claude-code-code-mode
description: "In Claude Code, Claude can now write JavaScript that calls your tools, including MCP tools, and reads back only what it needs, as an experimental opt-in."
published: 2026-11-12
---

# Code Mode trims tool output in Claude Code

In Claude Code, Claude can now write JavaScript that calls your tools, including MCP tools, and reads back only what it needs, as an experimental opt-in.

Claude Code now has Code Mode, an experimental opt-in in which Claude writes JavaScript that makes several tool calls in one step. Without Code Mode, Claude requests tool calls such as Bash, Read, or Edit directly and reads each result before deciding what to do next.

The code can call MCP tools, use one result in the next call, and return only the part Claude needs to read. Ask how many messages are in a Slack thread, and Claude gets back a number instead of the whole thread. You still see the tool calls, and `Ctrl+O` shows the code.

Code Mode is off by default and may change or be removed in any release. It works in interactive terminal sessions with a Claude subscription or Claude Console account, on Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, or Claude Fable 5.2.

It isn't available through gateways, or for organizations that use the HIPAA configuration or zero data retention. To try it, set

```bash
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1
```

and run `claude` on version 2.1.323 or later. The [Code Mode docs](../../claude-code/code-mode.md) list other requirements.

Update, December 10: Code Mode now also works through cloud providers such as Amazon Bedrock, Google Cloud's Agent Platform, and Microsoft Foundry, on version 2.1.331 or later. See the [requirements](../../claude-code/code-mode.md#requirements) for more details.

- **Launch stage:** Beta
- **Product:** Claude Code
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/code-mode.md), [Release notes](../../claude-code/changelog.md#21323)
