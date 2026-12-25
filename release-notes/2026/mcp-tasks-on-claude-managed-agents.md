---
title: "MCP Tasks is now available in beta on Claude Managed Agents"
source_url: https://claude.com/changelog/mcp-tasks-on-claude-managed-agents
description: "In beta, an MCP server can now run a long call as an MCP Task for up to 24 hours while your agent keeps working."
published: 2026-12-09
---

# MCP Tasks is now available in beta on Claude Managed Agents

In beta, an MCP server can now run a long call as an MCP Task for up to 24 hours while your agent keeps working.

In Claude Managed Agents, an MCP server can now run a call as an [MCP Task](../../api-guides/managed-agents/async-tools-features.md#mcp-tasks), a background job that runs for up to 24 hours while your agent keeps working and replying to your messages.

To start, turn on [async tools](../../api-guides/managed-agents/async-tools-run.md) when you create a session by setting `async_tools` to `{"type": "enabled"}`. When an MCP Task finishes, its result goes back to your agent.

MCP Tasks is in beta on the Claude API, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed) for [eligible models](../../api-guides/managed-agents/async-tools.md#availability), and it works with MCP servers that support the MCP Tasks extension and protocol version `2026-07-28`.

You're billed for session runtime for as long as an MCP Task runs.

- **Launch stage:** Beta
- **Product:** Claude Managed Agents, Claude Platform
- **Department:** Engineering
- **Related links:** [Docs](../../api-guides/managed-agents/async-tools-features.md#mcp-tasks)
