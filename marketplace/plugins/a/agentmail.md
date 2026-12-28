---
title: "AgentMail"
source_url: https://claude.com/marketplace/plugins/agentmail
description: "Give your agent its own email address, separate from your mailbox. Create inboxes, send and receive email, automate email workflows, and create accounts with AgentID."
updated: 2026-12-28
---

# AgentMail

Give your agent its own email address, separate from your mailbox. Create inboxes, send and receive email, automate email workflows, and create accounts with AgentID.

[Add to Claude](https://claude.ai/plugins/id/001a85ca-feeb-403f-80b8-efc32c0830be%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** AI models and agents, Email and messages
- **Source:** [GitHub](https://github.com/agentmail-to/agentmail-plugins)
- **Listed:** July 2026
- **More info:** [Developer website](https://docs.agentmail.to/)

## What’s included

### Connectors

- **Agentmail**: Connects to mcp.agentmail.to
  - Plugin URL: `https://mcp.agentmail.to/mcp`
  - Sign-in: Required
  - Tools: `auth_me`, `create_draft`, `create_inbox`, `delete_draft`, `delete_inbox`, `delete_thread`, `forward_message`, `get_attachment`, `get_draft`, `get_inbox`, `get_thread`, `list_drafts`, `list_inboxes`, `list_messages`, `list_threads`, `reply_to_message`, `search_messages`, `search_threads`, `send_draft`, `send_message`, `update_draft`, `update_inbox`, `update_message`, `update_thread`

### Skills

- **agent-email-patterns**: Architecture patterns for AI agents that communicate over email -- why agents need dedicated inboxes rather than human email accounts, infrastructure/provider tradeoffs, one-inbox-per-agent, two-way c…
- **agentid**: Create accounts for an agent at third-party services with AgentID, using an AgentMail inbox as the agent's identity, and see where each inbox already has an account. Use for ANY request like "create a…
- **agentmail**: Build with the AgentMail TypeScript or Python SDK for inbox, message, thread, draft, attachment, domain, allow/block list, pod, webhook, and WebSocket workflows, including programmatic agent sign-up,…
- **agentmail-cli**: Operate AgentMail from a shell with the official CLI. Use when the user wants commands for listing or creating inboxes, reading or searching mail, sending or replying, managing drafts, or scripting JS…
- **agentmail-mcp**: Configure or troubleshoot the hosted AgentMail MCP server for Codex, Claude Code, Cursor, Claude.ai, ChatGPT, or another Streamable HTTP MCP client. Use for installation, OAuth, API-key headers, conne…
- **agentmail-toolkit**: Add AgentMail tools to agent frameworks with the TypeScript or Python AgentMail Toolkit. Use for Vercel AI SDK, LangChain, OpenAI Agents SDK, LiveKit Agents, or MCP adapters; do not use for direct mai…
- **check-email**: Read, search, summarize, and triage AgentMail inboxes through the connected MCP server. Use for ANY request to look at, search, or process mail — even a simple 'search my inbox for X' or 'any new mail…
- **manage-inboxes**: Create, list, inspect, update, or delete AgentMail inboxes through the connected MCP server. Use for ANY inbox lifecycle request — even a quick list-inboxes or a simple delete; deletion safeguards app…
- **send-email**: Draft, send, reply to, or forward email through the connected AgentMail MCP server. Use for ANY request to send, reply to, or forward mail — even a quick one-line send or a simple forward that looks l…
