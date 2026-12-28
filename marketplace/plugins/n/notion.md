---
title: "Notion"
source_url: https://claude.com/marketplace/plugins/notion
description: "Notion Skills + Notion MCP server packaged as a Claude Code plugin."
updated: 2026-12-28
---

# Notion

Notion Skills + Notion MCP server packaged as a Claude Code plugin.

[Add to Claude](https://claude.ai/plugins/id/b2be6e33-a55f-45ca-9453-3dabeb179a53%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install Notion@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Files and documents, Notes and memory, Automation and workflows, Reference docs, Tickets and tasks
- **Source:** [GitHub](https://github.com/makenotion/claude-code-notion-plugin)
- **Listed:** December 2025

The Notion plugin brings your team's workspace directly into Claude Code. Search across your entire Notion workspace, retrieve pages and databases, create new documents, update existing content, and manage database rows—all without leaving your development environment.

The plugin includes four specialized skills from the Notion Cookbook: Knowledge Capture for organizing information, Meeting Intelligence for processing meeting notes, Research Documentation for structuring research findings, and Spec to Implementation for turning specifications into actionable tasks.

**How to use:** After installation, use slash commands like `/notion-search` to find content across your workspace, `/notion-create-page` to draft new documents, or `/notion-query-database` to pull data from your databases. You can also ask Claude directly to search your Notion, create documentation, set up task tracking, or document code changes in your team's knowledge base.

## What’s included

### Connectors

- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`

### Skills

- **notion-build-my-engineering-wiki**: Build a personalized Notion engineering home from technical docs, project context, and chat or connected sources. Use to get started with an engineering wiki and a clear view of current work.
- **notion-create-my-team-handbook**: Create a team handbook in Notion from scattered processes, team documents, requests, and chat context. Make procedures easy to find, show who maintains them, and track related requests.
- **notion-database-designer**: Turns scattered notes and recurring work into useful Notion trackers for requests, content plans, or team work. Use to set up or improve a tracker, choosing its fields and views from the user's needs;…
- **notion-knowledge-capture**: Captures conversations and supplied notes as Notion wiki pages, how-to guides, FAQs, decision records, or retrospectives. Use when saving or updating durable knowledge from existing context; use resea…
- **notion-meeting-prep**: Prepares meeting agendas, internal pre-reads, and decision briefs using Notion context and relevant research. Use for preparing the next or upcoming meeting, meeting preparation, recurring meeting con…
- **notion-organize-my-semester**: Organize a semester in Notion from course notes, syllabi, assignments, and chat context. Use when getting organized for a course or semester to keep notes clear and upcoming work easy to find.
- **notion-plan-marketing-campaigns**: Organize campaign briefs, content ideas, and production work in Notion. Use when planning a marketing campaign, building a content calendar, or tracking content production.
- **notion-planner**: Guides people from a multi-step goal to a working Notion plan, recommending a setup and building useful tasks, drafts and views. Keeps the same plan current as priorities and dates change. Use proacti…
- **notion-research-documentation**: Researches questions across Notion sources and synthesizes cited briefs, comparisons, or reports. Use when answering requires discovering and reconciling workspace information, optionally with externa…
- **notion-set-up-my-project**: Create a useful initial Notion project home with tasks, docs, and meeting notes, then work with the user to confirm the team and choose a Projects database. Use when starting or organizing a project i…
- **notion-setup**: Set up Notion so your agents can remember your preferences, find your work, and pick up where you left off.
- **notion-spec-to-implementation**: Converts Notion product or technical specs into implementation plans, linked tasks, and evidence-based progress updates. Use for planning or implementing a spec, creating tasks from requirements, or r…
- **notion-weekly-project-digest**: Produces evidence-based weekly project or team updates by comparing reporting periods, tasks, decisions, and blockers in Notion. Use for recurring status digests; use spec-to-implementation for requir…

### Commands

- **/create-database-row**: Insert a new row into a specified Notion database using natural-language property values.
- **/create-page**: Create a new Notion page, optionally under a specific parent, using the Notion Workspace Skill and Notion MCP server.
- **/create-task**: Create a new task in the user’s Notion tasks database with sensible defaults.
- **/database-query**: Query a Notion database by name or ID and return structured, readable results.
- **/find**: Quickly find pages or databases in Notion by title keywords.
- **/search**: Search the user’s Notion workspace using the Notion MCP server and Notion Workspace Skill.
- **/tasks:build**: Build a task from a Notion page URL
- **/tasks:explain-diff**: Makes a Notion doc explaining a code change.
- **/tasks:plan**: Plan a task from a Notion page URL
- **/tasks:setup**: Set up a Notion task board for tracking tasks
