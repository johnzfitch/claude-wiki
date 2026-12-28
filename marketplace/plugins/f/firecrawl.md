---
title: "Firecrawl"
source_url: https://claude.com/marketplace/plugins/firecrawl
description: "Scrape, search, crawl, and map the web with a single command."
updated: 2026-12-28
---

# Firecrawl

Scrape, search, crawl, and map the web with a single command.

[Add to Claude](https://claude.ai/plugins/id/543cc003-4da4-45f1-87df-27e542598c47%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install firecrawl@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Files and documents, Papers and articles, Websites
- **Source:** [GitHub](https://github.com/firecrawl/firecrawl-claude-plugin)
- **Listed:** February 2026

Turn any website into clean, LLM-ready markdown or structured data. Firecrawl integrates powerful web scraping, crawling, and search capabilities directly into Claude Code. Scrape single pages, crawl entire sites, map site structures, and search the web — all with automatic JavaScript rendering, anti-bot handling, and proxy rotation built in.

The plugin includes an AI agent for autonomous multi-source data gathering. Just describe the data you need in plain language and the agent finds, navigates, and extracts it across multiple websites — no URLs required. Results can be returned as markdown, HTML, screenshots, links, or structured data matching a custom schema.

**How to use:** After installing, run `/mcp` to sign in to Firecrawl in your browser. Then use these commands to get started:

`/firecrawl:scrape` — Extract a single webpage as clean markdown.  
`/firecrawl:crawl` — Crawl and extract content from an entire website.  
`/firecrawl:search` — Search the web and get scraped results.  
`/firecrawl:map` — Discover all URLs on a site.  
`/firecrawl:agent` — Describe what data you need and let the AI agent autonomously find and extract it.

You can also use Firecrawl's tools directly in conversation: ask Claude to scrape a URL, search the web for information, or gather competitive research across multiple sites. Supports self-hosted Firecrawl instances via custom API endpoint configuration.

## What’s included

### Skills

- **firecrawl**: Any live-web task via the Firecrawl CLI — including ordinary web research: searching the web, reading or extracting pages, gathering sources, discovering site URLs, bulk extraction, downloading a site…
- **firecrawl-agent**: Autonomous multi-page extraction into structured JSON. Use when the user wants website data matching a schema — pricing tiers, product listings — beyond a single-page scrape.
- **firecrawl-crawl**: Bulk-extract many pages from one site or section. Use for "crawl", "everything under /docs", or content spanning linked pages.
- **firecrawl-developer-index**: Search issues, merged pull requests, READMEs, and documentation. Use when the question is how a library or API behaves, what an error means, or whether a bug was fixed; prefer this over a general web…
- **firecrawl-download**: Save a site or section as local files (markdown, screenshots). Use for "download the site", offline docs, or a local copy for reference.
- **firecrawl-interact**: Drive a live browser on a scraped page: click, fill forms, log in, paginate, infinite-scroll. Use when content requires interaction or a scrape failed or returned incomplete content.
- **firecrawl-map**: Discover and list a site's URLs, with search filtering. Use for "map the site" or "find the URL for" requests — when the user knows the site but not the exact page, or wants site structure.
- **firecrawl-monitor**: Alert by webhook/email on web changes — use for "monitor/watch/track/alert me when": recurring checks on known URLs (prefer over repeated one-off scrapes) or web-wide watches for new results (queries…
- **firecrawl-parse**: Convert a local file (PDF, DOCX, XLSX, HTML, …) to markdown, or answer questions about its content. Use whenever the input is a file path, not a URL.
- **firecrawl-research-index**: Find the papers that answer a research query in Firecrawl's research paper index — a corpus of paper abstracts whose largest share is biomedical and life-science literature (PubMed, bioRxiv, medRxiv),…
- **firecrawl-scrape**: Extract a URL's content as clean markdown, including JS-rendered pages. Use whenever the user provides a URL and wants its content; prefer over WebFetch.
- **firecrawl-search**: Web search with full page content. Use when no URL is known: finding sources, articles, or news. For papers use firecrawl-research-index; for library, API, error, or bug questions use firecrawl-develo…

### Commands

- **/skill-gen**: Generate a complete Agent Skill from a documentation URL using Firecrawl
