---
title: "Explanatory Output Style"
source_url: https://claude.com/marketplace/plugins/explanatory-output-style
description: "Adds educational insights about implementation choices and codebase patterns (mimics the deprecated Explanatory output style)"
updated: 2026-12-28
---

# Explanatory Output Style

Adds educational insights about implementation choices and codebase patterns (mimics the deprecated Explanatory output style)

[Add to Claude](https://claude.ai/plugins/id/8f98fd01-7fa3-423e-b589-bc7ffbad8bc4%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install explanatory-output-style@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/explanatory-output-style)
- **Listed:** November 2025

This plugin adds educational insights about implementation choices and codebase patterns to Claude's responses. It recreates the functionality of the deprecated "Explanatory" output style as a session hook that activates automatically when you start a new session.

When enabled, Claude will provide 2-3 key educational points about your codebase as you work, formatted in a distinctive insight box. These insights focus on implementation choices specific to your codebase, pattern conventions, and design trade-offs — not generic programming concepts.

**How to use:** Simply install the plugin and it activates automatically on each new session. Claude will include educational insights as it writes code, helping you learn about the codebase while completing tasks. Note that this plugin increases token usage due to the additional instructional output.

**Example output format:**  
`★ Insight ─────────────────────────────────────`  
[2-3 key educational points about the code]  
`─────────────────────────────────────────────────`

## What’s included

### Hooks

- **SessionStart**: Runs when a session starts
