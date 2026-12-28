---
title: "Apollo"
source_url: https://claude.com/marketplace/plugins/apollo
description: "Prospect, enrich leads, load outreach sequences, and query sales analytics with Apollo.io — one-click MCP server integration for Claude Code and Cowork."
updated: 2026-12-28
---

# Apollo

Prospect, enrich leads, load outreach sequences, and query sales analytics with Apollo.io — one-click MCP server integration for Claude Code and Cowork.

[Add to Claude](https://claude.ai/plugins/id/62a06582-cfc2-438c-9a0f-535523391bd1%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=apollo)
- **Categories:** Sales, Contacts and leads, Tickets and tasks
- **Source:** [GitHub](https://github.com/apolloio/apollo-mcp-plugin)
- **Listed:** April 2026
- **More info:** [Developer website](https://www.apollo.io/)

The Apollo plugin offers 3 pre-built skills that chain multiple Apollo APIs into complete sales workflows — no manual steps, no tab switching. Enrich any contact from a name, email, or LinkedIn URL. Prospect by describing your ICP in plain English and get ranked leads. Find, enrich, and load contacts into a sequence in one shot.

**Instant contact enrichment:**  
"Who is the CEO of Figma?" — Apollo returns a full contact card with email, phone, title, location, and company details in seconds, even for fuzzy lookups where an exact match isn't available.

**ICP-driven prospecting:**  
"Find me 20 CFOs at Series B fintech companies in the US with over 200 employees." — Apollo searches for matching companies, bulk-enriches firmographic data, finds decision-makers, and returns a ranked lead table with ICP fit scores.

**One-shot sequence loading:**  
"Find and enroll decision-makers at my top 10 target accounts into my Q1 outbound sequence." — Apollo finds the contacts, enriches them, deduplicates, and bulk-loads them into your sequence with a full enrollment summary before and after enrollment.

## What’s included

### Connectors

- **Apollo** (Auto-connect): Connects to mcp.apollo.io
  - Plugin URL: `https://mcp.apollo.io/mcp`
  - Sign-in: Required
  - Tools: `apollo_enrich_organization`, `apollo_enrich_person`, `apollo_bulk_enrich_people`, `apollo_search_people`, `apollo_search_organizations`, `apollo_search_contacts`, `apollo_get_job_postings`, `apollo_create_contacts`, `apollo_update_contacts`, `apollo_search_sequences`, `apollo_add_contacts_to_sequence`, `apollo_remove_contacts_from_sequence`, `apollo_list_email_accounts`

### Skills

- **analytics**: Instant sales analytics. Ask any performance question — emails, calls, meetings, tasks, opportunities, sequences, conversation intelligence — and get formatted tables with real Apollo data.
- **enrich-lead**: Instant lead enrichment. Drop a name, company, LinkedIn URL, or email and get the full contact card with email, phone, title, company intel, and next actions.
- **gtm-strategist**: Turns a sales or pipeline goal into an opinionated, executable GTM play using Apollo.
- **prospect**: Full ICP-to-leads pipeline. Describe your ideal customer in plain English and get a ranked table of enriched decision-maker leads with emails and phone numbers.
- **sequence-load**: Find leads matching criteria and bulk-add them to an Apollo outreach sequence. Handles enrichment, contact creation, deduplication, and enrollment in one flow.
