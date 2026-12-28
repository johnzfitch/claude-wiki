---
title: "Microsoft Dataverse"
source_url: https://claude.com/marketplace/plugins/dataverse
description: "Microsoft Dataverse plugin for coding agents, covering record CRUD, bulk data operations, advanced queries, schema and metadata, administration, security, environment management, and solution lifecycle through MCP, CLI, and SDK workflows."
updated: 2026-12-28
---

# Microsoft Dataverse

Microsoft Dataverse plugin for coding agents, covering record CRUD, bulk data operations, advanced queries, schema and metadata, administration, security, environment management, and solution lifecycle through MCP, CLI, and SDK workflows.

[Add to Claude](https://claude.ai/plugins/id/761efefc-e823-4c4b-a6ef-e82f930ad7e6%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install dataverse@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Software and SaaS, APIs, Code, Databases
- **Source:** [GitHub](https://github.com/microsoft/dataverse-skills/tree/HEAD/.github/plugins/dataverse)
- **Listed:** March 2026
- **More info:** [Developer website](https://github.com/microsoft/Dataverse-skills)

Microsoft Dataverse Plugin empowers your AI coding agents to seamlessly connect with Microsoft Dataverse—the enterprise-grade data platform behind Dynamics 365 and Power Platform. Leveraging the official Dataverse MCP server, Dataverse CLI, Python SDK, and PAC CLI, this plugin enables you to build tables and forms, import or generate data, query and analyze records, deploy solutions across environments, and manage your tenant—entirely through natural language interactions, from initial setup to production deployment, without the need to toggle between multiple tools and skills.

Specialized agent skills intelligently orchestrate every aspect of the Dataverse workflow, including schema authoring, record creation and updates (CRUD), bulk data import, advanced queries and analytics, solution lifecycle management, environment administration, and security and access controls. The agent automatically selects the optimal tool for each task: MCP for straightforward reads and writes, the Python SDK for high-volume operations and analytics, Dataverse CLI for data-plane commands and MCP proxying, and PAC CLI for solution and tenant operations—eliminating the complexity of manual tool selection.

Getting started is simple: install the plugin and prompt your agent to "Connect to Dataverse" to initiate a streamlined, one-time setup that installs the Dataverse CLI, manages authentication, and registers the MCP server. Once connected, describe your goals in plain English and let your agent handle the rest. Example use cases include:

- "Show me my open deals over $100K closing this quarter"
- "Import this CSV into the contacts table"
- "Create a customer feedback table with name, rating, and comment columns"
- "Pull the schema and pack it into a solution"
- "Bulk delete activities older than 2024"
- "Add a teammate to the sales team on the dev environment"

Transform how you interact with enterprise data—making Dataverse accessible, secure, and easy to operate for both developers and business users.

## What’s included

### Skills

- **dv-admin**: Environment-level Dataverse administration — bulk delete, retention/archival, organization settings, OrgDB settings, recycle bin, audit, and the 37 allowlisted PPAC toggles. Use when the user wants to…
- **dv-connect**: One-step setup for a Dataverse environment — installs tools, authenticates, registers the MCP server, and writes \`.env\`. Use when starting a new project, switching environments, fixing authentication,…
- **dv-data**: Record-level CRUD and bulk operations — create, update, delete, upsert, CSV import, multi-table foreign-key loads, AI-generated sample data. Use when the user wants to write, modify, seed, or import d…
- **dv-metadata**: Dataverse schema authoring and inspection — tables, columns, relationships, forms, and views. Use when the user wants to define, evolve, or inspect the data model — add a column, create a table, set u…
- **dv-overview**: Foundational cross-cutting context for Dataverse / Power Platform work — scope and the skill map, the tool-capability reference, the safety rules, and the safe change lifecycle. Use when the user ment…
- **dv-query**: Bulk reads, multi-page iteration, and analytics over Dataverse data. Use when the user wants to read, list, filter, aggregate, group, join, or analyze records — including pandas DataFrame workflows an…
- **dv-security**: Security-role assignment, user access, application users, business units, and admin self-elevation in Dataverse environments. Use when the user wants to give someone access, grant a role, become an ad…
- **dv-solution**: Dataverse solution lifecycle — create, export, import, promote across environments, and validate deployments. Use when the user wants to package customizations, deploy to another environment, or move…
- **erp-xpp**: X++ code development lifecycle for Finance and Operations — scaffold models, author classes, custom services/APIs, and data entities, install matching SDKs, compile deployable packages, deploy package…
