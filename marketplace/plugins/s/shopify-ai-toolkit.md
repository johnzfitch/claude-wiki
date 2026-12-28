---
title: "Shopify AI Toolkit"
source_url: https://claude.com/marketplace/plugins/shopify-ai-toolkit
description: "Meet your AI thinking partner. Tackle complex problems, analyze data, write code, and collaborate on challenging projects."
updated: 2026-12-28
---

# Shopify AI Toolkit

[Add to Claude](https://claude.ai/plugins/id/b99a04ad-a23e-4004-b6ac-8245592701cb%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install shopify-ai-toolkit@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Retail and e-commerce, APIs, Code
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/shopify/shopify-ai-toolkit)
- **Listed:** April 2026

Shopify's AI Toolkit provides 18 development skills for building on the Shopify platform, covering documentation search, API schema access, GraphQL and Liquid code validation, Hydrogen storefronts, Polaris UI extensions, store management via CLI, and onboarding guidance for both developers and merchants.

## What’s included

### Skills

- **shopify-admin**: Write or explain \*\*Admin GraphQL\*\* queries and mutations for apps and integrations that extend the Shopify admin. Use when the user wants to \*\*understand, design, or generate\*\* the operation itself—ev…
- **shopify-app-pricing**: Merchant product subscriptions such as selling plans and subscription contracts use Admin, not App Pricing. For app monetization, MUST be used first for a new public app with pricing plans, paid tiers…
- **shopify-app-store-review**: Run a pre-submission compliance check against your Shopify app's codebase. Reviews App Store requirements and surfaces likely issues before you submit for official review.
- **shopify-custom-data**: MUST be used first when prompts mention Metafields or Metaobjects. Use Metafields and Metaobjects to model and store custom data for your app. Metafields extend built-in Shopify data types like produc…
- **shopify-customer**: The Customer Account API allows customers to access their own data including orders, payment methods, and addresses.
- **shopify-dev**: Search Shopify developer documentation across all APIs. Use only when no API-specific skill applies.
- **shopify-functions**: Shopify Functions allow developers to customize the backend logic that powers parts of Shopify. Available APIs: Discount, Cart and Checkout Validation, Cart Transform, Pickup Point Delivery Option Gen…
- **shopify-hydrogen**: Hydrogen storefront implementation cookbooks. Some of the available recipes are: B2B Commerce, Bundles, Combined Listings, Custom Cart Method, Dynamic Content with Metaobjects, Express Server, Google…
- **shopify-liquid**: Liquid is an open-source templating language created by Shopify. It is the backbone of Shopify themes and is used to load dynamic content on storefronts. Keywords: liquid, theme, shopify-theme, liquid…
- **shopify-onboarding-dev**: Get started building on Shopify. Use when a developer asks to build an app, build a theme, create a dev store, set up a partner account, scaffold a project, or get started developing for Shopify — inc…
- **shopify-onboarding-merchant**: Set up a Shopify store. Use whenever someone asks to make, build, open, or set up a store or shop that sells something (e.g. "make me a store that sells pet supplies"), even without saying Shopify: th…
- **shopify-partner**: The Partner API lets you programmatically access data about your Partner Dashboard, including your apps, themes, and affiliate referrals.
- **shopify-payments-apps**: The Payments Apps API enables payment providers to integrate their payment solutions with Shopify's checkout.
- **shopify-polaris-admin-extensions**: Add custom actions and blocks from your app at contextually relevant spots throughout the Shopify Admin. Covers the Intents API (\`shopify.intents.invoke\`) for launching native workflows from an extens…
- **shopify-polaris-app-home**: Build your app's primary user interface embedded in the Shopify admin. Covers the Intents API (\`shopify.intents.invoke\`) for launching native workflows from App Home. If the prompt just mentions \`Pola…
- **shopify-polaris-checkout-extensions**: Build custom functionality that merchants can install at defined points in the checkout flow, including product information, shipping, payment, order summary, and Shop Pay. Checkout UI Extensions also…
- **shopify-polaris-customer-account-extensions**: Build custom functionality that merchants can install at defined points on the Order index, Order status, and Profile pages in customer accounts. Customer Account UI Extensions also supports scaffoldi…
- **shopify-pos-ui**: Build retail point-of-sale applications using Shopify's POS UI components. These components provide a consistent and familiar interface for POS applications. POS UI Extensions also supports scaffoldin…
- **shopify-shopifyql**: Answer a merchant's \*\*analytics and reporting\*\* questions with \*\*ShopifyQL\*\* — Shopify's query language for aggregated store metrics that the Admin GraphQL API cannot compute. Choose this (not \`admin\`…
- **shopify-storefront-graphql**: Use for custom storefronts requiring direct GraphQL queries/mutations for data fetching and cart operations. Choose this when you need full control over data fetching and rendering your own UI. NOT fo…
- **shopify-use-shopify-cli**: Choose when the user needs \*\*Shopify CLI\*\* to run or fix something now: validate app or extension config on disk (\`shopify.app.toml\`, \`shopify.app.\<name>.toml\`, \`shopify.extension.toml\`); run or troub…
- **ucp**: Use when the user wants to use the UCP CLI to find, compare, buy, or track products from online merchants, or to set up and troubleshoot the local UCP profile required for merchant-scoped operations.

### Hooks

- **PostToolUse**: Runs after a tool call
- **UserPromptSubmit**: Runs when a prompt is submitted
