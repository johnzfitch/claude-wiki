---
title: "nCino MCP"
source_url: https://claude.com/marketplace/plugins/ncino-mcp
description: "Manage and troubleshoot your nCino configuration with Claude."
updated: 2026-12-28
---

# nCino MCP

Manage and troubleshoot your nCino configuration with Claude.

[Add to Claude](https://claude.ai/directory/5f863ec7-e3fc-4d2b-a575-a99bc6dc2e4f)

- **Developer tier:** Verified
- **Categories:** Financial services, Productivity
- **Made by:** [nCino](https://www.ncino.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.ncino.com/mcp`
- **Listed:** August 2026
- **More info:** [Documentation](https://developer.ncino.com/ncino-mcp/docs/ncino-mcp), [Support](mailto:evan.kurpiewski@ncino.com), [Privacy policy](https://www.ncino.com/privacy-statement)

The nCino MCP connects Claude to your nCino environment so administrators can work through conversation instead of clicking through the console. Ask which sandbox orgs you can access, search nCino help documentation and known issues, review release contents and package dependencies, inspect configuration such as Apex classes, flows, FlexiPages, validation rules, feature flags and system properties, and change feature flags or system properties in a registered sandbox.

The connector exposes two tools, search and execute, which discover and invoke the underlying nCino capabilities, so new capabilities become available without reinstalling. It authenticates with your nCino identity through OAuth 2.0 with dynamic client registration and PKCE.

Configuration changes are limited to registered sandbox orgs, and the tool that runs them is annotated as destructive so your AI client can require approval first. Built on the open Model Context Protocol, it connects with no custom integration code.

## Tools

`execute`, `search`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
