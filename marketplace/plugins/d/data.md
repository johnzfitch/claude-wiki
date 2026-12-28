---
title: "Data"
source_url: https://claude.com/marketplace/plugins/data
description: "Write SQL, explore datasets, and generate insights faster. Build visualizations and dashboards, and turn raw data into clear stories for stakeholders."
updated: 2026-12-28
---

# Data

Write SQL, explore datasets, and generate insights faster. Build visualizations and dashboards, and turn raw data into clear stories for stakeholders.

[Add to Claude](https://claude.ai/plugins/id/2529b2d1-9426-48a5-a8ad-2ebc77af2815%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=data)
- **Categories:** Data, Databases, Files and documents
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/data)
- **Listed:** January 2026

Data transforms Claude into a data analyst collaborator. Explore datasets, write optimized SQL for any dialect, build publication-quality visualizations, and create interactive dashboards — all in one plugin.

Connect your data warehouse (Snowflake, Databricks, BigQuery, or any SQL-compatible database) and Claude will query directly, explore schemas, and iterate on analyses end-to-end. Without a connection, paste SQL results or upload CSV/Excel files for analysis.

Use `/analyze` for ad-hoc data questions, `/explore-data` to profile a dataset's shape and quality, `/write-query` for optimized SQL with best practices, `/create-viz` for Python visualizations, `/build-dashboard` for interactive HTML dashboards with filters and charts, and `/validate` to QA an analysis before sharing.

The plugin covers SQL best practices across dialects, statistical analysis, data profiling, and pre-delivery validation to catch issues like survivorship bias or incorrect aggregation before results go to stakeholders.

## What’s included

### Connectors

- **Amplitude** (Auto-connect): Connects to mcp.amplitude.com
  - Plugin URL: United States `https://mcp.amplitude.com/mcp`, EU `https://mcp.eu.amplitude.com/mcp`
  - Sign-in: Required
  - Tools: `get_amp_session_replay_info`, `get_amp_taxonomy`, `get_amp_user_data`, `get_amplitude_agent_analytics_info`, `get_amplitude_charts`, `get_amplitude_context`, `get_data_warehouse_destinations`, `get_from_url`, `get_session_replay_timeline`, `manage_amp_entities`, `manage_amp_events`, `manage_amp_properties`, `query_amplitude_data`, `render_amplitude_chart`, `run_amp`, `search_amp_data_taxonomy`, `search_amp_entities`, `use_amp_ai_visibility`, `use_amp_dashboards`, `use_amp_experiments`, `use_amp_flags`, `use_amp_notebooks`, `use_amp_skill`, `use_amplitude_ai_feedback`, `use_amplitude_chart_monitors`, `use_amplitude_cohorts`, `use_amplitude_data_connections`, `use_amplitude_metrics`
- **Amplitude EU** (Auto-connect): Connects to mcp.eu.amplitude.com
  - Plugin URL: United States `https://mcp.amplitude.com/mcp`, EU `https://mcp.eu.amplitude.com/mcp`
  - Sign-in: Required
  - Tools: `get_amp_session_replay_info`, `get_amp_taxonomy`, `get_amp_user_data`, `get_amplitude_agent_analytics_info`, `get_amplitude_charts`, `get_amplitude_context`, `get_data_warehouse_destinations`, `get_from_url`, `get_session_replay_timeline`, `manage_amp_entities`, `manage_amp_events`, `manage_amp_properties`, `query_amplitude_data`, `render_amplitude_chart`, `run_amp`, `search_amp_data_taxonomy`, `search_amp_entities`, `use_amp_ai_visibility`, `use_amp_dashboards`, `use_amp_experiments`, `use_amp_flags`, `use_amp_notebooks`, `use_amp_skill`, `use_amplitude_ai_feedback`, `use_amplitude_chart_monitors`, `use_amplitude_cohorts`, `use_amplitude_data_connections`, `use_amplitude_metrics`
- **Atlassian** (Auto-connect): Connects to mcp.atlassian.com
  - Plugin URL: `https://mcp.atlassian.com/v2/mcp`
  - Sign-in: Required
  - Tools: `atlassianUserInfo`, `getAccessibleAtlassianResources`, `discover`, `executeRead`, `executeWrite`, `executeDestructive`, `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment`, `searchJiraIssuesUsingJql`, `getConfluenceContent`, `createConfluenceContent`, `updateConfluenceContent`, `searchConfluence`, `getTeamworkGraphContext`, `getTeamworkGraphObject`, `addTeamworkGraphContext`, `search`, `getLoomVideo`
- **BigQuery**: Connects to bigquery.googleapis.com
  - Plugin URL: `https://bigquery.googleapis.com/mcp`
  - Sign-in: Required
  - Tools: `list_dataset_ids`, `get_dataset_info`, `list_table_ids`, `get_table_info`, `execute_sql`
- **Databricks**: Sends data to another service
- **Definite**: Sends data to another service
- **Hex**: Connects to app.hex.tech
  - Sign-in: Required
  - Tools: `search_projects`, `create_thread`, `get_thread`, `continue_thread`
- **Snowflake**: Sends data to another service
  - Sign-in: Required
  - Tools: `Cortex Agents`, `Cortex Search`

### Skills

- **analyze**: Answer data questions -- from quick lookups to full analyses. Use when looking up a single metric, investigating what's driving a trend or drop, comparing segments over time, or preparing a formal dat…
- **build-dashboard**: Build an interactive HTML dashboard with charts, filters, and tables. Use when creating an executive overview with KPI cards, turning query results into a shareable self-contained report, building a t…
- **create-viz**: Create publication-quality visualizations with Python. Use when turning query results or a DataFrame into a chart, selecting the right chart type for a trend or comparison, generating a plot for a rep…
- **data-context-extractor**: Generate or improve a company-specific data analysis skill by extracting tribal knowledge from analysts. BOOTSTRAP MODE - Triggers: "Create a data context skill", "Set up data analysis for our warehou…
- **data-visualization**: Create effective data visualizations with Python (matplotlib, seaborn, plotly). Use when building charts, choosing the right chart type for a dataset, creating publication-quality figures, or applying…
- **explore-data**: Profile and explore a dataset to understand its shape, quality, and patterns. Use when encountering a new table or file, checking null rates and column distributions, spotting data quality issues like…
- **sql-queries**: Write correct, performant SQL across all major data warehouse dialects (Snowflake, BigQuery, Databricks, PostgreSQL, etc.). Use when writing queries, optimizing slow SQL, translating between dialects,…
- **statistical-analysis**: Apply statistical methods including descriptive stats, trend analysis, outlier detection, and hypothesis testing. Use when analyzing distributions, testing for significance, detecting anomalies, compu…
- **validate-data**: QA an analysis before sharing -- methodology, accuracy, and bias checks. Use when reviewing an analysis before a stakeholder presentation, spot-checking calculations and aggregation logic, verifying a…
- **write-query**: Write optimized SQL for your dialect with best practices. Use when translating a natural-language data need into SQL, building a multi-CTE query with joins and aggregations, optimizing a query against…
