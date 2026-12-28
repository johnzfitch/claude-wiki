---
title: "Incident postmortem: the result"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__incident-postmortem__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# Incident postmortem: the result

## Postmortem — checkout 5xx, 22 April 2026

#inc-2026-04-22-checkout-5xx · SEV-2 · 14:02–14:54 UTC (52 minutes) · Facilitator: Kira O'Brien · Status: draft for review · Blameless — this document describes what the system did.

## Summary

At 14:02 UTC a configuration change consolidating connection-pool settings deployed to all checkout-service pods, lowering the database pool ceiling from 120 to 40 connections per pod. Under normal afternoon traffic the pool saturated, connection acquires waited up to the 8-second timeout, and checkout requests returned 5xx or timed out. The change was reverted; error rates returned to baseline at 14:54.

## Customer impact

- About 18% of checkout attempts failed or timed out during the window — roughly 3,100 checkouts.
- Carts were preserved and retries after 14:54 succeeded; payment capture is idempotent and no duplicate charges occurred.
- Support logged 41 contacts; the status page carried the incident from 14:21 to 15:05. Browsing, search, and order tracking were unaffected.

## Root cause

The pool ceiling in the consolidated config was sized from a staging profile, and the config pipeline deploys straight to all pods — it has no canary stage, so nothing exercised the new ceiling under production load before it was everywhere. With 40 connections per pod, steady-state checkout traffic held every connection open; each new request waited the full 8-second acquire timeout before failing, which kept sockets and threads busy and turned pool pressure into slow failures rather than fast ones. Nothing paged until the 5xx alert, because the pool-saturation alert exists on the orders database but not on checkout-service.

## Contributing factors

1. Config changes deploy without the canary stage that releases use.
2. The pool-saturation alert exists on the orders database but not on checkout-service, so detection waited for the 5xx alert.
3. The runbook's dashboard link pointed at a retired dashboard.
4. An 8 s acquire timeout turns pool pressure into slow failures rather than fast ones.

## Timeline — 22 April 2026 (UTC)

| Time | What the system did |
| --- | --- |
| 13:57 | Config change `#4188` merges: pool settings consolidated; checkout-service ceiling drops 120 → 40 per pod. |
| 14:02 | Change deploys to all pods at once — the config pipeline has no canary stage. |
| 14:05 | First 5xx responses recorded on `POST /checkout`. |
| 14:08 | 5xx-rate alert pages on-call — three minutes after first errors. |
| 14:12 | Runbook's dashboard link opens a retired dashboard; on-call pivots to the service overview by hand. |
| 14:15 | deploy-bot listing shows the 14:02 config deploy as the only change in the window. |
| 14:21 | Status page incident published. |
| 14:24 | Database metrics confirm pool saturation; acquires waiting the full 8 s timeout. |
| 14:31 | Decision: revert the config change rather than roll back the unrelated 13:40 release. |
| 14:37 | Revert `#4191` merges and begins deploying. |
| 14:43 | Pool ceiling restored on all pods; error rate falling. |
| 14:54 | Error rate at baseline for ten minutes; incident resolved. |
| 15:30 | Channel note posted in `#inc-2026-04-22-checkout-5xx` linking this draft. |

## What went well

- The alert fired within three minutes of first errors.
- The deploy-bot listing made the untested change obvious within 15 minutes of the page.
- Reverting first avoided an unnecessary release rollback.

## Action items — 5, each with an owner and a date

| # | Action | Owner | Due | Addresses |
| --- | --- | --- | --- | --- |
| 1 | Add a canary stage to the config deploy pipeline, matching releases. | Marcus Nguyen (Platform) | 6 May | Factor 1 |
| 2 | Add the pool-saturation alert to checkout-service, mirroring orders. | Elena Barna (Observability) | 29 Apr | Factor 2 |
| 3 | Pre-merge check flags pool-sizing changes for load review; restore headroom targets. | Omar Johansson (Checkout) | 13 May | Root cause |
| 4 | Sweep runbooks for retired dashboard links; weekly automated link check. | Fatima Davis (SRE) | 25 Apr | Factor 3 |
| 5 | Lower the acquire timeout to 2 s; shed load at the pool boundary. | Nathan Wilson (Checkout) | 20 May | Factor 4 |

Saved to Incidents / 2026-04-22-checkout-5xx. Items tracked under Open on the incident board; review at the 6 May ops sync.
