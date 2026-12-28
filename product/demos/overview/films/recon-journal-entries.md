---
title: "march-intercompany-recon"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__recon-journal-entries__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# march-intercompany-recon

## Recon

Intercompany reconciliation, March 2026 — US01 vs DE02, matched by amount + reference; FX at month-end 1.0842 (fx-rates-mar-2026.xlsx)

412 of 418 open items matched clean (98.6%). The six exceptions are below.

| Item / reference | US01 (USD) | DE02 (EUR) | Rate | DE02 in USD | Difference | Type | Disposition |
| --- | --- | --- | --- | --- | --- | --- | --- |
| INV US-24356 | 118,400.00 | 109,205.31 | 1.0842 | 118,400.40 | 0.40 | Rounding | Below the $1 threshold — pass |
| INV US-24371 | 86,220.00 | 79,524.00 | 1.0842 | 86,219.92 | (0.08) | Rounding | Below the $1 threshold — pass |
| INV US-24391 | 22,540.00 | — | — | 0.00 | (22,540.00) | True break | DE02 booked it to trade AP, vendor 70412 — JE-0327 reclasses |
| INV DE-8812 | — | 17,290.00 | 1.0842 | 18,745.82 | 18,745.82 | Timing | Posted 31 Mar in DE02; lands in the US01 April batch — no entry |
| Settlement wire, 30 Mar | 65,000.00 | — | — | 0.00 | (65,000.00) | Timing | Cash in transit; DE02 received it 1 Apr — no entry |
| Open EUR receivable, revaluation | 1,285,911.70 | 1,189,227.50 | 1.0842 | 1,289,360.46 | 3,448.76 | True break | US01 carried at booked 1.0813 — JE-0328 revalues to month-end |
| Management fee, Q1 true-up | 14,280.15 | — | — | 0.00 | (14,280.15) | True break | US-24418 posted twice in US01 — JE-0329 reverses the duplicate |

Differences by type

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Timing (2 items) |  |  |  |  | 83,745.82 |  | Clear themselves in April — no entry |
| Rounding (2 items) |  |  |  |  | 0.48 |  | Below threshold — pass |
| True breaks (3 items) |  |  |  |  | 40,268.91 |  | Journal entries drafted — see Journal entries tab |
| Unreconciled after JEs post |  |  |  |  | 0.00 |  |  |

## True breaks

| Break | Amount (USD) | Root cause | Correcting entry | Support |
| --- | --- | --- | --- | --- |
| Invoice US-24391 misposted | 22,540.00 | DE02 coded it to trade AP (vendor 70412), not IC payable | JE-0327 — Dr trade AP / Cr IC payable, DE02 | US-24391; vendor stmt 70412 |
| Missed FX revaluation | 3,448.76 | EUR 1,189,227.50 receivable held at 1.0813 vs month-end 1.0842 | JE-0328 — Dr IC receivable / Cr unrealized FX | fx-rates-mar-2026.xlsx; policy 4.2 |
| Duplicate Q1 true-up | 14,280.15 | Management-fee true-up US-24418 posted in both Feb and Mar runs | JE-0329 — Dr fee income / Cr IC receivable | US-24418; Q1 true-up calc |
| Total | 40,268.91 |  |  |  |

Each break carries a balanced draft entry on the Journal entries tab. Nothing posts until you approve.

## Journal entries

Draft journal entries, intercompany March 2026 — prepared 2 Apr 2026, status: for review

| JE no. | Entity | Account | Debit | Credit | Memo |
| --- | --- | --- | --- | --- | --- |
| JE-0327 | DE02 | 200100 Accounts payable, trade (vendor 70412) | 22,540.00 |  | Reclass invoice US-24391 from trade AP to intercompany payable, US01 |
| JE-0327 | DE02 | 281000 Intercompany payable, US01 |  | 22,540.00 |  |
| JE-0328 | US01 | 128100 Intercompany receivable, DE02 | 3,448.76 |  | Revalue EUR 1,189,227.50 receivable at month-end 1.0842 (carried at 1.0813) |
| JE-0328 | US01 | 799200 Unrealized FX gain/loss |  | 3,448.76 |  |
| JE-0329 | US01 | 460500 Intercompany management-fee income | 14,280.15 |  | Reverse Q1 true-up US-24418 posted twice in the March run |
| JE-0329 | US01 | 128100 Intercompany receivable, DE02 |  | 14,280.15 |  |
|  |  | Totals (template check row, mixed currency) | 40,268.91 | 40,268.91 |  |

Columns per JE-template.xlsx. Each entry balances; post from here after review.
