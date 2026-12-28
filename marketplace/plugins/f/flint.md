---
title: "Flint"
source_url: https://claude.com/marketplace/plugins/flint
description: "Build and manage websites with Flint's AI website builder through natural conversation."
updated: 2026-12-28
---

# Flint

Build and manage websites with Flint's AI website builder through natural conversation.

Claude Code:

```
claude plugin install flint@claude-plugins-official
```

- **Install in:** Claude Code
- **Made by:** [Flint](https://tryflint.com)
- **Source:** [GitHub](https://github.com/tryflint/claude-code-plugin.git)

Build and manage websites through natural conversation using Flint's AI website builder. This plugin connects to Flint's platform via MCP, letting you create pages, update content, redesign sections, and publish sites — all without leaving your terminal. Describe what you want in plain language and Flint handles the design and implementation.

The plugin runs background agents that make changes to your Flint-managed sites, monitors their progress, and returns preview links when edits are complete. You can view sites across multiple connected organizations, queue up several changes at once, and deploy to production when you're ready.

**How to use:** After installing, authenticate via `/mcp` and select "Authenticate" for Flint. Then make requests conversationally or use the skill directly:

`/flint:edit-site Add a pricing page with three tiers to my site`  
`Update the hero section to say 'Welcome to the Future'`  
`Add a contact form with name, email, and message fields`  
`Publish my site`

For best results, describe your goals and intent rather than technical specifics — Flint excels when given creative freedom. You can also provide code examples or reference materials, and state specific constraints when you have them like colors or layout preferences.
