---
title: "Claude Mythos 5.2"
source_url: https://platform.claude.com/docs/en/models/mythos-5-2/overview
description: "Claude Mythos 5.2 is the same model as Claude Fable 5.2, available only to organizations verified through Anthropic's verification programs. Model IDs, specifications, pricing, and how to request access."
updated: 2026-12-19
---

# Claude Mythos 5.2

**Verification required.** Released November 9, 2026.

Claude Fable 5.2 for verified organizations

Model ID: `claude-mythos-5-2`

Context window: 1M tokens · Max output: 128K tokens · Input pricing: $8 / MTok · Output pricing: $40 / MTok

[Announcement](../../../news/2026/claude-fable-and-mythos-5-2.md) · [What’s new](../fable-5-2/whats-new-fable-5-2.md) · [Migration guide](../fable-5-2/migration-guide.md#migrating-to-claude-mythos-52-from-claude-mythos-51)

Claude Mythos 5.2 is available only to organizations verified through Anthropic’s verification programs, such as the [Cyber Verification Program](../../../help/safeguards/cyber-verification-program.md). It has the same specifications and pricing as Claude Fable 5.2. To request access, apply to the program that covers your use case. [See Claude Fable 5.2](../fable-5-2/overview.md) · [How refusals and fallback work](../../build-with-claude/refusals-and-fallback.md)

## How it compares

| Model | Context | Max output | Price / MTok | Latency | Thinking | Default effort | Knowledge cutoff |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [Claude Fable 5.2](../fable-5-2/overview.md) | 1M | 128K | $8 / $40 | Moderate | Adaptive (always on) | `high` | Jun 2026 |
| **Claude Mythos 5.2** (this model) | 1M | 128K | $8 / $40 | Moderate | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](../opus-5-6/overview.md) | 1M | 128K | $4 / $20 | Moderate | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Sonnet 5.6](../sonnet-5-6/overview.md) | 1M | 128K | $2 / $10 | Fast | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](../haiku-5-5/overview.md) | 1M | 128K | From $0.10 / $0.50 | Fastest | Adaptive | `medium` | Jun 2026 |

* **Context:** 1M tokens is roughly 555k words or 2.5M Unicode characters on the current tokenizer (introduced with Claude Opus 4.7); models before it fit about 750k words in 1M tokens. 200k tokens is roughly 150k words.
* **Max output:** Synchronous Messages API limit. On the Message Batches API, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, and Claude Sonnet 4.6 support up to 300k output tokens with the output-300k-2026-03-24 beta header.
* **Price / MTok:** Input / output, base price per million tokens. Batch API requests are 50% off; prompt caching reads cost 10% of the base input price (2.5% on Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, and Claude Mythos 5.1, 5% on Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, and Claude Sonnet 5.5). See Pricing for the full list.
* **Latency:** Comparative latency, relative to the current lineup, as published in the models overview. Actual latency depends on prompt length, output length, and thinking effort.
* **Thinking:** Adaptive thinking lets the model decide how much to think, steered by effort. Extended thinking is the manual budget_tokens mode on earlier models.
* **Default effort:** The effort parameter’s default on the Claude API. Models without a value don’t support the parameter.
* **Knowledge cutoff:** Reliable knowledge cutoff: the date through which the model’s knowledge is most extensive and reliable.

## Specifications

### Model IDs

| Platform | Model ID |
| :--- | :--- |
| Claude API | `claude-mythos-5-2` |
| [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md) | `global.anthropic.claude-mythos-5-2` |
| [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md) | `claude-mythos-5-2` |
| [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md) | `claude-mythos-5-2` |
| [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md) | `claude-mythos-5-2` |

### Pricing

| Feature | Value |
| :--- | :--- |
| Input | $8 / MTok |
| Output | $40 / MTok |
| [5m cache write](../../build-with-claude/prompt-caching.md) | $10 / MTok |
| [1h cache write](../../build-with-claude/prompt-caching.md) | $16 / MTok |
| [Cache read](../../build-with-claude/prompt-caching.md) | $0.20 / MTok |
| [Batch API](../../build-with-claude/batch-processing.md) | 50% discount on input and output |

[Full price list](../../about-claude/pricing.md)

### Capabilities

| Feature | Value |
| :--- | :--- |
| [Context window](../../build-with-claude/context-windows.md) | 1M tokens |
| Max output | 128K tokens |
| [Thinking](../../build-with-claude/thinking.md) | Adaptive (always on) |
| [Default effort](../../build-with-claude/effort.md) | `high` |
| Comparative latency | Moderate |
| Input → output | Text and images → text |
| Reliable knowledge cutoff | Jun 2026 |
| Training data cutoff | Jun 2026 |

### Availability

| Feature | Value |
| :--- | :--- |
| [Status](../../about-claude/model-deprecations.md) | Active (verification required) |
| Released | November 9, 2026 |
| Retirement | Not sooner than November 9, 2027 |
| Platforms | Claude API, [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md), [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md), [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md), [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md) |

## Reference

- [Migrating from Claude Mythos 5.1](../fable-5-2/migration-guide.md#migrating-to-claude-mythos-52-from-claude-mythos-51): What changes when you move from Claude Mythos 5.1.
- [System card](../../../papers/system-cards/fable-5-2-mythos-5-2.md): Safety evaluations and deployment decisions for Claude Fable 5.2 and Claude Mythos 5.2.
- [Pricing](../../about-claude/pricing.md): Full price list, including batch discounts and prompt caching rates.
- [Model IDs and versioning](../../about-claude/models/model-ids-and-versions.md): How model IDs, aliases, and pinned snapshots work.
- [Model deprecations](../../about-claude/model-deprecations.md): Lifecycle status and retirement commitments for every Claude model.
- [Fast mode](../../build-with-claude/fast-mode.md): Faster output from Claude Mythos 5.2 in Messages API requests, at premium pricing.
