---
title: "Lovable"
source_url: https://claude.com/marketplace/plugins/lovable
description: "Build, run and grow real apps from Claude with Lovable. Bundles the official Lovable MCP server (remote, OAuth 2.1) with 13 skills: launch pages, a CRM filled with lookalike customers, research and hiring trackers, plain-language answers from an app's live database, a workspace security review, root-cause fixes shipped live, and idea, spreadsheet or Claude Design to a working app. Every skill…"
updated: 2026-12-28
---

# Lovable

Build, run and grow real apps from Claude with Lovable. Bundles the official Lovable MCP server (remote, OAuth 2.1) with 13 skills: launch pages, a CRM filled with lookalike customers, research and hiring trackers, plain-language answers from an app's live database, a workspace security review, root-cause fixes shipped live, and idea, spreadsheet or Claude Design to a working app. Every skill asks before spending credits and before publishing.

[Add to Claude](https://claude.ai/plugins/id/f5721e7a-a4bb-4390-b900-35f1c0887740%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install lovable@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Claude history, Code, Contacts and leads, Databases, Files and documents, Servers and cloud, Tickets and tasks
- **Source:** [GitHub](https://github.com/lovablelabs/mcp)
- **Listed:** June 2026
- **More info:** [Developer website](https://lovable.dev/), [Privacy policy](https://lovable.dev/privacy)

Build, iterate on, deploy, and manage full-stack Lovable apps without leaving Claude Code. This plugin bundles the official Lovable MCP server (remote, OAuth 2.1 — no API keys to configure) and adds focused commands for the most common workflows: creating new apps, sending change requests, managing Cloud Postgres databases, and publishing to live URLs.

The plugin connects to Lovable's AI-powered app builder through three streamlined commands. `/lovable:build` creates a new project from a description, monitors the build, and optionally deploys it to a public URL. `/lovable:iterate` sends change requests to an existing project, shows unified diffs for review, and lets you continue refining or publish. `/lovable:db` manages your project's Cloud Postgres database — check status, provision new databases, run SQL queries, and retrieve connection info.

Safety prompts are built in: you'll be asked to confirm before spending build credits, before publishing to a public URL, and before executing any write or schema-altering SQL. Beyond the three main commands, the plugin gives access to the full Lovable MCP toolset including project inspection, edit history, analytics, file uploads, and external integrations with Linear, Notion, and Slack.

**How to use:** Run `/lovable:build` to create a new app (e.g., "build me a project tracker with a Kanban board"). Use `/lovable:iterate` to request changes to an existing project (e.g., "add dark mode to my project"). Use `/lovable:db` to manage your project's database (e.g., "show me all users in my app's database"). You can also ask naturally — "deploy my Lovable project" or "check the database status for my app" — and the plugin's tools will handle it.

## What’s included

### Connectors

- **Lovable** (Auto-connect): Connects to mcp.lovable.dev
  - Plugin URL: `https://mcp.lovable.dev/`
  - Sign-in: Required
  - Tools: `get_me`, `list_workspaces`, `get_workspace`, `list_projects`, `get_project`, `create_project`, `deploy_project`, `remix_project`, `set_project_visibility`, `set_folder_visibility`, `list_template_projects`, `list_library_projects`, `send_message`, `get_message`, `get_diff`, `list_files`, `read_file`, `list_edits`, `get_workspace_knowledge`, `set_workspace_knowledge`, `get_project_knowledge`, `set_project_knowledge`, `get_database_status`, `enable_database`, `query_database`, `get_database_connection_info`, `list_mcp_servers`, `list_mcp_catalog`, `list_connectors`, `list_connections`, `add_mcp_server`, `remove_mcp_server`, `get_project_analytics`, `get_project_analytics_trend`, `get_file_upload_url`

### Skills

- **ask-my-app-data**: Answers questions from a Lovable app's live database in plain language, with the SQL shown: signups this week, revenue by plan, the numbers for an investor update. Read-only. Use when the person asks…
- **build-from-this-conversation**: Turns the idea already worked out in this Claude conversation into a live Lovable app with a database, access the database limits to the right people, and a URL. Use when the person says "make this re…
- **claude-design-to-app**: Turns a Claude Design that was sent to Lovable into a working app that keeps the design and adds the data, sign-in and actions behind it. Use when the person says "I just sent a design to Lovable", pa…
- **document-my-app**: Writes a brief, spec, README or handover doc for an app built on Lovable, grounded in that project's actual code, schema and change log, and keeps the project knowledge that Lovable's agent reads up t…
- **find-what-to-build**: Reads the person's real week (calendar, inbox, the sheets they keep editing) or asks five questions, proposes the three tools worth building first with the evidence for each, and builds one on Lovable…
- **first-customers**: Builds a CRM the person owns on Lovable and loads it with companies that match their best customer, found through the tools connected in Claude, each row with its source. Use when the person says "fin…
- **fix-and-ship**: Finds the root cause of a problem in a Lovable app, proposes the fix with evidence, applies it through Lovable's plan and approval, and publishes once approved, with the rollback commit named. Use whe…
- **hiring-tracker**: Builds a hiring pipeline app on Lovable with stages, structured scorecards and a stage history, limited to the team's email domain because candidate data is personal. Use when the person says "we're h…
- **interview-tracker**: Builds a customer interview tracker as a Lovable app with sign-in and a database: the interview guide written first, every interview logged by the team in one place, and a summary that quotes people o…
- **know-my-business**: Writes a short business profile into the Lovable workspace knowledge (members keep it in the conversation and their Claude instructions) so every skill in this plugin builds for the right company, use…
- **launch**: Builds and publishes a launch page and a dated changelog entry on Lovable, on a new site or the person's existing Lovable site, then drafts three posts pointing at the live page. Use when the person s…
- **review-my-workspace**: Reviews every project in a Lovable workspace for exposed secrets, tables without row-level security, open sign-up on personal data and unintended public access, and returns a ranked table for a human…
- **spreadsheet-to-app**: Turns the spreadsheet that runs the business into a Lovable app: every tab read first, formulas kept as rules, rows imported into a real database and counted against the sheet. Use when the person say…

### Commands

- **/build**: Build a new Lovable app from a prompt and optionally deploy it
- **/db**: Provision or query a Lovable project's Cloud (Postgres) database
- **/iterate**: Send a change request to a Lovable project's agent and review the diff
