---
title: "Bright Data"
source_url: https://claude.com/marketplace/plugins/brightdata-plugin
description: "Web scraping, Google search, data extraction & MCP via Bright Data. Bot detection, CAPTCHA bypass, 40+ sites, 7 skills"
updated: 2026-12-28
---

# Bright Data

Web scraping, Google search, data extraction & MCP via Bright Data. Bot detection, CAPTCHA bypass, 40+ sites, 7 skills

Claude Code:

```
claude plugin install brightdata-plugin@claude-plugins-official
```

- **Install in:** Claude Code
- **Made by:** [Bright Data](https://brightdata.com)
- **Source:** [GitHub](https://github.com/brightdata/skills.git)

Integrates Bright Data's web infrastructure into Claude Code, giving your agent the ability to scrape any webpage as clean markdown (bypassing bot detection, CAPTCHAs, and JavaScript rendering), search Google with structured JSON results, and extract structured data from 40+ major websites including Amazon, LinkedIn, Instagram, TikTok, YouTube, Facebook, Reddit, and more. The plugin provides 9 skills spanning web scraping, search, structured data feeds, a guided scraper builder, and access to 60+ MCP tools for advanced browser automation and data collection.

The scraper builder skill walks you through a 6-phase workflow for creating production-ready scrapers — from requirements gathering and site reconnaissance to selector extraction, pagination handling, and final assembly. Background skills provide best-practice references for Bright Data's Web Unlocker, SERP API, Web Scraper API, Browser API, and Python SDK, ensuring your agent writes correct, efficient integration code.

How to use — try prompts like: `"Scrape https://example.com as markdown"` to fetch any webpage as clean text, `"Search Google for 'best hiking trails in Colorado'"` to get structured search results, `"Get the product details from this Amazon URL"` or `"Extract the Instagram profile data for @natgeo"` to pull structured data from supported platforms. Use `"Build me a scraper for product listings on this site"` to launch the guided scraper builder, or `"Use Bright Data MCP to search and scrape results about renewable energy"` to orchestrate the full suite of 60+ MCP tools for complex data collection workflows.
