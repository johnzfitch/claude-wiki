---
title: "PR Steward · GitHub"
source_url: https://assets.claude.ai/brand/artifacts/product/claude-ship/pr-steward.html
description: "Demo shown on “Claude Ship”"
updated: 2026-12-28
---

# PR Steward · GitHub

Illustrative example  
Pause

## Add proration to plan upgrades

Open **maya** opened 4 minutes ago main ← proration-on-upgrade  
Overview 2  
Commits 1 Checks 3 Files changed 2  
**maya** commented 4 minutes ago Author

Adds proration when a customer upgrades mid-cycle.

Test plan: `npm test -- billing`, 12 passed  
Generated with [Claude Code](../../claude-code.md)  
**claude** bot Code Review reviewed 3 minutes ago  
**maya** commented now Author  
**@claude** steward  
**claude** bot PR Steward commented now

I’m watching this PR. I’ll fix failing checks, keep the branch up to date and address review feedback. Comment `@claude stop` and I’ll step back.

**claude** bot PR Steward pushed 1 commit now  
Pass now to prorate() in checkout/summary.ts 4c1e7a2  
Merge main into proration-on-upgrade b83d0f5

Prorate over the plan’s own billing cycle, add annual test 9f2c1ab

**claude** bot PR Steward commented now

What I did: addressed Code Review’s finding on `billing/proration.ts`. `prorate()` now uses the length of the subscription’s own billing cycle, and there’s a new test for an annual plan upgraded mid-year.

To undo: `git revert 9f2c1ab`

ci / typecheck checkout/summary.ts no longer compiles Failing In progress Passing

Branch 6 commits behind main Out of date Up to date with main

Code Review Standard 1 Important 1 Nit 0 Important Reviewed Reviewing Reviewed again

Approvals Waiting on Code Review Checking policy Policy checked
