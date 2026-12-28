---
title: "Altimate Code"
source_url: https://claude.com/marketplace/plugins/altimate-code
description: "Delegates dbt and warehouse work to altimate-code, a specialized CLI agent with 100+ purpose-built data tools (SQL analysis, column-level lineage, dbt build/test/run, warehouse profiling, FinOps, connectivity to Snowflake, BigQuery, Redshift, Databricks, Postgres, MySQL, DuckDB)."
updated: 2026-12-28
---

# Altimate Code

Delegates dbt and warehouse work to altimate-code, a specialized CLI agent with 100+ purpose-built data tools (SQL analysis, column-level lineage, dbt build/test/run, warehouse profiling, FinOps, connectivity to Snowflake, BigQuery, Redshift, Databricks, Postgres, MySQL, DuckDB).

[Add to Claude](https://claude.ai/plugins/id/f058794c-e4c7-4a05-a0ba-6c1afec04e5f%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install altimate-code@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Data, Code, Databases, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/altimateai/altimate-claude-plugin/tree/HEAD/plugins/altimate-code)
- **Listed:** July 2026
- **More info:** [Developer website](https://github.com/AltimateAI/altimate-claude-plugin)

Delegates dbt and warehouse work to altimate-code, a specialized CLI agent with 100+ purpose-built data tools (SQL analysis, column-level lineage, dbt build/test/run, warehouse profiling, FinOps, connectivity to Snowflake, BigQuery, Redshift, Databricks, Postgres, MySQL, DuckDB).

## What’s included

### Skills

- **altimate-code**: Delegates dbt and warehouse work to altimate-code, a specialized CLI agent with 100+ purpose-built data tools. Suited for tasks that mention or imply: warehouse access (Snowflake, BigQuery, Redshift,…
- **review**: Review dbt project changes — dbt models (models/\*\*/\*.sql), schema.yml, dbt_project.yml, sources.yml, macros, snapshots, seeds. Use whenever the user asks to "review my dbt changes", "audit my dbt mode…

### Commands

- **/altimate**: Delegate a task to altimate-code, the specialised data-engineering CLI agent (warehouse access, column-level lineage, cross-DB, FinOps, query optimization)
- **/review**: Run the altimate-code dbt/SQL PR reviewer on the current diff, PR, or commit and present the signed verdict verbatim.

### Hooks

- **SessionStart**: Runs when a session starts
