---
title: "Allium"
source_url: https://claude.com/marketplace/plugins/allium
description: "Query blockchain data across 135+ chains with Allium. Search schemas, run SQL, and build Explorer queries, charts, and dashboards."
updated: 2026-12-28
---

# Allium

Query blockchain data across 135+ chains with Allium. Search schemas, run SQL, and build Explorer queries, charts, and dashboards.

[Add to Claude](https://claude.ai/plugins/id/1d748973-43d0-414f-adac-916b6b140ac5%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Data, Financial services, APIs, Databases
- **Source:** [GitHub](https://github.com/allium-labs/allium-claude-plugin)
- **Listed:** September 2026
- **More info:** [Developer website](https://github.com/allium-labs/allium-claude-plugin), [Privacy policy](https://www.allium.so/privacy-policy)

## What’s included

### Connectors

- **Allium**: Connects to mcp.allium.so
  - Plugin URL: `https://mcp.allium.so/`
  - Sign-in: Required
  - Tools: `browse_docs`, `create_explorer_query`, `create_explorer_visual`, `delete_dashboard`, `delete_explorer_query`, `delete_explorer_visual`, `delete_query_schedules`, `get_catalog_metric`, `get_explorer_query`, `get_explorer_visual`, `get_query_run_results`, `get_skill`, `get_terminal_results`, `list_catalog_metrics`, `list_compute_profiles`, `list_explorer_queries`, `list_query_schedules`, `list_skills`, `read_dashboard`, `run_explorer_query`, `run_sql_query`, `search_dashboards`, `search_docs`, `search_schemas`, `search_terminal`, `set_dashboard`, `set_query_schedules`, `share_dashboard`, `share_explorer_query`, `update_explorer_query`

### Skills

- **allium-investigation**: Investigate an onchain entity, protocol, market, or wallet question with Allium. Use when the task needs a defensible analytical answer rather than a one-off lookup: check Terminal for existing covera…
- **bridge-analysis**: Methodology playbook for analyzing cross-chain bridge and messaging-protocol data on Allium — CCTP, LayerZero, Wormhole, Across, canonical/application bridges, and general lock-and-mint flows. Use whe…
- **dashboard-design**: Build and update Allium Explorer dashboards with set_dashboard. Use when the user wants a dashboard created, edited, or laid out from Explorer queries.
- **data-matching**: Match an analytical question to the right Allium table, metric, dashboard, or realtime endpoint. Required when selecting a new data source for a query or analysis: define the intended meaning, compare…
- **dex-analysis**: Methodology playbook for analyzing DEX/AMM trade, liquidity, and pricing data on Allium — Uniswap, PancakeSwap, PumpSwap/Pump.fun, Orca, Pendle, aggregators (0x, 1inch), and perp DEXs like Hyperliquid…
- **explorer-visuals**: Attach charts to Allium Explorer queries. Use when the user wants a chart, graph, pie, table, map, sankey, treemap, or value card on a query result.
- **lending-analysis**: Methodology playbook for analyzing DeFi lending protocol data on Allium — Aave, Morpho, Fluid, Euler, Maple, Compound-style forks, and per-chain lending markets. Use whenever a question touches deposi…
- **product-guide**: Guide to Allium's five core products: Explorer, Datashares, Realtime APIs, Datastreams, and Beam. Explains what each product does, who it's for, and how to choose the right one for a customer's use ca…
- **rwa-analysis**: Methodology playbook for analyzing tokenized real-world assets (RWA) on Allium — tokenized treasuries, money market funds, tokenized equities/pre-IPO stocks, commodities, and private credit. Use whene…
- **sql-optimization**: \*\*Required reading before writing or running any SQL.\*\* Patterns for Snowflake query performance and chain-specific pitfalls. Covers: never querying deprecated tables, default time ranges, partition-p…
- **stablecoin-analysis**: Methodology playbook for analyzing stablecoin volume, supply, holders, and geographic usage on Allium — USDC, USDT, DAI, USDS, RLUSD, USDG, JPYC, and other fiat/crypto/ algorithmic-backed stablecoins.…

### Commands

- **/allium-query**: Answer a blockchain data question with SQL against Allium.

### Agents

- **dashboard-builder**: Use this agent to create or update an Allium Explorer dashboard from queries that already exist. Trigger it whenever the user asks for a dashboard, a report page, or a set of charts laid out together…
- **docs-expert**: Use this agent for questions about Allium itself — what data exists, which table holds it, what a column means, which product to use, what chains are covered, and how the APIs behave. Trigger it befor…
- **sql-expert**: Use this agent to write, debug, or optimize SQL against Allium's blockchain data. Trigger it for anything beyond a single-table lookup — joins, CTEs, window functions, multi-chain logic, USD pricing,…
