---
title: "Supabase"
source_url: https://claude.com/marketplace/plugins/supabase
description: "Official Supabase plugin for Claude Code with bundled Supabase skills and MCP access for project management, database work, auth, storage, and Postgres best practices."
updated: 2026-12-28
---

# Supabase

Official Supabase plugin for Claude Code with bundled Supabase skills and MCP access for project management, database work, auth, storage, and Postgres best practices.

[Add to Claude](https://claude.ai/plugins/id/3f17d0d5-ce56-438c-967a-45948afd8181%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install supabase@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Databases, Servers and cloud
- **Source:** [GitHub](https://github.com/supabase-community/supabase-plugin)
- **Listed:** April 2026

Connect Claude directly to your Supabase backend for seamless database management, project operations, and development workflows. This plugin provides over 20 tools for managing your Supabase infrastructure through natural conversation.

Key features include SQL query execution, table design with migration tracking, project creation and management, log retrieval for debugging, TypeScript type generation from your schema, Edge Function deployment, and experimental database branching for development workflows.

**How to use:** After connecting your Supabase account, you can interact with your projects naturally. Try prompts like "List all my Supabase projects", "Run a SQL query to get all users created this month", "Generate TypeScript types for my database schema", "Show me the logs for my Edge Functions", or "Create a new migration to add an email column to the users table".

## What’s included

### Connectors

- **Supabase** (Auto-connect): Connects to mcp.supabase.com
  - Plugin URL: `https://mcp.supabase.com/mcp`
  - Sign-in: Required
  - Tools: `list_organizations`, `get_organization`, `list_projects`, `get_project`, `get_cost`, `confirm_cost`, `create_project`, `pause_project`, `restore_project`, `create_branch`, `list_branches`, `delete_branch`, `merge_branch`, `reset_branch`, `rebase_branch`, `list_tables`, `list_extensions`, `list_migrations`, `apply_migration`, `execute_sql`, `query_logs`, `get_issues`, `get_advisors`, `get_project_url`, `get_publishable_keys`, `generate_typescript_types`, `search_docs`, `list_storage_buckets`, `get_storage_config`, `update_storage_config`, `list_edge_functions`, `get_edge_function`, `deploy_edge_function`, `create_edge_function_secret`, `submit_feedback`, `delete_feedback`, `create_notebook`, `get_notebook`, `list_notebooks`, `run_notebook`, `delete_notebook`

### Skills

- **supabase**: Use when doing ANY task involving Supabase. Triggers: Supabase products (Database, Auth, Edge Functions, Realtime, Storage, Vectors, Cron, Queues); client libraries and SSR integrations (supabase-js,…
- **supabase-postgres-best-practices**: Postgres best practices maintained by Supabase, for Postgres running anywhere. Load this skill BEFORE writing or changing anything that lives in a Postgres database: creating or altering tables and co…
