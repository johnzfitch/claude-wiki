---
title: "Intercom"
source_url: https://claude.com/marketplace/plugins/intercom
description: "Intercom integration for Claude Code. Search conversations, analyze customer support patterns, look up contacts and companies, and install the Intercom Messenger. Connect your Intercom workspace to get real-time insights from customer data."
updated: 2026-12-28
---

# Intercom

Intercom integration for Claude Code. Search conversations, analyze customer support patterns, look up contacts and companies, and install the Intercom Messenger. Connect your Intercom workspace to get real-time insights from customer data.

[Add to Claude](https://claude.ai/plugins/id/74e71b2d-56ad-48fc-b1a6-7a10923bfbf6%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install intercom@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Customer support, Contacts and leads, Email and messages, Tickets and tasks
- **Source:** [GitHub](https://github.com/intercom/claude-plugin-external)
- **Listed:** March 2026
- **More info:** [Developer website](https://developers.intercom.com/)

Connect your Intercom workspace to Claude Code for real-time access to customer support data. Search conversations, analyze support patterns, look up contacts and companies, and generate comprehensive customer profiles — all from your terminal. The plugin connects to Intercom's MCP server for read-only access to your workspace data.

The plugin provides three core skills: **Intercom Analysis** automatically activates when you ask questions about your support data, retrieving conversations, identifying recurring themes, and producing pattern reports with prioritized recommendations. **Customer 360** builds full customer profiles by aggregating contact info, conversation history, key themes, and outstanding items into a single view. **Install Messenger** generates production-ready backend and frontend code to add the Intercom chat widget to your app with secure JWT-based identity verification, supporting React, Next.js, Vue, Angular, Node.js, Python, PHP, Ruby, and more.

**How to use:** Ask naturally about your Intercom data and the analysis skill triggers automatically — try prompts like "What are the top support themes this week?" or "Search Intercom for conversations about billing errors." Use `/intercom:customer-360 jane@example.com` to generate a full customer profile, or `/intercom:install-messenger react` to scaffold a secure Messenger integration for your framework of choice.

## What’s included

### Connectors

- **Intercom**: Connects to mcp.intercom.com
  - Plugin URL: `https://mcp.intercom.com/mcp`
  - Sign-in: Required
  - Tools: `search`, `fetch`, `search_conversations`, `get_conversation`, `search_contacts`, `get_contact`

### Skills

- **customer-360**: Build a comprehensive customer profile from Intercom data, including conversation history, account context, and interaction timeline. Use when the user asks to "look up a customer", "customer profile"…
- **install-cli**: Install and authenticate the Intercom CLI (\`@intercom/cli\`) — a command-line tool for managing Intercom workspaces, designed for both human operators and AI agents. Use when the user asks to "install…
- **install-messenger**: Install the Intercom Messenger on a website or web application with secure JWT-based identity verification. Generates backend and frontend code for React, Next.js, Vue.js, Angular, Ember, and plain Ja…
- **intercom-analysis**: Analyze Intercom conversations to identify support patterns, investigate customer issues, and look up contacts and companies. Use when the user asks to "analyze conversations", "find support patterns"…
