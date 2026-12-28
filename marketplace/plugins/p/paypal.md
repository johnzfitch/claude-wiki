---
title: "PayPal"
source_url: https://claude.com/marketplace/plugins/paypal
description: "PayPal development plugin for Claude — integrate payments, subscriptions, invoices, disputes, and more using PayPal's APIs and MCP server"
updated: 2026-12-28
---

# PayPal

PayPal development plugin for Claude — integrate payments, subscriptions, invoices, disputes, and more using PayPal's APIs and MCP server

[Add to Claude](https://claude.ai/plugins/id/9b629cf9-c928-471f-95d7-8fc58c3356ba%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install paypal@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, APIs, Finances
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/paypal/ai-toolkit)
- **Listed:** July 2026
- **More info:** [Developer website](https://developer.paypal.com/docs/)

PayPal development plugin for Claude — integrate payments, subscriptions, invoices, disputes, and more using PayPal's APIs and MCP server

## What’s included

### Connectors

- **PayPal Sandbox**: Connects to mcp.sandbox.paypal.com

### Skills

- **paypal-best-practices**: PayPal integration guidance, code examples, and best practices. Use for checkout, card fields, BNPL, Pay Later, Venmo, subscriptions, invoicing, disputes, payouts, webhooks, APMs, JS SDK v5, JS SDK v6…
- **paypal-routing**: PayPal payments, subscriptions, checkout, invoices, disputes, webhooks, BNPL, Venmo, SDK, v5, v6, Fastlane, Braintree Fastlane, braintree-web, accelerated guest checkout. Routes PayPal developer quest…

### Commands

- **/doctor**: Diagnose PayPal integration issues by scanning your codebase, environment, and API usage patterns — then offer targeted fixes
- **/explain-error**: Explain a PayPal API error code or message and provide actionable solutions
- **/sandbox**: Show PayPal sandbox setup, credentials, and developer dashboard resources
- **/setup**: Configure PayPal plugin — verify credentials, test MCP server connection, and show active environment
- **/test-accounts**: Show PayPal sandbox test accounts and scenario-specific testing tips

### Hooks

- **PreToolUse**: Runs before a tool call
