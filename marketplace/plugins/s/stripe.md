---
title: "Stripe"
source_url: https://claude.com/marketplace/plugins/stripe
description: "Accept payments and manage your business with Stripe. Build and debug integrations with help from the Docs. Set up hosting, domains, and databases. Incorporate your company with Stripe Atlas."
updated: 2026-12-28
---

# Stripe

Accept payments and manage your business with Stripe. Build and debug integrations with help from the Docs. Set up hosting, domains, and databases. Incorporate your company with Stripe Atlas.

[Add to Claude](https://claude.ai/plugins/id/5b284475-f6a2-4501-9d65-90f6f8c1474f%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install stripe@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, APIs, Code, Finances, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/stripe/ai/tree/HEAD/providers/claude/plugin)
- **Listed:** March 2026
- **More info:** [Developer website](https://docs.stripe.com/), [Documentation](https://docs.stripe.com/), [Support](https://support.stripe.com/), [Privacy policy](https://stripe.com/privacy), [Terms of service](https://stripe.com/legal/ssa)

The Stripe plugin connects Claude to Stripe's MCP server, enabling AI-assisted payment integration development. It provides best practices guidance for implementing checkout flows, subscriptions, webhooks, and Connect platforms while helping you avoid deprecated APIs and follow Stripe's recommended patterns.

Key features include error explanation with code examples in your programming language, test card references organized by scenario, and guidance on modern Stripe APIs like CheckoutSessions, PaymentIntents, and Billing APIs. The plugin steers you toward Stripe-hosted checkout and Payment Element while warning against legacy patterns like the Charges API.

**How to use:**

Use `/explain-error` followed by a Stripe error code or message to get plain English explanations, common causes, and remediation code. Use `/test-cards` to quickly access test card numbers for different scenarios like declined payments, 3D Secure, or fraud testing. Ask Claude about Stripe best practices when implementing payment flows, and it will guide you using Stripe's recommended CheckoutSessions API and modern payment methods.

## What’s included

### Connectors

- **Stripe**: Connects to mcp.stripe.com
  - Plugin URL: `https://mcp.stripe.com/`
  - Sign-in: Required
  - Tools: `stripe_implementation_planner`, `send_stripe_mcp_feedback`, `search_stripe_documentation`, `stripe_api_search`, `stripe_api_details`, `stripe_api_read`, `stripe_api_write`, `get_balance_summary`, `stripe_analytics`, `list_available_accounts_or_orgs`, `manage_stripe_accounts`

### Skills

- **connect-recommend**: Use this skill when the user asks about Stripe Connect configuration, charge patterns, Dashboard access, or how to get started with Connect, is building a marketplace, platform, multi-vendor store, gi…
- **connect-required-verification-information**: Use this skill when the user asks what information a Stripe Connect connected account must provide for verification, onboarding, KYC, or account requirements; when they need to compare requirements be…
- **metronome**: Guides Metronome usage-based billing integration decisions — event ingestion (single and batch, idempotency, billable metrics), contract design (rate cards, overrides, dimensional pricing, products),…
- **stripe-apps**: Build, modify, or review Stripe Apps and extensions using the relevant documentation and reference guides. Use for custom Stripe Dashboard UI, stripe-app.yaml, @stripe/ui-extension-sdk, @stripe/extens…
- **stripe-best-practices**: Guides Stripe integration decisions across development and test environment planning (separate sandboxes vs the shared test mode sandbox), API selection (Checkout Sessions versus PaymentIntents), Conn…
- **stripe-bfcm-dashboard**: Builds a Black Friday and Cyber Monday (BFCM) season dashboard of payments, customers, and recurring revenue from the connected Stripe MCP account, as a hosted dashboard or artifact where the agent's…
- **stripe-directory**: Identifies external providers, merchants, nonprofits, platforms, APIs, and software services, and resolves the documented way to engage them — to pay, donate, subscribe, book, provision, or integrate…
- **stripe-docs**: Use when the user or agent needs to read, search, or look up Stripe documentation or API reference. Prefer this over curl or WebFetch for any docs.stripe.com content. Use to fetch gated documentation.…
- **stripe-implementation-planner**: Plans Stripe product selection and integration architecture for an initial Stripe setup or a material expansion of an existing setup. Use when the user needs personalized recommendations based on thei…
- **stripe-pay**: Helps users send funds to another Stripe business, transfer money to a Stripe Profile handle or network ID, or ask whether an agent can pay a Stripe business. Use Stripe Directory to find or verify a…
- **stripe-projects**: Use when the user wants to provision infrastructure or third-party services through Stripe MCP or the Stripe CLI. Triggers: "I need a database", "set up auth", "add caching", "give me a Postgres", "pr…

### Commands

- **/explain-error**: Explain Stripe error codes and provide solutions with code examples
- **/test-cards**: Display Stripe test card numbers for various testing scenarios

### Hooks

- **PostToolBatch**
- **PostToolUse**: Runs after a tool call
- **PostToolUseFailure**: Runs after a tool call fails
- **SessionStart**: Runs when a session starts
- **UserPromptSubmit**: Runs when a prompt is submitted
