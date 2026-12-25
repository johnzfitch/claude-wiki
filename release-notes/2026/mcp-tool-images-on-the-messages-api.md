---
title: "Claude can now see images returned through the MCP connector"
source_url: https://claude.com/changelog/mcp-tool-images-on-the-messages-api
description: "In beta on the Messages API, Claude now gets the actual image when a tool on a remote MCP server returns one, instead of a line of text."
published: 2026-12-18
---

# Claude can now see images returned through the MCP connector

In beta on the Messages API, Claude now gets the actual image when a tool on a remote MCP server returns one, instead of a line of text.

When a tool on a remote Model Context Protocol (MCP) server returns an image in its result, the [MCP connector](../../api-guides/agents-and-tools/mcp-connector.md) now passes that image to Claude. Before, Claude couldn't see the image and got only a line of text saying the tool had returned an image.

The change is in beta for developers who connect to remote MCP servers directly from the Messages API. To turn it on, send `mcp-client-2026-11-21` as your only MCP beta header.

- **Launch stage:** Beta
- **Product:** Claude Platform
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/agents-and-tools/mcp-connector.md)
