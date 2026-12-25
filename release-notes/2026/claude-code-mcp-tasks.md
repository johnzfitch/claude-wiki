---
title: "Claude Code keeps working while an MCP server runs a long job"
source_url: https://claude.com/changelog/claude-code-mcp-tasks
description: "When a server runs a call as a task, it moves to the background right away and Claude gets the result when it finishes."
published: 2026-11-06
---

# Claude Code keeps working while an MCP server runs a long job

When a server runs a call as a task, it moves to the background right away and Claude gets the result when it finishes.

A long job on an MCP server, like a report export or a build, no longer holds up your session. When the server runs a tool call as a task, Claude Code moves it to the background right away, Claude keeps working, and the result comes back when the job ends.

See and stop tasks in `/tasks`. A task on a remote server keeps running after you exit, and resuming the same session picks it up again.

MCP tasks are in public beta in the Claude Code terminal, with a server that supports them and is connected on protocol revision 2026-07-28. VS Code and the desktop app don't have them yet. To make Claude wait instead, set `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND`.

- **Launch stage:** Beta
- **Product:** Claude Code
- **Feature:** Plugins
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/mcp.md#mcp-tasks-that-run-on-the-server)
