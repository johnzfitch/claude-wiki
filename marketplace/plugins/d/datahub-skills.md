---
title: "DataHub Skills"
source_url: https://claude.com/marketplace/plugins/datahub-skills
description: "DataHub development and interaction toolkit with connector planning, PR review, catalog search, metadata enrichment, lineage tracing, data quality management, and connection setup skills"
updated: 2026-12-28
---

# DataHub Skills

DataHub development and interaction toolkit with connector planning, PR review, catalog search, metadata enrichment, lineage tracing, data quality management, and connection setup skills

[Add to Claude](https://claude.ai/plugins/id/08bd0d48-4102-4d5b-8338-e55d954825fd%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install datahub-skills@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Data, Code, Databases, Automation and workflows, Pull requests
- **Source:** [GitHub](https://github.com/datahub-project/datahub-skills)
- **Listed:** March 2026

DataHub development and interaction toolkit with connector planning, PR review, catalog search, metadata enrichment, lineage tracing, data quality management, and connection setup skills

## What’s included

### Skills

- **datahub-connector-planning**: Plans new DataHub connectors by classifying the source system, researching it using a dedicated agent or inline research, and generating a \_PLANNING.md blueprint with entity mapping and architecture d…
- **datahub-connector-pr-review**: Reviews DataHub connector implementations against 22 golden standards for compliance, code quality, silent failures, test coverage, type design, and merge readiness. Use when reviewing connector code,…
- **datahub-enrich**: Use this skill when the user wants to add or update metadata in DataHub: descriptions, tags, glossary terms, ownership, deprecation, domains, data products, structured properties, documents, or field-…
- **datahub-evals**: Use this skill to run DataHub's saved evals and report answers for judging. Triggers on: "run our evals", "run the eval suite", "run eval urn:li:eval:...", "how are our evals doing", "check for eval r…
- **datahub-lineage**: Use this skill when the user wants to explore lineage, trace data dependencies, perform impact analysis, find root causes, map data pipelines, or understand how data flows between systems. Triggers on…
- **datahub-mfe-configure-app**: Configure a DataHub instance to load and display a Micro Frontend (MFE) app. Use when the user wants to register an MFE with DataHub, add an MFE to the nav sidebar, set up MFE config for local dev or…
- **datahub-mfe-create-app**: Scaffold a new DataHub Micro Frontend (MFE) app with all boilerplate files. Use when the user wants to create a new micro frontend, MFE, remote app, or Module Federation app for DataHub.
- **datahub-quality**: Use this skill when the user wants to manage data quality in DataHub: create or run assertions, check assertion outcomes, raise or resolve incidents, create notification subscriptions, or diagnose hea…
- **datahub-search**: Use this skill when the user wants to search the DataHub catalog, discover entities, answer ad-hoc questions about their data, find datasets, or browse by platform or domain. Triggers on: "search Data…
- **datahub-setup**: Use this skill when the user needs to set up a DataHub connection, install the DataHub CLI, configure authentication, verify connectivity, set default scopes, or create agent configuration profiles. T…
- **datahub-sql-workflow**: Ground text-to-SQL work in DataHub catalog evidence. Use when a user asks to write, draft, debug, or execute SQL; answer a data question that requires SQL; calculate a metric; query named tables; or i…
- **load-standards**: Loads all 22 DataHub connector golden standards into context. Use before starting connector development or review work to ensure the full set of standards is available for reference. Triggers on: "loa…
- **using-datahub**: This skill provides routing guidance for all DataHub interaction skills. It is injected at session start and helps map user intent to the correct skill. Do not invoke this skill directly — it is loade…

### Commands

- **/catalog-enrich**: Add or update metadata in DataHub - descriptions, tags, glossary terms, ownership
- **/catalog-lineage**: Explore lineage, trace data dependencies, and perform impact analysis
- **/catalog-quality**: Manage data quality — assertions, incidents, and subscriptions
- **/catalog-search**: Search the DataHub catalog and answer questions about your data
- **/catalog-setup**: Set up DataHub connection, install CLI, configure authentication and default scopes
- **/connector-planning**: Plan a new DataHub connector - research the source system, map entities, design architecture, and create a planning document
- **/connector-review**: Review DataHub connector code for standards compliance and quality
- **/load-standards**: Read and confirm all golden connector standard files have been loaded.

### Agents

- **comment-resolution-checker**: Use this agent when you need to verify whether a PR author has genuinely addressed previous review comments before re-review. This agent fetches review comments, classifies them by type (code change r…
- **connector-researcher**: Research source systems for DataHub connector development. Gathers documentation, finds similar connectors, identifies entity mappings, and assesses implementation complexity. Returns structured findi…
- **connector-validator**: Run provided validation scripts, analyze their output, and report results for DataHub connector verification steps. Handles extraction verification, capability checks, code quality gates, source conne…
- **metadata-searcher**: Execute DataHub search, browse, and lineage operations, retrieve entity metadata, and return structured results. Used by the datahub-search and datahub-lineage skills to delegate catalog queries. \<exa…
