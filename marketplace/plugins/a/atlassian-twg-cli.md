---
title: "Atlassian Teamwork Graph CLI"
source_url: https://claude.com/marketplace/plugins/atlassian-twg-cli
description: "Your code lives in your repo. The reasons behind it live in Jira work items, Confluence specs, PRs, Loom videos and Slack threads. Teamwork Graph CLI (twg) gives Claude Code one command-line interface to that context. Claude runs twg commands, gets structured JSON back, and pulls in only what the task needs. Commands use your Atlassian sign-in, so Claude can only access what you have permission…"
updated: 2026-12-28
---

# Atlassian Teamwork Graph CLI

Your code lives in your repo. The reasons behind it live in Jira work items, Confluence specs, PRs, Loom videos and Slack threads. Teamwork Graph CLI (twg) gives Claude Code one command-line interface to that context. Claude runs twg commands, gets structured JSON back, and pulls in only what the task needs. Commands use your Atlassian sign-in, so Claude can only access what you have permission to see. Run /twg-setup to get started. How it works: 1. Install the plugin. 2. Run /twg-setup to

[Add to Claude](https://claude.ai/plugins/id/36b642ac-f00a-45d2-93f7-e35bd02a7dc6%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install atlassian-twg-cli@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Email and messages, Files and documents, Pull requests, Reference docs, Tickets and tasks
- **Source:** [GitHub](https://github.com/atlassian-labs/twg-plugins)
- **Listed:** August 2026
- **More info:** [Developer website](https://developer.atlassian.com/cloud/twg-cli/)

Teamwork Graph CLI is Atlassian's agent-first interface to your entire work context. It connects Claude Code to Jira issues, Confluence pages, Bitbucket PRs, Jira Service Management, Trello, Loom, Goals, and 15+ Atlassian products — plus third-party sources like Google Drive, Slack, GitHub, and Salesforce. Powered by Atlassian's context graph, it maps people, content, activities, and relationships across your tools in a permission-aware way, so your agent can query and act across your whole organization from the terminal.

Use natural language to work across your Atlassian ecosystem without switching tools. Draft Jira issues from a PR, look up related Confluence docs, summarize your week's work, surface risks and dependencies, or link issues to epics — all from your coding session. The plugin installs a lightweight CLI that handles authentication via OAuth; no binary is bundled in the plugin itself.

**How to use:** After installing, run `/twg-setup` to connect and authenticate with your Atlassian account. Then try prompts like:

- *"Draft a Jira issue from this PR and link it to the epic"*
- *"What are my open Jira issues?"*
- *"Summarize the work I did this week"*
- *"Find the Confluence page related to this feature"*
- *"Create a Bitbucket PR for my current branch"*

Note: If you're using Claude Code in the browser, install the Atlassian Rovo MCP plugin instead.

## What’s included

### Skills

- **twg-setup**: Install, upgrade, authenticate, or repair \`twg\` for your coding agent, including missing CLI or skills and doctor/auth follow-up. TWG gives your coding agent grounded work context across Jira, Conflue…
