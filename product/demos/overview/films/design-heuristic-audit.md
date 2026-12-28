---
title: "heuristic-audit-scores"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__design-heuristic-audit__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# heuristic-audit-scores

## Scorecard

Onboarding teardown — Q2 2026 · Rubric v2 (Nielsen 10 + 3 custom) · 0–4 per screen, averaged per product · baseline: Shipped v4.2

| # | Heuristic | Us (v4.2) | Northstar | Pallet | Kitewire | Best | Gap vs us | Where |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| H1 | Visibility of system status | 2.1 | 3.6 | 2.8 | 2.4 | 3.6 N | −1.5 | northstar-onboarding-05-progress |
| H2 | Match between system and the real world | 3.2 | 3.0 | 3.4 | 2.6 | 3.4 P | −0.2 | pallet-onboarding-03-name-your-space |
| H3 | User control and freedom | 2.5 | 2.2 | 3.5 | 2.0 | 3.5 P | −1.0 | pallet-onboarding-04-import |
| H4 | Consistency and standards | 3.4 | 3.1 | 3.3 | 2.9 | 3.3 P | +0.1 | — |
| H5 | Error prevention | 3.0 | 1.8 | 2.9 | 2.2 | 2.9 P | +0.1 | northstar-onboarding-02-workspace-url (low) |
| H6 | Recognition rather than recall | 2.6 | 3.3 | 3.6 | 2.1 | 3.6 P | −1.0 | pallet-onboarding-05-templates |
| H7 | Flexibility and efficiency of use | 2.2 | 2.4 | 3.1 | 3.4 | 3.4 K | −1.2 | kitewire-onboarding-05-shortcuts |
| H8 | Aesthetic and minimalist design | 3.5 | 3.7 | 3.0 | 2.3 | 3.7 N | −0.2 | northstar-onboarding-01-signup |
| H9 | Recognize, diagnose, recover from errors | 2.8 | 2.0 | 2.7 | 1.9 | 2.7 P | +0.1 | — |
| H10 | Help and documentation | 1.9 | 2.6 | 2.2 | 3.0 | 3.0 K | −1.1 | kitewire-onboarding-03-workspace |
| C1 | Time to first value | 2.0 | 3.4 | 2.9 | 2.5 | 3.4 N | −1.4 | northstar-onboarding-04-connect-data |
| C2 | Trust at commitment points | 3.3 | 2.1 | 3.0 | 2.4 | 3.0 P | +0.3 | — |
| C3 | Accessible by default | 3.1 | 2.5 | 2.8 | 1.8\* | 2.8 P | +0.3 | 2 Kitewire screens unscored |
|  | Mean | 2.7 | 2.7 | 3.0 | 2.4 |  | trail on 8, lead on 5 |  |

\* Kitewire C3 averaged over 4 of 6 screens — two sit behind a login wall, unscored. Best column: N = Northstar, P = Pallet, K = Kitewire.

Scores roll up from 416 per-screen rows (4 products × 8 screens × 13 heuristics) — capture set and method on the Run log tab.

## Patterns

| Pattern | Seen at | Heuristic | Score vs us | What to do with it |
| --- | --- | --- | --- | --- |

Worth stealing

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Provision-while-you-watch progress | northstar-onboarding-05-progress | H1, C1 | 3.6 vs 2.1 | Named steps and elapsed time while the workspace builds — replaces our spinner |
| Template gallery before empty state | pallet-onboarding-05-templates | H6 | 3.6 vs 2.6 | Six prefilled spaces at first run; blank canvas demoted behind a start-empty link |
| Shortcuts overlay on day one | kitewire-onboarding-05-shortcuts | H7 | 3.4 vs 2.2 | Cmd-K tour in the first session; the power path is visible from the start |

To avoid

|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| Card before value | northstar-onboarding-06-billing | C2 | 2.1 vs 3.3 | Northstar gates the trial behind a card; we lead here — keep the trial card-free |
| Validation that waits for submit | northstar-onboarding-02-workspace-url | H5 | 1.8 vs 3.0 | Accepts invalid workspace URLs, then errors after submit; keep our inline checks |
| Custom controls without labels | kitewire-onboarding-01-plan-picker | C3 | 1.8 vs 3.1 | Plan picker is div-only — no focus order, no SR labels; keep native controls |

Scores are per-product means on the shared rubric. Screen captures for each pattern are filed with the run log.

## Rubric

| ID | Heuristic | Source | Scored 0 when | Scored 4 when |
| --- | --- | --- | --- | --- |
| H1 | Visibility of system status | Nielsen | No feedback during waits or saves | State always visible; progress named and timed |
| H2 | Match between system and the real world | Nielsen | Internal jargon, system-first ordering | The user's words, in real-world order |
| H3 | User control and freedom | Nielsen | No undo or back; dead ends | Every step reversible and escapable |
| H4 | Consistency and standards | Nielsen | Controls conflict with platform conventions | Familiar patterns throughout |
| H5 | Error prevention | Nielsen | Errors surface only at submit | Inputs constrained; slips caught before commit |
| H6 | Recognition rather than recall | Nielsen | User must remember names or codes across steps | Options shown; nothing to memorize |
| H7 | Flexibility and efficiency of use | Nielsen | One slow path for everyone | Accelerators for experts, defaults for new users |
| H8 | Aesthetic and minimalist design | Nielsen | Cluttered; competing calls to action | Only what the step needs |
| H9 | Recognize, diagnose, recover from errors | Nielsen | Error codes without cause or fix | Plain-language cause and a one-tap fix |
| H10 | Help and documentation | Nielsen | No help in context | Searchable, task-shaped help where needed |
| C1 | Time to first value | Custom | Over 10 minutes, or demo data only | Real user value inside two minutes |
| C2 | Trust at commitment points | Custom | Card or PII demanded before value is shown | Cost, terms and exit clear at every commitment |
| C3 | Accessible by default | Custom | Keyboard traps; unlabeled controls | WCAG AA pass on every screen, unremediated |

Rubric v2, agreed with design ops in May. Each screen is scored 0–4 on every heuristic; per-product scores are the mean across its screens.

## Run log

| Item | Value | Notes |
| --- | --- | --- |
| Products scored | 4 | Shipped v4.2 (us), Northstar, Pallet, Kitewire |
| Screens per product | 8 | Signup through first project; capture list in the run folder |
| Heuristics | 13 | Nielsen 10 plus C1–C3 custom (rubric v2) |
| Per-screen scores | 416 | 4 × 8 × 13; two Kitewire C3 screens unscored (login wall) |
| Captures | 32 | Full-page, light mode, 1440px viewport |
| Run dates | 18–19 Aug 2026 | Production tenants, clean profiles, fresh accounts |
| Baseline | Shipped v4.2 | Per your answer — not the v4.3 beta |

Re-run scheduled quarterly; deltas will be tracked against this scorecard.
