---
title: "Streaming RFC: the result"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__design-doc__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# Streaming RFC: the result

## RFC-0087: Batch to streaming

Status: Draft for review · Owner: you (sections 6–7 left for you) · Saved to RFCs / 0087-streaming-events · 29 Aug 2026

### 1 Problem

Events reach the warehouse through the nightly `event-loader` batch — the README documents its 4–6 h lag (owner: Data Platform). Growth's activation triggers need to fire in under a minute.

### 2 Goals and non-goals

- **G1** p95 freshness under one minute for activation events.
- **G2** No second event bus — RFC-0072 standardized on Kafka.
- **G3** Warehouse tables stay byte-compatible for downstream dbt.
- **Non-goals** Rewriting producers; clickstream (stays per RFC-0061).

### 3 Prior art

- RFC-0072 — Kafka as the platform event bus. Accepted Nov 2025: MSK, 3 brokers, first tenant payments-ledger.
- RFC-0061 — Kinesis for clickstream. Rejected Mar 2025: resharding at peak, cost.
- event-loader README — the 4–6 h lag. ADR-019 — the micro-batch precedent.

### 4 Approaches

|  | A. Kafka (MSK, RFC-0072) + Flink | B. Kinesis + Firehose | C. Micro-batch every 5 min |
| --- | --- | --- | --- |
| **p95 freshness** | ~8 s | ~45 s | 5–7 min |
| **New things we run** | One Flink job | Second bus, Firehose, transform Lambda | Nothing new — DAG hourly to 5-min |
| **Added cost / month** | $3.1k | $4.6k | $400 |
| **At 55k events/s peak** | Headroom; add a broker at 70k | Reshard at peak — the RFC-0061 rejection | Loader already lags at peak |
| **Meets Growth's under 1 min** | Yes | Yes | No |
| **Prior art** | RFC-0072 | RFC-0061 | ADR-019 |

**A against B.** A adds one moving part on the bus we already run under RFC-0072. B stands up faster but reintroduces both objections that sank RFC-0061 — resharding at peak and a second bill.

**C against both.** C is cheapest and ADR-019 proves the pattern, but it cannot meet Growth's under-a-minute bar — a fallback, not a candidate.

### 5 Recommendation

A, phased: dual-write for two weeks, cut activation events over first, retire the nightly DAG after a parity report.

### 6 Rollout and migration plan

*Left for you: sequencing and staffing are not in the wiki or the repo.*

- Phase 1, weeks 1–2: dual-write, streaming path shadow-only.
- Phase 2: cut over by event class, activation events first.
- Phase 3: retire `event-loader` after the parity report.

### 7 Operational impact and on-call

*Left for you: Platform carries broker on-call today (RFC-0072); who carries the Flink job is your call.*

### 8 Open questions

- Who owns the schema registry, Platform or Data Platform?
- Backfill: replay 30 days through the streaming path, or start clean?
- Is 99.9% over 7 days the right parity bar before the DAG dies?
