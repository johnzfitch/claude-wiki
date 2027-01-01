---
title: "Neon"
source_url: https://claude.com/marketplace/plugins/neon
description: "Manage your Neon backend with the Neon agent skills and the Neon MCP Server: Lakebase Postgres, Managed Better Auth, Realtime, Object Storage, Functions, the Data API, and AI Gateway"
updated: 2027-01-01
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
- **Categories:** Engineering, AI models and agents, APIs, Code, Databases, Files and documents, Automation and workflows, Servers and cloud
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

- **neon**: Start here to build an app or backend on Neon. Use for "Neon", "Lakebase Postgres", "build a backend", choosing services for an app or agent, where code runs, setting up the Neon CLI or MCP server, li…
- **neon-ai-gateway**: Call LLMs and embedding models from an app on Neon with one API and one Neon credential. Use for "call an LLM", "add AI to my app", "add a chatbot", "build an agent", "chat completion", "generate embe…
- **neon-auth**: Add authentication to a new app. Use for "add auth", "add login", Neon Auth (Managed Better Auth), sign-up, sign-in, password reset, email OTP, magic links, organizations, phone OTP, OAuth, an OAuth s…
- **neon-functions**: Build and deploy a JavaScript or TypeScript backend on Neon. Use for "build a backend", "deploy an API", REST API, CRUD endpoints, server-side logic, webhooks ("add Stripe"), cron and scheduled jobs,…
- **neon-object-storage**: Store and serve files on Neon with S3-compatible buckets that branch with the database. Use when an app or agent needs somewhere to put uploads, images, documents, avatars, or generated files. Trigger…
- **neon-postgres**: Lakebase Postgres on Neon: connections, pooled vs direct, schema migrations, branching (reset-from-parent), autoscaling, scale-to-zero, instant restore, read replicas, IP allow lists, logical replicat…
- **neon-realtime**: Neon Realtime makes any SQL query live. Build realtime, reactive apps and agents on Lakebase Postgres with live SQL queries and reactivity primitives. Use when app UI or agent state must update live f…
