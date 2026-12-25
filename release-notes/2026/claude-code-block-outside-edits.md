---
title: "Claude Code's file tools can refuse edits outside your working directories"
source_url: https://claude.com/changelog/claude-code-block-outside-edits
description: "A new setting makes Write, Edit, and NotebookEdit refuse paths outside your working directories, in every permission mode."
published: 2026-10-30
---

# Claude Code's file tools can refuse edits outside your working directories

A new setting makes Write, Edit, and NotebookEdit refuse paths outside your working directories, in every permission mode.

Claude Code's Write, Edit, and NotebookEdit tools can now refuse paths outside your working directories, in every permission mode. Set `permissions.blockWritesOutsideWorkingDirectories` and those three tools stay inside the project. Shell commands, MCP tools, and hooks aren't covered. Use sandboxing to limit where shell commands write.

Reads already have a matching setting. You'll need Claude Code 2.1.314 or later, and an organization can deploy it in managed settings.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Feature:** Security and compliance
- **Department:** Engineering, Security
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/permissions.md#working-directories), [Block reads setting docs](../../claude-code/settings-reference.md#permissionsblockreadsoutsideworkingdirectories), [Release notes](../../claude-code/changelog.md#21314)
