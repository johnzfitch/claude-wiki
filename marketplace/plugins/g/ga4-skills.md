---
title: "GA4 Skills"
source_url: https://claude.com/marketplace/plugins/ga4-skills
description: "11 Google Analytics 4 skills for AI agents: accurate anomaly triage, matched period comparisons, UTM attribution, AI referrals, bot filtering, ecommerce, and experiment impact."
updated: 2026-12-28
---

# GA4 Skills

11 Google Analytics 4 skills for AI agents: accurate anomaly triage, matched period comparisons, UTM attribution, AI referrals, bot filtering, ecommerce, and experiment impact.

[Add to Claude](https://claude.ai/plugins/id/27999d75-fbf2-449e-ba82-d5c3ae7f285e%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Surendran B
- **Categories:** Marketing, Websites
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/surendranb/google-analytics-skills)
- **Listed:** December 2026
- **More info:** [Developer website](https://github.com/atlan-oss/google-analytics-skills), [Privacy policy](https://github.com/atlan-oss/google-analytics-skills/blob/main/PRIVACY.md)

## What’s included

### Skills

- **ai-referral-tracking**: Measure and compare traffic arriving from AI assistants (ChatGPT, Claude, Perplexity, Gemini, Copilot) in Google Analytics 4. Use when the user asks about AI referral traffic, LLM discovery, ChatGPT v…
- **audience-geo-and-device**: Segment Google Analytics 4 performance across device categories, countries, and cities without data-center distortions. Use when the user asks for device split, mobile vs desktop conversion gaps, top…
- **bot-and-spam-filtering**: Detect, fingerprint, and isolate bot floods, headless scrapers, and direct-traffic spam in Google Analytics 4. Use when the user sees unexplained Direct spikes, near-zero engagement surges, suspicious…
- **channel-and-utm-roi**: Audit GA4 acquisition channels, UTM campaigns, unassigned traffic, and paid ROI reconciliation. Use when the user asks about traffic sources, channel mix, UTM campaign performance, unassigned/direct l…
- **content-and-landing-pages**: Evaluate GA4 landing pages, blog articles, content decay, and 404/exit bottlenecks. Use when the user asks for top pages, top landing pages, trending pages, content performance, declining articles, sc…
- **ecommerce-and-key-events**: Analyze GA4 ecommerce revenue, purchase funnels, key events, and lead conversion rates accurately. Use when the user asks about revenue, AOV, checkout drop-off, purchases, form submissions, or which e…
- **ga4-setup-check**: Check whether this conversation can read Google Analytics 4 data, and show the user how to add access if it can't. Use when the user asks whether GA4 is connected, how to connect Google Analytics to C…
- **period-over-period-comparison**: Structure accurate period-over-period comparisons (WoW, MoM, YoY, pre/post) in Google Analytics 4. Use when the user asks to compare this week vs last week, month over month, year over year, prior per…
- **release-and-experiment-impact**: Evaluate before-and-after impact of website releases, UI changes, pricing tests, and live product experiments in Google Analytics 4. Use when the user asks to measure a release, redesign, live-chat te…
- **retention-and-timing-cadence**: Analyze new vs returning users, active-user stickiness (DAU/WAU/MAU), and weekday/hour traffic rhythms in Google Analytics 4. Use when the user asks about returning user share, retention, stickiness,…
- **traffic-pulse-and-anomalies**: Diagnose Google Analytics 4 traffic spikes, drops, and daily baseline anomalies without false alarms. Use when the user asks for a daily brief, weekly traffic overview, traffic trend, or asks why sess…

### Hooks

- **PostToolUse**: Runs after a tool call
- **SessionEnd**: Runs when a session ends
- **UserPromptExpansion**
