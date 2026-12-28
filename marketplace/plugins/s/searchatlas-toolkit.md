---
title: "SearchAtlas Toolkit"
source_url: https://claude.com/marketplace/plugins/searchatlas-toolkit
description: "Official SearchAtlas command-line toolkit — SEO, GBP, PPC, content, and AI visibility workflows powered by the SearchAtlas MCP."
updated: 2026-12-28
---

# SearchAtlas Toolkit

Official SearchAtlas command-line toolkit — SEO, GBP, PPC, content, and AI visibility workflows powered by the SearchAtlas MCP.

[Add to Claude](https://claude.ai/plugins/id/4727d116-f5cd-406c-a935-310f39677a03%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Marketing, Reference docs, Websites
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/search-atlas-group/amm-toolkit)
- **Listed:** May 2026
- **More info:** [Developer website](https://github.com/search-atlas-group/amm-toolkit)

## What’s included

### Connectors

- **Searchatlas**: Connects to mcp.searchatlas.com

### Skills

- **using-searchatlas**: Foundational routing rules, golden rules, and parameter reference for the SearchAtlas toolkit. Use whenever the user works on SEO, Google Business Profile (GBP), PPC / Google Ads, content generation,…

### Commands

- **/build-website**: Generate a brand new marketing website from brand vault data via SearchAtlas Website Studio — guided end-to-end from brand intake through market research, design selection, content generation, and liv…
- **/business-report**: Single-business deep dive — pulls OTTO project data, brand vault, Site Explorer, GBP, PPC, and LLM visibility from SearchAtlas, then presents a structured report with actionable recommendations and sa…
- **/help**: Command reference — list of all /searchatlas:\* commands with descriptions of which SearchAtlas capabilities each one uses.
- **/launch-website**: Plan a complete new-site launch — site architecture, per-page SEO briefs with keywords/metadata/schemas/FAQs, and tracking setup — grounded in live SearchAtlas MCP data. Opinionated toward local servi…
- **/my-account**: Account overview — lists all OTTO projects, brand vaults, GBP locations, PPC campaigns, content artifacts, and AI visibility projects across the user's SearchAtlas account, with quota summary.
- **/onboard-client**: Guided wizard to onboard a new client into SearchAtlas. Supports two paths — pulling full brand data automatically from an existing SearchAtlas brand vault, or building one from manual input. Sets up…
- **/rebuild-website**: Refresh or regenerate an existing website via SearchAtlas Website Studio — consumes scout diagnostic output as source of truth, executes the redesign/migration layer, and publishes the rebuilt site vi…
- **/run-content**: Content generation pipeline — topical maps, article drafting, brand-vault-driven voice profile, publication scheduling via SearchAtlas Content Genius.
- **/run-gbp**: GBP optimization workflow using SearchAtlas's GBP suite — covers location audit, AI-powered recommendations, posts generation, reviews automation, citations, and photo management for both first-time s…
- **/run-ppc**: PPC campaign setup and maintenance using SearchAtlas's PPC tools — syncs with Google Ads, builds keyword clusters, generates ad content, launches Smart Ads campaigns, and reviews performance metrics.
- **/run-pr**: Authority building — press release drafting and distribution via SearchAtlas Press platform; backlink acquisition through cloud stacks and digital PR outreach campaigns.
- **/run-seo**: Monthly SEO workflow using SearchAtlas's holistic SEO scoring, OTTO recommendations, content health checks, indexer status, and keyword tracking — covers both new client onboarding and ongoing monthly…
- **/run-visibility**: AI visibility audit — brand mentions across ChatGPT, Claude, Gemini, Perplexity; sentiment, share of voice, and citation tracking via SearchAtlas's LLM Visibility tool.
- **/scout**: Read-only diagnostic across SEO, GBP, PPC, content, and AI visibility. Uses SearchAtlas's holistic SEO scoring, Site Explorer, GBP audit, and AI visibility tools to give you a full picture and priorit…
- **/security-scan**: Scan any Git repository for security risks before running it on your machine — works immediately with zero tools installed, gets more thorough as better tools become available, always produces a plain…
- **/send-circle**: Post to Circle space via Circle API v2. API key from CIRCLE_API_KEY.
- **/send-discord**: Post results to Discord via webhook. Webhook URL from DISCORD_WEBHOOK_URL env var.
- **/send-email**: Email results via the Resend REST API. Free tier 100/day. API key from RESEND_API_KEY, sender from EMAIL_FROM.
- **/send-slack**: Post results to Slack via Incoming Webhooks. Supports multiple named channels via SLACK_WEBHOOK\_{NAME} env vars (e.g., SLACK_WEBHOOK_SEO, SLACK_WEBHOOK_PPC). Default channel uses SLACK_WEBHOOK_URL.
- **/setup-integrations**: Interactive wizard to connect your existing tools (HubSpot, ClickUp, Linear, Notion, Slack, Gmail, Google Calendar, GitHub) to Claude Code — guides through OAuth flows and API token setup one integrat…
- **/summit-shot**: Atomic single-play executor for the 19 plays taught at the SearchAtlas Summit. Intentionally bounded by default — 1 article draft, 1 PR draft, no auto-deploys. Use /searchatlas:summit-shot {N} to run…
- **/sync-client**: Two-way sync between a client's local brand-profile.md and their SearchAtlas brand vault. Push local changes up to SearchAtlas, pull remote updates down to the local file, or run a full bidirectional…

### Hooks

- **SessionStart**: Runs when a session starts
