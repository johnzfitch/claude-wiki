---
title: "AppFollow AI Toolkit"
source_url: https://claude.com/marketplace/plugins/appfollow-ai-toolkit
description: "Find and track apps, understand what users complain about, and find keyword opportunities — analyst workflows over the AppFollow MCP, using your own OAuth-authenticated session."
updated: 2026-12-28
---

# AppFollow AI Toolkit

Find and track apps, understand what users complain about, and find keyword opportunities — analyst workflows over the AppFollow MCP, using your own OAuth-authenticated session.

[Add to Claude](https://claude.ai/plugins/id/a8ad444e-09b2-45a5-b72d-e3f73d2e1fee%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Product, APIs, Websites
- **Source:** [GitHub](https://github.com/appfollow/appfollow-ai-toolkit)
- **Listed:** August 2026
- **More info:** [Developer website](https://developers.appfollow.io/), [Documentation](https://github.com/AppFollow/appfollow-ai-toolkit), [Support](https://support.appfollow.io/), [Privacy policy](https://appfollow.io/privacy), [Terms of service](https://appfollow.io/terms)

## What’s included

### Connectors

- **Appfollow**: Connects to mcp.appfollow.io

### Skills

- **aso-audit**: Read-only ASO audit of one app on the App Store or Google Play, per market — eight scored checks (listing fill, top terms in the text, terms close to page one, keyword gaps against search rivals, sear…
- **competitors**: Find an app's real competitors in one region on one or both platforms, add the chosen ones to tracking, and build a competitive audit — share of search across live store results, newly discovered comp…
- **feedback-analysis**: Analyze app or collection feedback over a window — KPIs with prev-window deltas, rating/volume/ sentiment trends, anomaly callouts, and ranked top bugs + feature requests — then emit a structured find…
- **keyword-tracking**: Track an app's keywords over time. A first full review sets a baseline of where the tracked keywords rank; later check-ins (two keyword-list reads each) compare against the skill's own tracking log an…
- **search**: Find an app on the App Store / Google Play and start tracking it in AppFollow, then hand structured app references to the feedback-analysis and keyword-tracking skills. Read-only search + dedupe works…
- **using-appfollow**: Always-loaded discipline for every AppFollow toolkit skill. Read this before calling any AppFollow MCP tool. Enforces the preview→approval→confirm write ritual, the shared MCP error-code vocabulary, a…

### Commands

- **/aso-analysis**: Renamed to /keyword-tracking. This alias will be removed in a later release.
- **/aso-audit**: Run a read-only ASO audit of one app — eight scored checks per market, up to three dated priorities, and the credit cost stated before the first paid call.
- **/competitors**: Find an app's real competitors in one region, add the chosen ones to tracking, and build a competitive audit — share of search, newly discovered rivals, category position, and 30-day rating velocity.
- **/feedback-analysis**: Build an AppFollow feedback report (KPIs, trends, anomalies, top bugs & requests) for an app, a collection, or a chosen subset of a collection's apps over a window.
- **/keyword-tracking**: Track an app's keywords over time — a full review sets the baseline, weekly check-ins tell you what moved, and you can add or remove tracked keywords — for an app, a collection, or a chosen subset of…
- **/search**: Find an app on the App Store / Google Play via the AppFollow MCP and start tracking it, then hand structured app refs to the report skills.
