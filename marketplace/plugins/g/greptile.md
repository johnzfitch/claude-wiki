---
title: "Greptile"
source_url: https://claude.com/marketplace/plugins/greptile
description: "AI code review agent for GitHub and GitLab. View and resolve Greptile's PR review comments, run reviews on your working branch, and search your organization's knowledge base and coding patterns, directly from Claude Code."
updated: 2026-12-28
---

# Greptile

AI code review agent for GitHub and GitLab. View and resolve Greptile's PR review comments, run reviews on your working branch, and search your organization's knowledge base and coding patterns, directly from Claude Code.

[Add to Claude](https://claude.ai/plugins/id/8a89acf5-67c2-48e1-8b00-1a6a2c25098a%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install greptile@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Pull requests
- **Source:** [GitHub](https://github.com/greptileai/claude-plugin/tree/HEAD/plugins/greptile)
- **Listed:** September 2026
- **More info:** [Developer website](https://www.greptile.com/docs/mcp-v2/overview)

Greptile is an AI-powered code review agent that integrates with GitHub and GitLab. View and resolve Greptile's automated PR review comments directly from Claude Code, eliminating context-switching between your terminal and browser.

The plugin provides tools for managing pull requests (list, filter by repository/branch/author/status), accessing detailed code reviews, and searching across all Greptile-generated feedback. You can also define and manage custom coding standards and patterns for your organization.

**How to use:** After setting up your Greptile API key, try prompts like "list my open pull requests", "show me the Greptile review for PR #42", "search for comments about error handling", or "trigger a new code review on my current branch".

## What’s included

### Connectors

- **Greptile**: Connects to api.greptile.com

### Commands

- **/login**: Sign the Greptile CLI in to your Greptile account
- **/review**: Review the current branch with Greptile
