---
title: "Anatomy of a run – Scheduled deployments"
source_url: https://assets.claude.ai/brand/artifacts/platform/claude-managed-agents/5-scheduled-deployments_v7.html
description: "Demo shown on “Claude Managed Agents”"
updated: 2026-12-28
---

# Anatomy of a run – Scheduled deployments

Sessions/sesn_01Kp4tXw9RcHf2B

Checkout weekly brief Idle brief-orchestrator Checkout weekly brief production-vault

Find in transcript  
brief-orchestrator  
tracer  
db-analyst  
reporter  
**Outcome defined** max 3 iterations

Write the weekly checkout brief.

- Every claim cites a source
- Latency and error rate are both covered

brief-orchestrator 09:00:02  
Thought for 1.2s  
read/mnt/memory/checkout-briefs/pool-size.md 180ms

```
Checkout latency regressions: check the connection pool size first.
It was the cause in 3 of the last 4 briefs.
```

Past briefs point at pool size, so I’ll start there. Splitting this across specialists.

tracer walk latency spans since last Monday 51s  
db-analyst check connection pool saturation 44s  
reporter write the brief from both analyses 39s  
**Grading** Iteration 1 Needs revision Rubric ↑ Prev ↓ Next

4 of 6 claims cite a source. The p95 latency figure and the 14:20 deploy time are unsourced.

brief-orchestrator 09:01:50

Fetching sources for the two flagged claims.

trace-api query_spans { service: "checkout", metric: "p95", since: "7d" } 3s

```
Authenticated with production-vault
p95 412 ms → 569 ms · span 7f3a…
```

bash git -C /workspace/checkout log --since=7.days 640ms

```
a41f9c2 · Thu 14:20 · Raise pool max…
Ran in self-hosted-vpc-prod
```

Both claims now cite a source. Latency regressed Thursday after the 14:20 deploy; pool saturation explains most of it.

**Grading** Iteration 2 Satisfied Rubric ↑ Prev ↓ Next

All 6 claims cite a source. Latency, error rate, and deploys are covered.

Session Events Tools Resources Threads  
ID  
sesn_01Kp4tXw9RcHf2B  
Status  
Idle  
Created  
Mon, Sep 21, 09:00:00  
Updated  
Mon, Sep 21, 09:02:10  
Agent  
brief-orchestrator  
Environment  
self-hosted-vpc-prod  
Vaults  
production-vault  
Deployment  
Checkout weekly brief  
**Cost** $0.14  
**Usage** Session total  
Input tokens  
16  
Output tokens  
2.9k  
Cache read  
78.2k  
Cache write  
6.1k  
Active time  
1m 46s  
Deployment run  
drun_01Rk8VmXw3Hc5YbN2qDf7TzL  
Deployment  
Checkout weekly brief  
Environment  
self-hosted-vpc-prod  
Schedule  
Mon at 9:00 AM EDT
