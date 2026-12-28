---
title: "SumUp"
source_url: https://claude.com/marketplace/plugins/sumup
description: "Skills for SumUp payment integrations across terminal and online checkout flows"
updated: 2026-12-28
---

# SumUp

Skills for SumUp payment integrations across terminal and online checkout flows

[Add to Claude](https://claude.ai/plugins/id/d9095596-5e71-4845-9fec-280e6b2b8bd2%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install sumup@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, APIs, Code
- **Source:** [GitHub](https://github.com/sumup/sumup-skills)
- **Listed:** March 2026
- **More info:** [Developer website](https://developer.sumup.com/), [Privacy policy](https://www.sumup.com/privacy/)

Integrate SumUp payment processing into your apps with guided implementation across terminal and online checkout flows. This plugin provides a comprehensive decision framework that helps you choose the right integration path — whether you're building in-person POS apps with card readers, embedding online checkout widgets, or orchestrating payments server-side via API. It connects to SumUp's MCP server for live API access and bundles detailed reference documentation for 18 integration types including server SDKs (Node.js, Python, Go, Java, PHP, Rust, .NET), terminal solutions (Android Reader SDK, iOS Terminal SDK, Tap to Pay, Cloud API, Payment Switch), and online options (Checkout Widget, Checkouts API, React Native SDK, Swift Checkout SDK, webhooks, and alternative payment methods).

The plugin enforces SumUp's security best practices throughout development — keeping API keys server-side, preventing raw card data handling, ensuring server-to-server checkout creation, and requiring unique transaction references for duplicate prevention. Every implementation includes failure handling strategies and validation test plans.

How to use: Ask Claude to help you build a SumUp integration. For example, try "Integrate SumUp card payments into my Android POS app", "Add SumUp online checkout to my e-commerce site", "Set up SumUp Cloud API to control a Solo card reader remotely", or "Add SumUp payment processing to my Node.js backend". The plugin will identify the right integration path, walk you through the implementation end-to-end, and provide endpoint specifications with retry and error handling.

## What’s included

### Connectors

- **SumUp**: Connects to mcp.sumup.com

### Skills

- **sumup**: Implement or modify SumUp payment integrations using Hosted Checkout, Card Widget, Checkouts API, saved cards, React Native Checkout, terminal SDKs, Tap to Pay, or Cloud API. Use for integration code…
- **sumup-best-practices**: Choose a SumUp integration and credential model, or review its payment security. Use for Hosted Checkout vs Card Widget, reader SDK vs Cloud API, API key vs OAuth, and public vs secret key decisions.
- **sumup-debug**: Diagnose and fix failing SumUp payment integrations, including checkout errors, callback verification, widget mounting, merchant or currency mismatches, missing scopes, affiliate setup, and uncertain…
- **sumup-mcp**: Configure, authenticate, troubleshoot, or use the SumUp MCP server at mcp.sumup.com. Use for MCP client setup, missing tools, OAuth connection failures, merchant account queries, and SumUp documentati…
- **sumup-testing**: Set up SumUp sandbox merchants, choose online test cards or terminal simulation amounts, test saved-card tokenization, and design or run payment-flow regression checks. Use for requested test setup, s…
- **upgrade-sumup**: Upgrade SumUp server or mobile SDKs, migrate deprecated endpoints, and assess release compatibility. Use for dependency bumps or migrations involving @sumup/sdk, Go, Python, PHP, Java, Rust, .NET, rea…
