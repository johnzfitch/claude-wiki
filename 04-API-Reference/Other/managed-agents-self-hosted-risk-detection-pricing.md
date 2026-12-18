---
title: "Risk detection pricing - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/risk-detection/pricing"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:02Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Self-hosted Managed Agents](managed-agents-self-hosted.md)
4.  [Risk detection](managed-agents-self-hosted-risk-detection.md)

# Risk detection pricing

See how risk detection is billed, which sessions a check reviews, and how to control spend.

This page lists how [risk detection](managed-agents-self-hosted-risk-detection.md) is billed and what limits its spend.

## Rates

Each review calls Claude Haiku 5.5 through your server’s [inference provider](managed-agents-self-hosted-inference-provider.md), which bills you for the calls. For the model’s rates on the Claude API, see [Model pricing](../../17-Billing-Plans/about-claude-pricing.md#model-pricing).

## How usage is counted

The first check reviews [sessions from the last 28 days](managed-agents-self-hosted-risk-detection-settings-and-limits.md#what-a-check-covers). Then, the daily check reviews new and changed sessions since the last check.

Administrators see the last completed check’s cost on the **Risk detection** page.

## Controlling spend

- **Agents:** An administrator can [select fewer agents](managed-agents-self-hosted-risk-detection-setup.md#turn-on-risk-detection) to review.
- **Daily limit:** Checks stop at a daily spend limit of \$2,000 USD at [list prices](../../17-Billing-Plans/about-claude-pricing.md#model-pricing).

[PreviousInvestigate a flagged agent](managed-agents-self-hosted-risk-detection-investigate-a-flagged-agent.md)[NextRisk detection troubleshooting](managed-agents-self-hosted-risk-detection-troubleshooting.md)
