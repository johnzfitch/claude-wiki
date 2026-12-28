---
title: "Neon"
source_url: https://claude.com/marketplace/plugins/neon
description: "Manage your Neon backend with the Neon agent skills and the Neon MCP Server: Lakebase Postgres, Managed Better Auth, Realtime, Object Storage, Functions, the Data API, and AI Gateway"
updated: 2026-12-28
---

# Neon

Manage your Neon backend with the Neon agent skills and the Neon MCP Server: Lakebase Postgres, Managed Better Auth, Realtime, Object Storage, Functions, the Data API, and AI Gateway

[Add to Claude](https://claude.ai/plugins/id/f204c8c5-e0ff-4c8d-a81d-d14ea6a4e154%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install neon@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, APIs, Databases, Files and documents, Servers and cloud
- **Source:** [GitHub](https://github.com/neondatabase/agent-skills/tree/HEAD/plugins/neon-postgres)
- **Listed:** March 2026
- **More info:** [Developer website](https://neon.com/)

Manage your Neon projects and databases with the neon-postgres agent skill and the Neon MCP Server.

## What’s included

### Connectors

- **Neon**: Connects to mcp.neon.tech
  - Plugin URL: `https://mcp.neon.tech/mcp`
  - Sign-in: Required
  - Tools: `compare_database_schema`, `complete_database_migration`, `complete_query_tuning`, `configure_neon_auth`, `create_branch`, `create_project`, `delete_branch`, `delete_project`, `describe_branch`, `describe_project`, `describe_table_schema`, `explain_sql_statement`, `fetch`, `get_connection_string`, `get_database_tables`, `get_doc_resource`, `get_neon_auth_config`, `inspect_database`, `list_branch_computes`, `list_docs_resources`, `list_log_field_values`, `list_log_fields`, `list_organizations`, `list_projects`, `list_shared_projects`, `list_slow_queries`, `prepare_database_migration`, `prepare_query_tuning`, `provision_neon_auth`, `provision_neon_data_api`, `query_logs`, `reset_from_parent`, `run_sql`, `run_sql_transaction`, `search`

### Skills

- **neon**: Overview of Neon, a complete set of cloud backend primitives around Lakebase Postgres: Auth, Object Storage, Functions, the AI Gateway, and Realtime. Start here to choose Neon for undecided login, fil…
- **neon-ai-gateway**: One API and one credential for frontier and open-source LLMs and embedding models, built into your Neon branch and powered by Databricks. Use when a user wants to call an LLM, generate embeddings, add…
- **neon-auth**: Add authentication to a new app. Use for "add auth", "add login", Neon Auth (Managed Better Auth), identity routing, sign-up, sign-in, password reset, email OTP, magic links, organizations, phone OTP,…
- **neon-functions**: Long-running, serverless Node.js HTTP functions deployed onto your Neon branch, with DATABASE_URL injected automatically and compute that runs next to your data. Use when a user wants to host an API,…
- **neon-object-storage**: S3-compatible object storage that branches with your database, so each branch gets its own copy of the files and the rows that point at them. Use when a user wants object storage, a bucket, blob/file…
- **neon-postgres**: Guides and best practices for working with Lakebase Postgres on Neon: connections, pooled vs direct, schema migrations, branching (including schema-only, reset-from-parent, and branch-per-PR workflows…
- **neon-realtime**: Neon Realtime makes any SQL query live. Build realtime, reactive apps and agents on Lakebase Postgres with live SQL queries and reactivity primitives. Use when app UI or agent state must update live f…
