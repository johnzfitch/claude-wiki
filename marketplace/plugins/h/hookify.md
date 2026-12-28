---
title: "Hookify"
source_url: https://claude.com/marketplace/plugins/hookify
description: "Easily create hooks to prevent unwanted behaviors by analyzing conversation patterns"
updated: 2026-12-28
---

# Hookify

Easily create hooks to prevent unwanted behaviors by analyzing conversation patterns

[Add to Claude](https://claude.ai/plugins/id/6459f953-4d1a-44e8-b5af-ae0562830e94%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install hookify@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Claude settings
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/hookify)
- **Listed:** November 2025

Hookify lets you create custom behavioral guardrails for Claude using simple markdown files. Define rules to warn about or block unwanted behaviors like dangerous bash commands, debug code in production files, or hardcoded credentials—all without writing any code.

Rules are configured with YAML frontmatter in markdown files, supporting regex pattern matching across different event types: bash commands, file edits, user prompts, and session stops. Changes take effect immediately without restarting Claude.

**How to use:**

Create rules from natural language: `/hookify Warn me when I use rm -rf commands` or `/hookify Don't use console.log in TypeScript files`. Run `/hookify` without arguments to analyze recent conversation and auto-generate rules from behaviors you've corrected. Use `/hookify:list` to see active rules and `/hookify:configure` for interactive management.

## What’s included

### Skills

- **writing-hookify-rules**: This skill should be used when the user asks to "create a hookify rule", "write a hook rule", "configure hookify", "add a hookify rule", or needs guidance on hookify rule syntax and patterns.

### Commands

- **/configure**: Enable or disable hookify rules interactively
- **/help**: Get help with the hookify plugin
- **/hookify**: Create hooks to prevent unwanted behaviors from conversation analysis or explicit instructions
- **/list**: List all configured hookify rules

### Agents

- **conversation-analyzer**: Use this agent when analyzing conversation transcripts to find behaviors worth preventing with hooks. Typical triggers include the /hookify command being invoked without arguments, or the user explici…

### Hooks

- **PostToolUse**: Runs after a tool call
- **PreToolUse**: Runs before a tool call
- **Stop**: Runs when Claude finishes responding
- **UserPromptSubmit**: Runs when a prompt is submitted
