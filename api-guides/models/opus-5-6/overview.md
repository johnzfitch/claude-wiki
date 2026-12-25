---
title: "Claude Opus 5.6"
source_url: https://platform.claude.com/docs/en/models/opus-5-6/overview
description: "Claude Opus 5.6 at a glance: what it's for, model IDs on every platform, context window, output limits, pricing, availability, and the guides and resources for building with it."
---

# Claude Opus 5.6

**Latest.** Released December 21, 2026.

For long-running agentic coding and knowledge work

Model ID: `claude-opus-5-6`

Context window: 1M tokens · Max output: 128K tokens · Input pricing: $4 / MTok · Output pricing: $20 / MTok

[Announcement](../../../news/2026/claude-opus-5-6-and-sonnet-5-6.md) · [What’s new](whats-new-opus-5-6.md) · [Migration guide](migration-guide.md)

Let Claude help you build with Claude Opus 5.6

Migrate an existing project:

```text
/claude-api migrate this project to claude-opus-5-6
```

Check what would break:

```text
/claude-api list what breaks moving to claude-opus-5-6. Don’t edit code.
```

Update prompts:

```text
/claude-api update this project’s prompts for claude-opus-5-6. Only fix behavior that I confirm.
```

Start fresh:

```text
/claude-api build a small app that uses claude-opus-5-6
```

## About Claude Opus 5.6

Claude Opus 5.6 is built for long-running agentic coding and knowledge work, and it’s the model to start with for most workloads. Typical uses include multihour autonomous coding agents, large-scale refactoring, complex systems engineering, vision-heavy workflows, and computer use. Adaptive [thinking](../../build-with-claude/thinking.md) is always on, and you control its depth with [effort](../../build-with-claude/effort.md).

Claude Opus 5.6 requires 30-day data retention unless your organization is eligible to use it with zero data retention. On the Claude API, a request that doesn’t meet this requirement returns a 400 error. If you use zero data retention or a cloud platform, check [Model-specific data retention requirements](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements) first.

## Guides

- [What’s new](whats-new-opus-5-6.md): Review the capabilities and breaking changes in Claude Opus 5.6.
- [Prompting](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md): Get the best results from Claude Opus 5.6.
- [Migration](migration-guide.md): Move your code from an earlier model to Claude Opus 5.6.

## Specifications

### Model IDs

| Platform | Model ID |
| :--- | :--- |
| Claude API | `claude-opus-5-6` |
| [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md) | `global.anthropic.claude-opus-5-6` |
| [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md) | `claude-opus-5-6` |
| [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md) | `claude-opus-5-6` |
| [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md) | `claude-opus-5-6` |
| [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md) | `claude-opus-5-6` |

### Pricing

| Feature | Value |
| :--- | :--- |
| Input | $4 / MTok |
| Output | $20 / MTok |
| [5m cache write](../../build-with-claude/prompt-caching.md) | $5 / MTok |
| [1h cache write](../../build-with-claude/prompt-caching.md) | $8 / MTok |
| [Cache read](../../build-with-claude/prompt-caching.md) | $0.20 / MTok |
| [Batch API](../../build-with-claude/batch-processing.md) | 50% discount on input and output |

[Full price list](../../about-claude/pricing.md)

### Capabilities

| Feature | Value |
| :--- | :--- |
| [Context window](../../build-with-claude/context-windows.md) | 1M tokens |
| Max output | 128K tokens |
| [Thinking](../../build-with-claude/thinking.md) | Adaptive (always on) |
| [Default effort](../../build-with-claude/effort.md) | `medium` |
| Comparative latency | Moderate |
| Input → output | Text and images → text |
| Reliable knowledge cutoff | Oct 2026 |
| Training data cutoff | Oct 2026 |

### Availability

| Feature | Value |
| :--- | :--- |
| [Status](../../about-claude/model-deprecations.md) | Active (latest) |
| Released | December 21, 2026 |
| Retirement | Not sooner than December 21, 2027 |
| Platforms | Claude API, [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md), [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md), [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md), [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md) |

On Microsoft Foundry, Claude Opus 5.6 requires the **Hosted on Anthropic** [hosting option](../../build-with-claude/claude-in-microsoft-foundry.md#hosting-options).

## Compare models

| Model | Context | Max output | Price / MTok | Latency | Thinking | Default effort | Knowledge cutoff |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [Claude Fable 5.2](../fable-5-2/overview.md) | 1M | 128K | $8 / $40 | Moderate | Adaptive (always on) | `high` | Jun 2026 |
| **Claude Opus 5.6** (this model) | 1M | 128K | $4 / $20 | Moderate | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Sonnet 5.6](../sonnet-5-6/overview.md) | 1M | 128K | $2 / $10 | Fast | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](../haiku-5-5/overview.md) | 1M | 128K | From $0.10 / $0.50 | Fastest | Adaptive | `medium` | Jun 2026 |

* **Context:** 1M tokens is roughly 555k words or 2.5M Unicode characters on the current tokenizer (introduced with Claude Opus 4.7); models before it fit about 750k words in 1M tokens. 200k tokens is roughly 150k words.
* **Max output:** Synchronous Messages API limit. On the Message Batches API, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, and Claude Sonnet 4.6 support up to 300k output tokens with the output-300k-2026-03-24 beta header.
* **Price / MTok:** Input / output, base price per million tokens. Batch API requests are 50% off; prompt caching reads cost 10% of the base input price (2.5% on Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, and Claude Mythos 5.1, 5% on Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, and Claude Sonnet 5.5). See Pricing for the full list.
* **Latency:** Comparative latency, relative to the current lineup, as published in the models overview. Actual latency depends on prompt length, output length, and thinking effort.
* **Thinking:** Adaptive thinking lets the model decide how much to think, steered by effort. Extended thinking is the manual budget_tokens mode on earlier models.
* **Default effort:** The effort parameter’s default on the Claude API. Models without a value don’t support the parameter.
* **Knowledge cutoff:** Reliable knowledge cutoff: the date through which the model’s knowledge is most extensive and reliable.

## Reference

- [Request requirements](migration-guide.md#request-requirements): Settings that can return a 400 error, such as forced tool use, prefill, and sampling parameters.
- [Preserved thinking](../../build-with-claude/preserved-thinking.md): Why editing earlier turns can return a 400 error when you send thinking blocks back.
- [System prompt](../../release-notes/system-prompts/claude-opus-5-6.md): The system prompt Claude Opus 5.6 uses on claude.ai and the Claude apps.
- [Choosing the right model](../../about-claude/models/choosing-a-model.md): How to weigh capabilities, speed, and cost.
- [Model IDs and versioning](../../about-claude/models/model-ids-and-versions.md): How model IDs, aliases, and pinned snapshots work.
- [Models API](../../../api-reference/models/list.md): How to query a model’s limits and capabilities from code.

## Additional resources

- [System card](../../../papers/system-cards/opus-5-6-sonnet-5-6.md): Safety evaluations and deployment decisions for Claude Opus 5.6.
- [Announcement](../../../news/2026/claude-opus-5-6-and-sonnet-5-6.md): The Claude Opus 5.6 launch post on anthropic.com.
