---
title: "MCP servers now deliver skills"
source_url: https://claude.com/changelog/mcp-servers-now-deliver-skills
description: "In beta, an MCP server can now bring its own skills. For Team and Enterprise members who sign in with /login, Skills over MCP is off until an admin turns it on."
published: 2026-11-24
---

# MCP servers now deliver skills

In beta, an MCP server can now bring its own skills. For Team and Enterprise members who sign in with /login, Skills over MCP is off until an admin turns it on.

MCP servers can now deliver skills alongside their tools, in beta.

Skills over MCP is in beta in Claude and in Claude Code v2.1.331 or later, in the terminal and the Desktop app's Code tab, and it's on by default on Pro, Max, and Ultra plans. It's also rolling out in the VS Code extension. It isn't on the web for the Enterprise plan yet, and the Desktop app doesn't support skills from connectors.

For Team and Enterprise members who sign in with `/login`, Skills over MCP is off until an Owner turns on two switches: the Skills over MCP switch in admin settings under Connectors, and the existing Skills switch.

In Claude Code's auto mode, the default, and in bypass mode, a skill can load without asking, even after it changes, unless an ask rule or the connector's Ask setting applies. In other modes, a server's skill needs approval before it first loads, and again for a new version.

A server can change its skills at any time, and a skill can direct Claude to run code, so use servers you trust.

The Skills over MCP switch applies only to your organization's connectors and doesn't cover MCP servers members add directly in Claude Code. On Team and Enterprise plans, skills from those servers work only if managed settings turn them on for members who sign in with `/login`.

Skills over MCP isn't available to some organizations, including those with HIPAA, zero data retention, or FERPA, during the beta. Skills from connectors also aren't available to some others, including those with customer-managed keys.

During the beta, it also isn't available in Claude Code used through cloud platforms, claude.ai/code, or the SDKs. It doesn't work in HIPAA sessions or with Claude Opus 4.7, Claude Sonnet 4.6, or older models.

- **Launch stage:** Beta
- **Product:** Claude, Claude Code
- **Feature:** Plugins
- **Department:** Engineering
- **Related links:** [Blog](../../blog/2026/skills-over-mcp-tasks-and-more.md), [Docs](../../claude-code/mcp.md#use-skills-from-mcp-servers)
