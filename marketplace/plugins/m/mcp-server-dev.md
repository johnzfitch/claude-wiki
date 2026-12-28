---
title: "MCP Server Dev"
source_url: https://claude.com/marketplace/plugins/mcp-server-dev
description: "Skills for designing and building MCP servers that work seamlessly with Claude — guides you through deployment models (remote HTTP, MCPB, local), tool design patterns, auth, and interactive MCP apps."
updated: 2026-12-28
---

# MCP Server Dev

Skills for designing and building MCP servers that work seamlessly with Claude — guides you through deployment models (remote HTTP, MCPB, local), tool design patterns, auth, and interactive MCP apps.

[Add to Claude](https://claude.ai/plugins/id/c06bc0ae-2457-436c-8b47-a33fa1b835f2%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install mcp-server-dev@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, APIs, Code, Computing (as a hobby)
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/mcp-server-dev)
- **Listed:** March 2026

A comprehensive guide for designing and building MCP (Model Context Protocol) servers that work seamlessly with Claude. This plugin provides three composable skills that walk you through the entire process — from choosing the right deployment model and tool design patterns to scaffolding code, adding authentication, and packaging for distribution. It covers remote streamable-HTTP servers, interactive MCP apps with embedded UI widgets, and MCPB bundles for local machine access.

The core **build-mcp-server** skill follows a structured five-phase workflow: it interrogates your use case, recommends a deployment model (remote HTTP, elicitation, MCP app, MCPB, or local stdio), selects a tool-design pattern (one-tool-per-action vs. search+execute for large APIs), picks a framework (TypeScript SDK or FastMCP for Python), and scaffolds your project. The **build-mcp-app** skill adds interactive UI capabilities — form widgets, searchable pickers, confirmation dialogs, charts, and live-updating status displays — rendered directly in chat via sandboxed iframes. The **build-mcpb** skill handles packaging local stdio servers with their runtime into installable bundles that require no Node.js or Python on the user's machine.

**How to use:** Invoke the entry skill with `/mcp-server-dev:build-mcp-server` or simply ask "help me build an MCP server" to start the guided workflow. Use `/mcp-server-dev:build-mcp-app` when you need to add interactive widgets like contact pickers or confirmation dialogs to your server. Use `/mcp-server-dev:build-mcpb` to package a local server into a distributable MCPB bundle. Each skill includes reference files covering auth flows, widget templates, iframe sandbox constraints, manifest schemas, and security hardening guidelines.

## What’s included

### Skills

- **build-mcp-app**: This skill should be used when the user wants to build an "MCP app", add "interactive UI" or "widgets" to an MCP server, "render components in chat", build "MCP UI resources", make a tool that shows a…
- **build-mcp-server**: This skill should be used when the user asks to "build an MCP server", "create an MCP", "make an MCP integration", "wrap an API for Claude", "expose tools to Claude", "make an MCP app", or discusses b…
- **build-mcpb**: This skill should be used when the user wants to "package an MCP server", "bundle an MCP", "make an MCPB", "ship a local MCP server", "distribute a local MCP", discusses ".mcpb files", mentions bundli…
