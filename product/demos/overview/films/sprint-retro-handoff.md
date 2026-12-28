---
title: "sprint-08-retro"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__sprint-retro-handoff__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# sprint-08-retro

## Sprint 08 retro — Platform

```
Cycle 13–24 Apr 2026 · retro Mon 27 Apr · sources: Linear
          cycle 08, #team-platform and #oncall-platform (13–26 Apr) · sized for a
          30-minute meeting. The on-call handoff is separate, on page 3. Format follows
          retro-template.md.
```

### Shipped — 11 of 16

- Gateway rate limiting v2, on for all API tenants `PLT-407`
- Ingest v2 behind flag at 25% of traffic — cutover decision below `PLT-423`
- Billing reconciliation job; first clean run Fri `PLT-431`
- staging-2 disk patch — bought room, did not fix the instability `PLT-438`
- Pager alert dedupe for the rotation `PLT-440`
- Six smaller fixes — list on the cycle page in Linear

### Slipped — 5, each with its reason and where it was said

| Issue | Reason | Source |
| --- | --- | --- |
| Load test at 5× in staging<br>In progress | staging-2 fell over twice at 3× — blocked on environment, not code | #team-platform, Dev, Apr 14 and 23 |
| Ingest v2 full cutover<br>In review | Held at 25% while the duplicate-batch fix waited for review | #team-platform, Edward, Apr 15 |
| Un-quarantine gateway tests<br>In progress | Flaky only on staging-2; 50/50 green locally | #team-platform, Kira, Apr 23 |
| Postgres primary cutover<br>Todo | Deferred — nobody wanted it in the same week as the ingest ramp | #team-platform, Omar, Apr 23 |
| Self-serve staging RFC<br>In review | Waited four days for a reviewer | Linear activity; #team-platform, Kira and Elena, Apr 20 |

### To discuss Monday — you picked two of four themes

#### 1. Staging environment instability

Behind 3 of the 5 slipped issues and roughly two engineer-days lost.

“I lost most of Tuesday to it. Every deploy to staging-2 is a coin flip.” Edward Martinez · #team-platform, Apr 21

The proposed fix is already written (PLT-442, self-serve staging).

For the room Fund it as a Sprint 09 goal, or keep patching staging-2?

#### 2. Review wait time

PLT-442 waited four days for a reviewer; the third 3-day-plus wait this quarter, per Linear activity.

For the room A review rota, or a two-reviewers-within-a-day norm for RFCs?

Not picked (parking lot): flaky-test quarantine policy; deploy-train timing on Fridays. Both are in the cycle notes if the meeting runs short.

### Proposed actions — to confirm in the meeting

- Make self-serve staging (PLT-442) a Sprint 09 goal Elena · decide Monday
- Agree an RFC review norm and write it into the team page team · Monday
- Cut ingest v2 over to full traffic Edward · Mon Apr 27 `PLT-423`

## On-call handoff — next rotation

```
Separate from the retro, per the ask; posted to #oncall-platform
          Sunday evening as well.
```

### Open alerts

- `ingest-consumer-lag` warns whenever the 25% flag flips; snoozed until the cutover lands. Un-snooze after `PLT-423` closes.
- `staging2-disk > 85%` — still armed after the patch; fires roughly every other day and self-clears. Tune or delete once PLT-442 is decided.

### Toil

9 interrupts this rotation, 6 of them staging-2 — about two engineer-days across the cycle. That is the number behind retro theme 1; if the room funds PLT-442, this line should drop to near zero by Sprint 10.

### What to watch

- **Mon Apr 27:** ingest v2 cutover to full traffic (Edward). Watch the duplicate-batch metric for 24 h; the rollback is the 25% flag, one click.
- **After ingest is stable:** Postgres primary cutover gets scheduled — do not let both land in the same week (that was the Apr 23 deferral reason).
- **When staging is funded or patched:** the 5× load test resumes; until then treat staging-2 failures as environment noise, not regressions.
