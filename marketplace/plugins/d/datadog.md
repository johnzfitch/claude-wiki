---
title: "Datadog"
source_url: https://claude.com/marketplace/plugins/datadog
description: "Use Datadog directly in Claude Code through a preconfigured Datadog MCP server. Query logs, metrics, traces, dashboards, and more through natural conversation. This plugin is in preview."
updated: 2026-12-28
---

# Datadog

Use Datadog directly in Claude Code through a preconfigured Datadog MCP server. Query logs, metrics, traces, dashboards, and more through natural conversation. This plugin is in preview.

[Add to Claude](https://claude.ai/plugins/id/16a00a8b-f142-4e33-9ced-ab00611aedce%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install datadog@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Logs and errors, Automation and workflows, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/datadog-labs/claude-code-plugin)
- **Listed:** April 2026

Use Datadog directly in Claude Code through a preconfigured Datadog MCP server. Query logs, metrics, traces, dashboards, and more through natural conversation. This plugin is in preview.

## What’s included

### Connectors

- **MCP**: Sends data to another service

### Skills

- **datadog-app**: Use ONLY when the user explicitly asks to create, scaffold, or initialize a new Datadog App project — they must use action words like "create", "scaffold", "new", or "build" together with "Datadog App…
- **ddtoolsets**: Manages toolsets for the plugin's Datadog MCP server. Use when the user wants to view, enable, or disable toolsets that control which tools are available on the MCP server.
- **ddviz**: Enables, disables, checks whether it's on, or diagnoses why the ddviz visualization panel isn't showing. macOS only. Use for anything involving turning ddviz on or off, or "ddviz isn't working"/"why i…
- **visualizations**: Choosing and presenting charts or product views to explore Datadog data, understand findings, or investigate issues, including without an explicit visualization request. Reuse helpful views and respec…

### Hooks

- **PostToolUse**: Runs after a tool call
