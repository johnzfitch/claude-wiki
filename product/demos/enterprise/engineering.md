---
title: "Engineering: plan a legacy billing API migration"
source_url: https://assets.claude.ai/brand/artifacts/solutions/enterprise/v5/engineering.html
description: "Demo shown on “Claude Enterprise”"
updated: 2026-12-28
---

# Engineering: plan a legacy billing API migration

New  
Projects New  
Artifacts  
Customize  
More  
Pinned  
Plan the billing API migration  
Recents  
Compare vendor contracts  
Review PR 482 for injection risks  
Summarize trial safety findings  
Draft the credit memo  
Build the support agent  
Dana Okafor  
billing-platform/Plan the billing API migration

Find every service that still calls the legacy billing API, then draft a migration plan I can review.

I’ll search for direct calls to `LegacyBillingClient` and the old `/v1/invoices` routes, then order the work and try the first change on a branch.

just now  
Searched 212 repositories, read 38 files  
Edited **client.ts** +14 -9  
services/invoice/client.ts

```
 21 export async function issueInvoice(order: Order) {
 22 - const res = await legacy.post('/v1/invoices', order)
 23 + const res = await billing.invoices.create({
 24 + orderId: order.id,
 25 + idempotencyKey: order.key,
 26 + })
 27  return res.invoice
 28 }
```

Found **41 calls in 5 services**. The plan is ready.

just now  
Auto  
Opus  
Extra high  
docs/billing-migration-plan.md

## Legacy billing API migration

41 call sites across 5 services. Ordered so nothing ships before the service it depends on.

### Sequence

| Service | Calls | Owner | Week |
| --- | --- | --- | --- |
| invoice-service | 14 | Payments | 1 |
| ledger-sync | 9 | Finance eng | 1 |
| tax-calculator | 6 | Payments | 2 |
| refunds-worker | 8 | Support eng | 4 |
| dunning-cron | 4 | Unowned | Confirm |

### Rollback

1. Each service keeps the old client behind `billing_v2`.
2. Dual write for 7 days and diff the ledger nightly.
3. Remove the flag after two clean closes.

### Needs your call

- refunds-worker overlaps the audit freeze.
- dunning-cron has no traffic in 90 days.

Open preview
