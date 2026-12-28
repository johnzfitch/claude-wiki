---
title: "Adspirer Search Ads"
source_url: https://claude.com/marketplace/plugins/adspirer-search-ads
description: "Run Google Ads and Microsoft Advertising (Bing Ads) search campaigns from Claude through Adspirer's hosted Search Ads MCP server. Research Google keywords with live CPC and search volume, review search terms and add negative keywords, find wasted spend, check impression share and Quality Score, and manage bids, budgets and responsive search ad copy across Search, Shopping and Performance Max. It…"
updated: 2026-12-28
---

# Adspirer Search Ads

Run Google Ads and Microsoft Advertising (Bing Ads) search campaigns from Claude through Adspirer's hosted Search Ads MCP server. Research Google keywords with live CPC and search volume, review search terms and add negative keywords, find wasted spend, check impression share and Quality Score, and manage bids, budgets and responsive search ad copy across Search, Shopping and Performance Max. It can also read Google Analytics 4, Search Console and Tag Manager when you connect them, and audit

[Add to Claude](https://claude.ai/plugins/id/a551a8a6-7df1-42a8-aaa8-38aa25197efc%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Adspirer
- **Categories:** Marketing, APIs, Websites
- **Source:** [GitHub](https://github.com/adspirer/adspirer-search-ads-claude-plugin)
- **Listed:** December 2026
- **More info:** [Developer website](https://www.adspirer.com/), [Documentation](https://www.adspirer.com/docs/ai-clients/claude-code), [Privacy policy](https://www.adspirer.com/privacy), [Terms of service](https://www.adspirer.com/terms)

## What’s included

### Connectors

- **Adspirer Search Ads**: Connects to mcp.adspirer.com
  - Plugin URL: `https://mcp.adspirer.com/search-ads`
  - Sign-in: Required
  - Tools: `activate_ad_accounts`, `audit_conversion_tracking`, `bing_ads_read`, `bing_ads_write`, `competitor_ads_research`, `get_campaign_performance`, `get_connections_status`, `get_tool_schema`, `get_usage_status`, `google_ads_read`, `google_ads_write`, `google_analytics`, `google_search_console`, `google_tag_manager`, `start_here`

### Skills

- **adspirer-search-agent**: Coordinate Google and Microsoft paid-search tasks, preserve brand context, and route to focused Adspirer skills with approval before changes.
- **adspirer-search-campaigns**: Plan and create user-approved paused Google Ads or Microsoft Advertising campaigns from research.
- **adspirer-search-competitors**: Research public competitor ads and messaging for user-supplied domains through Adspirer Search Ads.
- **adspirer-search-creative**: Write and refresh Google and Microsoft search-ad copy, using brand evidence, supported formats, and approval-controlled updates.
- **adspirer-search-docs**: Answer questions about Adspirer itself — pricing, plans, quota and tool-call limits, what Adspirer can do, connecting an ad account, supported platforms and AI clients, security, and troubleshooting.
- **adspirer-search-google-ads**: Create and manage Google Ads campaigns through Adspirer — Search, Performance Max, Demand Gen, YouTube, and Display. Use for Google Ads keywords, search terms, quality score, bid strategies, sitelinks…
- **adspirer-search-google-analytics**: Analyze GA4 acquisition, landing pages, and conversion events for paid-search decisions using authorized Google Analytics properties.
- **adspirer-search-google-search-console**: Research organic queries and landing-page search performance to inform paid-search planning with Google Search Console.
- **adspirer-search-google-tag-manager**: Inspect Google Tag Manager tracking configuration and plan approved measurement fixes for search advertising.
- **adspirer-search-keywords**: Research paid-search keyword opportunities, intent, match types, and negative-keyword candidates for Google Ads.
- **adspirer-search-mcp**: Discover and safely use the Adspirer Search Ads MCP tools. Load before any tool call through this plugin.
- **adspirer-search-measurement**: Audit search-ad conversion tracking and investigate performance using available Google Analytics, Search Console, and Tag Manager tools.
- **adspirer-search-microsoft-ads**: Plan and manage Microsoft Advertising and Bing Ads campaigns through Adspirer's Search Ads connector.
- **adspirer-search-optimize**: Analyze Google paid-search waste and budget pacing, inspect Microsoft campaigns, and apply only explicitly approved changes.
- **adspirer-search-performance-review**: Read-only Google Ads and Microsoft Advertising reporting, scorecards, conversion checks, and evidence-backed recommendations.
- **adspirer-search-setup**: Connect Google or Microsoft and optionally build a preserved, user-approved brand workspace from relevant files and live account data.

### Commands

- **/performance-review**: Read-only scorecard for your Google Ads and Microsoft Advertising campaigns, compared with the previous period, with the top problems and next actions.
- **/setup**: Connect Google Ads and Microsoft Advertising to Adspirer, choose the accounts to work on, and get a first look at what is running.
- **/status**: Show which Google Ads and Microsoft Advertising accounts are connected and active on Adspirer Search Ads, and how much of your plan's usage is left.
- **/wasted-spend**: Find Google Ads and Microsoft Advertising spend that is not converting, such as search terms, keywords and campaigns, and propose fixes that are applied only after you approve.

### Agents

- **adspirer-search-advertising-agent**: Research paid-search opportunities and competitor ads, plan Google and Microsoft campaigns, and analyze connected search advertising with explicit approval for changes. Use for multi-step search adver…
