---
title: "Product visual — Slack PR triage"
source_url: https://assets.claude.ai/brand/artifacts/product/tag/pv-triage.html
description: "Demo shown on “Tag Claude in Slack”"
updated: 2026-12-28
---

# Product visual — Slack PR triage

Thread #eng-triage  
×  
Sentry APP 10:02 AM

**New issue** · `NullPointerException` in `CheckoutService.applyPromo()`

142 events in the last 30m · first seen 10:02 AM · 38 users affected

View in Sentry  
2 replies  
Claude AGENT 10:03 AM

Reproduced — a null promo code slips past validation and hits `applyPromo()`. Fix is a one-line guard plus a regression test.

Claude AGENT 10:05 AM

Opened PR #1247 with the fix. cc @Marcus Nguyen — you own `checkout`, mind reviewing?

Open session in Claude
