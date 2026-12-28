---
title: "ClickHouse Best Practices"
source_url: https://claude.com/marketplace/plugins/clickhouse-best-practices
description: "28 best practice rules for ClickHouse schema design, query optimization, and data ingestion — prioritized by impact"
updated: 2026-12-28
---

# ClickHouse Best Practices

28 best practice rules for ClickHouse schema design, query optimization, and data ingestion — prioritized by impact

[Add to Claude](https://claude.ai/plugins/id/206e4fad-9bc2-424c-b494-624410fef602%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install clickhouse-best-practices@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Databases
- **Source:** [GitHub](https://github.com/clickhouse/agent-skills)
- **Listed:** April 2026
- **More info:** [Developer website](https://clickhouse.ai/)

28 best practice rules for ClickHouse schema design, query optimization, and data ingestion — prioritized by impact

## What’s included

### Skills

- **chdb-datastore**: Use when the user has tabular data (pandas DataFrame, parquet, csv, Arrow, json) and wants to filter, group, aggregate, join, or speed up slow pandas. Provides chDB DataStore — same pandas API, ClickH…
- **chdb-sql**: Use when the user wants to run SQL — especially analytical SQL — on local files (parquet/csv/json), URLs, S3 paths, or remote databases (Postgres, MySQL, MongoDB, ClickHouse Cloud, Iceberg, Delta Lake…
- **clickhouse-architecture-advisor**: MUST USE when designing ClickHouse architectures, selecting between ingestion or modeling patterns, or translating best practices into workload-specific system designs. Complements clickhouse-best-pra…
- **clickhouse-best-practices**: MUST USE when reviewing ClickHouse schemas, queries, or configurations. Contains 31 rules that MUST be checked before providing recommendations. Always read relevant rule files and cite specific rules…
- **clickhouse-js-node-coding**: Write idiomatic application code with the ClickHouse Node.js client (\`@clickhouse/client\`). Use this skill whenever a user is \*building\* against the Node.js client — configuring the client, pinging, i…
- **clickhouse-js-node-rowbinary**: Generate TypeScript/JavaScript code that reads/decodes AND writes/encodes ClickHouse RowBinary streams for the ClickHouse HTTP server. Use this skill whenever a user wants to parse or produce \`RowBina…
- **clickhouse-js-node-troubleshooting**: Troubleshoot and resolve common issues with the ClickHouse Node.js client (@clickhouse/client). Use this skill whenever a user reports errors, unexpected behavior, or configuration questions involving…
- **clickhouse-managed-postgres-rca**: MUST USE when investigating performance issues on a ClickHouse-managed Postgres instance. Provides an evidence-based RCA workflow that scrapes the Prometheus endpoint for system signal, pulls per-dige…
- **clickstack-otel-collector**: Use when a user wants to wire an OpenTelemetry collector into a Managed ClickStack service on ClickHouse Cloud, either by deploying a new local collector (Docker run or Docker Compose) or by configuri…
- **infra-clickhouse**: Sets up and manages ClickHouse using the clickhousectl CLI — installs and runs a local ClickHouse server for development, and creates managed ClickHouse Cloud services for production (authentication,…
- **infra-postgres**: Sets up and manages Postgres using the clickhousectl CLI — runs a local Docker-backed Postgres for development, and creates and operates managed ClickHouse Cloud Postgres services (connections, TLS, r…
