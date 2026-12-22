---
title: "Claude Opus 4.6 - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/models/opus-4-6/overview"
category: "20-Models"
fetched_at: "2026-12-22T06:28:26Z"
tags: ["models"]
---

Although Claude Opus 4.6 is still available, you should consider migrating to Claude Opus 5.6. [See Claude Opus 5.6](models-opus-5-6-overview.md)

1.  [Build](../04-API-Reference/Other/home.md)
2.  [Claude models](about-claude-models-overview.md)

# Claude Opus 4.6Legacy

Cloud platform: Claude API

claude-opus-4-6

[Migrate to Claude Opus 5.6](models-opus-5-6-migration-guide.md#migrating-from-claude-opus-46)

[Announcement(opens in new tab)](../19-Reference/claude-opus-4-6.md)

Context window  
1Mtokens

Max output  
128Ktokens

Input pricing  
\$5/ MTok

Output pricing  
\$25/ MTok

Context  
- 1M tokens

Max output  
- 128K tokens

Price  
- \$5 input
- \$25 output

Per million tokens

Status  
- ActiveLegacy

Released  
- February 5, 2026

Retires  
- Not sooner than February 5, 2027

[Model deprecations](about-claude-model-deprecations.md)[Details](about-claude-model-deprecations.md)



Although Claude Opus 4.6 is still available, you should consider migrating to Claude Opus 5.6. [See Claude Opus 5.6](models-opus-5-6-overview.md)

[Announcement(opens in new tab)](../19-Reference/claude-opus-4-6.md)

## How it compares to the current lineup

| Model | Context | Max output | Price / MTok | Thinking | Default effort | Knowledge cutoff |
|----|----|----|----|----|----|----|
| [Claude Fable 5.2](models-fable-5-2-overview.md) | 1M | 128K | \$8 / \$40 | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](models-opus-5-6-overview.md) | 1M | 128K | \$4 / \$20 | Adaptive (always on) | `medium` | Oct 2026 |
| Claude Opus 4.6Legacy | 1M | 128K | \$5 / \$25 | Adaptive (extended deprecated) | `high` | May 2025 |
| [Claude Sonnet 5.6](models-sonnet-5-6-overview.md) | 1M | 128K | \$2 / \$10 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](models-haiku-5-5-overview.md) | 1M | 128K | From \$0.10 / \$0.50 | Adaptive | `medium` | Jun 2026 |

## Specifications

### Model ID

- Cloud platform 
  Cloud platform: Claude API
- Model ID 
  claude-opus-4-6

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

- Claude API claude-opus-4-6
- Amazon Bedrock (bedrock-runtime) global.anthropic.claude-opus-4-6-v1
- Claude Platform on AWS claude-opus-4-6
- Claude Models on Google Cloud (Anthropic managed) claude-opus-4-6
- Claude Models on Google Cloud (Google managed) claude-opus-4-6
- Microsoft Foundry claude-opus-4-6

### Pricing

- Input \$5 / MTok
- Output \$25 / MTok
- [5m cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$6.25 / MTok
- [1h cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$10 / MTok
- [Cache read](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$0.50 / MTok
- [Batch API](../04-API-Reference/Guides/build-with-claude-batch-processing.md) 50% discount on input and output

[Full price list](../17-Billing-Plans/about-claude-pricing.md)

### Capabilities

- [Context window](../04-API-Reference/Guides/build-with-claude-context-windows.md) 1M tokens
- Max output 128K tokens
- [Max output (Batch API, beta)](../04-API-Reference/Guides/build-with-claude-batch-processing.md#extended-output-beta) 300K tokens
- [Thinking](../04-API-Reference/Guides/build-with-claude-thinking.md) Adaptive (extended deprecated)
- [Default effort](../04-API-Reference/Guides/build-with-claude-effort.md) `high`
- Input → output Text and images → text
- Reliable knowledge cutoff May 2025
- Training data cutoff Aug 2025

### Availability

- [Status](about-claude-model-deprecations.md) Active (legacy)
- Released February 5, 2026
- Retirement Not sooner than February 5, 2027
- Platforms Claude API[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)[Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md)[Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md)[Claude Platform on AWS](../04-API-Reference/Guides/build-with-claude-claude-platform-on-aws.md)[Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md)

## Resources

[Migrate to Claude Opus 5.6](models-opus-5-6-migration-guide.md#migrating-from-claude-opus-46)

What changes when moving from Claude Opus 4.6 to Claude Opus 5.6.



[Claude Opus 5.6](models-opus-5-6-overview.md)

The current Opus model: overview, specs, and resources.

## Reference



[System prompt](release-notes-system-prompts-overview.md#claude-opus-4-6)

The system prompt Claude Opus 4.6 uses on claude.ai and the Claude apps.



[System card](../19-Reference/updated-all-instances-of-osworld-to-specify-osworld-verified-ee9df636.md)

Safety evaluations and deployment decisions for Claude Opus 4.6.

[Pricing](../17-Billing-Plans/about-claude-pricing.md)

Full price list, including batch discounts and prompt caching rates.

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

How model IDs, aliases, and pinned snapshots work.



[Model deprecations](about-claude-model-deprecations.md)

Lifecycle status and retirement commitments for every Claude model.



[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)

Claude Opus 4.6 is on the `bedrock-runtime` endpoint (the InvokeModel and Converse APIs), with Bedrock-style model IDs.
