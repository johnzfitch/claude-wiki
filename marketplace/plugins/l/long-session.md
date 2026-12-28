---
title: "Long Session"
source_url: https://claude.com/marketplace/plugins/long-session
description: "Tells Claude to write a handoff when the context passes a token threshold (once per 50k band, and before running a plan approved late), checks CLAUDE.md and skill files against size budgets, and adds a measured git and handoff board at session start. Local Python, no network."
updated: 2026-12-28
---

# Long Session

Tells Claude to write a handoff when the context passes a token threshold (once per 50k band, and before running a plan approved late), checks CLAUDE.md and skill files against size budgets, and adds a measured git and handoff board at session start. Local Python, no network.

[Add to Claude](https://claude.ai/plugins/id/f206159b-38d4-4da8-a337-acea6aa75d73%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** makeusmania
- **Categories:** Engineering, Claude history, Claude settings, Files and documents
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/makeusmania/claude-plugins/tree/HEAD/plugins/long-session)
- **Listed:** December 2026
- **More info:** [Developer website](https://github.com/makeusmania/claude-plugins/tree/main/plugins/long-session), [Documentation](https://github.com/makeusmania/claude-plugins/blob/main/plugins/long-session/README.md), [Support](https://github.com/makeusmania/claude-plugins/issues), [Privacy policy](https://github.com/makeusmania/claude-plugins/blob/main/plugins/long-session/README.md)

## What’s included

### Skills

- **budget**: Check CLAUDE.md, rules, skills and other configured files against their size budgets and suggest how to trim the ones that are over.
- **handoff**: Write or update a handoff document so a fresh Claude Code session can continue the current work without this conversation. Use when the long-session hook says context is large, before executing a plan…

### Hooks

- **PostToolUse**: Runs after a tool call
- **SessionStart**: Runs when a session starts
- **UserPromptSubmit**: Runs when a prompt is submitted
