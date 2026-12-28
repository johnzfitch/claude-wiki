---
title: "Zyte Web Data"
source_url: https://claude.com/marketplace/plugins/zyte-web-data
description: "Zyte Web Data for Claude Code"
updated: 2026-12-28
---

# Zyte Web Data

Zyte Web Data for Claude Code

[Add to Claude](https://claude.ai/plugins/id/9e422a0d-ebdc-4583-9342-8bd4191b992d%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install zyte-web-data@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Files and documents, Websites
- **Source:** [GitHub](https://github.com/zytedata/claude-skills)
- **Listed:** June 2026
- **More info:** [Developer website](https://github.com/zytedata/claude-skills)

Turn plain-English prompts into production-ready Scrapy spiders. This plugin provides an end-to-end web scraping workflow powered by the Zyte API — from schema definition and site exploration to code generation, testing, and deployment. It automatically discovers extractable fields from target websites, generates web-poet page objects with pytest test suites, and wires everything into standard Scrapy projects you can run independently.

The plugin handles the full scraping lifecycle: it analyzes target pages (supporting both static HTML and JavaScript-rendered content via Zyte API), builds typed extraction schemas through an interactive approval loop, generates maintainable page objects and navigation spiders, and validates everything with automated test crawls. Projects are scaffolded with all necessary dependencies including scrapy-poet, scrapy-zyte-api, and web-poet.

**How to use:** Run `/scrape` followed by a URL and a description of what you want to extract — for example, `/scrape https://books.toscrape.com extract book titles, prices, and ratings`. The plugin walks you through five stages: defining the extraction schema, analyzing the website structure, creating a Scrapy project, generating page object code, and assembling the spider. You can also deploy finished spiders to Scrapy Cloud for scheduled, monitored crawls with `/scrape-deploy`. Individual stages are available as standalone skills: `/scrape-define` to build a schema, `/scrape-spec` to explore and validate a site, and `/scrape-codegen` to generate extraction code.

## What’s included

### Skills

- **scrape**: End-to-end web scraping workflow — from URL to working spider with web-poet page objects. Use this for full-site or multiple-page crawls that create a new scraping workflow. Do not use for fixing, deb…
- **scrape-add-page-object**: Add an empty web-poet page object to a Scrapy project
- **scrape-analyze-page**: Extract structured data (all available fields with values) from a page saved locally as an HTML file, optionally following a schema. Use this skill only to process already downloaded files. Do not inv…
- **scrape-codegen**: Generate web-poet page object code from an extraction spec
- **scrape-codegen-analyze**: Analyze an HTML page to produce field extraction instructions for code generation
- **scrape-codegen-generate**: Generate web-poet page object code from per-page extraction analyses
- **scrape-create-spider**: Generate a Scrapy spider that wires page objects together
- **scrape-define**: Create a new extraction spec from a URL — explore a detail page, discover fields, quick schema approval
- **scrape-ensure-project**: Ensure a Scrapy project exists with scrapy-poet and Zyte API support
- **scrape-explore-site**: Explore a website to find and save diverse pages (start, list, detail) with classified links
- **scrape-review-schema**: Generate an HTML review page for schema and extracted data verification
- **scrape-scrapy-cloud**: General-purpose Scrapy Cloud skill — deploy projects, schedule spiders, list/stop jobs, and view items or logs. Use when asked to deploy a project or spider to Scrapy Cloud / Zyte Cloud / Scrapinghub,…
- **scrape-spec**: Expand a spec created by /scrape-define — download more pages, compare HTML variants, extract values, optional browser review
- **scrape-zyte-api-stats**: Query usage stats for Zyte API requests that have already been sent, including cost, request volume, response times, status codes, filters, grouping, and pagination. Use this skill whenever answering…
- **scrape-zyte-login**: Set up the user's Zyte account and credentials. Use when the user asks to set up, log in, sign up, or get an API key for Zyte; when ZYTE_API_KEY is missing; when a site is blocked; or before Scrapy Cl…
