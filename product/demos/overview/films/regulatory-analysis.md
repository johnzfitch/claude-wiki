---
title: "EU-AI-Act-applicability-brief"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__regulatory-analysis__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# EU-AI-Act-applicability-brief

**To** Product and compliance leads — Screen, Coach, Pulse  
**From** Legal, Regulatory (drafted with Claude)  
**Date** 1 September 2026  
**Re** EU AI Act — what applies to us, and by when

## Executive summary

The final text replaces the prior draft's flat obligations list with a risk-tiered scheme. Screen and Coach land in Annex III category 4 (employment) as high-risk; Pulse carries transparency duties only. Ten provisions apply — each has an owner and a date in §3, and two judgment calls are flagged for outside counsel.

## §1 What changed from the prior rule

- **Provider vs. deployer split.** We are the *provider* for Screen and Coach, a *deployer* only for Pulse (third-party model).
- **Risk tiers with a named category for us.** Annex III(4) covers "evaluating individuals at work" — Screen's scoring and Coach's performance signals sit squarely in it.
- **Documentation before market, not after.** Annex IV technical file and registration replace self-declaration for high-risk systems.
- **Phased dates.** Obligations phase in at 6, 12 and 24 months — hence §3's staggered deadlines.

## §2 Provisions that apply, and why

Mapped against product-descriptions.docx (3 products) and current policies.

| Provision | Applies to | Why |
| --- | --- | --- |
| Art. 9 — Risk management | Screen, Coach | High-risk under Annex III(4); must be continuous, not a one-off review |
| Art. 10 — Data governance | Screen, Coach | Training-data lineage and bias testing for evaluation features |
| Art. 11 + Annex IV — Technical file | Screen, Coach | Required before market; current docs cover roughly 60% of the annex |
| Arts. 12, 14 — Logs and oversight | Screen, Coach | Lifetime event logs; oversight must be documented, not just available |
| Art. 13 — Transparency | All three | Instructions for use that a deployer can act on |
| Art. 15 — Accuracy, robustness | Screen, Coach | Declared accuracy metrics; resilience to input manipulation |
| Art. 26 — Deployer duties | Pulse | We deploy an upstream vendor's model; duties flow from use, not build |
| Evaluating individuals at work (A10) | Coach self-assessment | flag for counsel — reach of "evaluating" into self-assessment mode |

**Not applicable as described:** Art. 5 practices (none found in the three products), Chapter V GPAI duties (we are downstream), Art. 27 impact assessment (a deployer duty for public bodies, credit and insurance), Annex I product route. **Second flag for counsel:** whether v5 is a "significant change" is a judgment — treated as yes (conservative).

## §3 Action table

Each rule that applies becomes a task with an owner and a date.

| # | Action | Owner | By | Provision | Policy / doc to change |
| --- | --- | --- | --- | --- | --- |
| A1 | Stand up the risk-management file for Screen and Coach; fold the quarterly model review into it | M. Nguyen | **30 Sep** | Art. 9 | model-risk-policy v4 |
| A2 | Document training-data lineage and bias tests for both evaluation features | F. Davis (Data lead) | **15 Oct** | Art. 10 | data-governance-standard |
| A3 | Close the Annex IV gaps in the technical file; register before the next release | E. Barna | **31 Oct** | Art. 11, Annex IV | tech-file/Screen, tech-file/Coach |
| A4 | Turn on lifetime event logging; document reviewer-in-the-loop controls | K. O'Brien | **24 Oct** | Arts. 12, 14 | logging-standard v2 |
| A5 | Rewrite instructions-for-use so a deployer can meet their duties from our docs | A. Harris | **7 Nov** | Art. 13 | product-docs/instructions |
| A6 | Vendor letter to Pulse's model provider; confirm downstream duties in the DPA | O. Johansson | **14 Nov** | Art. 26 | vendor-dpa-pulse |

### Two items for outside counsel

1. Whether A10's "evaluating individuals at work" reaches Coach's self-assessment mode. In scope until counsel says otherwise.
2. Whether v5 is a "significant change" under Art. 43(4). Treated as yes (conservative), which pulls A3 ahead of the release.

Saved to Regulatory / EU-AI-Act / briefs. Owners in §3 notified; next review at the 15 Oct checkpoint.
