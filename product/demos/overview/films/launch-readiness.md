---
title: "saved-views-readiness-2026-08-27"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__launch-readiness__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# saved-views-readiness-2026-08-27

## Saved views — launch readiness

Thursday 27 August 2026 · Launch Thursday 3 September · Go/no-go Monday 31 August, 10:00  
Prepared for Astrid Harris (launch lead) from the PRD, the GTM brief, the Linear project, #launch-saved-views and the last two launch retros

**Readiness** Yellow **7** green · **3** yellow · **2** red of 12 lines

### The call

Recommend **go on 3 September if both red items clear by the go or no-go on Monday 31 August**: the three help-center articles drafted and in review, and plan availability decided so the pricing page line can be written. If either is still open on Monday, hold one release train to Thursday 10 September; nothing else on the list needs the extra week. The decision is Astrid’s at Monday’s go or no-go; this document is the input, not the call.

### Blockers

1. **Help content not started** with five working days left: needs Fatima Davis to start before Monday, or a second writer.
2. **Plan availability undecided**: Marcus Nguyen cannot write the pricing line until Astrid decides; everything else in the brief is final.

### Checklist 12 lines from launch-checklist-template.md

| # | Item | Status | Owner | Evidence · next step |
| --- | --- | --- | --- | --- |
| 1 | **Scope frozen** | Green | Astrid Harris | PRD locked 14 Aug |
| 2 | Feature flag and staged rollout (5 → 25 → 100%) | Green | Camilla Lee | → 5% on launch morning |
| 3 | **Migration dry-run on prod snapshot** | Green | Marcus Nguyen | 41 min clean · re-run 1 Sep |
| 4 | **Dashboards and pager alerts** | Green | Omar Johansson | saved-views board live |
| 5 | **QA regression pass** | Green | Elena Barna | 212/212 green, 26 Aug |
| 6 | **Privacy and legal review** | Green | Nathan Wilson | no retention change |
| 7 | **In-app announcement and tooltip** | Green | Kira O’Brien | copy approved 25 Aug |
| 8 | **GTM email** | Yellow | Edward Martinez | scheduled; held for go/no-go |
| 9 | **Sales one-pager** | Yellow | Angela Patel | draft in review with GTM |
| 10 | **Pricing page line** | Yellow | Marcus Nguyen | blocked on red item 2 |
| 11 | Help-center articles (3) | Red | Fatima Davis | not started; start before Mon |
| 12 | **Plan availability decision** | Red | Astrid Harris | decide at Monday 10:00 |

Status is from Linear and the linked docs as of Thursday 16:30. Lines 1–7 have their evidence linked in the project; nothing green depends on a yellow or red.

### History echoes

Checked against the retros for the shared-dashboards launch (May) and the exports launch (February).

#### Matches what went wrong before

- **Help content was the late item in both retros.** Exports shipped with one article of four and support ran a doc-gap thread for two weeks (Feb retro, “Docs”). Red item 1 is the same shape, earlier in the week.
- **The pricing line was written on launch afternoon in May** and week one took 31 tickets on plan confusion (May retro, “What hurt”). Red item 2 is this again unless decided Monday.

#### Matches what went well before

- The 5 → 25 → 100% staged rollout mirrors May’s, which caught a cache regression at 5% with zero customer reports.
- Holding the GTM email for the go/no-go (line 8) is the February pattern that avoided January’s announce-then-slip.

#### Not covered by the template

Rollback: turning the flag off restores prior behavior with no migration reversal; verified in the dry-run (line 3). Neither retro covers saved-view sharing — no history to echo there.
