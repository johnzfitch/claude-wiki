---
title: "Vulnerability scanning in Claude Code"
source_url: https://claude.com/changelog/claude-security-plugin-beta
description: "Claude Security now runs in Claude Code as a beta plugin that finds and verifies vulnerabilities, then drafts patches for you to apply."
published: 2026-07-22
---

# Vulnerability scanning in Claude Code

Claude Security now runs in Claude Code as a beta plugin that finds and verifies vulnerabilities, then drafts patches for you to apply.

Claude Security now runs in Claude Code as a plugin, in beta for all Claude Code users in the terminal, the VS Code extension, and the desktop app. You can check a whole codebase or only your changes before you commit, and the plugin works on any repository you can clone.

The plugin maps your repository, sends agents to look for vulnerabilities, and has separate agents verify each finding. It can also draft fixes as patch files that you review and apply yourself. Each scan counts toward your usage.

To start, install `claude-security` from the official Anthropic marketplace through `/plugin`, then run `/claude-security`.

- **Launch stage:** Beta
- **Product:** Claude Code, Claude Security
- **Feature:** Plugins
- **Department:** Engineering, Security
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/claude-security.md), [See Claude Security](../../product/claude-security.md)
