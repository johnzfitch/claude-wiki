---
title: "Claude Opus 5.5 - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/models/opus-5-5/overview"
category: "20-Models"
fetched_at: "2026-12-23T06:26:21Z"
tags: ["models"]
---

Although Claude Opus 5.5 is still available, you should consider migrating to Claude Opus 5.6. [See Claude Opus 5.6](models-opus-5-6-overview.md)

1.  [Build](../04-API-Reference/Other/home.md)
2.  [Claude models](about-claude-models-overview.md)

# Claude Opus 5.5Legacy

Cloud platform: Claude API

claude-opus-5-5

[Migrate to Claude Opus 5.6](models-opus-5-6-migration-guide.md#migrating-from-claude-opus-5-5)

[Announcement(opens in new tab)](../15-Claude-AI-Features/claude-opus-5-5.md)

Context window  
1Mtokens

Max output  
128Ktokens

Input pricing  
\$4/ MTok

Output pricing  
\$20/ MTok

Context  
- 1M tokens

Max output  
- 128K tokens

Price  
- \$4 input
- \$20 output

Per million tokens

Status  
- ActiveLegacy

Released  
- September 22, 2026

Retires  
- Not sooner than September 22, 2027

[Model deprecations](about-claude-model-deprecations.md)[Details](about-claude-model-deprecations.md)



Although Claude Opus 5.5 is still available, you should consider migrating to Claude Opus 5.6. [See Claude Opus 5.6](models-opus-5-6-overview.md)

[Announcement(opens in new tab)](../15-Claude-AI-Features/claude-opus-5-5.md)

## How it compares to the current lineup

| Model | Context | Max output | Price / MTok | Thinking | Default effort | Knowledge cutoff |
|----|----|----|----|----|----|----|
| [Claude Fable 5.2](models-fable-5-2-overview.md) | 1M | 128K | \$8 / \$40 | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](models-opus-5-6-overview.md) | 1M | 128K | \$4 / \$20 | Adaptive (always on) | `medium` | Oct 2026 |
| Claude Opus 5.5Legacy | 1M | 128K | \$4 / \$20 | Adaptive (always on) | `medium` | Jun 2026 |
| [Claude Sonnet 5.6](models-sonnet-5-6-overview.md) | 1M | 128K | \$2 / \$10 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](models-haiku-5-5-overview.md) | 1M | 128K | From \$0.10 / \$0.50 | Adaptive | `medium` | Jun 2026 |

## Specifications

### Model ID

- Cloud platform 
  Cloud platform: Claude API
- Model ID 
  claude-opus-5-5

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

- Claude API claude-opus-5-5
- Amazon Bedrock anthropic.claude-opus-5-5
- Amazon Bedrock (bedrock-runtime) global.anthropic.claude-opus-5-5
- Claude Platform on AWS claude-opus-5-5
- Claude Models on Google Cloud (Anthropic managed) claude-opus-5-5
- Claude Models on Google Cloud (Google managed) claude-opus-5-5
- Microsoft Foundry claude-opus-5-5

### Pricing

- Input \$4 / MTok
- Output \$20 / MTok
- [5m cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$5 / MTok
- [1h cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$8 / MTok
- [Cache read](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$0.20 / MTok
- [Batch API](../04-API-Reference/Guides/build-with-claude-batch-processing.md) 50% discount on input and output

[Full price list](../17-Billing-Plans/about-claude-pricing.md)

### Capabilities

- [Context window](../04-API-Reference/Guides/build-with-claude-context-windows.md) 1M tokens
- Max output 128K tokens
- [Max output (Batch API, beta)](../04-API-Reference/Guides/build-with-claude-batch-processing.md#extended-output-beta) 300K tokens
- [Thinking](../04-API-Reference/Guides/build-with-claude-thinking.md) Adaptive (always on)
- [Default effort](../04-API-Reference/Guides/build-with-claude-effort.md) `medium`
- Input → output Text and images → text
- Reliable knowledge cutoff Jun 2026
- Training data cutoff Jun 2026

### Availability

- [Status](about-claude-model-deprecations.md) Active (legacy)
- Released September 22, 2026
- Retirement Not sooner than September 22, 2027
- Platforms Claude API[Amazon Bedrock](../04-API-Reference/Guides/build-with-claude-claude-in-amazon-bedrock.md)[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)[Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md)[Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md)[Claude Platform on AWS](../04-API-Reference/Guides/build-with-claude-claude-platform-on-aws.md)[Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md)

## Good to know

- Adaptive thinking is always on and can’t be turned off. Control thinking depth with the [effort parameter](../04-API-Reference/Guides/build-with-claude-effort.md).
- On the [Message Batches API](../04-API-Reference/Guides/build-with-claude-batch-processing.md#extended-output-beta), Claude Opus 5.5 supports up to 300k output tokens with the `output-300k-2026-03-24` beta header.
- The minimum cacheable prompt length is 512 tokens. See [Prompt caching](../04-API-Reference/Guides/build-with-claude-prompt-caching.md#cache-limitations).
- Query limits and capabilities programmatically with the [Models API](../04-API-Reference/Endpoints/models-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return..

## Resources

[Migrate to Claude Opus 5.6](models-opus-5-6-migration-guide.md#migrating-from-claude-opus-5-5)

What changes when moving from Claude Opus 5.5 to Claude Opus 5.6.



[Claude Opus 5.6](models-opus-5-6-overview.md)

The current Opus model: overview, specs, and resources.



[Prompting Claude Opus 5.5](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5-5.md)

Behavioral differences and prompting patterns specific to Claude Opus 5.5.



[Fast mode](../04-API-Reference/Guides/build-with-claude-fast-mode.md)

Faster output from Claude Opus 5.5 at premium pricing.

## Reference



[System prompt](release-notes-system-prompts-claude-opus-5-5.md)

The system prompt Claude Opus 5.5 uses on claude.ai and the Claude apps.



[System card](../19-Reference/this-system-card-describes-claude-opus-5-5-the-latest-opus-class-large.md)

Safety evaluations and deployment decisions for Claude Opus 5.5.

[Pricing](../17-Billing-Plans/about-claude-pricing.md)

Full price list, including batch discounts and prompt caching rates.

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

How model IDs, aliases, and pinned snapshots work.



[Model deprecations](about-claude-model-deprecations.md)

Lifecycle status and retirement commitments for every Claude model.
