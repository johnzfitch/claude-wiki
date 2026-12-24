---
title: "Claude Fable 5.1 - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/models/fable-5-1/overview"
category: "20-Models"
fetched_at: "2026-12-22T06:29:00Z"
tags: ["models"]
---

Although Claude Fable 5.1 is still available, you should consider migrating to Claude Fable 5.2. [See Claude Fable 5.2](models-fable-5-2-overview.md)

1.  [Build](../04-API-Reference/Other/home.md)
2.  [Claude models](about-claude-models-overview.md)

# Claude Fable 5.1Legacy

Cloud platform: Claude API

claude-fable-5-1

[Migrate to Claude Fable 5.2](models-fable-5-2-migration-guide.md#migrating-from-claude-fable-5-1-to-claude-fable-5-2)

[Announcement(opens in new tab)](../15-Claude-AI-Features/claude-fable-and-mythos-5-1.md)

Context window  
1Mtokens

Max output  
128Ktokens

Input pricing  
\$10/ MTok

Output pricing  
\$50/ MTok

Context  
- 1M tokens

Max output  
- 128K tokens

Price  
- \$10 input
- \$50 output

Per million tokens

Status  
- ActiveLegacy

Released  
- September 1, 2026

Retires  
- Not sooner than September 1, 2027

[Model deprecations](about-claude-model-deprecations.md)[Details](about-claude-model-deprecations.md)



Although Claude Fable 5.1 is still available, you should consider migrating to Claude Fable 5.2. [See Claude Fable 5.2](models-fable-5-2-overview.md)

[Announcement(opens in new tab)](../15-Claude-AI-Features/claude-fable-and-mythos-5-1.md)

## Claude Fable 5.1 and Claude Mythos 5.1

[Claude Mythos 5.1](models-mythos-5-1-overview.md) offers the same capabilities only to organizations verified through Anthropic’s verification programs, such as the [Cyber Verification Program](../21-Account-Support/cyber-verification-program-claude-help-center.md). It shares Claude Fable 5.1’s specifications and pricing. To request access, apply to the program that covers your use case, or contact your Anthropic, AWS, or Google Cloud account team.

## How it compares to the current lineup

| Model | Context | Max output | Price / MTok | Thinking | Default effort | Knowledge cutoff |
|----|----|----|----|----|----|----|
| [Claude Fable 5.2](models-fable-5-2-overview.md) | 1M | 128K | \$8 / \$40 | Adaptive (always on) | `high` | Jun 2026 |
| Claude Fable 5.1Legacy | 1M | 128K | \$10 / \$50 | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](models-opus-5-6-overview.md) | 1M | 128K | \$4 / \$20 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Sonnet 5.6](models-sonnet-5-6-overview.md) | 1M | 128K | \$2 / \$10 | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](models-haiku-5-5-overview.md) | 1M | 128K | From \$0.10 / \$0.50 | Adaptive | `medium` | Jun 2026 |

## Specifications

### Model ID

- Cloud platform 
  Cloud platform: Claude API
- Model ID 
  claude-fable-5-1

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

- Claude API claude-fable-5-1
- Amazon Bedrock anthropic.claude-fable-5-1
- Amazon Bedrock (bedrock-runtime) global.anthropic.claude-fable-5-1
- Claude Platform on AWS claude-fable-5-1
- Claude Models on Google Cloud (Anthropic managed) claude-fable-5-1
- Claude Models on Google Cloud (Google managed) claude-fable-5-1
- Microsoft Foundry claude-fable-5-1

### Pricing

- Input \$10 / MTok
- Output \$50 / MTok
- [5m cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$12.50 / MTok
- [1h cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$20 / MTok
- [Cache read](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$0.25 / MTok
- [Batch API](../04-API-Reference/Guides/build-with-claude-batch-processing.md) 50% discount on input and output

[Full price list](../17-Billing-Plans/about-claude-pricing.md)

### Capabilities

- [Context window](../04-API-Reference/Guides/build-with-claude-context-windows.md) 1M tokens
- Max output 128K tokens
- [Thinking](../04-API-Reference/Guides/build-with-claude-thinking.md) Adaptive (always on)
- [Default effort](../04-API-Reference/Guides/build-with-claude-effort.md) `high`
- Input → output Text and images → text
- Reliable knowledge cutoff Jun 2026
- Training data cutoff Jun 2026

### Availability

- [Status](about-claude-model-deprecations.md) Active (legacy)
- Released September 1, 2026
- Retirement Not sooner than September 1, 2027
- Platforms Claude API[Amazon Bedrock](../04-API-Reference/Guides/build-with-claude-claude-in-amazon-bedrock.md)[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)[Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md)[Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md)[Claude Platform on AWS](../04-API-Reference/Guides/build-with-claude-claude-platform-on-aws.md)[Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md)

## Resources

[Migrate to Claude Fable 5.2](models-fable-5-2-migration-guide.md#migrating-from-claude-fable-5-1-to-claude-fable-5-2)

What changes when moving from Claude Fable 5.1 to Claude Fable 5.2.



[Claude Fable 5.2](models-fable-5-2-overview.md)

The current Fable model: overview, specs, and resources.



[Prompting Claude Fable 5.1](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-1.md)

Model-specific prompting guidance for long-horizon and agentic work.



[Preserved thinking](../04-API-Reference/Guides/build-with-claude-preserved-thinking.md)

When this model’s thinking blocks stay usable: across model switches and across changes to the conversation.



[Per-message effort](../04-API-Reference/Guides/build-with-claude-effort-per-message.md)

Change the effort level partway through a conversation without invalidating the prompt cache.



[Refusals and fallback](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback.md)

Handle classifier refusals and retry on another Claude model.



[Adaptive thinking](../04-API-Reference/Guides/build-with-claude-thinking-adaptive.md)

The only thinking mode on Claude Fable 5.1. Steer depth with `effort`.

## Reference



[System prompt](release-notes-system-prompts-claude-fable-5-1.md)

The system prompt Claude Fable 5.1 uses on claude.ai and the Claude apps.



[System card](../19-Reference/this-system-card-describes-claude-fable-5-1-and-claude-mythos-5-1-two.md)

Safety evaluations and deployment decisions for Claude Fable 5.1 and Claude Mythos 5.1.

[Pricing](../17-Billing-Plans/about-claude-pricing.md)

Full price list, including batch discounts and prompt caching rates.

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

How model IDs, aliases, and pinned snapshots work.



[Model deprecations](about-claude-model-deprecations.md)

Lifecycle status and retirement commitments for every Claude model.
