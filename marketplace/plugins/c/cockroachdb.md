---
title: "CockroachDB"
source_url: https://claude.com/marketplace/plugins/cockroachdb
description: "CockroachDB plugin for Claude Code — explore schemas, write SQL, debug queries, manage clusters"
updated: 2026-12-28
---

# CockroachDB

CockroachDB plugin for Claude Code — explore schemas, write SQL, debug queries, manage clusters

Claude Code:

```
claude plugin install cockroachdb@claude-plugins-official
```

- **Install in:** Claude Code
- **Made by:** [Cockroach Labs](https://www.cockroachlabs.com)
- **Source:** [GitHub](https://github.com/cockroachdb/claude-plugin.git)

Connect Claude Code directly to your CockroachDB clusters for hands-on database work. This plugin provides three core MCP tools — execute SQL, list schemas, and list tables — letting you explore database structure, run queries, and manage data without leaving your coding session. It includes a specialized DBA agent with deep knowledge of CockroachDB distributed SQL internals for diagnosing performance issues, reviewing schema designs, analyzing query plans, and planning multi-region deployments.

The plugin ships with 22+ structured skills across 9 operational domains: onboarding and migrations (MOLT fetch, replicator, and verify), observability and diagnostics (range distribution analysis, statement and transaction fingerprint profiling, live SQL activity triage), operations and lifecycle (cluster provisioning, maintenance, upgrades, health reviews), and security and governance (audit logging, TLS certificates, SSO/SCIM, CMEK encryption, compliance documentation). Built-in safety hooks validate SQL before execution and check SQL files after edits to prevent destructive operations and catch anti-patterns.

**How to use:** Install with `claude plugin install cockroachdb`, then set your connection environment variables (COCKROACHDB_HOST, COCKROACHDB_PORT, COCKROACHDB_USER, COCKROACHDB_PASSWORD, COCKROACHDB_DATABASE). Try prompts like: "List all tables in my database and describe their schemas", "Write an optimized query to find the top 10 customers by order volume", "Analyze the EXPLAIN plan for this slow query and suggest indexes", "Review my schema for write hotspot risks", or "Help me plan a multi-region deployment for this cluster". Use the DBA agent for autonomous deep-dive diagnostics with prompts like "Diagnose why this query is slow" or "Check my cluster health and recommend improvements".
