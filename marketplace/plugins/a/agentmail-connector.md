---
title: "AgentMail"
source_url: https://claude.com/marketplace/plugins/agentmail-connector
description: "Email inboxes for AI agents"
updated: 2026-12-28
---

# AgentMail

Email inboxes for AI agents

[Add to Claude](https://claude.ai/directory/a99a3b09-26fc-4251-a412-fa2593123267)

- **Developer tier:** Verified
- **Categories:** Email and messages, Files and documents
- **Made by:** [AgentMail, Inc.](https://www.agentmail.to/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.agentmail.to/mcp`
- **Listed:** June 2026
- **More info:** [Documentation](https://docs.agentmail.to/), [Support](mailto:support@agentmail.cc), [Privacy policy](https://www.agentmail.to/legal/privacy-policy)

AgentMail gives AI agents their own email inboxes. Through this connector, an agent (or you, in Claude) can spin up a dedicated inbox on the fly, then send, receive, reply to, and forward email, with full thread context, drafts, and attachments, entirely through tool calls.

Unlike traditional email APIs built for one-way notifications, AgentMail is built for two-way conversations: an agent can read an incoming thread, understand it, and respond in context, just like a person would. This makes email a first-class communication and identity channel for agents, letting them sign up for services, coordinate with people, and talk to other agents.

Key capabilities exposed over MCP:

• Inboxes: create, list, get, update, and delete agent inboxes

• Messages: send, reply, forward, list, and update

• Threads: list, read, label, and delete full conversation threads

• Search: full-text search across threads and messages

• Drafts: create, list, read, update, send (with scheduling), and delete

• Attachments: retrieve attachments by ID, with text extraction for PDF/DOCX

Connect in seconds via OAuth using your AgentMail console identity. No API key required in Claude. Sign up free at console.agentmail.to.

## Tools

`auth_me`, `create_draft`, `create_inbox`, `delete_draft`, `delete_inbox`, `delete_thread`, `forward_message`, `get_attachment`, `get_draft`, `get_inbox`, `get_thread`, `list_drafts`, `list_inboxes`, `list_messages`, `list_threads`, `reply_to_message`, `search_messages`, `search_threads`, `send_draft`, `send_message`, `update_draft`, `update_inbox`, `update_message`, `update_thread`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
