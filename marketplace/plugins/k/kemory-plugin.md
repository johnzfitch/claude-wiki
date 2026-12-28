---
title: "Kemory Plugin"
source_url: https://claude.com/marketplace/plugins/kemory-plugin
description: "Persistent cross-session memory via Kemory: hooks that keep recall quality improving, a skill for using memory well, and opt-in session capture."
updated: 2026-12-28
---

# Kemory Plugin

Persistent cross-session memory via Kemory: hooks that keep recall quality improving, a skill for using memory well, and opt-in session capture.

[Add to Claude](https://claude.ai/plugins/id/dce4dc6d-8e86-465c-9951-9510aa813e47%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Claude history, Notes and memory
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/sekondbrainailabs/kemory-plugin/tree/HEAD/plugin)
- **Listed:** September 2026
- **More info:** [Developer website](https://github.com/SeKondBrainAILabs/kemory-plugin)

## What’s included

### Connectors

- **Kemory**: Runs on your computer

### Skills

- **kemory**: How to use kemory persistent memory well - recall before re-deriving, rate what you use, store durable facts as they happen, and write memories so semantic search can find them again. Load when workin…
- **kemory-setup**: Get Kemory connected after installing the plugin, or diagnose it when the kemory\_\* tools are missing, the MCP server is unauthorised, or context injection is silent. Load when the user installs this p…

### Commands

- **/login**: Sign in to Kemory in the browser — no CLI to install, no API key to paste
- **/status**: Check whether Kemory is actually working — credentials, API reachability, capture and context-injection settings

### Hooks

- **PostToolUse**: Runs after a tool call
- **PreToolUse**: Runs before a tool call
- **SessionEnd**: Runs when a session ends
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
- **UserPromptSubmit**: Runs when a prompt is submitted
