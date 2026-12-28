---
title: "northwind-vendor-risk-review"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__vendor-risk-review__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# northwind-vendor-risk-review

**To** Vendor review board

**From** Vendor risk review — drafted for Kira O’Brien (Procurement)

**Date** 1 September 2026  
**Re** Northwind — risk review and go/no-go

## Decision

**Go, with conditions.** Northwind scores 68/100 against vendor-risk-framework.pdf (threshold 60), meeting 18 of 24 controls.

The go is conditional on **R1 before any production data** and **R2–R3 at signature**; if any of the three is refused, this review flips to no-go. All three mitigations were accepted in principle on the 28 Aug vendor call.

## Scope and sources

- SOC 2 Type II, FY25 (86 pages) — northwind-soc2-fy25.pdf
- Security questionnaire, 312 rows — northwind-secq-2026.xlsx
- DPA v2.1 draft and MSA v3 draft — Vendors / Northwind /

Every finding below cites its source document and section; scores roll up per the framework’s 24 controls across 5 domains. Findings marked **R** are required; **A** are recommended and tracked in the risk register.

## Domain scores

| Domain | Weight | Score | Controls met |
| --- | --- | --- | --- |
| Identity and access | 25 | 16 | 4 of 6 |
| Data protection | 25 | 17 | 5 of 6 |
| Subprocessors and privacy | 20 | 12 | 4 of 5 |
| Business continuity | 15 | 10 | 2 of 3 |
| Security operations | 15 | 13 | 3 of 4 |
| **Total** | **100** | **68** | **18 of 24** · 4 partial, 2 not met |

## Required before production data

| # | Finding | Source | Mitigation | Owner · due |
| --- | --- | --- | --- | --- |
| **R1** | SSO cannot be enforced for tenant admins; admin MFA is optional | Questionnaire IAM-02, IAM-04 (rows 113, 115); SOC 2 CC6.1, p. 31 | Northwind enables admin SSO enforcement and mandatory MFA on our tenant; tenant policy screenshot as evidence | Security — Fatima Davis<br>Before go-live |
| **R2** | Backups retained “indefinitely”; DPA deletion duty covers live data only | Questionnaire DAT-09 (row 231); DPA §8.2 | Amend DPA §8.2: backups purged within 90 days of a deletion request | Legal — Marcus Nguyen<br>At signature |
| **R3** | Subprocessor changes notified “via website”, no objection right; Annex III list dated June 2025 | DPA §6.3, Annex III; MSA §12.3; framework L-3 | Amend DPA §6.3: 30 days’ written notice and a right to object; refreshed Annex III | Legal — Marcus Nguyen<br>At signature |

## Recommended track in register

| # | Finding | Source | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| **A1** | Auditor exception: 2 of 25 sampled high-severity vulnerabilities remediated outside the 30-day policy | SOC 2 Section IV, CC7.1, p. 47; management response p. 79 | Quarterly remediation report for the first year | Security — Fatima Davis |
| **A2** | Last disaster-recovery test evidenced May 2025; the framework asks for annual | Questionnaire BCP-04, row 268 | Request the 2026 test summary; escalate if not run by 31 Oct | Procurement — Kira O’Brien |

## Checked and passed samples

- Encryption at rest and in transit — met (SOC 2 CC6.7, p. 33; questionnaire DAT-01–04).
- 24-hour incident notification — meets framework L-2 (DPA §9.1).
- Annual penetration test, February 2026, all highs closed (attestation letter, Vendors / Northwind /).

## Conditions and sign-off

Signature only with R2 and R3 amended into the DPA; production data only after R1 evidence is on file. Sign-off on this memo: Fatima Davis (Security) and Marcus Nguyen (Legal); the register and renewal review in twelve months stay with Procurement.
