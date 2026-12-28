---
title: "INC-4417 — customer incident review"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__support-incident-postmortem__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# INC-4417 — customer incident review

## Data export failures on 24 April — incident review

```
INC-4417 · draft 1, prepared 27 Apr 2026 · saved to
          Support / Incidents / INC-4417 · format: customer-postmortem.md ·
          built from the #inc-4417 war room, tickets in the impact window (tickets-2026-04-24.csv),
          and deploys from the prior 24 hours.
```

### Summary

On Friday 24 April, between 2:04 PM and 3:40 PM ET (96 minutes), scheduled and manual data exports failed or were delayed for 212 accounts. No data was lost, and every queued export completed by 4:20 PM. The cause was a change to how large exports are written, which we rolled back. Several of you were exporting against end-of-week deadlines; we are sorry we put ourselves in the middle of them.

### What happened

At 1:47 PM we deployed a change to the export service that streams large exports through a chunked writer. Under production load, exports over roughly 50 MB held their worker connections far longer than in testing, exhausting the export worker pool. From 2:04 PM new exports failed with 500 errors, and scheduled deliveries did not leave the queue. Rolling back the change restored the service; the backlog then drained and every queued export was re-run and delivered.

### Timeline (ET, 24 April)

|  |  |
| --- | --- |
| 1:47 PM | Export-service deploy (the suspect change) goes out |
| 2:04 PM | First failed export in the service log |
| 2:09 PM | First customer report (ticket #29408) |
| 2:31 PM | Support flags the spike; incident opened, war room #inc-4417 |
| 2:58 PM | Cause narrowed to the 1:47 PM deploy |
| 3:26 PM | Rollback deployed |
| 3:38 PM | Failure rate back to zero; queue draining |
| 3:52 PM | Status page marked resolved |
| 4:20 PM | All queued exports replayed and delivered |

### Who was affected

212 accounts attempted an export inside the window. For 168 the export failed outright; the other 44 completed late, by up to 78 minutes. 38 of you wrote in (31 accounts). If your exports run outside 2:04–3:40 PM ET, you were not affected.

### Service credits

Accounts on an Enterprise agreement with the 99.9% export availability commitment (44 affected accounts) receive a 10% credit on the May invoice. The month's allowance is 43 minutes and this incident ran 96. Credits are applied automatically; no claim is needed.

### What we're changing

| Remediation | Owner | By |
| --- | --- | --- |
| Large-export changes ship behind a canary that exercises exports over 250 MB before full rollout | Omar Johansson | 8 May |
| Alert on export failure *rate* (2% over 10 minutes), not error volume — detection came from tickets, 27 minutes after the first failure | Kira O'Brien | 1 May |
| Export-service deploys frozen after 12 PM Fridays until the canary exists | Nathan Wilson | in effect |
| Status page updates automatically when the export failure alert fires — this time it lagged the incident by 40 minutes | Astrid Harris | 15 May |

### Questions

Reply to your account owner or to support@halyard.io and reference INC-4417.

### Internal appendix

delete before sending

**Tickets.** 38 from 31 accounts between 2:09 and 3:36 PM, against about 5 an hour normally; 9 from Enterprise accounts. All 31 are in the 212 from the export-service log.

#### What customers said

“Every export we try is erroring out — is this on your end or ours? We have a board pack due at 4.” Fatima Davis, Corbel Freight · #29432, 2:31 PM

“Scheduled 2pm export to our warehouse never arrived, and a manual retry gives a 500.” Edward Martinez, Pinegrove Health · #29423, 2:17 PM

“Third time this quarter something breaks on a Friday afternoon. We need to know what you're changing before you change it.” Angela Patel, Tessellate Labs · #29447, 3:04 PM

**Suspect change.** halyard/export-service PR #2871 “Stream large exports through the chunked writer”, merged 1:01 PM, deployed 1:47 PM — 15 minutes before the first failure appeared in the service log. Reverted in PR #2874. The Tessellate quote above should shape how the Friday-freeze line is worded for customers.

**Credit math.** 96 min against the 43-min monthly allowance triggers the 10% clause (commercial terms v3, § 6.2). 44 of the 212 affected accounts carry the commitment; list attached to the incident record.
