---
title: "ClickHouse"
source_url: https://claude.com/marketplace/plugins/clickhouse
description: "ClickHouse Claude Code plugin: skills (ClickHouse best practices), rules and MCP."
updated: 2026-12-28
---

# ClickHouse

ClickHouse Claude Code plugin: skills (ClickHouse best practices), rules and MCP.

[Add to Claude](https://claude.ai/plugins/id/b6516e3e-d4b7-4eb6-9eb2-7e6499f5c965%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install clickhouse@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Data, Databases
- **Source:** [GitHub](https://github.com/clickhouse/clickhouse-claude-code-plugin)
- **Listed:** April 2026
- **More info:** [Developer website](https://clickhouse.com/)

Connect Claude to your ClickHouse Cloud databases. Browse organizations, services, databases, and table schemas. Run read-only SQL queries against your data and get instant analytical answers. Monitor service backups, review billing costs, and inspect ClickPipe configurations - all through natural conversation.

## What’s included

### Connectors

- **ClickHouse**: Connects to mcp.clickhouse.cloud
  - Plugin URL: `https://mcp.clickhouse.cloud/mcp`
  - Sign-in: Required
  - Tools: `get_organizations`, `get_organization_details`, `get_services_list`, `get_service_details`, `get_organization_cost`, `run_select_query`, `list_databases`, `list_tables`, `list_service_backups`, `get_service_backup_details`, `get_service_backup_configuration`, `list_clickpipes`, `get_clickpipe`

### Skills

- **clickhouse-best-practices**: MUST USE when reviewing ClickHouse schemas, queries, or configurations. Contains 31 rules that MUST be checked before providing recommendations. Always read relevant rule files and cite specific rules…
- **setup**: Guides users through setting up the ClickHouse MCP server connection bundled with this plugin. Use when the user first installs the plugin or has trouble connecting to ClickHouse.
