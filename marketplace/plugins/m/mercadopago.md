---
title: "Mercado Pago"
source_url: https://claude.com/marketplace/plugins/mercadopago
description: "Mercado Pago integration toolkit for Claude Code. One agent routes to four skills: mp-integrate (wizard for Checkout Pro, Checkout API, Bricks, QR Code, Point, Subscriptions, Marketplace, Wallet Connect, Payouts, and SmartApps — plus migration of legacy Instore integrations to the Orders API), mp-webhooks (HMAC-validated receiver scaffold and diagnostics), mp-test-setup (test users, credentials…"
updated: 2026-12-28
---

# Mercado Pago

Mercado Pago integration toolkit for Claude Code. One agent routes to four skills: mp-integrate (wizard for Checkout Pro, Checkout API, Bricks, QR Code, Point, Subscriptions, Marketplace, Wallet Connect, Payouts, and SmartApps — plus migration of legacy Instore integrations to the Orders API), mp-webhooks (HMAC-validated receiver scaffold and diagnostics), mp-test-setup (test users, credentials, and test cards), and mp-review (quality and security checks). Scaffolding works offline where possibl

[Add to Claude](https://claude.ai/plugins/id/45df3b04-ffc2-4124-9788-3812130235c1%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install mercadopago@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Financial services, APIs, Code
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/mercadopago/mercadopago-claude-marketplace/tree/HEAD/plugins/mercadopago)
- **Listed:** May 2026

Mercado Pago full-product integration toolkit. Covers online checkout (Pro, Bricks, API), in-store (QR, Point), subscriptions, marketplace, wallet, money-out, security (3DS, PCI), reporting, SDKs, and specialized integrations. Hybrid architecture: 13 skills provide stable integration intelligence, MCP provides live API data.

## What’s included

### Connectors

- **MCP**: Connects to mcp.mercadopago.com

### Skills

- **mp-integrate**: Wizard that scaffolds a complete Mercado Pago integration from official and bundled sources, using MCP only for selected account actions or documentation gaps. Use whenever the developer wants to add…
- **mp-review**: Review a Mercado Pago integration with a local cross-cutting security checklist and official MCP quality tools on demand. Use after the integration is in place, or when /mp-review is invoked.
- **mp-test-setup**: Create test users and add funds to them for Mercado Pago testing. Wraps create_test_user and add_money_test_user from the MCP. Clarifies that credentials come in APP_USR- (Orders API, Checkout Pro, Po…
- **mp-webhooks**: Configure and validate Mercado Pago webhooks. Wraps the MCP webhook tools (save_webhook, notifications_history) and provides the HMAC-SHA256 signature validation pattern that every receiver must imple…

### Commands

- **/mp-connect**: Verify or manually trigger Mercado Pago MCP authentication
- **/mp-integrate**: Scaffold a Mercado Pago integration via the mp-integrate wizard. Supports Checkout Pro, Checkout API, Bricks, QR, Point, Subscriptions, Marketplace, Wallet Connect, Payouts, and SmartApps. Also migrat…
- **/mp-review**: Review a Mercado Pago integration with a local security checklist and, when requested, the official quality checklist from MCP.
- **/mp-test-cards**: Returns test card numbers for a given country. No MCP authentication required.

### Agents

- **mp-integration-expert**: Use when implementing, reviewing, or debugging any Mercado Pago payment integration. Routes requests to one of four skills, supports offline scaffolding and local checks, and connects to MCP only imme…

### Hooks

- **PreToolUse**: Runs before a tool call
- **UserPromptSubmit**: Runs when a prompt is submitted
