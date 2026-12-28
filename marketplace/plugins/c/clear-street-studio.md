---
title: "Clear Street Studio"
source_url: https://claude.com/marketplace/plugins/clear-street-studio
description: "Query your Clear Street Studio portfolio in Claude: holdings, positions, orders, trades, and P&L and more."
updated: 2026-12-28
---

# Clear Street Studio

Query your Clear Street Studio portfolio in Claude: holdings, positions, orders, trades, and P&L and more.

[Add to Claude](https://claude.ai/directory/d8121157-d655-4277-8c51-45e8f50b6418)

- **Developer tier:** Verified
- **Categories:** Data & analytics, Financial services
- **Made by:** [Clear Street Technologies LLC](https://clearstreet.io/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.clearstreet.io/v1/studio/toolsets/public-api-read`
- **Listed:** November 2026
- **More info:** [Documentation](https://docs.clearstreet.io/studio/docs/mcp-server), [Support](mailto:studiosupport@clearstreet.io), [Privacy policy](https://www.clearstreet.io/legal/privacy-notice)

Clear Street Studio connects Claude to your Clear Street accounts, so you can ask questions about your portfolio and activity in plain language instead of pulling reports.

What you can do

\- Holdings and P&L: view custodial holdings, real-time holdings and P&L summaries across your accounts.

\- Positions, orders and trades: look up positions, orders and executions, including event contracts and digital asset orders.

\- Account activity: search activity for an account or a legal entity over a date range.

\- Securities lending: check locate orders, available inventory and the easy-to-borrow list.

\- Reference data: list the accounts and entities you have access to.

Example prompts

\- "What are my largest positions across all accounts today?"

\- "Show me yesterday's filled orders in account ABC123."

\- "Summarize P&L for my entity this month."

\- "Is TSLA on the easy-to-borrow list, and what locates do I have open?"

Access and security

The connector is read-only. It can't place orders, move cash or change your accounts. You sign in with your existing Clear Street Studio login, and Claude only sees the accounts and data your Studio permissions allow. Every request is checked against your entitlements by Clear Street's own services.

Requirements

You need a Clear Street Studio login with AI connector access enabled. To turn it on, contact your Clear Street representative.

## Tools

`studio-public-api.create_regt_margin_simulation`, `studio-public-api.fetch_account_activity`, `studio-public-api.fetch_account_real_time_activity`, `studio-public-api.fetch_entity_activity`, `studio-public-api.fetch_entity_real_time_activity`, `studio-public-api.get_account`, `studio-public-api.get_account_pnl_summary`, `studio-public-api.get_digital_asset_order`, `studio-public-api.get_digital_asset_trade`, `studio-public-api.get_election`, `studio-public-api.get_election_withdrawal`, `studio-public-api.get_entity`, `studio-public-api.get_entity_pnl_summary`, `studio-public-api.get_event_contract_cash_balance`, `studio-public-api.get_event_contract_order`, `studio-public-api.get_event_contract_trade`, `studio-public-api.get_inventory`, `studio-public-api.get_locate_order`, `studio-public-api.get_market_maker_margin`, `studio-public-api.get_order`, `studio-public-api.get_portfolio_margin`, `studio-public-api.get_portfolio_margin_details`, `studio-public-api.get_position`, `studio-public-api.get_regt_margin`, `studio-public-api.get_regt_margin_simulation`, `studio-public-api.get_report`, `studio-public-api.get_report_download_url`, `studio-public-api.get_trade`, `studio-public-api.get_voluntary_corporate_action`, `studio-public-api.list_account_reports`, `studio-public-api.list_accounts`, `studio-public-api.list_digital_asset_orders`, `studio-public-api.list_digital_asset_trades`, `studio-public-api.list_easy_borrows`, `studio-public-api.list_election_withdrawals`, `studio-public-api.list_elections`, `studio-public-api.list_entities`, `studio-public-api.list_entity_reports`, `studio-public-api.list_event_contract_orders`, `studio-public-api.list_event_contract_positions`, `studio-public-api.list_event_contract_trades`, `studio-public-api.list_holdings`, `studio-public-api.list_locate_orders`, `studio-public-api.list_orders`, `studio-public-api.list_org_reports`, `studio-public-api.list_pnl_details`, `studio-public-api.list_pnl_sums`, `studio-public-api.list_positions`, `studio-public-api.list_real_time_holdings`, `studio-public-api.list_trades`, `studio-public-api.list_voluntary_corporate_actions`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
