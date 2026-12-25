---
title: "Risk detection pricing"
source_url: https://platform.claude.com/docs/en/managed-agents/self-hosted/risk-detection/pricing
description: "See how risk detection is billed, which sessions a check reviews, and how to control spend."
updated: 2026-12-18
---

# Risk detection pricing

This page lists how [risk detection](../risk-detection.md) is billed and what limits its spend.

## Rates

Each review calls Claude Haiku 5.5 through your server’s [inference provider](../inference-provider.md), which bills you for the calls. For the model’s rates on the Claude API, see [Model pricing](../../../about-claude/pricing.md#model-pricing).

## How usage is counted

The first check reviews [sessions from the last 28 days](settings-and-limits.md#what-a-check-covers). Then, the daily check reviews new and changed sessions since the last check.

Administrators see the last completed check’s cost on the **Risk detection** page.

## Controlling spend

* **Agents:** An administrator can [select fewer agents](setup.md#turn-on-risk-detection) to review.
* **Daily limit:** Checks stop at a daily spend limit of $2,000 USD at [list prices](../../../about-claude/pricing.md#model-pricing).
