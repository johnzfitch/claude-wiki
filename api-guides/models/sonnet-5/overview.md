---
title: "Claude Sonnet 5"
source_url: https://platform.claude.com/docs/en/models/sonnet-5/overview
description: "Claude Sonnet 5 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Sonnet 5 is a legacy model; Claude Sonnet 5.6 is the current Sonnet model."
updated: 2026-12-06
---

# Claude Sonnet 5

**Legacy.** Released June 30, 2026.

Although Claude Sonnet 5 is still available, you should consider migrating to Claude Sonnet 5.6. [See Claude Sonnet 5.6](../sonnet-5-6/overview.md) · [Migrate to Claude Sonnet 5.6](../sonnet-5-6/migration-guide.md#claude-sonnet-56-migration-guide)

Model ID: `claude-sonnet-5`

Context window: 1M tokens · Max output: 128K tokens · Input pricing: $2 / MTok · Output pricing: $10 / MTok

[Announcement](../../../news/2026/claude-sonnet-5.md)

## How it compares to the current lineup

| Model | Context | Max output | Price / MTok | Thinking | Default effort | Knowledge cutoff |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [Claude Fable 5.2](../fable-5-2/overview.md) | 1M | 128K | $8 / $40 | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](../opus-5-6/overview.md) | 1M | 128K | $4 / $20 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Sonnet 5.6](../sonnet-5-6/overview.md) | 1M | 128K | $2 / $10 | Adaptive (always on) | `medium` | Oct 2026 |
| **Claude Sonnet 5** (this model) | 1M | 128K | $2 / $10 | Adaptive | `high` | Jan 2026 |
| [Claude Haiku 5.5](../haiku-5-5/overview.md) | 1M | 128K | From $0.10 / $0.50 | Adaptive | `medium` | Jun 2026 |

* **Context:** 1M tokens is roughly 555k words or 2.5M Unicode characters on the current tokenizer (introduced with Claude Opus 4.7); models before it fit about 750k words in 1M tokens. 200k tokens is roughly 150k words.
* **Max output:** Synchronous Messages API limit. On the Message Batches API, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, and Claude Sonnet 4.6 support up to 300k output tokens with the output-300k-2026-03-24 beta header.
* **Price / MTok:** Input / output, base price per million tokens. Batch API requests are 50% off; prompt caching reads cost 10% of the base input price (2.5% on Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, and Claude Mythos 5.1, 5% on Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, and Claude Sonnet 5.5). See Pricing for the full list.
* **Thinking:** Adaptive thinking lets the model decide how much to think, steered by effort. Extended thinking is the manual budget_tokens mode on earlier models.
* **Default effort:** The effort parameter’s default on the Claude API. Models without a value don’t support the parameter.
* **Knowledge cutoff:** Reliable knowledge cutoff: the date through which the model’s knowledge is most extensive and reliable.

## Specifications

### Model IDs

| Platform | Model ID |
| :--- | :--- |
| Claude API | `claude-sonnet-5` |
| [Amazon Bedrock](../../build-with-claude/claude-in-amazon-bedrock.md) | `anthropic.claude-sonnet-5` |
| [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md) | `global.anthropic.claude-sonnet-5` |
| [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md) | `claude-sonnet-5` |
| [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md) | `claude-sonnet-5` |
| [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md) | `claude-sonnet-5` |
| [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md) | `claude-sonnet-5` |

### Pricing

| Feature | Value |
| :--- | :--- |
| Input | $2 / MTok |
| Output | $10 / MTok |
| [5m cache write](../../build-with-claude/prompt-caching.md) | $2.50 / MTok |
| [1h cache write](../../build-with-claude/prompt-caching.md) | $4 / MTok |
| [Cache read](../../build-with-claude/prompt-caching.md) | $0.20 / MTok |
| [Batch API](../../build-with-claude/batch-processing.md) | 50% discount on input and output |

[Full price list](../../about-claude/pricing.md)

### Capabilities

| Feature | Value |
| :--- | :--- |
| [Context window](../../build-with-claude/context-windows.md) | 1M tokens |
| Max output | 128K tokens |
| [Max output (Batch API, beta)](../../build-with-claude/batch-processing.md#extended-output-beta) | 300K tokens |
| [Thinking](../../build-with-claude/thinking.md) | Adaptive |
| [Default effort](../../build-with-claude/effort.md) | `high` |
| Input → output | Text and images → text |
| Reliable knowledge cutoff | Jan 2026 |
| Training data cutoff | Jan 2026 |

### Availability

| Feature | Value |
| :--- | :--- |
| [Status](../../about-claude/model-deprecations.md) | Active (legacy) |
| Released | June 30, 2026 |
| Retirement | Not sooner than June 30, 2027 |
| Platforms | Claude API, [Amazon Bedrock](../../build-with-claude/claude-in-amazon-bedrock.md), [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md), [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md), [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md), [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md) |

## Good to know

* On the [Message Batches API](../../build-with-claude/batch-processing.md#extended-output-beta), Claude Sonnet 5 supports up to 300k output tokens with the `output-300k-2026-03-24` beta header.
* Setting `temperature`, `top_p`, or `top_k` returns a 400 error.
* Query limits and capabilities programmatically with the [Models API](../../../api-reference/models/list.md).

## Resources

- [Migrate to Claude Sonnet 5.6](../sonnet-5-6/migration-guide.md#claude-sonnet-56-migration-guide): What changes when moving from Claude Sonnet 5 to Claude Sonnet 5.6.
- [Claude Sonnet 5.6](../sonnet-5-6/overview.md): The current Sonnet model: overview, specs, and resources.
- [Prompting Claude Sonnet 5](../../build-with-claude/prompt-engineering/prompting-claude-sonnet-5.md): Behavioral differences and prompting patterns specific to Claude Sonnet 5.
- [Adaptive thinking](../../build-with-claude/thinking/adaptive.md): On by default on Claude Sonnet 5. Steer depth with `effort`.
- [Effort](../../build-with-claude/effort.md): Effort defaults to `high` on the Claude API and Claude Code. Choose a level for each workload.
- [Context windows](../../build-with-claude/context-windows.md): What counts toward the 1M-token context window and how to manage it.

## Reference

- [System prompt](../../release-notes/system-prompts/claude-sonnet-5.md): The system prompt Claude Sonnet 5 uses on claude.ai and the Claude apps.
- [System card](../../../papers/system-cards/sonnet-5.md): Safety evaluations and deployment decisions for Claude Sonnet 5.
- [Pricing](../../about-claude/pricing.md): Full price list, including batch discounts and prompt caching rates.
- [Model IDs and versioning](../../about-claude/models/model-ids-and-versions.md): How model IDs, aliases, and pinned snapshots work.
- [Model deprecations](../../about-claude/model-deprecations.md): Lifecycle status and retirement commitments for every Claude model.
