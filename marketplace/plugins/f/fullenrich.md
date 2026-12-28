---
title: "FullEnrich"
source_url: https://claude.com/marketplace/plugins/fullenrich
description: "FullEnrich MCP search, enrichment, and CSV/JSON export for AI agents. Find prospects, enrich verified emails and phone numbers via waterfall enrichment (25+ data providers), and export results. Includes 9 guided skills for prospecting, CSV enrichment, outreach, sequences, meeting prep, talent sourcing, lookalikes, org charts, and optional orchestration of a separately connected CRM MCP."
updated: 2026-12-28
---

# FullEnrich

FullEnrich MCP search, enrichment, and CSV/JSON export for AI agents. Find prospects, enrich verified emails and phone numbers via waterfall enrichment (25+ data providers), and export results. Includes 9 guided skills for prospecting, CSV enrichment, outreach, sequences, meeting prep, talent sourcing, lookalikes, org charts, and optional orchestration of a separately connected CRM MCP.

[Add to Claude](https://claude.ai/plugins/id/b6f58603-f016-40c1-9c15-fcd22e418efe%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Sales, Contacts and leads, Files and documents
- **Source:** [GitHub](https://github.com/fullenrich/fullenrich-skills)
- **Listed:** July 2026
- **More info:** [Developer website](https://docs.fullenrich.com/)

## What’s included

### Connectors

- **Fullenrich**: Connects to mcp.fullenrich.com
  - Plugin URL: `https://mcp.fullenrich.com/mcp`
  - Sign-in: Required
  - Tools: `enrich_bulk`, `enrich_search_contact`, `export_companies`, `export_contacts`, `export_enrichment_results`, `get_credits`, `get_enrichment_results`, `list_functions_subfunctions`, `list_industries`, `list_seniorities`, `search_companies`, `search_contact_by_email`, `search_people`

### Skills

- **full-crm**: Use when the user wants to move already enriched contacts into a CRM and has a separate CRM MCP connected. Orchestrates that separately connected CRM MCP: confirms the connector, proposes field mappin…
- **full-csv**: Use when the user uploads a CSV file containing contacts (LinkedIn URLs, names + companies, or any combination) and wants to enrich them with verified emails and phone numbers via FullEnrich. Parses t…
- **full-lookalike**: Use when the user has a LinkedIn profile and wants to find similar people — same type of role, seniority, industry, and company size. Acts as a Sales Ops / RevOps specialist: analyzes the source profi…
- **full-meeting**: Use when the user has an upcoming meeting and wants a comprehensive brief on the person they're meeting. Acts as a senior meeting strategist: pulls rich profile data (work history, education, skills)
- **full-org**: Use when the user wants to map a company's team structure, visualize the org chart, and identify the right people to contact. Acts as a sales intelligence analyst: searches FullEnrich for employees at…
- **full-outreach**: Use when the user wants to craft hyper-personalized outreach messages for B2B contacts. Acts as a senior outreach strategist: captures the user's voice and value prop through a discovery questionnaire…
- **full-prospecting**: Use when the user wants to find and enrich B2B contacts matching an ICP. Triggers on: "find me contacts", "build a prospect list", "search for people", "enrich leads", or any request describing a targ…
- **full-sequence**: Use when the user wants to design and deploy a multi-touch outreach sequence. Acts as a senior outbound strategist: designs the sequence architecture (touchpoints, timing, channels, conditional branch…
- **full-talent**: Use when the user wants to source candidates for a role. Acts as a senior talent acquisition partner and headhunter: runs a deep conversational intake to understand the role, team, and hiring context,…
