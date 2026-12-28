---
title: "Toffu"
source_url: https://claude.com/marketplace/plugins/toffu
description: "AI advertising agent for Google Ads, Meta Ads (Facebook Ads, Instagram), TikTok Ads, LinkedIn Ads, Microsoft Ads (Bing Ads): campaigns, ads performance, wasted…"
updated: 2026-12-28
---

# Toffu

AI advertising agent for Google Ads, Meta Ads (Facebook Ads, Instagram), TikTok Ads, LinkedIn Ads, Microsoft Ads (Bing Ads): campaigns, ads performance, wasted ad spend, budget changes you approve.

[Add to Claude](https://claude.ai/directory/915e7e6d-7eaa-4508-b13e-40c5e7d0ed79)

- **Developer tier:** Verified
- **Categories:** Data & analytics, Sales & marketing
- **Made by:** [Toffu AI](https://toffu.ai/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.toffu.ai/mcp`
- **Listed:** October 2026
- **More info:** [Documentation](https://toffu.ai/docs), [Support](mailto:support@toffu.ai), [Privacy policy](https://toffu.ai/privacy)

Toffu is an AI marketing teammate for agencies and in-house teams. Connect your ad accounts and analytics once in Toffu (Google Ads, Meta, LinkedIn, TikTok, Microsoft Ads, Pinterest, Reddit, X, DV360, GA4 and more), then ask Claude about them in plain language.

Try:

\- "Where did my Google and Meta spend go last week, and what did it return?"

\- "Which Meta ads are fatiguing? Show the creatives and what to test next."

\- "Find wasted spend in my search terms and propose negative keywords."

\- "Run a health check on all my ad accounts."

What you get:

\- Cross-platform performance in one answer: spend, conversions, ROAS and CPA, with breakdowns by campaign, ad set, ad, age, placement or region.

\- Creative reports, account health checks and wasted-spend reviews.

\- Your workspace's own skills (the playbooks your team saved) load by themselves in clients that support the MCP skills extension; other clients get them through get_account_context.

\- Deep analysis and drafts from the Toffu agent through send_message.

Tools that can change things, and how each is confirmed:

\- propose_change, propose_create_campaign, propose_create_ad_set, propose_create_ad, propose_update_campaign, propose_update_ad_set, propose_update_ad, propose_delete_campaign, propose_delete_ad_set, propose_delete_ad and propose_ab_test store a change and return a preview. Nothing reaches the ad account.

\- apply_change runs one stored proposal, after you see the preview and approve it. undo_change reverts it within 24 hours.

\- Writes are off until a workspace owner or admin turns them on, and server-side budget limits apply to every change.

\- set_report_email emails a confirmation link to the address you typed; the weekly report starts only after you click it.

\- send_message cannot change ad accounts, publish or send anything; it returns proposed changes as drafts.

\- send_feedback reports a failed Toffu operation to Toffu's team. It changes nothing in your accounts.

## Tools

`account_health`, `apply_change`, `creative_report`, `get_account_context`, `get_task_result`, `list_ad_sets`, `list_ads`, `list_campaigns`, `propose_ab_test`, `propose_change`, `propose_create_ad`, `propose_create_ad_set`, `propose_create_campaign`, `propose_delete_ad`, `propose_delete_ad_set`, `propose_delete_campaign`, `propose_update_ad`, `propose_update_ad_set`, `propose_update_campaign`, `query_campaign_performance`, `send_feedback`, `send_message`, `set_report_email`, `undo_change`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
