---
title: "Job sync retry queue — design review — Coldharbour"
source_url: https://assets.claude.ai/brand/artifacts/product/artifacts/slides/design-review-deck.html
description: "Demo shown on “Artifacts”"
updated: 2026-12-28
---

# Job sync retry queue — design review — Coldharbour

Eng design review · Sep 9, 2026

## Job sync — retry queue

docs/rfc-retry-queue.md · coldharbour/sync-gateway  
coldharbour rfc-retry-queue · rev 03 1 / 6  
fig. 02 · current  
Current architecture

### Retries live inside the request

coldharbour rfc-retry-queue · rev 03 2 / 6  
fig. 03 · proposal  
Proposal

### A durable queue between gateway and service

coldharbour rfc-retry-queue · rev 03 3 / 6  
tbl. 01 · tradeoffs  
Tradeoffs · from the RFC

### Against the alternatives

|  | Inline retries (today) | Cron sweep | Managed broker | Durable queue |
| --- | --- | --- | --- | --- |
| Lost updates | Yes, after 3 tries | Window between sweeps | No | No |
| Ordering per job | Best effort | None | Config-dependent | Guaranteed |
| New infra to run | None | None | A broker cluster | One table + worker |

coldharbour rfc-retry-queue · rev 03 4 / 6  
plan · rollout  
Rollout

### Shadow first, one region at a time

rollout.plan 3 steps

1. 01 ▸ **Two weeks in shadow** — enqueue everything, keep serving from the inline path, diff the outcomes.
2. 02 ▸ **Pacific Northwest techs first**, the same ramp shape as the auth cutover.
3. 03 ▸ **Kill switch is one flag** back to the inline path; nothing is deleted until the queue has been boring for two weeks.

coldharbour rfc-retry-queue · rev 03 5 / 6  
q · open  
Open questions

### Decide in the review

- q01 Max offline window before dead-letter — **24 hours or 72?** Rural crews can be out for a weekend. owner · eng
- q02 Ordering scope — **per job, or per tech?** Per tech is simpler; per job is what dispatch actually assumes. owner · dispatch
- q03 **Who owns the dead-letter rota** once support gets the alerts? owner · tbd

coldharbour rfc-retry-queue · rev 03 6 / 6
