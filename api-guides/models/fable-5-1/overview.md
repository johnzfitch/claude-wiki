---
title: "Claude Fable 5.1"
source_url: https://platform.claude.com/docs/en/models/fable-5-1/overview
description: "Claude Fable 5.1 reference: lifecycle status, model IDs on every platform, context window, output limits, pricing, and migration resources. Claude Fable 5.1 is a legacy model, and Claude Fable 5.2 is the current Fable model."
updated: 2026-12-06
---

# Claude Fable 5.1

**Legacy.** Released September 1, 2026.

Although Claude Fable 5.1 is still available, you should consider migrating to Claude Fable 5.2. [See Claude Fable 5.2](../fable-5-2/overview.md) · [Migrate to Claude Fable 5.2](../fable-5-2/migration-guide.md#migrating-to-claude-fable-52-from-claude-fable-51)

Model ID: `claude-fable-5-1`

Context window: 1M tokens · Max output: 128K tokens · Input pricing: $10 / MTok · Output pricing: $50 / MTok

[Announcement](../../../news/2026/claude-fable-and-mythos-5-1.md)

## Claude Fable 5.1 and Claude Mythos 5.1

[Claude Mythos 5.1](../mythos-5-1/overview.md) offers the same capabilities only to organizations verified through Anthropic’s verification programs, such as the [Cyber Verification Program](../../../help/safeguards/cyber-verification-program.md). It shares Claude Fable 5.1’s specifications and pricing. To request access, apply to the program that covers your use case, or contact your Anthropic, AWS, or Google Cloud account team.

## How it compares to the current lineup

| Model | Context | Max output | Price / MTok | Thinking | Default effort | Knowledge cutoff |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| [Claude Fable 5.2](../fable-5-2/overview.md) | 1M | 128K | $8 / $40 | Adaptive (always on) | `high` | Jun 2026 |
| **Claude Fable 5.1** (this model) | 1M | 128K | $10 / $50 | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](../opus-5-6/overview.md) | 1M | 128K | $4 / $20 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Sonnet 5.6](../sonnet-5-6/overview.md) | 1M | 128K | $2 / $10 | Adaptive (always on) | `medium` | Oct 2026 |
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
| Claude API | `claude-fable-5-1` |
| [Amazon Bedrock](../../build-with-claude/claude-in-amazon-bedrock.md) | `anthropic.claude-fable-5-1` |
| [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md) | `global.anthropic.claude-fable-5-1` |
| [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md) | `claude-fable-5-1` |
| [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md) | `claude-fable-5-1` |
| [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md) | `claude-fable-5-1` |
| [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md) | `claude-fable-5-1` |

### Pricing

| Feature | Value |
| :--- | :--- |
| Input | $10 / MTok |
| Output | $50 / MTok |
| [5m cache write](../../build-with-claude/prompt-caching.md) | $12.50 / MTok |
| [1h cache write](../../build-with-claude/prompt-caching.md) | $20 / MTok |
| [Cache read](../../build-with-claude/prompt-caching.md) | $0.25 / MTok |
| [Batch API](../../build-with-claude/batch-processing.md) | 50% discount on input and output |

[Full price list](../../about-claude/pricing.md)

### Capabilities

| Feature | Value |
| :--- | :--- |
| [Context window](../../build-with-claude/context-windows.md) | 1M tokens |
| Max output | 128K tokens |
| [Thinking](../../build-with-claude/thinking.md) | Adaptive (always on) |
| [Default effort](../../build-with-claude/effort.md) | `high` |
| Input → output | Text and images → text |
| Reliable knowledge cutoff | Jun 2026 |
| Training data cutoff | Jun 2026 |

### Availability

| Feature | Value |
| :--- | :--- |
| [Status](../../about-claude/model-deprecations.md) | Active (legacy) |
| Released | September 1, 2026 |
| Retirement | Not sooner than September 1, 2027 |
| Platforms | Claude API, [Amazon Bedrock](../../build-with-claude/claude-in-amazon-bedrock.md), [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md), [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md), [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md), [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md) |

## Resources

- [Migrate to Claude Fable 5.2](../fable-5-2/migration-guide.md#migrating-to-claude-fable-52-from-claude-fable-51): What changes when moving from Claude Fable 5.1 to Claude Fable 5.2.
- [Claude Fable 5.2](../fable-5-2/overview.md): The current Fable model: overview, specs, and resources.
- [Prompting Claude Fable 5.1](../../build-with-claude/prompt-engineering/prompting-claude-fable-5-1.md): Model-specific prompting guidance for long-horizon and agentic work.
- [Preserved thinking](../../build-with-claude/preserved-thinking.md): When this model’s thinking blocks stay usable: across model switches and across changes to the conversation.
- [Per-message effort](../../build-with-claude/effort-per-message.md): Change the effort level partway through a conversation without invalidating the prompt cache.
- [Refusals and fallback](../../build-with-claude/refusals-and-fallback.md): Handle classifier refusals and retry on another Claude model.
- [Adaptive thinking](../../build-with-claude/thinking/adaptive.md): The only thinking mode on Claude Fable 5.1. Steer depth with `effort`.

## Reference

- [System prompt](../../release-notes/system-prompts/claude-fable-5-1.md): The system prompt Claude Fable 5.1 uses on claude.ai and the Claude apps.
- [System card](../../../papers/system-cards/fable-5-1-mythos-5-1.md): Safety evaluations and deployment decisions for Claude Fable 5.1 and Claude Mythos 5.1.
- [Pricing](../../about-claude/pricing.md): Full price list, including batch discounts and prompt caching rates.
- [Model IDs and versioning](../../about-claude/models/model-ids-and-versions.md): How model IDs, aliases, and pinned snapshots work.
- [Model deprecations](../../about-claude/model-deprecations.md): Lifecycle status and retirement commitments for every Claude model.
