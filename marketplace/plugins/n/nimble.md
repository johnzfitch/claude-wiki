---
title: "Nimble"
source_url: https://claude.com/marketplace/plugins/nimble
description: "Nimble web data toolkit — search, extract, map, crawl the web and work with structured data agents"
updated: 2026-12-28
---

# Nimble

Nimble web data toolkit — search, extract, map, crawl the web and work with structured data agents

[Add to Claude](https://claude.ai/plugins/id/9148d942-7ece-47d8-b7be-731fd70a594e%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install nimble@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Contacts and leads, Databases, Files and documents, Websites
- **Source:** [GitHub](https://github.com/nimbleway/agent-skills)
- **Listed:** March 2026
- **More info:** [Developer website](https://www.nimbleway.com/)

Nimble gives Claude the ability to fetch, search, scrape, and crawl the live web. It provides two complementary skills: a **Web Expert** for immediate data retrieval and a reusable **Agent Builder** for creating structured extraction workflows that run at scale. The toolkit connects to Nimble's cloud infrastructure via MCP and the Nimble CLI, with pre-built agents covering 50+ popular websites for structured data extraction out of the box.

The Web Expert skill handles one-off fetches, real-time lookups, and live research. It can extract content from any URL, run web searches across eight focus modes (general, coding, news, academic, shopping, social, geo, and location), discover URLs with site mapping, and bulk-crawl entire website sections. Results are returned as structured data tables with automatic render-tier escalation for difficult pages.

The Agent Builder skill lets you create, refine, and publish reusable extraction agents for recurring data needs. It searches existing agents first, supports interactive testing with schema previews, and can generate batch scripts for large-scale runs (50+ items). Built agents automatically become available to the Web Expert, forming a feedback loop between ad-hoc extraction and repeatable pipelines.

**How to use:** Ask Claude to fetch or scrape a webpage (e.g., "scrape the product listings from this URL"), search the web ("search for recent funding rounds in AI startups"), discover URLs on a site ("map all blog post URLs on example.com"), or build a reusable extractor ("build an agent to extract job listings from LinkedIn"). You can also use the `/search` command for quick web lookups (e.g., `/search latest Python release notes`).

## What’s included

### Connectors

- **Nimble**: Connects to mcp.nimbleway.com
  - Plugin URL: `https://mcp.nimbleway.com/mcp`
  - Sign-in: Required
  - Tools: `nimble_search`, `nimble_extract`, `nimble_extract_async`, `nimble_map`, `nimble_crawl_run`, `nimble_crawl_status`, `nimble_crawl_list`, `nimble_crawl_terminate`, `nimble_task_results`, `nimble_agents_list`, `nimble_agents_get`, `nimble_agents_run`, `nimble_agent_run_async`, `nimble_agents_status`, `nimble_agents_generate`, `nimble_agents_publish`, `nimble_agents_update_from_agent`, `nimble_agents_update_session`

### Skills

- **brand-mention-monitor**: Scans Reddit, X, LinkedIn, Instagram, TikTok, YouTube, blogs, news, and review platforms for brand mentions — scoring each across four dimensions (reach, velocity, sentiment, and risk-topic match) so…
- **company-deep-dive**: Use this skill ANY TIME the user asks about a specific company. Triggers: "tell me about [company]", "research [company]", "what does [company] do", "who is [company]", "look up [company]", "company d…
- **competitor-intel**: Searches the live web via Nimble APIs to monitor competitors and produce a structured intelligence briefing. Runs parallel searches for news, product launches, hiring signals, and funding — then compa…
- **competitor-positioning**: Tracks how competitors position themselves online — scrapes homepages, features, pricing, and blogs to extract messaging, value props, CTAs, and pricing models. Compares against previous snapshots to…
- **healthcare-providers-enrich**: Fills gaps in existing healthcare practitioner lists — adds missing phone numbers, credentials, specialties, contact info, education, reviews, and regulatory data. Triggers: "enrich my provider list",…
- **healthcare-providers-extract**: Extracts structured practitioner data from healthcare practice websites. Returns names, credentials, specialties, contact info, and education for every provider on a practice's site. Use when user ask…
- **healthcare-providers-verify**: Validates practitioner credentials and license status against the NPI registry. Cross-references specialties, credentials, and practice addresses against official records. Returns Verified / Partially…
- **launch-monitor**: Monitors press, social, developer communities, and competitor channels from any point around a product launch — tracking sentiment, flagging mischaracterizations, surfacing competitor responses, and r…
- **local-places**: Discovers, enriches, and scores local businesses in any neighborhood using Nimble Web Search Agents (WSAs) and web data. Returns a structured, ranked list with confidence scores, reviews, social prese…
- **market-finder**: Discovers all businesses of a given type in any geography using Nimble WSAs. Two modes: Discovery finds businesses from scratch; Audit compares a user's existing list (Google Sheet, CSV, inline) again…
- **meeting-prep**: Researches meeting attendees and their companies before any meeting using real-time web data. Surfaces roles, recent activity, company context, and talking points — then maps cross-attendee relationsh…
- **nimble-databricks-data-products**: Builds Databricks data products from live web data, end to end: discovers the right Nimble web-data agents, scrapes into Delta tables, and produces an AI/BI dashboard and/or a deployed Databricks App…
- **nimble-web-expert**: Get web data now — fast, incremental, immediately responsive to what the user needs. The only way Claude can access live websites. USE FOR: - Fetching any URL or reading any webpage - Scraping prices,…
- **seo-intel**: SEO intelligence toolkit covering the full lifecycle via live web data: keyword research, rank tracking, site audits, content gap analysis, competitor keyword reverse-engineering, AI visibility across…
- **talent-sourcing**: Finds qualified candidates for a role by searching LinkedIn, Indeed, GitHub, and other professional platforms using Nimble Web Search Agents. Accepts a job description, role title, or freeform request…

### Commands

- **/search**: Web search (default for all search and research queries)

### Agents

- **nimble-analyst**: Deep analysis agent for Nimble business skills. Use when a skill needs to synthesize research findings, cross-reference data, produce structured reports, or make strategic assessments. Has persistent…
- **nimble-researcher**: Fast data gathering agent for Nimble business skills. Use proactively when a skill needs to search the web, find news, or gather raw data about companies, competitors, or people. Optimized for speed a…
