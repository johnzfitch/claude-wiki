---
title: "GrowthBook Skills"
source_url: https://claude.com/marketplace/plugins/growthbook
description: "Domain skills for the full GrowthBook feature flag, experimentation, and product analytics lifecycle."
updated: 2026-12-31
---

# GrowthBook Skills

Domain skills for the full GrowthBook feature flag, experimentation, and product analytics lifecycle.

[Add to Claude](https://claude.ai/plugins/id/9a38e1a8-2847-4d90-b80b-457c386cc2c8%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install growthbook@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Product, Software and SaaS, AI models and agents, Automation and workflows
- **Source:** [GitHub](https://github.com/growthbook/skills)
- **Listed:** July 2026

Manage the full GrowthBook feature flag and experimentation lifecycle without leaving your editor. This plugin provides a comprehensive suite of skills that connect directly to the GrowthBook REST API, covering flag creation, targeting, rollouts, experiment design, dependency auditing, and stale flag cleanup — all through natural-language commands.

The flag management skills handle the complete lifecycle: create flags with collision-safe key validation, toggle environments on or off, configure targeting rules and progressive rollouts with metric guardrails, manage draft revisions and approvals, and safely archive or delete stale flags with automated code-reference inlining. A dependency graph skill traces prerequisites, reverse dependencies, and linked experiments to assess blast radius before changes.

For experimentation, dedicated skills walk you through designing statistically rigorous A/B tests — from hypothesis framing and metric selection to sample-size estimation — then hand off a launchable spec. Discovery skills let you search, filter, and audit your flag inventory, surfacing cleanup candidates based on staleness criteria.

**How to use:** Start with `/growthbook:gb-setup` to configure your GrowthBook API credentials. Then try commands like `/growthbook:flag-create` to create a new feature flag, `/growthbook:flag-search` to find and audit existing flags, `/growthbook:experiment-design` to plan an A/B test, `/growthbook:flag-graph` to visualize flag dependencies, or `/growthbook:flag-cleanup` to safely remove stale flags.

## What’s included

### Skills

- **analytics**: Chart GrowthBook product data, build Analytics dashboards, manage the metric catalog, or query the warehouse directly — run Product Analytics explorations, save charts together on a dashboard, search…
- **experiments**: Design, launch, analyze, and stop GrowthBook A/B tests, and search or record durable Learnings across experiments. Use for experiments, split tests, variations, hypotheses, sample size, guardrail metr…
- **feature-flags**: Read and modify GrowthBook feature flags — create, search, toggle, target, schedule, ramp, monitor, publish drafts, and archive. Use when the user mentions a feature flag, feature toggle, kill switch,…
- **gb-setup**: Configure GrowthBook API credentials and the trusted app origin so the other skills can run and link to the UI. Use when the user says "set up growthbook", "configure my api key", "growthbook isn't wo…
- **growthbook-docs**: Search the GrowthBook documentation and REST API reference, and read full pages. Use for how-to, SDK, setup, configuration, and "how does X work?" questions about GrowthBook itself, and whenever you n…
