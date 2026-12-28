---
title: "Data Engineering"
source_url: https://claude.com/marketplace/plugins/data-engineering
description: "Data engineering plugin - warehouse exploration, pipeline authoring, Airflow integration"
updated: 2026-12-28
---

# Data Engineering

Data engineering plugin - warehouse exploration, pipeline authoring, Airflow integration

Claude Code:

```
claude plugin install data-engineering@claude-plugins-official
```

- **Install in:** Claude Code
- **Made by:** [Astronomer](https://www.astronomer.io)
- **Source:** [GitHub](https://github.com/astronomer/agents.git)

A comprehensive data engineering plugin that brings warehouse exploration, pipeline authoring, and Apache Airflow management directly into your coding workflow. It provides over 30 specialized skills spanning DAG development, data analysis, dbt integration, data lineage tracing, and Airflow deployment — plus an MCP server for full Airflow REST API access. An integrated `af` CLI tool lets you interact with Airflow instances from your terminal to list DAGs, trigger runs, diagnose failures, and manage connections.

Query your data warehouse to answer business questions using natural language, profile tables, check data freshness, and trace upstream or downstream lineage across your pipelines. The plugin caches discovered patterns and table-to-concept mappings so repeated analysis gets faster over time.

Author new Airflow DAGs through a guided Discover → Plan → Implement → Validate → Test → Iterate workflow, with built-in validation commands that catch errors before you deploy. Integrate dbt projects into Airflow using Astronomer Cosmos, with support for multiple execution modes and parsing strategies. Migrate pipelines from Airflow 2.x to 3.x with dedicated upgrade assistance.

**How to use:** Ask questions and give commands like: "Create a new DAG that ingests data from S3 into Snowflake every hour", "Why did my ETL pipeline fail last night?", "Trace the upstream lineage of the orders table", "How many active users signed up last month?", "Profile the customers table and check freshness", "Help me migrate this DAG from Airflow 2 to 3", or "Set up a dbt project with Cosmos in my Airflow environment".
