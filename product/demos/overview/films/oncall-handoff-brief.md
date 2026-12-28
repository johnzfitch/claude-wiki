---
title: "handoff-2026-W35"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__oncall-handoff-brief__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# handoff-2026-W35

## On-call handoff — Platform, week 35

```
Shift Mon 24 – Sun 30 Aug 2026 · incoming: Astrid Harris ·
          saved to Platform / Oncall / 2026-W35 and posted to #oncall Sun 9:12 PM.
          Sources: PagerDuty (pages + incident channels, 7 days), #support-escalations, the
          production deploy log. Each item carries a status, so open ones read first.
```

### Pages and incidents — last 7 days

| Item | Status | Cause (one line) | Watch |
| --- | --- | --- | --- |
| Brisa Retail nightly export slow<br>#support-escalations, Fri 16:40 | Still open | Suspected IO contention with the search-index rebuild; not confirmed | Monday's run: past 20 min, page data-infra |
| INC-5109 — stale search results<br>Wed 16:20 | Monitoring | search-indexer v4.12.0 mapping change forced a full re-index; deploy stayed in | Rebuild finished Sun 02:10; freshness alert stays until Tue |
| SSO logins failing, SAML orgs<br>Fri 13:58, #inc-auth-sso | Resolved | auth-service v2.31.0 regressed assertion parsing; rolled back 14:24 | RCA due Wed to Northbeam, Askeland, Brisa Retail |
| Tidegate Marketplace webhook retries<br>#support-escalations, Wed 17:25 | Resolved | Their WAF change returned 429s to our deliveries; fixed on their side | Nothing — they confirmed Thu 09:40 |
| kafka-broker-3 disk pages ×5 | Resolved | Self-resolved each time when log compaction ran | See "Noisy alert to tune" |

### Carried from last week — 1, kept per your answer

| Item | Status | Cause | Watch |
| --- | --- | --- | --- |
| Webhook delivery delays | Monitoring | Consumer-group rebalance loop after the broker upgrade; backlog drains overnight | `webhook-lag > 5 min`; close if quiet through Wed |

### Production deploys — 16

14 clean 1 caused an incident search-indexer v4.12.0, Wed 15:55 → INC-5109, stayed  
1 rolled back auth-service v2.31.0, Fri 13:58 → 14:24

**Coming Monday:** payments-api v7.4.0 at 15:00 UTC makes acquirer failover automatic; watch p99 for 30 min after.

### Noisy alert to tune

“Disk usage > 80% on kafka-broker-3” paged 5 times (Mon, Tue, Thu, Sat, Sun) and self-resolved within 10 min each time when log compaction ran; no action taken. Proposal in PLAT-3391: alert at 88% or on growth rate.

### Monday checklist for Astrid

- Mon 15:00 payments-api v7.4.0 deploy; watch p99 for 30 min
- before Tue Confirm PR #2287 has merged before the release train, or pull v2.31.0 from it
- Wed 01:00 Acquirer maintenance window
- Wed RCA due to Northbeam, Askeland and Brisa Retail (draft in Incidents/2026-08-28-auth-sso)

### Week in one line

11 pages, 3 out of hours — quietest week since W29. The only thing likely to page you before Tuesday is the Brisa export; everything else is watching, not firefighting.
