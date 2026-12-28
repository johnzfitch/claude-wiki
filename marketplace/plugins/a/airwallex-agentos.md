---
title: "Airwallex AgentOS"
source_url: https://claude.com/marketplace/plugins/airwallex-agentos
description: "Bring Airwallex's global financial infrastructure to Claude. Orchestrate actions across your account in plain language, e.g., set up invoices from a PO, onboard suppliers from invoices, and check current cash position across currencies. AgentOS bundles pre-built finance Skills with MCP servers. A public CLI connects your agent to Airwallex's capabilities."
updated: 2026-12-28
---

# Airwallex AgentOS

Bring Airwallex's global financial infrastructure to Claude. Orchestrate actions across your account in plain language, e.g., set up invoices from a PO, onboard suppliers from invoices, and check current cash position across currencies. AgentOS bundles pre-built finance Skills with MCP servers. A public CLI connects your agent to Airwallex's capabilities.

[Add to Claude](https://claude.ai/plugins/id/a8a99c64-2301-4acf-ab02-7e78df2d600e%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install airwallex-agentos@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Finance, Financial services, Contacts and leads, Finances
- **Source:** [GitHub](https://github.com/airwallex/airwallex-marketplace/tree/HEAD/plugins/airwallex-agentos)
- **Listed:** June 2026
- **More info:** [Developer website](https://www.airwallex.com/docs)

Bring Airwallex's global financial infrastructure to Claude. Orchestrate actions across your account in plain language, e.g., set up invoices from a PO, onboard suppliers from invoices, and check current cash position across currencies. AgentOS bundles pre-built finance Skills with MCP servers. A public CLI connects your agent to Airwallex's capabilities.

## What’s included

### Connectors

- **Airwallex Agentos**: Connects to mcp.airwallex.com
  - Plugin URL: `https://mcp.airwallex.com/mcp`
  - Sign-in: Required
  - Tools: `activate_card`, `add_billing_invoice_line_items`, `create_beneficiary`, `create_billing_coupon`, `create_billing_customer`, `create_billing_invoice`, `create_billing_meter`, `create_billing_price`, `create_billing_product`, `create_billing_subscription`, `create_card`, `create_cardholder`, `create_payment_link`, `delete_billing_invoice_line_items`, `finalize_billing_invoice`, `get_account_balances`, `get_account_details`, `get_beneficiary_schema`, `get_fx_rate`, `list_balance_history`, `list_beneficiaries`, `list_billing_coupons`, `list_billing_customers`, `list_billing_invoice_line_items`, `list_billing_invoices`, `list_billing_meters`, `list_billing_payment_sources`, `list_billing_prices`, `list_billing_products`, `list_billing_subscription_items`, `list_billing_transactions`, `list_cardholders`, `list_cards`, `list_fx_conversion_amendments`, `list_fx_conversions`, `list_global_account_transactions`, `list_global_accounts`, `list_issuing_transactions`, `list_payment_intents`, `list_payment_links`, `list_refunds`, `list_spend_bills`, `list_spend_card_expenses`, `list_spend_vendors`, `list_transfers`, `mark_billing_invoice_as_paid`, `retrieve_billing_customer`, `retrieve_billing_invoice`, `retrieve_billing_transaction`, `retrieve_card`, `retrieve_card_limits`, `retrieve_spend_bill`, `retrieve_spend_vendor`, `search_public_docs`, `submit_tool_feedback`, `update_billing_coupon`, `update_billing_customer`, `update_billing_invoice`, `update_billing_invoice_line_items`, `update_billing_meter`, `update_card`, `update_cardholder`, `verify_beneficiary_account`, `void_billing_invoice`
- **Airwallex Dev**: Connects to mcp.sandbox.airwallex.com

### Skills

- **awx-best-practices**: Fallback Airwallex skill — works with the Airwallex CLI or the Airwallex MCP server. Use ONLY when no dedicated workflow skill matches the task. Covers ad-hoc operations (list, get, update, delete, vo…
- **beneficiary-creation**: Extract bank details from supplier invoices or documents, validate per-country requirements, and create beneficiaries in Airwallex. Use when the user says "set up this supplier", "onboard these vendor…
- **card-provisioning**: Provision virtual or physical corporate cards in Airwallex Issuing — create cardholders, issue cards with spend limits, and manage card spending. Use when the user says "create a card for", "spin up a…
- **contract-to-billing**: Extract billing details from purchase orders, contracts, or quotes, then set up Airwallex Billing by creating invoices and/or subscriptions — matching existing customers, products, and prices to avoid…
- **manage-cashflow**: Multi-currency cash management — balances, receivables, obligations, FX exposure, runway, rebalancing, and indicative FX rates. Use when the user asks about cash position, treasury health, what is owe…
