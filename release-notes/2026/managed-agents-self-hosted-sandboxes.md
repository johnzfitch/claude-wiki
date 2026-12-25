---
title: "Self-hosted sandboxes for tool execution in Claude Managed Agents"
source_url: https://claude.com/changelog/managed-agents-self-hosted-sandboxes
description: "Claude Managed Agents can now run tools in a sandbox you control, in public beta, so tool execution runs in an environment you configure."
published: 2026-05-19
---

# Self-hosted sandboxes for tool execution in Claude Managed Agents

Claude Managed Agents can now run tools in a sandbox you control, in public beta, so tool execution runs in an environment you configure.

Claude Managed Agents can now run tools in a sandbox you control instead of on our infrastructure, so tool execution and the files it uses run in an environment you configure, while the agent loop stays on Anthropic's infrastructure.

Run the sandbox on your own infrastructure, or let a managed provider such as Cloudflare, Daytona, Modal, or Vercel handle compute and isolation. It's in public beta, and you create one from the Environments page in the [Claude Console](https://platform.claude.com/environments).

- **Launch stage:** Beta
- **Product:** Claude Platform, Claude Managed Agents
- **Feature:** Security and compliance, Code execution
- **Department:** Engineering, Security
- **Account type:** API
- **Related links:** [Create an environment](https://platform.claude.com/environments), [Blog](../../blog/2026/claude-managed-agents-updates.md), [Docs](../../api-guides/managed-agents/self-hosted-sandboxes.md)
