---
title: "Claude Haiku 4.5 - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/models/haiku-4-5/overview"
category: "20-Models"
fetched_at: "2026-12-22T06:28:25Z"
tags: ["models"]
---

Although Claude Haiku 4.5 is still available, you should consider migrating to Claude Haiku 5.5. [See Claude Haiku 5.5](models-haiku-5-5-overview.md)

1.  [Build](../04-API-Reference/Other/home.md)
2.  [Claude models](about-claude-models-overview.md)

# Claude Haiku 4.5Legacy

Cloud platform: Claude API

claude-haiku-4-5-20251001

[Migrate to Claude Haiku 5.5](models-haiku-5-5-migration-guide.md)

[Announcement(opens in new tab)](../19-Reference/claude-haiku-4-5.md)

Context window  
200Ktokens

Max output  
64Ktokens

Input pricing  
\$1/ MTok

Output pricing  
\$5/ MTok

Context  
- 200K tokens

Max output  
- 64K tokens

Price  
- \$1 input
- \$5 output

Per million tokens

Status  
- ActiveLegacy

Released  
- October 15, 2025

Retires  
- Not sooner than October 15, 2026

[Model deprecations](about-claude-model-deprecations.md)[Details](about-claude-model-deprecations.md)



Although Claude Haiku 4.5 is still available, you should consider migrating to Claude Haiku 5.5. [See Claude Haiku 5.5](models-haiku-5-5-overview.md)

[Announcement(opens in new tab)](../19-Reference/claude-haiku-4-5.md)

## How it compares to the current lineup

| Model | Context | Max output | Price / MTok | Thinking | Default effort | Knowledge cutoff |
|----|----|----|----|----|----|----|
| [Claude Fable 5.2](models-fable-5-2-overview.md) | 1M | 128K | \$8 / \$40 | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](models-opus-5-6-overview.md) | 1M | 128K | \$4 / \$20 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Sonnet 5.6](models-sonnet-5-6-overview.md) | 1M | 128K | \$2 / \$10 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](models-haiku-5-5-overview.md) | 1M | 128K | From \$0.10 / \$0.50 | Adaptive | `medium` | Jun 2026 |
| Claude Haiku 4.5Legacy | 200K | 64K | \$1 / \$5 | Extended | — | Feb 2025 |

## Specifications

### Model ID

- Cloud platform 
  Cloud platform: Claude API
- Model ID 
  claude-haiku-4-5-20251001
- Alias 
  claude-haiku-4-5

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

- Claude API claude-haiku-4-5-20251001 claude-haiku-4-5
- Amazon Bedrock anthropic.claude-haiku-4-5
- Amazon Bedrock (bedrock-runtime) global.anthropic.claude-haiku-4-5-20251001-v1:0
- Claude Platform on AWS claude-haiku-4-5
- Claude Models on Google Cloud (Anthropic managed) claude-haiku-4-5-20251001
- Claude Models on Google Cloud (Google managed) claude-haiku-4-5@20251001
- Microsoft Foundry claude-haiku-4-5

### Pricing

- Input \$1 / MTok
- Output \$5 / MTok
- [5m cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$1.25 / MTok
- [1h cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$2 / MTok
- [Cache read](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$0.10 / MTok
- [Batch API](../04-API-Reference/Guides/build-with-claude-batch-processing.md) 50% discount on input and output

[Full price list](../17-Billing-Plans/about-claude-pricing.md)

### Capabilities

- [Context window](../04-API-Reference/Guides/build-with-claude-context-windows.md) 200K tokens
- Max output 64K tokens
- [Thinking](../04-API-Reference/Guides/build-with-claude-thinking.md) Extended
- [Default effort](../04-API-Reference/Guides/build-with-claude-effort.md) Not supported
- Input → output Text and images → text
- Reliable knowledge cutoff Feb 2025
- Training data cutoff Jul 2025

### Availability

- [Status](about-claude-model-deprecations.md) Active (legacy)
- Released October 15, 2025
- Retirement Not sooner than October 15, 2026
- Platforms Claude API[Amazon Bedrock](../04-API-Reference/Guides/build-with-claude-claude-in-amazon-bedrock.md)[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)[Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md)[Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md)[Claude Platform on AWS](../04-API-Reference/Guides/build-with-claude-claude-platform-on-aws.md)[Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md)

## Good to know

- `claude-haiku-4-5` is a convenience alias that resolves to the pinned snapshot `claude-haiku-4-5-20251001`. See [Model IDs and versioning](about-claude-models-model-ids-and-versions.md).
- Claude Haiku 4.5 uses manual extended thinking (`thinking.type: "enabled"`), not adaptive thinking.
- Query limits and capabilities programmatically with the [Models API](../04-API-Reference/Endpoints/models-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return..

## Resources

[Migrate to Claude Haiku 5.5](models-haiku-5-5-migration-guide.md)

What changes when moving from Claude Haiku 4.5 to Claude Haiku 5.5.



[Claude Haiku 5.5](models-haiku-5-5-overview.md)

The current Haiku model: overview, specs, and resources.



[Extended thinking](../04-API-Reference/Guides/build-with-claude-extended-thinking.md)

Claude Haiku 4.5 supports manual extended thinking with `budget_tokens`.

## Reference



[System prompt](release-notes-system-prompts-overview.md#claude-haiku-4-5)

The system prompt Claude Haiku 4.5 uses on claude.ai and the Claude apps.



[System card](../19-Reference/this-system-card-introduces-claude-haiku-4-5-a-new-hybrid-reasoning-large.md)

Safety evaluations and deployment decisions for Claude Haiku 4.5.

[Pricing](../17-Billing-Plans/about-claude-pricing.md)

Full price list, including batch discounts and prompt caching rates.

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

How model IDs, aliases, and pinned snapshots work.



[Model deprecations](about-claude-model-deprecations.md)

Lifecycle status and retirement commitments for every Claude model.



[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)

Claude Haiku 4.5 is also on the `bedrock-runtime` endpoint (the InvokeModel and Converse APIs), with Bedrock-style model IDs.
