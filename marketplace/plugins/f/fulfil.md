---
title: "Fulfil"
source_url: https://claude.com/marketplace/plugins/fulfil
description: "Ask questions and get work done in Fulfil, the ERP for growing e-commerce brands: orders, inventory, fulfillment, EDI and accounting."
updated: 2026-12-28
---

# Fulfil

Ask questions and get work done in Fulfil, the ERP for growing e-commerce brands: orders, inventory, fulfillment, EDI and accounting.

[Add to Claude](https://claude.ai/directory/a6ff4803-bdd8-4ded-a462-f3487a8061e5)

- **Developer tier:** Verified
- **Categories:** Commerce & shopping, Data & analytics, Productivity
- **Made by:** [Fulfil](https://www.fulfil.io/)
- **Sign-in:** Required
- **Listed:** August 2026
- **More info:** [Documentation](https://docs.fulfil.io/), [Support](mailto:help@fulfil.io), [Privacy policy](https://www.fulfil.io/privacy-policy/)

Fulfil is the ERP for growing e-commerce brands. Orders from Shopify, marketplaces, wholesale and retail, inventory across warehouses, fulfillment, EDI, purchasing and accounting run in one system, so the operational record and the financial record are the same record.

This connector lets Claude work from those records. Some of what you can ask:

• Inventory: "How many units of SKU-1042 are on hand in each warehouse, and how many are already allocated?"

• Orders: "Why hasn't order SO-8891 shipped?"

• Purchasing: "Which purchase orders are past their expected delivery date?"

• Reports: "Run the inventory valuation report as of month end and summarize the biggest movers." Claude can run any built-in Fulfil report and page through long results.

• Analysis: read-only SQL against the data warehouse for questions the standard reports don't answer, like gross margin by channel over the last four quarters.

• Integrations: model schemas and REST and JSON-RPC API docs, so Claude can help write and debug integrations against your own instance.

Claude can also do the work. It can confirm a sale, create or update a record, or move a document through its workflow. Writes follow the same permissions and workflow rules as the Fulfil app.

Access is scoped to the person asking. Each request runs as the signed-in user over OAuth, with that user's permissions, model access and record rules. Claude can't see or change anything that user couldn't already see or change in Fulfil.

Each merchant connects to their own Fulfil subdomain.

## Tools

`discover_tables`, `execute_report`, `fetch`, `get_model_jsonrpc_api_docs`, `get_model_rest_api_docs`, `get_model_schema`, `get_report_page`, `get_report_schema`, `get_table_schema`, `list_models`, `list_reports`, `query_data_warehouse`, `rpc`, `search`, `search_fulfil_docs`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
