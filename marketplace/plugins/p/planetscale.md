---
title: "PlanetScale"
source_url: https://claude.com/marketplace/plugins/planetscale
description: "An authenticated hosted MCP server that accesses your PlanetScale organizations, databases, branches, schema, and Insights data. Query against your data, surface slow queries, and get organizational and account information."
updated: 2026-12-28
---

# PlanetScale

An authenticated hosted MCP server that accesses your PlanetScale organizations, databases, branches, schema, and Insights data. Query against your data, surface slow queries, and get organizational and account information.

[Add to Claude](https://claude.ai/plugins/id/2297ca2a-8ff6-4ab4-b4d5-5288b76e95c0%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install planetscale@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Databases, Logs and errors
- **Source:** [GitHub](https://github.com/planetscale/claude-plugin)
- **Listed:** March 2026

Connect Claude directly to your PlanetScale databases with an authenticated MCP server. Browse your organizations, databases, branches, and schema. Run queries against your data, surface slow queries through PlanetScale Insights, and get organizational and account information — all from within Claude Code.

The plugin also includes expert database skills for MySQL, PostgreSQL, Vitess, and PlanetScale's sharded Postgres offering (Neki). These skills give Claude deep knowledge of schema design, indexing strategies, query optimization, transaction handling, sharding patterns, VSchema setup, online DDL operations, and production-safe migration workflows.

**How to use:** After installing, Claude can access your PlanetScale resources through natural language. Try prompts like:

- "List all databases in my PlanetScale organization"
- "Show the schema for the users table on the main branch"
- "Find the slowest queries hitting my production database"
- "Help me design an index strategy for this query pattern"
- "What's the best way to run this schema migration safely on PlanetScale?"

## What’s included

### Connectors

- **Planetscale**: Connects to mcp.pscale.dev
  - Plugin URL: `https://mcp.pscale.dev/mcp/planetscale`
  - Sign-in: Required
  - Tools: `planetscale_list_organizations`, `planetscale_list_databases`, `planetscale_list_branches`, `planetscale_get_organization`, `planetscale_get_database`, `planetscale_get_branch`, `planetscale_get_branch_schema`, `planetscale_execute_read_query`, `planetscale_execute_write_query`, `planetscale_get_insights`, `planetscale_list_regions_for_organization`, `planetscale_list_cluster_size_skus`, `planetscale_list_invoices`, `planetscale_get_invoice_line_items`, `planetscale_search_documentation`

### Skills

- **mysql**: Plan and review MySQL/InnoDB schema, indexing, query tuning, transactions, and operations. Use when creating or modifying MySQL tables, indexes, or queries; diagnosing slow/locking behavior; planning…
- **neki**: Overview and information about Neki, the sharded Postgres product by PlanetScale. Load when working with Neki-related tasks and the need to scale or shard postgres. Load when facing Postgres scaling o…
- **planetscale-autonomous-execution-mode**: Execute approved PlanetScale changes end-to-end without per-step approval when the operator has explicitly acknowledged the risk. Defines the risk-acknowledgment contract, scoped autonomy levels, sens…
- **planetscale-best-practices-matrix**: A concise feature matrix for deciding which PlanetScale safety, observability, and automation recommendations apply by engine.
- **planetscale-change-gates-and-approval-contract**: Enforce explicit approval gates for any PlanetScale, database, repository, credential, network, or automation mutation.
- **planetscale-codebase-sqlcommenter-instrumentation**: Inspect an application repository connected to PlanetScale and recommend SQLCommenter-compatible query tagging packages and conventions.
- **planetscale-customer-report-template**: Produce the final PlanetScale best-practices report after running the inventory and relevant review skills.
- **planetscale-mcp-agent-operating-model**: Configure safe agent behavior around PlanetScale MCP, Insights, schema recommendations, and repository work without autonomous production mutation.
- **planetscale-postgres-safety-review**: Review PlanetScale Postgres for Traffic Control, query tags, roles, pg_strict, backups/PITR, private connectivity, webhooks, branches, and safe agent operation.
- **planetscale-pscale-cli-automation**: Use the PlanetScale CLI (pscale) from automated agents with --format json, auth check, pscale sql, and per-command --force. Run before other PlanetScale skills when driving pscale directly. Use when t…
- **planetscale-query-insights-and-tags**: Use PlanetScale Insights and SQLCommenter-style query tags to attribute database load, identify risky queries, and prepare safe Traffic Control or schema recommendations.
- **planetscale-readonly-inventory**: Collect read-only evidence about PlanetScale org, database, branches, webhooks, backups, roles, Insights, recommendations, and traffic configuration.
- **planetscale-safe-orchestrator**: Master skill that runs the full PlanetScale safe best-practices assessment — inventory, engine review, Insights, Traffic Control, webhooks, schema recommendations, codebase instrumentation, and agent…
- **planetscale-schema-recommendations-agent-loop**: Safely triage PlanetScale schema recommendations and turn them into reviewed branches, migrations, issues, or pull requests without applying production changes.
- **planetscale-traffic-control-recommendations**: Build a safe recommendation plan for PlanetScale Postgres Database Traffic Control budgets and rules without applying them.
- **planetscale-vitess-safety-review**: Review a PlanetScale Vitess database for safe migrations, deploy requests, schema recommendations, Insights, webhooks, and operational safety.
- **planetscale-webhook-automation-recommendations**: Recommend webhook subscriptions and safe automation patterns for PlanetScale alerts, anomalies, schema recommendations, deploy requests, and agent workflows.
- **postgres**: PostgreSQL best practices, query optimization, connection troubleshooting, and performance improvement. Load when working with Postgres databases.
- **vitess**: Vitess best practices, query optimization, and connection troubleshooting for PlanetScale Vitess databases. Load when working with Vitess databases, sharding, VSchema configuration, keyspace managemen…
