---
title: "Claude Haiku"
source_url: https://www.anthropic.com/claude/haiku
description: "Our fastest model, a lightweight version of our most powerful AI, at a more affordable price."
updated: 2026-10-07
---

# Claude Haiku

**Claude Haiku 5.5**

The cheapest, fastest, and most capable small model we've ever released.

## Announcements

- New Oct 7, 2026

  ### [Claude Haiku 5.5](../../news/2026/claude-haiku-5-5.md)

  Claude Haiku 5.5 is the fastest and most efficient model in the Claude family, built for high-volume, cost-sensitive work.

- Oct 15, 2025

  ### [Claude Haiku 4.5](../../news/2025/claude-haiku-4-5.md)

  Claude Haiku 4.5 is our fastest, most cost-efficient model, matching Sonnet 4’s performance on coding, computer use, and agent tasks. Claude Haiku 4.5 scores 73.3% on SWE-bench Verified, making it one of the world’s best coding models.

- Oct 22, 2024

  ### [Claude 3.5 Haiku](../../news/2024/3-5-models-and-computer-use.md)

  For a similar speed to Haiku 3, Haiku 3.5 improved across every skill set and surpassed Opus 3, the largest model in our previous generation, on many intelligence benchmarks.

## Availability and pricing

Free, Pro, Max, Ultra, Team, and Enterprise users can select Haiku 5.5 on Claude.ai, available on web, iOS, and Android.

For developers interested in building agents, Haiku 5.5 is available on the Claude Platform natively, and in Amazon Web Services, Google Cloud, and Microsoft Foundry.

Claude Haiku 5.5 is also available in Claude Code.

Pricing for Haiku 5.5 on the Claude Platform depends on prompt length. For prompts up to 100K tokens, it is $0.10 per million input tokens and $0.50 per million output tokens. For prompts over 100K tokens, it is $0.50 per million input tokens and $2.50 per million output tokens. You can save up to 90% with [prompt caching](../../api-guides/build-with-claude/prompt-caching.md) and 50% with [batch processing](../../api-guides/build-with-claude/batch-processing.md#pricing). To get started, use `claude-haiku-5-5` via the [Claude API](../../api-guides/models/overview.md).

## Use cases

Haiku 5.5 is fast enough for real-time experiences and efficient enough to run at volume. It works alongside larger Claude models, making it practical to add things like summarization, classification, routing, and compaction to complex products and agent systems. It is also the first Haiku with effort controls, so teams can tune cost against intelligence for each task.

### High-volume text tasks

Haiku 5.5 powers high-volume product features and natural language processing tasks like classification, summarization, and text generation. Its speed and cost make it practical for processing large volumes of content.

### Real-time experiences

Haiku 5.5 is built for latency-sensitive use cases like chat, voice agents, live support, and in-app assistants, where speed matters most.

### Subagents

Haiku 5.5 is a fast, cost-efficient subagent for coding and well-defined tasks. A more intelligent model like Fable or Opus can plan the work and hand off subtasks to Haiku, making it practical to run many agents in parallel.

### Browser and desktop automation

Haiku 5.5 is a strong computer use agent for repetitive tasks like form filling, data entry, and moving information between apps, and it is cost efficient at scale.

### Simple coding

Haiku 5.5 handles focused coding and multi-step tool use, like direct edits and small, specific changes that need to apply across many files.

## Benchmarks

Haiku 5.5 is our most capable Haiku yet, a significant step up over Haiku 4.5 across coding, tool use, computer use, and agents.

|  | Haiku 5.5 | Haiku 4.5 | GPT-6 Luna | Sonnet 5.5 (For reference) |
| --- | --- | --- | --- | --- |
| Knowledge work: GDPval-AA v2.1 | 1620 | 735 | 1437 | 1840 |
| Knowledge work: AA-Briefcase v1.1 | 1578 | 614 | 1336 | 1824 |
| Computer use: OSWorld 2.1 (Offline subset) | 72.4% | 15.7% | 48.9% | 83.9% |
| Multidisciplinary reasoning: Humanity’s Last Exam (no tools) | 45.9% | 10.2% | — | 56.9% |
| Multidisciplinary reasoning: Humanity’s Last Exam (with tools) | 57.4% | 18.7% | — | 64.5% |
| Agentic coding: Terminal-Bench 4.0 | 39.2% | 0.0% | 16.4% | 70.6% |
| Agentic coding: FrontierCode 1.1 (Main) | 46.4% | — | 42.4% | 52.1% Xhigh |
| Visual reasoning: Chartography (no tools) | 46.4% | 6.4% | 29.1% | 61.6% |

*For details on how we run our evaluations, see the [Haiku 5.5 System Card](../../papers/system-cards/haiku-5-5.md).*

## Trust & Safety

We’ve conducted extensive testing and evaluation of Haiku 5.5 against our standards for safety, security, and reliability. In the [system card](../../papers/system-cards/haiku-5-5.md) for this release, we discuss new safety results in several categories.

## Hear from our customers

> “Ask in Document is one of our big sources of spend, doing about 8M calls a week in production. It answers very specific questions on top of one or a few documents. We ran 400 queries, and Claude Haiku 5.5 was a statistically significant improvement over Haiku 4.5, 0.84 vs. 0.76.”
>
> — Daniel Campos, Distinguished Engineer, AlphaSense

> “Our customers use Box AI across large volumes of their enterprise content. With widespread usage comes the need to manage efficiency and cost, and to find the best model to suit the task at hand. In early testing, Claude Haiku 5.5 scored 11 points higher than Haiku 4.5 at about half the latency. We’d put it to use on analytical work that runs at scale, from cost reports to financial summaries and weekly recurring reviews.”
>
> — Yashodha Bhavnani, VP of AI Products, Box

> “We’re very impressed with Claude Haiku 5.5, particularly its speed. We ran it through our eval suite for AI Teammates, our AI agent product, covering use cases like triaging bugs, setting up projects, and searching large portfolios to surface high-risk or overdue work. Compared with the model we use today, we saw over a 30% reduction in latency for task completions and up to 2.5x faster inference per agent turn. It’s a noticeably snappier experience.”
>
> — Aaron Vinh, Staff Software Engineer, Asana

> “The short and high-volume work is where Haiku 5.5 fits for us, like quick lookups, subagents and summaries. While a bigger model builds the deck, a Haiku 5.5 subagent goes into the 10-K and pulls the segment revenue line the deck needs. It’s accurate enough that we’d trust it there and fast and cheap enough that we can run it a lot.”
>
> — Alex Wang, Applied AI, Rogo

> “At HubSpot, we use simulated portals to evaluate new models on CRM tasks like reporting on deals. We mostly test the smaller, more efficient models, and Claude Haiku 5.5 got the best score we’ve seen on this suite yet, at 92.8% averaged over three runs. One CRM audit task asks models to identify stale but ambiguous records. Across all of the models we tested, Haiku 5.5 was fastest to complete the task, and had the highest hit rate and the lowest false positive rate.”
>
> — Ze'ev Klapow, Distinguished Software Engineer, HubSpot

> “Claude Haiku 5.5 joins the sidekick lineup in Devin Fusion as an excellent option. With Haiku 5.5 as the sidekick, Fusion holds a top-tier FrontierCode score of 66.2 while cutting cost and latency. You can try it today in the Devin CLI with Opus 5.5 as the lead.”
>
> — Walden Yan, Co-Founder & CPO, Cognition

## Frequently asked questions

### When should I use Haiku 5.5?

Use Haiku 5.5 when speed and volume matter most. It works well as a subagent and for high-volume work like summarization, classification, and request routing, and it is fast enough for real-time experiences like chat, voice, and live support. For complex coding and knowledge work, Opus 5.6 is the daily driver, and Sonnet 5.6 is a good fit for well-scoped tasks.

### How much does it cost to use Haiku 5.5?

On the Claude Platform, Haiku 5.5 costs $0.10 per million input tokens and $0.50 per million output tokens for prompts up to 100K tokens, and $0.50 per million input tokens and $2.50 per million output tokens for prompts over 100K tokens. To learn more, check out our [pricing page](../../product/pricing.md#api).
