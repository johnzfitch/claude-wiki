---
title: "Claude Mythos 5.2 - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/models/mythos-5-2/overview"
category: "20-Models"
fetched_at: "2026-12-04T06:21:27Z"
tags: ["models"]
---

# Claude Mythos 5.2Verification required

Claude Fable 5.2 for verified organizations

Copy page



claude-mythos-5-2

[How refusals and fallback work](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback.md)

Copy page



[Announcement(opens in new tab)](../15-Claude-AI-Features/claude-fable-and-mythos-5-2.md)[What’s new](models-fable-5-2-whats-new-fable-5-2.md)[Migration guide](models-fable-5-2-migration-guide.md#migrating-from-claude-mythos-5-1-to-claude-mythos-5-2)

Context window  
1Mtokens

Max output  
128Ktokens

Input pricing  
\$8/ MTok

Output pricing  
\$40/ MTok



Claude Mythos 5.2 is available only to organizations verified through Anthropic’s verification programs, such as the [Cyber Verification Program(opens in new tab)](https://support.claude.com/en/articles/14604842). It has the same specifications and pricing as Claude Fable 5.2. To request access, apply to the program that covers your use case.

[See Claude Fable 5.2](models-fable-5-2-overview.md)

## How it compares

[TABLE]

## Specifications

### Model IDs

Claude API  
`claude-mythos-5-2`

[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)  
`global.anthropic.claude-mythos-5-2`

[Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md)  
`claude-mythos-5-2`

[Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md)  
`claude-mythos-5-2`

[Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md)  
`claude-mythos-5-2`

### Pricing

Input  
\$8 / MTok

Output  
\$40 / MTok

[5m cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md)  
\$10 / MTok

[1h cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md)  
\$16 / MTok

[Cache read](../04-API-Reference/Guides/build-with-claude-prompt-caching.md)  
\$0.20 / MTok

[Batch API](../04-API-Reference/Guides/build-with-claude-batch-processing.md)  
50% discount on input and output

[Full price list](../17-Billing-Plans/about-claude-pricing.md)

### Capabilities

[Context window](../04-API-Reference/Guides/build-with-claude-context-windows.md)  
1M tokens

Max output  
128K tokens

[Thinking](../04-API-Reference/Guides/build-with-claude-thinking.md)  
Adaptive (always on)

[Default effort](../04-API-Reference/Guides/build-with-claude-effort.md)  
`high`

Comparative latency  
Moderate

Input → output  
Text and images → text

Reliable knowledge cutoff  
Jun 2026

Training data cutoff  
Jun 2026

### Availability

[Status](about-claude-model-deprecations.md)  
Active (verification required)

Released  
November 9, 2026

Retirement  
Not sooner than November 9, 2027

Platforms  
Claude API[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)[Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md)[Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md)[Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md)

## Reference



[Migrating from Claude Mythos 5.1](models-fable-5-2-migration-guide.md#migrating-from-claude-mythos-5-1-to-claude-mythos-5-2)

What changes when you move from Claude Mythos 5.1.



[System card](https://www.anthropic.com/document/claude-fable-5-2-mythos-5-2-system-card)

Safety evaluations and deployment decisions for Claude Fable 5.2 and Claude Mythos 5.2.

[Pricing](../17-Billing-Plans/about-claude-pricing.md)

Full price list, including batch discounts and prompt caching rates.

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

How model IDs, aliases, and pinned snapshots work.



[Model deprecations](about-claude-model-deprecations.md)

Lifecycle status and retirement commitments for every Claude model.



[Fast mode](../04-API-Reference/Guides/build-with-claude-fast-mode.md)

Faster output from Claude Mythos 5.2 in Messages API requests, at premium pricing.
