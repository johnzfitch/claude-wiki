---
title: "Semgrep Guardian"
source_url: https://claude.com/marketplace/plugins/semgrep-guardian
description: "Semgrep Guardian: Scans agent-generated code for security vulnerabilities."
updated: 2026-12-28
---

# Semgrep Guardian

Semgrep Guardian: Scans agent-generated code for security vulnerabilities.

[Add to Claude](https://claude.ai/plugins/id/4da1622a-201b-43b2-bc96-62dc2c93cb29%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, AI models and agents, Code
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/semgrep/mcp-marketplace/tree/HEAD/plugin)
- **Listed:** March 2026

## What’s included

### Connectors

- **Guardian**: Runs on your computer

### Skills

- **add-and-validate-guardian-developer-semgrep-rule**: write a custom semgrep rule with the user, add it to guardian in either user or repo scope, and prove it fires by writing a file that should trip it. use when someone wants guardian to catch something…
- **install-mfw**: Install the mfw (Semgrep Malware Firewall) CLI via the curl|sh installer and walk the user through setup — trust store, PATH shims, shell integration, and the background daemon — asking questions at r…
- **remove-guardian-developer-semgrep-rule**: Remove a custom Semgrep rule from Guardian — list what is installed, work out which file holds the rule, and delete or edit it out of the user or repo rules directory. Use when someone wants Guardian…

### Hooks

- **PostToolUse**: Runs after a tool call
- **PreToolUse**: Runs before a tool call
- **SessionEnd**: Runs when a session ends
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
