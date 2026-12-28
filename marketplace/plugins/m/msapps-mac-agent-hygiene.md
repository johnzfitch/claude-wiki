---
title: "MSApps Mac Agent Hygiene"
source_url: https://claude.com/marketplace/plugins/msapps-mac-agent-hygiene
description: "Keeps a Mac that runs Claude Code agents from filling its disk: a daily LaunchAgent plus an MCP server that clears regenerable caches (Xcode DerivedData, leftover plugin clones, browser-profile caches) and reaps stale git worktrees that are clean and already pushed. Plan first, apply on confirm."
updated: 2026-12-28
---

# MSApps Mac Agent Hygiene

Keeps a Mac that runs Claude Code agents from filling its disk: a daily LaunchAgent plus an MCP server that clears regenerable caches (Xcode DerivedData, leftover plugin clones, browser-profile caches) and reaps stale git worktrees that are clean and already pushed. Plan first, apply on confirm.

[Add to Claude](https://claude.ai/plugins/id/96c5f4e3-6116-4d48-83be-6657dc6dc5ce%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** MSApps
- **Categories:** Engineering, Code, Automation and workflows, Servers and cloud
- **Source:** [GitHub](https://github.com/msapps-mobile/claude-plugins/tree/HEAD/plugins/mac-agent-hygiene)
- **Listed:** December 2026
- **More info:** [Developer website](https://claudeservices.ai/plugins), [Documentation](https://github.com/MSApps-Mobile/claude-plugins/tree/main/plugins/mac-agent-hygiene), [Support](https://github.com/MSApps-Mobile/claude-plugins/issues), [Privacy policy](https://msapps.mobi/privacy), [Terms of service](https://msapps.mobi/terms)

## What’s included

### Connectors

- **Mac Agent Hygiene**: Runs on your computer

### Skills

- **mac-agent-hygiene**: This skill should be used when the user asks to "clean up the Mac", "the disk is full", "free disk space", "why is my Mac full", "stale worktrees", "remove old worktrees", "install the hygiene agent",…

### Commands

- **/hygiene-status**: Disk hygiene snapshot for this Mac — free space, caches, stale worktrees, LaunchAgent state
