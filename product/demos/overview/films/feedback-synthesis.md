---
title: "Voice of the customer — Q2 2026"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__feedback-synthesis__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# Voice of the customer — Q2 2026

```
One-page brief for roadmap review · prepared 6 Jul 2026 ·
          saved to Product / voc-q2.
          838 items, 1 Apr–30 Jun: NPS comments (nps-verbatims), #product-feedback, open
          Zendesk tickets tagged feedback, sales-call-snippets.md (40 calls), 6 customer
          interviews. Every item is coded in feedback-coded-q2.xlsx; counts below link to its
          tabs. Roadmap mapping checked against Linear on 5 Jul.
```

## Six themes, ranked

| # | Theme | Items | Share | Severity | Roadmap |
| --- | --- | --- | --- | --- | --- |
| 1 | Teams can't limit who sees or edits what | 186 | 22% | **High** | On roadmap — LIN-1842, August |
| 2 | No bulk import of users and records from CSV | 127 | 15% | **High** | Net-new |
| 3 | Nightly syncs die at the API rate limit | 82 | 10% | **High** — paused two paid pilots | On roadmap — LIN-1990, July |
| 4 | Reports can't be scheduled or shared outside the app | 114 | 14% | Medium | On roadmap — LIN-1764, June (partial) |
| 5 | Approvals can't be done from a phone | 95 | 11% | Medium | On roadmap — LIN-2054, backlog, no date |
| 6 | Summarize what changed on a record | 62 | 7% | Medium, rising — 4 of 6 interviews | Net-new |
| — | Praise, one-offs, unclear (not themed) | 172 | 21% | — | — |

`Theme 3 ranks above theme 4 on severity: fewer mentions, but it has paused two paid pilots.`

Each theme is counted across every source, with the best verbatim and its roadmap status. Details, themes 1–6, follow; the decision list for the review is on the last page.

### 1. Teams can't limit who sees or edits what, and it is holding up wider rollouts

**186 mentions** — NPS 101, Slack 39, Zendesk 24, calls 13, interviews 9. High: named in three at-risk renewals ($412k ARR) and two lost evaluations this quarter.

“Love the product, but everyone on my team can see everything. We need proper roles before we roll this out past the pilot group.” NPS, score 6, admin at a 200–500 seat account

**Accounts:** 41 of 210 active (13 of 40 calls), heaviest at 200–500 seats; up from 9% of items in Q1.

**What they ask for:** per-workspace view, edit and export roles (148), lock specific fields or sheets (31), see who has access at a glance (24); items overlap.

Roadmap **On roadmap — LIN-1842 Custom roles and permission sets, planned for August.** Covers view, edit and export per workspace; does not yet cover field-level locks (31 asks), worth a scope note at review. All 186 items: feedback-coded-q2.xlsx › Permissions.

### 2. No bulk import of users and records from CSV

**127 mentions** — NPS 52, Slack 27, Zendesk 31, calls 11, interviews 6. High: onboarding stalls past about fifty seats; median setup ticket open 9 days.

“Had to add sixty people one at a time the night before the workshop.” Zendesk #47790, admin, Business plan

**Accounts:** 33, mostly Business plan in their first ninety days (11 of 40 calls).

Roadmap **Net-new.** Related: LIN-2331 SCIM provisioning (identity-provider sync, Enterprise only) does not cover CSV; flagged net-new per your call on 2 July. Items: feedback-coded-q2.xlsx › Import.

### 3. Nightly syncs die at the API rate limit

**82 mentions** — Zendesk 34, Slack 21, calls 15, NPS 8, interviews 4. High: has paused the Askeland and Pinegrove Health paid pilots; both said so in writing.

“Our 2 a.m. sync hits the cap around record 40,000 and everything after silently drops.” sales call, data lead, enterprise evaluation · sales-call-snippets.md, 14 May

**Accounts:** 12, all API-integrated (15 of 40 calls — the highest call share of any theme).

Roadmap **On roadmap — LIN-1990 burst limits and retry headers, July.** Decide whether it ships before the two pilots resume; both are waiting on it by name.

### 4. Reports can't be scheduled or shared outside the app

**114 mentions** — NPS 61, Zendesk 28, Slack 14, calls 8, interviews 3. Medium: a weekly irritation, not a blocker; no renewal names it.

“Every Monday I screenshot the dashboard into an email for my VP.” NPS, score 7, ops manager, mid-market

**Accounts:** 37 (8 of 40 calls); flat against Q1.

Roadmap **On roadmap — LIN-1764 scheduled email reports, shipped June — partial.** Covers PDF email only; shareable live links (41 of the 114) are not scoped anywhere.

### 5. Approvals can't be done from a phone

**95 mentions** — NPS 48, Slack 22, Zendesk 16, calls 6, interviews 3. Medium.

“Approvals sit until I'm back at a desk.” interview 4, field supervisor, 200-seat account

**Accounts:** 24 (6 of 40 calls). Roadmap On roadmap — LIN-2054, backlog, no date.

### 6. Summarize what changed on a record since I last opened it

**62 mentions** — NPS 21, Slack 19, Zendesk 13, calls 5; 4 of 6 interviews. Medium, rising: 11 items in Q1.

“Tell me what changed since I last opened it — just the delta.” interview 2, CS lead, enterprise

**Accounts:** 18 (5 of 40 calls). Roadmap Net-new; no related Linear item found.

## For product

| Theme | Calls | Accounts | Their ARR | Renewing in Q3 | What they ask for |
| --- | --- | --- | --- | --- | --- |
| Permissions | 13 | 41 | $2.1M | 9 ($640k) | Workspace roles; field locks |
| CSV import | 11 | 33 | $1.4M | 7 ($310k) | Bulk add users and records |
| Rate limits | 15 | 12 | $860k | 2 ($95k) | Higher burst caps; retry headers |
| Scheduled reports | 8 | 37 | $1.2M | 6 ($270k) | Email schedules; live links |
| Mobile approvals | 6 | 24 | $700k | 3 ($120k) | Approve from phone |
| Change summaries | 5 | 18 | $540k | 2 ($75k) | Delta digest per record |

For the review (PM to decide)

1. Confirm the scope of LIN-1842 covers field locks, or split it.
2. Approve CSV import as a net-new Q3 candidate (theme 2).
3. Decide whether LIN-1990 ships before the two paused pilots resume (theme 3).
