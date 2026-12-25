---
title: "Tune code review with /eval-builder"
source_url: https://claude.com/changelog/eval-builder-for-code-review-beta
description: "/eval-builder, now in beta in Claude Code, shows which of your past bugs /code-review would have caught, so you can tune its rules."
published: 2026-12-14
---

# Tune code review with /eval-builder

/eval-builder, now in beta in Claude Code, shows which of your past bugs /code-review would have caught, so you can tune its rules.

You can now run [/eval-builder](../../claude-code/eval-builder.md) to check how [/code-review](../../claude-code/code-review-local.md) does on your own code, for example after a bug slips through review.

To start, run `/eval-builder` at your repository root. /eval-builder helps you build a test set from old pull requests that introduced bugs you later fixed, then runs /code-review on each pull request as it was at merge time and reports which bugs /code-review would have caught.

You can then add a rule to [`REVIEW.md`](../../claude-code/code-review-customize.md#use-reviewmd-for-review-only-rules) for the bugs /code-review missed and rerun the eval to see whether the rule helped.

/eval-builder is in beta for eligible Claude subscriptions. Building a test set and running evals count toward your usage.

- **Launch stage:** Beta
- **Product:** Claude Code
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise
- **Related links:** [Docs](../../claude-code/eval-builder.md)
