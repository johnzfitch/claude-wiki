---
title: "Tavily"
source_url: https://claude.com/marketplace/plugins/tavily
description: "Build AI applications with real-time web data using Tavily's search, extract, crawl, and research APIs."
updated: 2026-12-28
---

# Tavily

Build AI applications with real-time web data using Tavily's search, extract, crawl, and research APIs.

[Add to Claude](https://claude.ai/plugins/id/6640f0b6-e42b-4ec9-b70c-65b1560c5bfc%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install tavily@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Papers and articles, Reference docs, Websites
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/tavily-ai/skills)
- **Listed:** June 2026
- **More info:** [Developer website](https://docs.tavily.com/), [Privacy policy](https://www.tavily.com/privacy)

Tavily brings real-time web intelligence into Claude Code through a suite of search, extraction, crawling, and research skills powered by the Tavily CLI. Search the web with LLM-optimized results, extract clean content from URLs (including JavaScript-rendered pages), crawl entire websites into local markdown files, discover all URLs on a site with the map skill, and run comprehensive AI-powered research that synthesizes multiple sources into cited reports.

Key features include domain and time-range filtering, multiple search depths (ultra-fast to advanced), topic-specialized queries (general, news, finance), semantic content filtering for crawls, and research reports with configurable citation formats (numbered, MLA, APA, Chicago). Results are structured as JSON for easy downstream processing.

**How to use:** Ask Claude to search the web and it will use Tavily automatically — try prompts like "search for the latest developments in quantum computing", "extract the content from this URL", "crawl the docs at docs.example.com and save them locally", "map all the URLs on example.com", or "research the competitive landscape for AI code editors and cite your sources". You can also use the skills directly: `/tavily-search`, `/tavily-extract`, `/tavily-crawl`, `/tavily-map`, and `/tavily-research`.

Requires a Tavily API key from tavily.com. After installing, authenticate with the Tavily CLI to get started.

## What’s included

### Connectors

- **Tavily**: Connects to mcp.tavily.com
  - Plugin URL: `https://mcp.tavily.com/mcp`
  - Sign-in: Required
  - Tools: `tavily_search`, `tavily_extract`, `tavily_crawl`, `tavily_map`, `tavily_research`

### Skills

- **tavily-entity**: Fill in a company, person, or organization for a CRM from the web, using Tavily, including a CSV of rows the user already has. Identifies the right entity when others share the name, then fills the fi…
- **tavily-list**: Build a deduplicated table of matches for a set, using Tavily. The table is what search returned, not every match that exists. Use when the user wants a list, all of something, or a table with duplica…
- **tavily-monitor**: Build a Tavily search or extraction that runs on a cadence, with a saved baseline. Search monitors set max_age_hours to the interval so a cached copy from before it is not returned. Use when the user…
- **tavily-research**: Research a topic in depth with Tavily. Use this skill when a question needs many sources gathered and weighed together: analysing a market, policy, technology or trend, comparing options across severa…
- **tavily-sdk**: Build production-ready Tavily integrations with best practices baked in. Reference documentation for developers using coding assistants to implement web search, content extraction, crawling, and resea…
- **tavily-search**: Use this skill whenever a task needs the web: searching for information, checking current facts or news, finding sources, reading a URL, finding a page on a site, or collecting many pages from a site.…

### Hooks

- **SessionStart**: Runs when a session starts
