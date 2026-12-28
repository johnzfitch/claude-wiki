---
title: "Product visual — Slack incident triage"
source_url: https://assets.claude.ai/brand/artifacts/product/tag/pv-tag-in.html
description: "Demo shown on “Tag Claude in Slack”"
updated: 2026-12-28
---

# Product visual — Slack incident triage

Thread #checkout-incidents  
×  
Marcus Nguyen 2:14 PM

@Claude checkout error rate jumped from 0.3% to 6% right after the 14:00 deploy — can you dig in and figure out what broke?

1 reply  
Claude AGENT 2:14 PM

On it — tracing the checkout error spike since the 14:00 deploy.

✓ Pulled the 14:00 deploy diff from GitHub (`#4821`)  
✓ Queried Datadog — 502s isolated to the `cart-service`  
✓ Correlated with a 5× spike in DB connection-pool timeouts

✓ Compared error rates by region against rollback candidates

✱ Writing root-cause summary + rollback recommendation…

To-dos as of 2:18 PM (Now)  
Open session in Claude
