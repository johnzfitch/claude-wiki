---
title: "Claude Sonnet"
source_url: https://www.anthropic.com/claude/sonnet
description: "Hybrid reasoning model with fast, capable intelligence for real-time agents and high-volume work, featuring a 1M context window"
updated: 2026-06-09
---

# Claude Sonnet

**Claude Sonnet 5.6**

Hybrid reasoning model with fast, cost-efficient intelligence for well-scoped coding and knowledge work, featuring a 1M context window

## Announcements

- NEW Dec 21, 2026

  ### [Claude Sonnet 5.6](../../news/2026/claude-opus-5-6-and-sonnet-5-6.md)

  A smarter, more dependable Sonnet for everyday coding, agents, and knowledge work at scale.

- Sep 28, 2026

  ### [Claude Sonnet 5.5](../../news/2026/claude-sonnet-5-5.md)

  A clear upgrade over Sonnet 5 that runs 30% faster and costs up to 30% less for most work.

- Jun 30, 2026

  ### [Claude Sonnet 5](../../news/2026/claude-sonnet-5.md)

  Our most agentic Sonnet yet. It brings performance that recently required larger, more expensive models to coding, tool use, and everyday work, at Sonnet’s speed and price.

- Feb 17, 2026

  ### [Claude Sonnet 4.6](../../news/2026/claude-sonnet-4-6.md)

  Sonnet 4.6 delivers frontier performance across coding, agents, and professional work at scale. It can compress multi-day coding projects into hours and deliver production-ready solutions.

- Sep 29, 2025

  ### [Claude Sonnet 4.5](../../news/2025/claude-sonnet-4-5.md)

  Sonnet 4.5 is the best model in the world for agents, coding, and computer use. It’s also our most accurate and detailed model for long-running tasks, with enhanced domain knowledge in coding, finance, and cybersecurity.

## Availability and pricing

Anyone can chat with Claude using Sonnet 5.6 on Claude.ai, available on web, iOS, and Android.

For developers interested in building agents, Sonnet 5.6 is available on the Claude Platform natively, and in Amazon Web Services, Google Cloud, and Microsoft Foundry.

Sonnet 5.6 is the same price per token as Sonnet 5.5, at $2 per million input tokens and $10 per million output tokens, with up to 95% cost savings with [prompt caching](../../api-guides/build-with-claude/prompt-caching.md) and 50% cost savings with [batch processing](../../api-guides/build-with-claude/batch-processing.md#pricing). To learn more, check out our [pricing page](../../product/pricing.md#api). To get started, use `claude-sonnet-5-6` via the [Claude API](../../api-guides/models/overview.md).

For workloads that need to run in the US, US-only inference is available at 1.1x pricing for input and output tokens. [Learn more](../../api-guides/manage-claude/data-residency.md).

## Use cases

Claude Sonnet 5.6 is a cost-effective model for everyday coding, agent, and knowledge work. Key use cases include:

### Coding

Sonnet 5.6 helps take a project from a rough idea to code that’s ready for review. Describe what you want to build, and it creates a working prototype you can refine together. As you iterate, it adds features, fixes bugs, writes tests, and reviews pull requests. It follows your project’s conventions, checks its work, and explains each change, so the code is easier to merge.

### Knowledge work

Sonnet 5.6 drafts and reviews reports, spreadsheets, and presentations. It reads source material closely, including charts, screenshots, and scanned forms, so it can pull out the data you need and help catch errors and inconsistencies.

### Agentic systems

Sonnet 5.6 is a good fit for agents that handle everyday work, from personal assistants to subagents in larger systems. As a personal assistant, it keeps track of context over a day of messages and meetings, flags what needs attention, and moves routine tasks forward. As a subagent, it takes on focused jobs from Opus or Fable, like exploring a codebase or running tests, and sends back short, complete reports. Many instances can run in parallel.

### Computer use

Sonnet 5.6 lets teams automate routine work at volume in tools without an API, like filling in forms, moving data between systems, and checking the result on screen.

## Benchmarks

Claude Sonnet 5.6 delivers strong results on the everyday coding and knowledge work teams do most.

|  | Sonnet 5.6 | Sonnet 5.5 | GPT-6.3 Astra | GPT-6.2 Sol | Gemini 4 Neon | Gemini Helium |
| --- | --- | --- | --- | --- | --- | --- |
| Agentic coding: FrontierCode 2.0 Main | 52.1% Xhigh effort | 42.2% | 44.1% | 43.8% | 46.2% High effort | 37.0% |
| Agentic coding: Terminal-Bench 4.1 | 67.9% | 68.8% | 67.3% | 61.5% | 65.2% | 60.0% |
| Agentic scientific research: Terminal-Bench-Science 0.1 | 74.9% | 59.9% | 78.9% | 68.0% | 70.5% | 61.0% |
| Legal work: Harvey LAB 2.0 (Elo) | 2109 | 2029 | 1996 | — | 1719 | — |
| General intelligence: AA Intelligence Index v5.1 | 59 | 52 | 61 | 54 | 59 | 55 |
| Business workflows: AutomationBench 1.5 | 50.0% | 35.0% | 45.0% | — | 71.0% | 52.0% |
| Healthcare: HealthBench Professional (AA, raw) | 76.1% | 70.8% | 72.0% | 65.3% | 75.1% | — |
| Visual reasoning: BenchCAD 2.1 (with tools) | 82.0% | 60.9% | — | 73.1% | — | — |
| Robotics: RoboDojo Sim<sup>†</sup> | 59.6% | 37.6% | 75.5% | 53.2% | 44.2% | — |
| Cybersecurity: CVE Rediscovery<sup>‡</sup> | 85.6% | 82.5% | — | — | — | — |
| Computational materials science: Internal benchmark | 45.5 | 41.2 | — | — | — | — |

Unless otherwise noted, scores are at each model’s highest effort setting where reported. For more information, see the system card. <sup>†</sup> **RoboDojo Sim:** All scores are from our own runs. See the system card for methodology and setup differences. <sup>‡</sup> **CVE Rediscovery:** An internal evaluation run with cyber and bio safeguards off.

## Trust & Safety

We’ve tested and evaluated Sonnet 5.6 against our standards for safety, security, and reliability. The accompanying [system card](../../papers/system-cards/opus-5-6-sonnet-5-6.md) covers safety results in depth.

## Safeguards

Claude Sonnet 5.6 builds on the safeguards in Sonnet 5.5, with expanded coverage for biology and new safeguards for cryptography. If a safeguard flags a request, Claude may fall back to a previous Sonnet model to respond. [Learn more](../../api-guides/build-with-claude/refusals-and-fallback.md) about how the fallback experience works. We also enforce our [Usage Policy](../legal/usage-policy.md) on visuals Claude makes through code in our own products.

We start with broader safeguards as our models become more capable, so some work will be affected, including some biology research and most research in cryptography, number theory, complexity theory, and quantum algorithms. We expect to refine these safeguards as we learn more. Teams doing [cybersecurity](../../news/2026/cyber-verification-program.md) or [life sciences](../../news/2026/life-sciences-verification-program.md) work can apply to our verification programs for adjusted safeguards, though cryptography safeguards still apply.

## Hear from our customers

> “Claude Sonnet 5.6 delivers Opus-level research at Sonnet speed. On FrontierFinance, our benchmark of real investor questions, it matches Opus 5.5 and edges it out on cross-company comparisons and multi-period financial data, in about half the time. For the everyday questions analysts ask dozens of times a day, that’s exactly the trade-off we want.”
>
> — Thejas Venkatesh, Member of Technical Staff, Samaya

> “Claude Sonnet 5.6 is the first Sonnet model I’ve found usable as a daily driver. For most one-off tasks, like invoking an agent from Slack to answer a question, it’s what I’d use. It’s much better than Sonnet 5.5. I asked for a visualization of a feature at one point and was very surprised at how well done that was.”
>
> — John Ruelas, Staff Software Engineer, Ramp

> “With Claude Sonnet 5.6, reviewers get more from a merge request before they ever open the diff. Its merge request descriptions give reviewers more to work with, including caveats and explicit asks, and it also follows the requested workflow it’s given. For developers, that means more context up front.”
>
> — Tan Le, Staff Machine Learning Engineer, GitLab

> “When I have Droids working through bugs in the backlog in parallel, I’d default to Claude Sonnet 5.6 at medium effort so I’m not burning extra reasoning where it doesn’t pay off. On a mix of code fixes and regression tests, medium got about as much done as high, wrapped up faster, and used ~45% fewer output tokens per run.”
>
> — Zimu Li, Member of Technical Staff, Factory

> “Claude Sonnet 5.6 was more persistent than Sonnet 5.5 about checking context before acting. In one test, a user asked Town’s assistant to email their doctor about an inhaler refill. Sonnet 5.6 didn’t stop at an old thread with the doctor. It found another email saying the doctor had left the practice and wrote to the new provider.”
>
> — Daniel Sternberg, Head of AI, Town

## See Claude in action

Coding

### What should I look for when reviewing a Pull Request for a Python web app?

Writing

### Create a 3-month editorial calendar template for a weekly newsletter

Students

### What’s an effective study schedule template for final exams?

## Frequently asked questions

### When should I use Claude Sonnet 5.6?

We offer Claude models across the capability-cost-speed curve. We recommend Sonnet 5.6 for everyday coding, agent, and knowledge work, particularly well-scoped tasks that run at volume. For complex, long-running projects, we recommend Claude Opus 5.6. For your most ambitious technical work, we recommend Claude Fable 5.2.

### How much does it cost to use Claude Sonnet 5.6?

Pricing depends on how you want to use Sonnet 5.6. To learn more, check out our [pricing page](../../product/pricing.md#api).
