---
title: "MCP Tunnels"
source_url: https://claude.com/marketplace/plugins/mcp-tunnels
description: "Connect Claude to a private MCP server through an Anthropic MCP tunnel. Drives the Docker Compose quickstart end to end: certificates, proxy config, cloudflared, and a verifiable sample server."
updated: 2026-12-28
---

# MCP Tunnels

Connect Claude to a private MCP server through an Anthropic MCP tunnel. Drives the Docker Compose quickstart end to end: certificates, proxy config, cloudflared, and a verifiable sample server.

[Add to Claude](https://claude.ai/plugins/id/2a6339cf-73c7-4f10-8eff-9093fb33d0aa%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install mcp-tunnels@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Servers and cloud
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/mcp-tunnels)
- **Listed:** May 2026

Connect Claude to a private MCP server through an Anthropic MCP tunnel. The /create-docker-mcp-tunnel command drives the Docker Compose quickstart end to end: certificates, proxy config, cloudflared, and a verifiable sample server.

## What’s included

### Commands

- **/create-docker-mcp-tunnel**: Stand up an Anthropic MCP tunnel locally with Docker Compose so Claude can call a private MCP server (manual-credentials quickstart).
