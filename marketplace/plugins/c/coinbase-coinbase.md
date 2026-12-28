---
title: "Coinbase"
source_url: https://claude.com/marketplace/plugins/coinbase-coinbase
description: "Read-only Coinbase MCP access to market data, authorized balances and holdings, and order history."
updated: 2026-12-28
---

# Coinbase

Read-only Coinbase MCP access to market data, authorized balances and holdings, and order history.

[Add to Claude](https://claude.ai/plugins/id/a9930702-0085-4830-a47c-a5dda588016e%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Coinbase
- **Categories:** Money and personal finance, Financial services, APIs, Finances
- **Source:** [GitHub](https://github.com/coinbase/agents/tree/HEAD/src/plugins/claude)
- **Listed:** December 2026
- **More info:** [Developer website](https://docs.cdp.coinbase.com/ai-agents/coinbase-for-agents/coinbase-mcp), [Documentation](https://docs.cdp.coinbase.com/ai-agents/coinbase-for-agents/coinbase-mcp), [Support](https://help.coinbase.com/en), [Privacy policy](https://www.coinbase.com/legal/privacy), [Terms of service](https://www.coinbase.com/legal/user_agreement/united_states)

## What’s included

### Connectors

- **Coinbase**: Connects to agents.coinbase.com
  - Plugin URL: `https://agents.coinbase.com/mcp/claude`
  - Sign-in: Required
  - Tools: `coinbase_agent_controls_get`, `coinbase_balance`, `coinbase_fees`, `coinbase_orders_fills`, `coinbase_orders_get`, `coinbase_orders_list`, `coinbase_portfolios_get`, `coinbase_portfolios_list`, `coinbase_products_best_bid_ask`, `coinbase_products_book`, `coinbase_products_candles`, `coinbase_products_get`, `coinbase_products_list`, `coinbase_products_ticker`

### Skills

- **coinbase**: Find the right Coinbase product and load its workflows. Start here for Coinbase setup, product selection, or requests that could use more than one product. Product-specific skills handle connections,…
- **coinbase-mcp**: Connect hosted Coinbase MCP through native OAuth, verify access, and use the tools exposed by the selected client for market data, portfolios, orders, and other supported workflows. Use for MCP authen…
