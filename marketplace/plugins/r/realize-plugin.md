---
title: "Realize Plugin"
source_url: https://claude.com/marketplace/plugins/realize-plugin
description: "Query Realize campaigns, pull performance reports, and create/update campaigns, ad items, and conversion rules through natural language — powered by the Realize remote MCP."
updated: 2026-12-28
---

# Realize Plugin

Query Realize campaigns, pull performance reports, and create/update campaigns, ad items, and conversion rules through natural language — powered by the Realize remote MCP.

[Add to Claude](https://claude.ai/plugins/id/0afeb2c5-5564-4e25-898f-c5e9b3b503c2%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Marketing, Retail and e-commerce, APIs, Automation and workflows
- **Source:** [GitHub](https://github.com/taboola/realize-claude-plugin)
- **Listed:** July 2026
- **More info:** [Developer website](https://github.com/taboola/realize-claude-plugin)

## What’s included

### Connectors

- **Realize MCP**: Connects to mcp.realize.com

### Skills

- **accounts**: Discover Realize accounts and capture the account_id required by every other Realize MCP tool. Must run before any campaign or report query.
- **campaigns**: List and inspect Realize campaigns and their creatives/items. Use after an account_id is resolved.
- **diagnose-tracking**: Diagnose whether the Taboola Pixel on an advertiser's site is installed correctly, actually firing, and feeding conversions into Realize — and route the fix. Covers both the base pixel ("pixel shows i…
- **discovery**: Look up Realize targeting metadata, audiences, publishers, conversion rules, time zones, and CTA types. Use when the user asks "what X is available" or needs an opaque ID before going to the Realize U…
- **manage-campaigns**: Create and update Realize campaigns, native + display items, and account-level conversion rules via the Realize MCP write tools. Activates on any write-intent request — create, edit, pause/resume, lau…
- **optimize-campaign**: Diagnose a Realize campaign that's underperforming or had a discrete performance event, and prescribe fixes. Walks 5 mandatory pre-checks then routes to RCA (when something broke on a specific date) o…
- **reports**: Pull Realize performance reports (CSV) and interpret them. Covers top-content, breakdown, history, and site/day breakdown reports with sort, filter, and pagination rules.
- **support**: Package the current conversation into a single Markdown file the user can email to Taboola Support so Professional Services can debug what happened. Activates on /realize-plugin:support, and whenever…
- **web-fallback**: Answer in-scope Realize questions the plugin's own knowledge base does not cover, by looking the topic up in Taboola's public advertiser help documentation. Activates only after a real miss — no knowl…

### Agents

- **realize-analyst**: Use when the user asks about Realize campaigns, accounts, conversion tracking, or performance data in natural language. Routes the request to the right Realize MCP tool(s), enforces the search_account…
