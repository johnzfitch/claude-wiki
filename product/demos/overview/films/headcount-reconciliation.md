---
title: "march-headcount-recon"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__headcount-reconciliation__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# march-headcount-recon

## Recon by CC

Headcount reconciliation, March 2026 — employees only; contractors as memo; matched on employee ID via cost-center-map.csv

| Cost center | Plan | Roster | Payroll | Roster − Plan | Breaks | Unexplained | Contractors (memo) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4110 Product management | 18 | 18 | 18 | 0 | 0 | 0 | 1 |
| 4120 Engineering | 86 | 89 | 88 | +3 | 3 | 0 | 6 |
| 4130 Infrastructure | 24 | 23 | 24 | −1 | 2 | 0 | 2 |
| 5200 Sales | 64 | 60 | 60 | −4 | 4 | 0 | 0 |
| 5300 Customer success | 31 | 32 | 31 | +1 | 1 | 0 | 1 |
| 6100 Marketing | 22 | 22 | 21 | 0 | 3 | 0 | 3 |
| 7100 G&A | 41 | 43 | 41 | +2 | 2 | 0 | 1 |
| 7200 IT and security | 12 | 12 | 12 | 0 | 0 | 0 | 0 |
| Total | 298 | 299 | 295 | +1 | 15 | 0 | 14 |

Every plan/roster/payroll difference is typed, costed and owned on the Breaks tab. Unexplained = differences not yet typed — zero at close.

## Breaks

| Cost center | Person / req | ID | Type | Detail | Monthly cost | Owner |
| --- | --- | --- | --- | --- | --- | --- |
| 4120 Engineering | Marcus Nguyen | E-10412 | Unplanned hire | Started 9 Mar; not in FY26 plan — backfill swap approved verbally | 21,400 | Recruiting |
| 4120 Engineering | Elena Barna | E-10418 | Unplanned hire | Started 16 Mar; req opened after plan lock | 19,900 | Recruiting |
| 4120 Engineering | Omar Johansson | E-10421 | Unplanned hire, no payroll yet | Started 30 Mar; first check in the April run | 20,600 | Payroll ops |
| 4130 Infrastructure | REQ-2231 | — | Budgeted head open | Backfill for SRE transfer; candidate at offer stage | 18,200 | Recruiting |
| 4130 Infrastructure | Edward Martinez | E-9906 | Payroll, not on roster | Termed 14 Mar; final check in March GL after Workday closed | 17,800 | Payroll ops |
| 5200 Sales | REQ-2205 | — | Budgeted head open | AE, East — offer declined 20 Mar; re-sourcing | 23,000 | Recruiting |
| 5200 Sales | REQ-2206 | — | Budgeted head open | AE, West — onsite scheduled | 23,000 | Recruiting |
| 5200 Sales | REQ-2207 | — | Budgeted head open | Solutions engineer — sourcing | 21,000 | Recruiting |
| 5200 Sales | REQ-2208 | — | Budgeted head open | SDR — offer out, start expected mid-April | 9,800 | Recruiting |
| 5300 Customer success | Kira O'Brien | E-10430 | Unplanned hire, no payroll yet | Started 30 Mar; payroll enrollment pending | 11,900 | Payroll ops |
| 6100 Marketing | Fatima Davis | E-10102 | Roster, no payroll | Unpaid leave in March; roster active, payroll suppressed | 14,700 | HRBP |
| 6100 Marketing | Astrid Harris | C-2011 | Contractor coded as FTE (GL) | Agency contractor in GL salaries (6010); reclass to 6310 | 13,200 | Finance |
| 6100 Marketing | Camilla Lee | C-2014 | Contractor coded as FTE (GL) | Freelance designer in GL salaries (6010); reclass to 6310 | 12,400 | Finance |
| 7100 G&A | Angela Patel | E-10425 | Unplanned hire, no payroll yet | Started 23 Mar; off-cycle add approved by CFO note 12 Mar | 16,300 | Payroll ops |
| 7100 G&A | Nathan Wilson | E-10427 | Unplanned hire, no payroll yet | Started 30 Mar; equipment issued, payroll starts April | 15,400 | Payroll ops |
| Total — 15 breaks |  |  |  |  | 258,600 |  |

Types: unplanned hire · budgeted head open · roster, no payroll · payroll, not on roster · contractor coded as FTE. Costs are monthly run-rate.

## Sources

| Source | As of | Count | Notes |
| --- | --- | --- | --- |
| Workday roster snapshot | 31 Mar 2026, 23:59 | 299 | Active employees; contractors excluded and carried as memo |
| FY26 plan, v3 (locked) | 15 Dec 2025 | 298 | Budgeted heads by cost center, Planning / FY26 folder |
| GL payroll register | March runs 1 + 2 | 295 | Employees paid in March; matched to roster on employee ID |
| cost-center-map.csv | 28 Aug 2026 | 8 | Maps legacy department codes to the 8 close cost centers |

Match key: employee ID, then cost center. 293 IDs matched across all three sources first pass; every residual is typed on the Breaks tab.

Written to FY26-Close / Headcount / 03-March.
