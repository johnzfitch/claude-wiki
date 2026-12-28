---
title: "Code Review · GitHub"
source_url: https://assets.claude.ai/brand/artifacts/product/claude-ship/code-review.html
description: "Demo shown on “Claude Ship”"
updated: 2026-12-28
---

# Code Review · GitHub

Illustrative example  
Pause

## Add proration to plan upgrades

Open **maya** opened now main ← proration-on-upgrade  
Overview 1  
Commits 1 Checks 3  
Files changed 2  
**maya** commented now Author

Adds proration when a customer upgrades mid-cycle.

Test plan: `npm test -- billing`, 12 passed  
Generated with [Claude Code](../../claude-code.md)

ci / typecheck checkout/summary.ts no longer compiles In progress Failing

Branch 6 commits behind main Out of date

Code Review Quick Standard Deep 1 Important 1 Nit 0 Pre-existing Reviewing Reviewed

Approvals Waiting on Code Review  
billing/proration.ts

```
 14 export function prorate(sub: Subscription, next: Plan) {
14export function prorate(sub: Subscription, next: Plan, now: Date) {
 15  return next.price;
15 const daysInCycle = daysInMonth(now);
```

**claude** bot Code Review on line 15

Important Annual plans are prorated as if they were monthly. `daysInCycle` is always the length of the current month, but `sub.plan.interval` can be `year`. A customer halfway through an annual plan would be credited more than they paid.

Why this was flagged

Three plans in `plans/catalog.ts` bill yearly. Tracing a subscription with 183 days left, `unused` comes out to 6.1 instead of 0.5. The tests in this PR only cover monthly plans.

```
16 const unused = daysLeft(sub, now) / daysInCycle;
17 const credit = sub.plan.price * unused;
18 return next.price - credit;
 16 19}
```
