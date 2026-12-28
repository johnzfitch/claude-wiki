---
title: "Workday Developer Agent for Claude"
source_url: https://claude.com/marketplace/plugins/workday-developer-agent-for-claude
description: "Use Workday Developer Agent to build Workday Extend apps from the Claude Code CLI."
updated: 2026-12-28
---

# Workday Developer Agent for Claude

Use Workday Developer Agent to build Workday Extend apps from the Claude Code CLI.

[Add to Claude](https://claude.ai/plugins/id/0fb35a06-255a-47b6-a952-39850a84c385%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Works with:** Claude Code
- **Categories:** Engineering, Software and SaaS, Code
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/workday/workdaydeveloperagentforclaude)
- **Listed:** September 2026
- **More info:** [Developer website](https://developer.workday.com/developer-agent), [Privacy policy](https://www.workday.com/en-us/privacy.html)

The Workday Developer Agent plugin lets developers use Workday Developer Agent from Claude Code. Workday Developer Agent is Workday’s purpose-built agent for developing Workday Extend apps. When you ask Claude to create, scaffold, edit or fix an Extend app in a project you have open in VS Code or Cursor, Claude hands the task to the Developer Agent, which does the file work.

The agent runs in the Developer Agent panel in your IDE, where you see the live session and approve or reject every gated edit. Claude then summarizes what changed. The plugin includes a skill that tells Claude when to delegate, a local MCP server started through the Workday CLI (wdcli), a session start hook that checks whether you opened Claude Code in an Extend project, and a /dev-agent-doctor command that checks your wdcli install, sign-in and IDE extension.

**How to use:**  
You need a Workday Developer Platform account. Download and install the Workday Developer CLI (wdcli) from the Workday Developer Portal and sign in, install the Workday Developer Agent extension in VS Code or Cursor and sign in, then install this plugin in Claude Code. Open an Extend project in your IDE and ask Claude for the change you want. Try “Scaffold a new page in my Extend app”, “Add a business object”, or “Fix this WQL query”. If the agent isn’t reachable, run /dev-agent-doctor.

## What’s included

### Connectors

- **Workday Developer Agent**: Runs on your computer

### Skills

- **workday-developer-agent**: Delegate building or changing a Workday Extend app to the Workday Developer Agent, which runs in the user's IDE panel. Use when the user wants to create, scaffold, edit, understand, fix, or enhance a…

### Commands

- **/dev-agent-doctor**: Diagnose why the Workday Developer Agent isn't reachable from Claude Code (wdcli, sign-in, IDE extension).

### Hooks

- **SessionStart**: Runs when a session starts
