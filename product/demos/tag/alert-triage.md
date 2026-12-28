---
title: "Watch what matters — interactive demo"
source_url: https://assets.claude.ai/brand/artifacts/product/tag/tag-alert-triage.html
description: "Demo shown on “Tag Claude in Slack”"
updated: 2026-12-28
---

# Watch what matters — interactive demo

## #prod-alerts

**Nathan Wilson** 9:14 PM

@Claude Watch this channel, triage what comes in, and work through the backlog. Tag me only when something needs my call.

**Claude** AGENT 9:14 PM

On it — watching **#prod-alerts** now. I’ll triage what comes in and work the backlog, and only tag you when something needs your call.

**Datadog** APP 10:06 PM

🚨 `checkout-api` — p99 latency **4,812ms** (threshold 2,000ms)

env: `prod` · 3/12 hosts · started 02:06 UTC · monitor · APM trace

**Claude** AGENT 10:07 PM

On it. Spike lines up with deploy `c4f1a09` (02:04) — new inventory check in `CartService.validate()` is calling `inventory-svc` per line item instead of batched. Only the 3 canary hosts have it.

✓ Paused rollout at 25%  
✓ Opened revert #48231 — merging once CI is green (~6m)  
✱ Watching p99, should recover as canaries drain

Not paging anyone. @Nathan — only flagging because the real fix (batch the inventory call) touches the pricing path you own; revert ships regardless.

Open session in Claude
