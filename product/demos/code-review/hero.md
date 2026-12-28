---
title: "Code Review on a pull request"
source_url: https://assets.claude.ai/brand/artifacts/product/code-review/code-review-hero.html
description: "Demo shown on “Code Review”"
updated: 2026-12-28
---

# Code Review on a pull request

github.com/acme/payments-api/pull/2318  
Play

## Retry payment captures on gateway timeouts

Open **kobrien** opened 3 hours ago main ← retry-captures  
Overview Commits 1 Checks 3 Files changed 3  
**kobrien** opened this pull request now Author

Retries captures when the gateway times out, so slow responses stop failing orders.

Adds `captureWithRetry()` and uses it at checkout.

Test plan: `npm test -- payments`, 14 passed  
ci / test Successful in 48s Details  
ci / lint Successful in 21s Details

Claude Code Review Code review in progress... Found 5 candidates, confirmed 3 Details

**claude** Bot reviewed now  
payments/capture.ts

```
 18  const capture = () => gateway.capture(order.id, order.total);
 19  return retry(capture, { attempts: 3, on: [TimeoutError] });
```

**claude** Bot on line 19

Important Can charge a customer twice. A capture that times out may still have gone through, and this retries it with no idempotency key.

Why this was flagged

`gateway.capture` only dedupes calls with an `idempotencyKey`. If a capture succeeds but times out, attempt 2 is a new charge. Tests here only mock failures.

payments/capture.ts

```
 24   logger.error("capture failed after 3 attempts", { id: order.id });
```

**claude** Bot on line 24

Nit The message hard-codes the attempt count, so it will drift if `attempts` changes. Log the value from the retry options instead.

payments/refund.ts

```
 57  if (amount > order.total) throw new RefundError("too_large");
```

**claude** Bot on line 57

Pre-existing Each refund is checked against the full order total, not what remains after earlier refunds, so repeated partial refunds can exceed what was paid. This predates the PR.

**Claude Code Review**

Found 5 candidates, confirmed 3. See review comments for details.

Severity File:Line Issue  
Important payments/capture.ts:19 Retry can charge twice  
Nit payments/capture.ts:24 Log hard-codes attempt count

Pre-existing payments/refund.ts:57 Refunds can exceed the total
