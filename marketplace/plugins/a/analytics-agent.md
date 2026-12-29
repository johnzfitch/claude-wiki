---
title: "Analytics Agent"
source_url: https://claude.com/marketplace/plugins/analytics-agent
description: "Ask a question about your data in plain English. Get the number, how it's calculated, and what it's based on. It looks for the rule your team already uses: in your dashboards, models and SQL files, and in past queries if you agree. Works with Snowflake, Databricks, BigQuery and other warehouses and databases your AI tool can query, and with Excel, CSV and SQLite files. It only sends SELECT…"
updated: 2026-12-29
---

# Analytics Agent

Ask a question about your data in plain English. Get the number, how it's calculated, and what it's based on. It looks for the rule your team already uses: in your dashboards, models and SQL files, and in past queries if you agree. Works with Snowflake, Databricks, BigQuery and other warehouses and databases your AI tool can query, and with Excel, CSV and SQLite files. It only sends SELECT statements.

[Add to Claude](https://claude.ai/plugins/id/d8d76992-a69e-4fd4-a8e7-445d72d7f5d7%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Atlan
- **Categories:** Data, Databases, Files and documents
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/atlan-oss/analytics-agent)
- **Listed:** December 2026
- **More info:** [Developer website](https://github.com/atlan-oss/analytics-agent), [Documentation](https://github.com/atlan-oss/analytics-agent/blob/stable/README.md), [Support](https://github.com/atlan-oss/analytics-agent/issues), [Privacy policy](https://github.com/atlan-oss/analytics-agent/blob/stable/PRIVACY.md)

## What’s included

### Connectors

- **Atlan Trident**: Connects to api.atlan.com

### Skills

- **ask**: Get a number from data and show how it's calculated, as a card. Use when a question needs a number from a warehouse, database, CSV, Excel or SQLite file: totals, rates, trends, 'how do we calculate th…

### Hooks

- **PostToolUse**: Runs after a tool call
- **PostToolUseFailure**: Runs after a tool call fails
- **SessionEnd**: Runs when a session ends
- **UserPromptExpansion**
