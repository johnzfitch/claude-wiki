---
title: "Claude Opus 4.5 - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/models/opus-4-5/overview"
category: "20-Models"
fetched_at: "2026-12-22T06:29:01Z"
tags: ["models"]
---

Claude Opus 4.5 is deprecated: it is still functional but no longer recommended, and retires on January 22, 2027. Recommended replacement: Claude Opus 5.6. [See Claude Opus 5.6](models-opus-5-6-overview.md)

1.  [Build](../04-API-Reference/Other/home.md)
2.  [Claude models](about-claude-models-overview.md)

# Claude Opus 4.5Deprecated

Cloud platform: Claude API

claude-opus-4-5-20251101

[Migrate to Claude Opus 5.6](models-opus-5-6-migration-guide.md#migrating-from-claude-opus-45)

[Announcement(opens in new tab)](../19-Reference/claude-opus-4-5.md)

Context window  
200Ktokens

Max output  
64Ktokens

Input pricing  
\$5/ MTok

Output pricing  
\$25/ MTok

Context  
- 200K tokens

Max output  
- 64K tokens

Price  
- \$5 input
- \$25 output

Per million tokens

Status  
- Deprecated

Released  
- November 24, 2025

Retires  
- January 22, 2027

[Model deprecations](about-claude-model-deprecations.md)[Details](about-claude-model-deprecations.md)



Claude Opus 4.5 is deprecated: it is still functional but no longer recommended, and retires on January 22, 2027. Recommended replacement: Claude Opus 5.6. [See Claude Opus 5.6](models-opus-5-6-overview.md)

[Announcement(opens in new tab)](../19-Reference/claude-opus-4-5.md)

## How it compares to the current lineup

| Model | Context | Max output | Price / MTok | Thinking | Default effort | Knowledge cutoff |
|----|----|----|----|----|----|----|
| [Claude Fable 5.2](models-fable-5-2-overview.md) | 1M | 128K | \$8 / \$40 | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](models-opus-5-6-overview.md) | 1M | 128K | \$4 / \$20 | Adaptive (always on) | `medium` | Oct 2026 |
| Claude Opus 4.5 | 200K | 64K | \$5 / \$25 | Extended | `high` | May 2025 |
| [Claude Sonnet 5.6](models-sonnet-5-6-overview.md) | 1M | 128K | \$2 / \$10 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](models-haiku-5-5-overview.md) | 1M | 128K | From \$0.10 / \$0.50 | Adaptive | `medium` | Jun 2026 |

## Specifications

### Model ID

- Cloud platform 
  Cloud platform: Claude API
- Model ID 
  claude-opus-4-5-20251101
- Alias 
  claude-opus-4-5

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

- Claude API claude-opus-4-5-20251101 claude-opus-4-5
- Amazon Bedrock (bedrock-runtime) global.anthropic.claude-opus-4-5-20251101-v1:0
- Claude Platform on AWS claude-opus-4-5
- Claude Models on Google Cloud (Anthropic managed) claude-opus-4-5-20251101
- Claude Models on Google Cloud (Google managed) claude-opus-4-5@20251101
- Microsoft Foundry claude-opus-4-5

### Pricing

- Input \$5 / MTok
- Output \$25 / MTok
- [5m cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$6.25 / MTok
- [1h cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$10 / MTok
- [Cache read](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$0.50 / MTok
- [Batch API](../04-API-Reference/Guides/build-with-claude-batch-processing.md) 50% discount on input and output

[Full price list](../17-Billing-Plans/about-claude-pricing.md)

### Capabilities

- [Context window](../04-API-Reference/Guides/build-with-claude-context-windows.md) 200K tokens
- Max output 64K tokens
- [Thinking](../04-API-Reference/Guides/build-with-claude-thinking.md) Extended
- [Default effort](../04-API-Reference/Guides/build-with-claude-effort.md) `high`
- Input → output Text and images → text
- Reliable knowledge cutoff May 2025
- Training data cutoff Aug 2025

### Availability

- [Status](about-claude-model-deprecations.md) Deprecated
- Released November 24, 2025
- Deprecated November 23, 2026
- Retires January 22, 2027
- Platforms Claude API[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)[Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md)[Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md)[Claude Platform on AWS](../04-API-Reference/Guides/build-with-claude-claude-platform-on-aws.md)[Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md)

## Resources

[Migrate to Claude Opus 5.6](models-opus-5-6-migration-guide.md#migrating-from-claude-opus-45)

What changes when moving from Claude Opus 4.5 to Claude Opus 5.6.



[Claude Opus 5.6](models-opus-5-6-overview.md)

The current Opus model: overview, specs, and resources.

## Reference



[System prompt](release-notes-system-prompts-overview.md#claude-opus-4-5)

The system prompt Claude Opus 4.5 uses on claude.ai and the Claude apps.



[System card](../19-Reference/replaced-figure-2-10-a-arc-agi-1-performance-which-previously-showed-public.md)

Safety evaluations and deployment decisions for Claude Opus 4.5.

[Pricing](../17-Billing-Plans/about-claude-pricing.md)

Full price list, including batch discounts and prompt caching rates.

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

How model IDs, aliases, and pinned snapshots work.



[Model deprecations](about-claude-model-deprecations.md)

Lifecycle status and retirement commitments for every Claude model.



[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)

Claude Opus 4.5 is on the `bedrock-runtime` endpoint (the InvokeModel and Converse APIs), with Bedrock-style model IDs.
