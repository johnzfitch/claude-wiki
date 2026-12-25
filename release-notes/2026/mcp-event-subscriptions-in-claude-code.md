---
title: "MCP events are now in beta in Claude Code"
source_url: https://claude.com/changelog/mcp-event-subscriptions-in-claude-code
description: "We’re testing a way for Claude Code to react to events from MCP servers, and we’d like your feedback."
published: 2026-12-15
---

# MCP events are now in beta in Claude Code

We’re testing a way for Claude Code to react to events from MCP servers, and we’d like your feedback.

Claude Code can now subscribe to events from Model Context Protocol (MCP) servers that offer them. When an event arrives, like a build finishing, Claude can act on it.

This is an opt-in beta on Pro, Max, and Ultra plans. To try it, start Claude Code v2.1.345 or later in a local terminal with the environment variable `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`.

The beta may change as we learn from your feedback. If something breaks or could work better, [open an issue on GitHub](https://github.com/anthropics/claude-code/issues).

- **Launch stage:** Beta
- **Product:** Claude Code
- **Feature:** Plugins
- **Department:** Engineering
- **Account type:** Individual
- **Related links:** [Docs](../../claude-code/mcp.md#subscribe-to-events-from-an-mcp-server)
