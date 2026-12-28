---
title: "Qodo"
source_url: https://claude.com/marketplace/plugins/qodo
description: "Bring Qodo's codebase intelligence, coding standards, and code review into your coding agent."
updated: 2026-12-28
---

# Qodo

Bring Qodo's codebase intelligence, coding standards, and code review into your coding agent.

[Add to Claude](https://claude.ai/plugins/id/4c1f260b-b235-42a5-8bc9-76f83bec33e2%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install qodo@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Pull requests
- **Source:** [GitHub](https://github.com/qodo-ai/qodo-skills/tree/HEAD/packages/qodo)
- **Listed:** September 2026
- **More info:** [Developer website](https://www.qodo.ai/)

Qodo brings shift-left code review directly into your Claude Code workflow. It connects to Qodo's AI-powered code quality platform to retrieve relevant coding rules before you write or refactor code, and to resolve PR review feedback without leaving your agent session. The plugin enforces your organization's coding standards consistently across your entire development lifecycle.

The **qodo-get-rules** skill automatically fetches the most relevant coding rules for your current task using semantic search. When you're about to write, edit, or refactor code, it queries Qodo's rules database and returns applicable standards ranked by relevance, with severity levels (error, warning, recommendation) so you know which rules are strict requirements and which are advisory.

The **qodo-pr-resolver** skill fetches AI-generated review comments from Qodo on your current branch's pull request, then lets you fix issues interactively or in batch mode. It supports GitHub, GitLab, Bitbucket, Azure DevOps, and Gerrit. It includes safety features like oscillation prevention (detecting when a fix would reverse a prior decision) and automatic deduplication of findings across multiple review rounds.

**How to use:** Run `/qodo-get-rules` before starting a coding task to load relevant coding standards — the skill also triggers automatically during code generation and refactoring. Use `/qodo-pr-resolver` to pull in Qodo's review comments on your current branch's PR and fix them one by one or all at once. Requires a Qodo API key configured in `~/.qodo/config.json` (get one at [app.qodo.ai](https://app.qodo.ai/account/api-keys)).

## What’s included

### Skills

- **qodo-codebase-wisdom**: Understand how code works, how a change was done before, and which repos are coupled — to answer a question, plan a code change, debug a regression, or scope a fix, using Qodo managed tools through MC…
- **qodo-review**: Review local changes with Qodo after coherent substantive work and before a PR or completed-work handoff. Use default auto effort, attach coding-session context, assess findings, batch authorized fixe…
- **qodo-review-notes**: Preserve reasoning for independent review of plans and PRs through Qodo notes tools. Use during substantive planning and development, when decisions, scope or validation change, when resuming or handi…
- **qodo-review-resolver**: Read or resolve a pull request's Qodo review using Qodo managed tools through MCP or the CLI — fetch structured status, reviewed commit SHA, and findings for ANY PR as JSON, with optional extended det…
- **qodo-setup**: Set up Qodo in a coding agent — install the CLI, sign in, and verify tools. Use after plugin installation, on setup requests, or when a Qodo skill finds a missing CLI or login.
