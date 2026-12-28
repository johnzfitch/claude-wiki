---
title: "Cloud cost anomalies: the result"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__cloud-cost-anomalies__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# Cloud cost anomalies: the result

## Cloud cost anomaly report — April 2026

AWS, by service and tag:team · baseline: trailing three-month average (Jan–Mar 2026) · threshold: ±20% vs trend · prepared 2 May 2026

**For #infra:** April AWS is $412.0K, 9.3% over trend; five lines crossed the 20% threshold — EC2·payments (planned), NAT·search, OpenSearch·search, Lambda·growth, RDS·payments — each traced below with an owner and an action.

## What crossed the threshold

| # | Line (service · tag:team) | April | 3-mo avg | vs trend | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | EC2 · payments | $118.4K | $88.6K | +34% | PLANNED |
| 2 | NAT Gateway · search | $22.6K | $16.0K | +41% | OVER |
| 3 | OpenSearch · search | $41.3K | $32.5K | +27% | OVER |
| 4 | Lambda · growth | $18.9K | $15.4K | +23% | OVER |
| 5 | RDS · payments | $54.1K | $44.3K | +22% | OVER |

April total: **$412.0K** against a $376.8K trailing average (+9.3%). Chart `april-cost-vs-trend` (published alongside) plots only these five lines; the dashed line is the 20% threshold and the hatched bar is the planned spike.

Everything else is inside the threshold — see "Under the threshold" on page 3.

## Each line, traced

### 1 · EC2 · payments — +34%, planned

**Cause:** card-vault migration capacity, dual-running old and new fleets through 15 May. Flagged in the 2026-03 report as an expected April spike.  
**Owner:** Angela Patel · **Action:** none now; confirm teardown of the old fleet at the 15 May checkpoint — May should return under trend.

### 2 · NAT Gateway · search — +41%

**Cause:** the full reindex job (`#7312`, 8 Apr) reads S3 through private subnets, pushing processing bytes through NAT.  
**Owner:** Edward Martinez · **Action:** add an S3 gateway endpoint to the reindex VPC before the May run; estimated saving $5.1K/month.

### 3 · OpenSearch · search — +27%

**Cause:** log retention on the new cluster defaulted to 90 days against 30 in the old config (change `#7288`, 2 Apr).  
**Owner:** Camilla Lee · **Action:** set ILM back to a 30-day hot/warm policy and run the delete backfill this week.

### 4 · Lambda · growth — +23%

**Cause:** the experiment sweep enabled per-request enrichment (deploy 14 Apr); invocations rose 2.1M → 3.4M/day.  
**Owner:** Astrid Harris · **Action:** cache enrichment lookups (draft `#7351`); cap concurrency at 600 until it merges.

### 5 · RDS · payments — +22%

**Cause:** a read replica added for the 11 Apr cutover test was left running after the test passed.  
**Owner:** Angela Patel · **Action:** stop the idle replica today; snapshot, then delete after seven quiet days. Saving $9.8K/month.

## Under the threshold

EC2 · growth finished +12% (autoscaling with traffic), S3 across all teams +6%, and every remaining line was within ±10% of its trend. CloudFront · payments and RDS · growth were flat month over month. No line under the threshold moved more than $4K.

## Method

- Costs from the Snowflake billing export (`Infra / cloud-cost / 2026-04`, 3 files); trend is the trailing three-month average, January–March 2026.
- Lines are service × `tag:team` using `tag-team-map.csv`; untagged spend was $6.2K (1.5%) and is assigned by account owner.
- Threshold: more than 20% over trend, on lines of at least $5K/month. Causes traced through Datadog workload metrics and the GitHub deploy log for the window.
- Format follows `2026-03-anomaly-report.md`; next review runs against May actuals on 2 June.

## Follow-ups carried from March

The March report's single flag — the ElastiCache reservation gap — closed on 21 Apr when the reservation purchase landed; April shows the line back on trend. No other carry-overs.
