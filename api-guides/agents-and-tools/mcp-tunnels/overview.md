---
title: "MCP tunnels"
source_url: https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview
description: "Use MCP servers inside your private network with Claude Platform or Claude Enterprise."
updated: 2026-12-06
---

# MCP tunnels

What if you want Claude to search an internal knowledge base, but its [Model Context Protocol (MCP)](../../../mcp/docs/2026-07-28/getting-started/intro.md) server is private? An MCP tunnel gives Claude a path to that server. The tunnel’s connections start inside your network, so your firewall doesn’t need inbound rules.

## When to use MCP tunnels

Use MCP tunnels when you:

* Need Claude to use an MCP server that can’t have a public endpoint
* Can’t allow inbound traffic from Anthropic’s [IP addresses](../../../api-reference/ip-addresses.md)

If the server is already reachable from the internet, connect to it directly. Use the [Messages API MCP connector](../mcp-connector.md), the [Claude Managed Agents MCP connector](../../managed-agents/mcp-connector.md), or a [custom connector in claude.ai](../../../claude-apps/connectors/custom/add-unlisted.md#add-a-connector-by-url).

## Choose Claude Platform or Claude Enterprise

Choose the product where you want to use the server. To use the server in both, get access and set up a tunnel for each.

MCP tunnels are available in Claude Enterprise. On Claude Platform, they’re in research preview.

- [Claude Platform](claude-platform/overview.md): For apps and agents that you build with the Messages API or Managed Agents. Request access to the research preview.
- [Claude Enterprise](claude-enterprise/overview.md): For your organization’s members who work in claude.ai. Ask your Anthropic account team for access.
