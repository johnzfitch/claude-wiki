---
title: "Scapegoat"
source_url: https://claude.com/marketplace/plugins/scapegoat
description: "Consistent code for Claude. Eight gates every task passes, hard lines such as test first and nothing silent, a guard that blocks commits, pushes, terraform apply and remote writes until you type yes, a guard that refuses edits that cross a line, a check that no change ends without a commit message and a tag, and an audit that says which tests are noise, so the same nitpick is never said twice."
updated: 2026-12-28
---

# Scapegoat

Consistent code for Claude. Eight gates every task passes, hard lines such as test first and nothing silent, a guard that blocks commits, pushes, terraform apply and remote writes until you type yes, a guard that refuses edits that cross a line, a check that no change ends without a commit message and a tag, and an audit that says which tests are noise, so the same nitpick is never said twice.

[Add to Claude](https://claude.ai/plugins/id/c93da0a1-c5ce-479a-9a97-9b8bf15d2f37%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** kiraum
- **Categories:** Engineering, Code, Pull requests
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/kiraum/scapegoat)
- **Listed:** December 2026
- **More info:** [Developer website](https://github.com/kiraum/scapegoat), [Documentation](https://github.com/kiraum/scapegoat), [Support](https://github.com/kiraum/scapegoat/issues), [Privacy policy](https://github.com/kiraum/scapegoat)

## What’s included

### Skills

- **scapegoat**: Holds every change to the owner's standard, so the same nitpick is never said twice. Runs each task through eight gates in order (mandate, evidence, precedent, proof, substance, ripples, diff, handove…
- **test-audit**: Audits tests that already exist, in a diff, a file or a whole suite, and gives each one a verdict, keep, merge, rewrite or delete, with the reason, so a suite loses its noise without losing what it pr…

### Hooks

- **PreToolUse**: Runs before a tool call
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
- **SubagentStart**: Runs when a subagent starts
