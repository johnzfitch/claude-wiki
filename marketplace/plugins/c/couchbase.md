---
title: "Couchbase"
source_url: https://claude.com/marketplace/plugins/couchbase
description: "Official Couchbase plugin (MCP Server + Skills). Connect to a live Couchbase cluster, explore data, write and run SQL++ queries, optimize queries and GSI indexes, and design data models — grounded in your real cluster via the Couchbase MCP server."
updated: 2026-12-28
---

# Couchbase

Official Couchbase plugin (MCP Server + Skills). Connect to a live Couchbase cluster, explore data, write and run SQL++ queries, optimize queries and GSI indexes, and design data models — grounded in your real cluster via the Couchbase MCP server.

[Add to Claude](https://claude.ai/plugins/id/3b0054e1-0a6f-4b63-a8e8-fac5aa545fc9%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, Databases
- **Source:** [GitHub](https://github.com/couchbase-ecosystem/agent-skills)
- **Listed:** June 2026
- **More info:** [Developer website](https://docs.couchbase.com/)

## What’s included

### Connectors

- **Couchbase**: Runs on your computer

### Skills

- **couchbase-data-modeling**: Design document models, choose document boundaries, and pick access patterns for Couchbase — grounded in real cluster data via the MCP server. Use whenever the user asks about document model, schema d…
- **couchbase-mcp-setup**: Guide a user through configuring the Couchbase MCP server in their coding agent. Use this skill when the Couchbase MCP server is installed but its connection fails or the CB\_\* environment variables ar…
- **couchbase-natural-language-querying**: Turn a plain-English data question into a read-only SQL++ query, grounded in the live cluster's schema, sample data, and indexes — then run it and return the results. Use when the user wants to read o…
- **couchbase-query-optimizer**: Diagnose and tune slow Couchbase SQL++ / N1QL queries. Use whenever the user asks about query performance, slow queries, EXPLAIN plans, why an index isn't being used, IntersectScan, PrimaryScan, cover…
