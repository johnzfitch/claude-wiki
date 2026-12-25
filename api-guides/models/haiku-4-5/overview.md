---
title: "Claude Haiku 4.5"
source_url: https://platform.claude.com/docs/en/models/haiku-4-5/overview
description: "Claude Haiku 4.5 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Haiku 4.5 is a legacy model; Claude Haiku 5.5 is the current Haiku model."
---

# Claude Haiku 4.5

**Legacy.** Released October 15, 2025.

Although Claude Haiku 4.5 is still available, you should consider migrating to Claude Haiku 5.5. [See Claude Haiku 5.5](../haiku-5-5/overview.md) · [Migrate to Claude Haiku 5.5](../haiku-5-5/migration-guide.md)

Model ID: `claude-haiku-4-5-20251001`

Context window: 200K tokens · Max output: 64K tokens · Input pricing: $1 / MTok · Output pricing: $5 / MTok

[Announcement](../../../news/2025/claude-haiku-4-5.md)

## How it compares to the current lineup

| Model | Context | Max output | Price / MTok | Thinking | Default effort | Knowledge cutoff |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [Claude Fable 5.2](../fable-5-2/overview.md) | 1M | 128K | $8 / $40 | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](../opus-5-6/overview.md) | 1M | 128K | $4 / $20 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Sonnet 5.6](../sonnet-5-6/overview.md) | 1M | 128K | $2 / $10 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](../haiku-5-5/overview.md) | 1M | 128K | From $0.10 / $0.50 | Adaptive | `medium` | Jun 2026 |
| **Claude Haiku 4.5** (this model) | 200K | 64K | $1 / $5 | Extended | — | Feb 2025 |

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
| Claude API | `claude-haiku-4-5-20251001` |
| Claude API alias | `claude-haiku-4-5` |
| [Amazon Bedrock](../../build-with-claude/claude-in-amazon-bedrock.md) | `anthropic.claude-haiku-4-5` |
| [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md) | `global.anthropic.claude-haiku-4-5-20251001-v1:0` |
| [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md) | `claude-haiku-4-5@20251001` |
| [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md) | `claude-haiku-4-5` |
| [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md) | `claude-haiku-4-5` |
| [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md) | `claude-haiku-4-5-20251001` |

### Pricing

| Feature | Value |
| :--- | :--- |
| Input | $1 / MTok |
| Output | $5 / MTok |
| [5m cache write](../../build-with-claude/prompt-caching.md) | $1.25 / MTok |
| [1h cache write](../../build-with-claude/prompt-caching.md) | $2 / MTok |
| [Cache read](../../build-with-claude/prompt-caching.md) | $0.10 / MTok |
| [Batch API](../../build-with-claude/batch-processing.md) | 50% discount on input and output |

[Full price list](../../about-claude/pricing.md)

### Capabilities

| Feature | Value |
| :--- | :--- |
| [Context window](../../build-with-claude/context-windows.md) | 200K tokens |
| Max output | 64K tokens |
| [Thinking](../../build-with-claude/thinking.md) | Extended |
| [Default effort](../../build-with-claude/effort.md) | Not supported |
| Input → output | Text and images → text |
| Reliable knowledge cutoff | Feb 2025 |
| Training data cutoff | Jul 2025 |

### Availability

| Feature | Value |
| :--- | :--- |
| [Status](../../about-claude/model-deprecations.md) | Active (legacy) |
| Released | October 15, 2025 |
| Retirement | Not sooner than October 15, 2026 |
| Platforms | Claude API, [Amazon Bedrock](../../build-with-claude/claude-in-amazon-bedrock.md), [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md), [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md), [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md), [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md) |

## Good to know

* `claude-haiku-4-5` is a convenience alias that resolves to the pinned snapshot `claude-haiku-4-5-20251001`. See [Model IDs and versioning](../../about-claude/models/model-ids-and-versions.md).
* Claude Haiku 4.5 uses manual extended thinking (`thinking.type: "enabled"`), not adaptive thinking.
* Query limits and capabilities programmatically with the [Models API](../../../api-reference/models/list.md).

## Resources

- [Migrate to Claude Haiku 5.5](../haiku-5-5/migration-guide.md): What changes when moving from Claude Haiku 4.5 to Claude Haiku 5.5.
- [Claude Haiku 5.5](../haiku-5-5/overview.md): The current Haiku model: overview, specs, and resources.
- [Extended thinking](../../build-with-claude/extended-thinking.md): Claude Haiku 4.5 supports manual extended thinking with `budget_tokens`.

## Reference

- [System prompt](../../release-notes/system-prompts/overview.md#system-prompts): The system prompt Claude Haiku 4.5 uses on claude.ai and the Claude apps.
- [System card](../../../papers/system-cards/haiku-4-5.md): Safety evaluations and deployment decisions for Claude Haiku 4.5.
- [Pricing](../../about-claude/pricing.md): Full price list, including batch discounts and prompt caching rates.
- [Model IDs and versioning](../../about-claude/models/model-ids-and-versions.md): How model IDs, aliases, and pinned snapshots work.
- [Model deprecations](../../about-claude/model-deprecations.md): Lifecycle status and retirement commitments for every Claude model.
- [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md): Claude Haiku 4.5 is also on the `bedrock-runtime` endpoint (the InvokeModel and Converse APIs), with Bedrock-style model IDs.
