---
title: "Claude Code Setup"
source_url: https://claude.com/marketplace/plugins/claude-code-setup
description: "Analyze codebases and recommend tailored Claude Code automations such as hooks, skills, MCP servers, and subagents."
updated: 2026-12-28
---

# Claude Code Setup

Analyze codebases and recommend tailored Claude Code automations such as hooks, skills, MCP servers, and subagents.

[Add to Claude](https://claude.ai/plugins/id/a382e72d-390f-41fe-bb53-eeb7050ed284%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install claude-code-setup@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, Code
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/claude-code-setup)
- **Listed:** January 2026

Claude Code Setup analyzes your codebase and recommends tailored Claude Code automations to supercharge your development workflow. It examines your project structure, dependencies, and patterns to suggest the most valuable integrations across five categories: MCP servers, skills, hooks, subagents, and slash commands.

The plugin operates in read-only mode, providing expert recommendations without modifying your files. It detects your project type by examining package.json, language files, and directory structure, then generates targeted suggestions based on your specific tech stack—for example, recommending Playwright MCP for React projects or security-reviewer subagents when it detects authentication code.

**How to use:** Invoke the automation recommender with prompts like "recommend automations for this project", "help me set up Claude Code", or "what hooks should I use?" The plugin will analyze your codebase and surface the top 1-2 highest-value recommendations per category. Ask for a specific type (e.g., "what MCP servers should I use?") to get expanded lists of 3-5 options.

## What’s included

### Skills

- **claude-automation-recommender**: Analyze a codebase and recommend Claude Code automations (hooks, subagents, skills, plugins, MCP servers). Use when user asks for automation recommendations, wants to optimize their Claude Code setup,…
