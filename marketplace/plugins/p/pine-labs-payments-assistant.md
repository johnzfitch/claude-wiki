---
title: "Pine Labs Payments Assistant"
source_url: https://claude.com/marketplace/plugins/pine-labs-payments-assistant
description: "Query your Pine Labs payments data in plain language — orders, transactions, settlements, subscriptions and success rates, plus integration help for developers."
updated: 2026-12-28
---

# Pine Labs Payments Assistant

Query your Pine Labs payments data in plain language — orders, transactions, settlements, subscriptions and success rates, plus integration help for developers.

[Add to Claude](https://claude.ai/directory/b20c4865-4ef3-4a57-8f8f-7e36f4fe4e89)

- **Developer tier:** Verified
- **Categories:** Finance, Code, Finances, Reference docs
- **Made by:** [Pine Labs](https://www.pinelabs.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.pinelabs.com/mcp`
- **Listed:** August 2026
- **More info:** [Documentation](https://www.pinelabs.com/docs/online-payments), [Support](https://www.pinelabs.com/contact-support), [Privacy policy](https://www.pinelabs.com/privacy-policy)

Pine Labs Payments Assistant connects Claude to your Pine Labs merchant account so you can ask questions about your payments data in plain language and get straight answers — without hopping between dashboards.

Once connected, you can:

Look up orders and transactions — find an order by Pine Labs order ID or your own merchant reference, pull orders and refunds over a date range, or search a transaction by ID, and see full status and payment-method breakdown.

Track settlements — check settlement status, amounts, and which transactions make up a given payout, by UTR or across a date range.

Monitor payment links — retrieve payment link details and current status, individually or as a date-range report.

Manage recurring payments — review subscription plans, subscriptions, and subscription presentations, with filters for status, frequency, amount, and date.

Monitor performance — check your transaction success rate over a recent window.

Ship integrations faster — generate Pine Labs checkout integration code for your stack (Django, Flask, FastAPI, Express, Next.js, or Gin) and pull the right API reference from the live OpenAPI specs.

Built for merchants, finance and operations teams, and developers integrating Pine Labs.

Access uses OAuth — you sign in with your Pine Labs credentials, and Claude can only see data for accounts you authorise. The payments, settlement, subscription, and reporting tools are read-only: they retrieve and explain your data. The integration tools read your project's dependency files to detect your stack and generate code for you to review before applying. No tool in this connector can move funds, issue refunds, or modify your account.

## Tools

`detect_stack`, `get_api_documentation`, `get_bin_details`, `get_merchant_success_rate`, `get_order_details`, `get_payment_link`, `get_plans`, `get_presentation`, `get_settlement`, `get_subscriptions`, `integrate_pinelabs_checkout`, `list_plural_apis`, `search_transaction`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
