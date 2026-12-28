---
title: "Snowflake Cortex Code"
source_url: https://claude.com/marketplace/plugins/snowflake-cortex-code
description: "Automatically route Snowflake prompts from Claude Code to Cortex Code for execution."
updated: 2026-12-28
---

# Snowflake Cortex Code

Automatically route Snowflake prompts from Claude Code to Cortex Code for execution.

[Add to Claude](https://claude.ai/plugins/id/7f46224c-1cc9-4034-a311-d3d213e89de4%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install snowflake-cortex-code@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Data, Code, Databases
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/snowflake-labs/snowflake-ai-kit/tree/HEAD/plugins/cortex-code)
- **Listed:** May 2026
- **More info:** [Developer website](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code)

Automatically route Snowflake prompts from Claude Code to Cortex Code for execution. Provides slash commands for code review and task delegation, plus skills for routing, run, and setup.

## What’s included

### Skills

- **cortex-router**: Auto-routing skill loaded by the prompt filter hook. Routes Snowflake-related operations to Cortex Code CLI. Not for direct invocation — use $cortex-run instead.
- **cortex-run**: ONLY load this skill when the user explicitly types $cortex-run or /cortex-run. NEVER load this skill from auto-routing hooks or keyword matching. For auto-routed prompts, use snowflake-cortex-code:co…
- **cortex-setup**: Install Snowflake CLI and Cortex Code CLI. Use when cortex is not installed, when the user asks to set up Cortex Code, or when routing fails because the CLI is missing. Triggers: setup cortex, install…

### Hooks

- **SessionStart**: Runs when a session starts
- **UserPromptSubmit**: Runs when a prompt is submitted
