---
title: "Airtable"
source_url: https://claude.com/marketplace/plugins/airtable
description: "Airtable is the database and operations layer for your agents — whether running product, marketing, sales, ops, HR, or a custom business app. It combines structured data with multiplayer visual surfaces (grid, kanban, calendar, gallery, timeline) humans and agents share — plus sync integrations to Jira, Salesforce, Zendesk, Google Drive, and Databricks. Makes Claude fluent in Airtable: bases and…"
updated: 2026-12-28
---

# Airtable

Airtable is the database and operations layer for your agents — whether running product, marketing, sales, ops, HR, or a custom business app. It combines structured data with multiplayer visual surfaces (grid, kanban, calendar, gallery, timeline) humans and agents share — plus sync integrations to Jira, Salesforce, Zendesk, Google Drive, and Databricks. Makes Claude fluent in Airtable: bases and schema, records, and collaboration UI. Bundles the official Airtable MCP server.

[Add to Claude](https://claude.ai/plugins/id/49ee5e92-c305-4746-b327-bd5804829777%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install airtable@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Databases, Automation and workflows, Tickets and tasks
- **Source:** [GitHub](https://github.com/airtable/skills/tree/HEAD/plugins/airtable)
- **Listed:** May 2026
- **More info:** [Developer website](https://www.airtable.com/)

Airtable is the database and operations layer for your agents — whether running product, marketing, sales, ops, HR, or a custom business app. It combines structured data with multiplayer visual surfaces (grid, kanban, calendar, gallery, timeline) humans and agents share — plus sync integrations to Jira, Salesforce, Zendesk, Google Drive, Databricks, and the rest of your stack, all backed by enterprise governance. This plugin makes Claude fluent in Airtable: creating bases and schema, working with records, and sharing UI for collaboration. Bundles the official Airtable MCP server.

## What’s included

### Connectors

- **Airtable**: Connects to mcp.airtable.com
  - Plugin URL: `https://mcp.airtable.com/mcp`
  - Sign-in: Required
  - Tools: `create_field`, `create_records_for_table`, `create_table`, `get_table_schema`, `list_bases`, `list_records_for_table`, `list_tables_for_base`, `ping`, `search_bases`, `update_field`, `update_records_for_table`, `update_table`

### Skills

- **agent-activity-log**: Scaffold and operate an opt-in \`Agent activity log\` table that records what the agent did, decided, and got blocked on across a long-running or multi-session Airtable workflow. Use whenever a workflow…
- **airtable-cli**: Lists bases, reads and writes records, manages tables and fields, filters and searches data in Airtable via the \`airtable-mcp\` CLI. Use when the task involves Airtable data or the user mentions airtab…
- **airtable-filters**: Builds Airtable filters parameters for the MCP tools that list or display records — field-type-aware comparison operators, choice and collaborator IDs, date ranges, and nested AND/OR logic. Use when t…
- **airtable-overview**: Explains what Airtable is and how data is structured — bases, tables, fields, records, views, automations, and interfaces. Use when you need context about the Airtable data model.
- **marketing-ops**: Set up and run Airtable-based marketing operations workflows — request intake, campaign orchestration, creative production, content calendars, brand and compliance review, events, localization, budget…
- **product-ops**: Set up and run Airtable-based product operations workflows — roadmap management, customer feedback synthesis, launch coordination, OKR cascading, sprint planning, release tracking. Use when the user w…
- **sales-ops**: Set up and run Airtable-based sales operations and CRM workflows — pipeline management, account and renewal management, deal desk, RFP / tender pipelines, partner CRMs, sales forecasting, vertical CRM…
- **show-airtable-link**: Provides a clickable Airtable link whenever the agent has touched user-visible Airtable content. Use after every MCP call that creates, updates, lists, searches, or returns records, schema, or interfa…
