---
title: "Spotify Ads API"
source_url: https://claude.com/marketplace/plugins/spotify-ads-api
description: "Manage Spotify ad campaigns, audiences, measurement, account access, assets, and reporting with natural language and OAuth."
updated: 2026-12-28
---

# Spotify Ads API

Manage Spotify ad campaigns, audiences, measurement, account access, assets, and reporting with natural language and OAuth.

[Add to Claude](https://claude.ai/plugins/id/c6e5b425-0fcf-491d-ac53-eb20242c136a%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install spotify-ads-api@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Marketing, Contacts and leads, Designs and media, Automation and workflows
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/spotify/ads-claude-plugin)
- **Listed:** April 2026
- **More info:** [Developer website](https://github.com/spotify/ads-agentic-tools)

Manage Spotify ad campaigns with natural language. Create campaigns, ad sets, ads, pull reports, and handle OAuth — all through conversation.

## What’s included

### Skills

- **account-admin**: Administer Spotify Ads API businesses and ad accounts: discover businesses and accounts, inspect or update supported profile and billing fields, create businesses or ad accounts, list members and role…
- **ads**: List or get Spotify Ads API ad sets and ads, and stage their creation or updates through drafts by default. Use direct live writes only when explicitly requested.
- **assets**: Upload, list, and manage Spotify Ads API creative assets — audio, video, and images for ad campaigns.
- **audiences**: Manage Spotify Ads API audiences: upload or replace customer lists, create custom web-event or ad-engagement audiences, create lookalikes, list/get/edit audiences, inspect eligible datasets, and delet…
- **build-campaign**: Create a full campaign (campaign + ad sets + ads) from a plain-text description. Parses natural language into structured API calls. Prefers the draft workflow for safer creation with batch validation.…
- **bulk**: Stage batch changes to Spotify Ads API campaigns, ad sets, and ads through drafts by default — pause, resume, budgets, delivery, archive, creative, and tracking changes. Ad set and ad pause, resume, a…
- **campaign-strategy**: Generate Spotify Ads campaign strategy from a landing page, product or business page, brand brief, location page, uploaded creative assets, existing Spotify Ads assets, or a natural-language business…
- **campaigns**: List or get Spotify Ads API campaigns, and stage campaign creation or updates through drafts by default. Use direct live writes only when explicitly requested.
- **change-history**: View a timeline of changes made to campaigns, ad sets, creatives, and other entities in an ad account — who changed what, when, and how.
- **clone**: Clone an existing Spotify Ads API campaign or ad set as a validated draft hierarchy by default, with optional modifications to name, dates, budget, or targeting.
- **configure**: Configure Spotify Ads API credentials via OAuth 2.0 with PKCE or a direct token. Sets up authentication, ad account, and execution preferences.
- **dashboard**: Quick performance overview of all active Spotify ad campaigns — impressions, spend, reach, clicks, and pacing at a glance.
- **drafts**: Default write workflow for Spotify Ads API campaigns, ad sets, and ads. Stage new entities or changes to published entities as drafts, validate them, and publish only after explicit confirmation. Use…
- **export**: Export Spotify Ads API campaign data to CSV — full campaign hierarchies with ad sets, ads, targeting, budgets, and performance metrics for offline review, campaign analysis, or budget reconciliation.
- **measurement-debug**: Diagnose existing Spotify Ads Pixel, Conversions API (CAPI), and dataset implementations when events are missing, stale, duplicated, unexpectedly high or low, not deduplicated, attached to the wrong a…
- **measurement-setup**: Plan and configure Spotify Ads conversion measurement with Spotify Pixel, direct or Google Tag Manager-based Conversions API (CAPI), datasets, advanced matching, mobile apps, event mapping, parameters…
- **media-plan-to-draft**: Turn advertiser or third-party media plans from spreadsheets, CSVs, PDFs, documents, presentations, or text into a source-traceable Spotify Ads implementation plan, enrich and forecast it with live Ad…
- **monitor**: Check Spotify Ads API campaign health — pacing, delivery issues, budget burn rate, stalled campaigns, and underpacing alerts. Use for one-shot health checks or recurring monitoring when the host suppo…
- **report**: Pull Spotify Ads API reporting data — aggregate metrics, audience insights, or async CSV reports.
- **spotify-ads-api-reference**: This skill should be used when the user asks to "call the Spotify Ads API", "create a Spotify ad campaign", "manage Spotify ads", "pull Spotify ad reports", "set up ad sets or ads", "upload ad assets"…

### Agents

- **spotify-ads-request-builder**: Use this agent when the user describes an advertising task in natural language and needs it translated into Spotify Ads API calls.

### Hooks

- **PreToolUse**: Runs before a tool call
