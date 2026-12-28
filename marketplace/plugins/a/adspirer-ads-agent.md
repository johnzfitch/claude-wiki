---
title: "Adspirer"
source_url: https://claude.com/marketplace/plugins/adspirer-ads-agent
description: "Cross-platform ad management for Google Ads, Meta Ads, TikTok Ads, and LinkedIn Ads. 91 tools for keyword research, campaign creation, performance analysis, and budget optimization."
updated: 2026-12-28
---

# Adspirer

Cross-platform ad management for Google Ads, Meta Ads, TikTok Ads, and LinkedIn Ads. 91 tools for keyword research, campaign creation, performance analysis, and budget optimization.

[Add to Claude](https://claude.ai/plugins/id/7bb5ea42-d7d7-4256-89d7-5798f5dc9c83%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install adspirer-ads-agent@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Marketing, APIs
- **Source:** [GitHub](https://github.com/amekala/adspirer-mcp-plugin)
- **Listed:** March 2026
- **More info:** [Developer website](https://www.adspirer.com/)

Manage advertising campaigns across Google Ads, Meta Ads, TikTok Ads, and LinkedIn Ads through natural language. Adspirer Ads Agent provides 91 tools spanning keyword research, campaign creation, performance analysis, and budget optimization — all accessible conversationally. Google Ads coverage includes search campaigns, Performance Max, asset management, and ad extensions. LinkedIn Ads tools handle sponsored content, lead generation forms, and audience targeting. Meta Ads supports image and carousel campaigns with audience management, and TikTok Ads covers in-feed campaigns and asset validation.

The plugin connects to your advertising accounts via OAuth 2.1 authentication through your Adspirer account. A built-in best practices skill guides campaign creation with platform-specific workflows, budget minimums, and safety confirmations — ensuring you always confirm before spending real money.

**How to use:** Run `/campaign-performance google_ads last 30 days` to pull performance metrics with strategic recommendations across any connected platform. Use `/keyword-research emergency plumbing business in Chicago` to get keyword suggestions with search volume, CPC ranges, and budget guidance. Ask conversationally to create campaigns, such as "Create a Google Performance Max campaign for luxury watches targeting New York with a $50/day budget" or "Set up a LinkedIn sponsored content campaign targeting CFOs in the finance industry."

## What’s included

### Connectors

- **Adspirer**: Connects to mcp.adspirer.com

### Skills

- **adspirer-agent**: Paid-media advertising agent behavior for Adspirer — create, analyze, and optimize ad campaigns across Google Ads, Meta, TikTok, LinkedIn, Amazon, and ChatGPT Ads. Use for any request about ads, campa…
- **adspirer-amazon-ads**: Create and manage Amazon Ads through Adspirer — Sponsored Products, Sponsored Brands, and Sponsored Display, with ASIN targeting, search-term reports, ACoS, and bid optimization. Use for anything on A…
- **adspirer-chatgpt-ads**: Create and manage ChatGPT Ads (OpenAI Ads) through Adspirer — ads that appear inside ChatGPT responses. Use for OpenAI Ads, ChatGPT advertising, chat card ads, or placing ads in ChatGPT. Covers the on…
- **adspirer-creative**: Write and refresh ad creative with Adspirer — headlines, descriptions, primary text, and ad copy for Google, Meta, TikTok, LinkedIn, and Amazon, plus diagnosing and fixing creative fatigue when CTR fa…
- **adspirer-docs**: Answer questions about Adspirer itself — pricing, plans, quota and tool-call limits, what Adspirer can do, connecting an ad account, supported platforms and AI clients, security, and troubleshooting.
- **adspirer-get-started**: Install and set up Adspirer — the AI advertising agent for Google Ads, Meta Ads (Facebook & Instagram), TikTok Ads, LinkedIn Ads, Amazon Ads, and ChatGPT Ads. Use when asked to "install adspirer", "se…
- **adspirer-google-ads**: Create and manage Google Ads campaigns through Adspirer — Search, Performance Max, Demand Gen, YouTube, and Display. Use for Google Ads keywords, search terms, quality score, bid strategies, sitelinks…
- **adspirer-launch**: Plan and launch a new ad campaign with Adspirer — start, create, set up, or launch campaigns on one or several platforms, choose which channel fits the goal, and split a budget across channels. Campai…
- **adspirer-linkedin-ads**: Create and manage LinkedIn Ads through Adspirer — sponsored content, single image, video, carousel, text ads, and lead-gen forms with B2B job-title, company, and industry targeting. Use for anything o…
- **adspirer-mcp**: How to call the Adspirer MCP hub correctly — the router two-step (action "list_tools" then action "execute" with tool_name), the direct tools search_tools and get_tool_schema, per-platform account IDs…
- **adspirer-meta-ads**: Create and manage Meta Ads (Facebook and Instagram) through Adspirer — image, video, carousel, and lead-gen campaigns, ad sets, audiences, pixels, and creative fatigue. Use for anything on Facebook, I…
- **adspirer-optimize**: Find and fix wasted ad spend with Adspirer — cut spend that isn't converting, add negative keywords, exclude audiences and placements, reallocate budget to what works, and check whether campaigns are…
- **adspirer-performance-review**: Review ad performance across platforms with Adspirer — how are my ads doing, weekly or monthly reports, a cross-channel scorecard, CPA, ROAS, CTR, spend trends, and auditing whether conversion trackin…
- **adspirer-setup**: Set up your brand workspace — connect to Adspirer, scan brand docs, pull campaign data, and create CLAUDE.md. Use on first time in a new brand folder, or when the user wants to refresh brand context.
- **adspirer-tiktok-ads**: Create and manage TikTok Ads through Adspirer — in-feed video, Spark Ads, carousel, app promotion, and conversions campaigns. Use for anything on TikTok. Covers the pixel-placement rule that causes mo…

### Commands

- **/performance-review**: Run a cross-platform performance review for this brand
- **/refresh-brand-context**: Re-scan brand docs and update CLAUDE.md with latest info
- **/setup**: Set up your brand workspace — connect to Adspirer and pull campaign data
- **/wasted-spend**: Find and fix wasted ad spend across all platforms
- **/write-ad-copy**: Write brand-voice-compliant ad copy for a specific platform

### Agents

- **performance-marketing-agent**: Brand-specific performance marketing agent. Connects to Adspirer MCP for live ad platform data, bootstraps brand workspaces, and manages campaigns across Google Ads, Meta Ads, Amazon Ads, ChatGPT Ads,…
