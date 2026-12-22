---
title: "Claude Sonnet 5.6 - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/models/sonnet-5-6/overview"
category: "20-Models"
fetched_at: "2026-12-22T06:28:29Z"
tags: ["models"]
---

2.  [Claude models](about-claude-models-overview.md)

# Claude Sonnet 5.6Latest

The best combination of speed and intelligence

Cloud platform: Claude API

claude-sonnet-5-6

[Try in playground](../04-API-Reference/Other/spending-rate-limits.md)

[Announcement(opens in new tab)](../15-Claude-AI-Features/claude-opus-5-6-and-sonnet-5-6.md)[What’s new](models-sonnet-5-6-whats-new-sonnet-5-6.md)[Migration guide](models-sonnet-5-6-migration-guide.md)

Context window  
1Mtokens

Max output  
128Ktokens

Input pricing  
\$2/ MTok

Output pricing  
\$10/ MTok

Context  
- 1M tokens

Max output  
- 128K tokens

Price  
- \$2 input
- \$10 output

Per million tokens

Status  
- ActiveLatest

Released  
- December 21, 2026

Retires  
- Not sooner than December 21, 2027

[Announcement(opens in new tab)](../15-Claude-AI-Features/claude-opus-5-6-and-sonnet-5-6.md)[What’s new](models-sonnet-5-6-whats-new-sonnet-5-6.md)[Migration guide](models-sonnet-5-6-migration-guide.md)

/claude-api migrate this project to claude-sonnet-5-6

Migrate an existing projectMigrate

claude.ai/codeWeb



## About Claude Sonnet 5.6

Claude Sonnet 5.6 is built for well-scoped coding, agent, and enterprise workloads. Typical uses include bug fixes, targeted code generation, data analysis, content creation, visual understanding, and agentic tool use. Adaptive [thinking](../04-API-Reference/Guides/build-with-claude-thinking.md) is always on, and you control its depth with [effort](../04-API-Reference/Guides/build-with-claude-effort.md).

## Guides



[What’s new](models-sonnet-5-6-whats-new-sonnet-5-6.md)

Review the capabilities and breaking changes in Claude Sonnet 5.6.



[Prompting](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-sonnet-5-6.md)

Get the best results from Claude Sonnet 5.6.

[Migration](models-sonnet-5-6-migration-guide.md)

Move your code from an earlier model to Claude Sonnet 5.6.

## Specifications

### Model ID

- Cloud platform 
  Cloud platform: Claude API
- Model ID 
  claude-sonnet-5-6

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

- Claude API claude-sonnet-5-6
- Amazon Bedrock (bedrock-runtime) global.anthropic.claude-sonnet-5-6
- Claude Platform on AWS claude-sonnet-5-6
- Claude Models on Google Cloud (Anthropic managed) claude-sonnet-5-6
- Claude Models on Google Cloud (Google managed) claude-sonnet-5-6
- Microsoft Foundry claude-sonnet-5-6

### Pricing

- Input \$2 / MTok
- Output \$10 / MTok
- [5m cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$2.50 / MTok
- [1h cache write](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$4 / MTok
- [Cache read](../04-API-Reference/Guides/build-with-claude-prompt-caching.md) \$0.10 / MTok
- [Batch API](../04-API-Reference/Guides/build-with-claude-batch-processing.md) 50% discount on input and output

[Full price list](../17-Billing-Plans/about-claude-pricing.md)

### Capabilities

- [Context window](../04-API-Reference/Guides/build-with-claude-context-windows.md) 1M tokens
- Max output 128K tokens
- [Thinking](../04-API-Reference/Guides/build-with-claude-thinking.md) Adaptive (always on)
- [Default effort](../04-API-Reference/Guides/build-with-claude-effort.md) `medium`
- Comparative latency Fast
- Input → output Text and images → text
- Reliable knowledge cutoff Oct 2026
- Training data cutoff Oct 2026

### Availability

- [Status](about-claude-model-deprecations.md) Active (latest)
- Released December 21, 2026
- Retirement Not sooner than December 21, 2027
- Platforms Claude API[Amazon Bedrock (bedrock-runtime)](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)[Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md)[Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md)[Claude Platform on AWS](../04-API-Reference/Guides/build-with-claude-claude-platform-on-aws.md)[Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md)

## Compare models

| Model | Context | Max output | Price / MTok | Latency | Thinking | Default effort | Knowledge cutoff |
|----|----|----|----|----|----|----|----|
| [Claude Fable 5.2](models-fable-5-2-overview.md) | 1M | 128K | \$8 / \$40 | Moderate | Adaptive (always on) | `high` | Jun 2026 |
| [Claude Opus 5.6](models-opus-5-6-overview.md) | 1M | 128K | \$4 / \$20 | Moderate | Adaptive (always on) | `medium` | Oct 2026 |
| Claude Sonnet 5.6 | 1M | 128K | \$2 / \$10 | Fast | Adaptive (always on) | `medium` | Oct 2026 |
| [Claude Haiku 5.5](models-haiku-5-5-overview.md) | 1M | 128K | From \$0.10 / \$0.50 | Fastest | Adaptive | `medium` | Jun 2026 |

## Reference



[Request requirements](models-sonnet-5-6-migration-guide.md#request-requirements)

Settings that can return a 400 error, such as forced tool use, prefill, and sampling parameters.



[Preserved thinking](../04-API-Reference/Guides/build-with-claude-preserved-thinking.md)

Why editing earlier turns can return a 400 error when you send thinking blocks back.



[System prompt](release-notes-system-prompts-claude-sonnet-5-6.md)

The system prompt Claude Sonnet 5.6 uses on claude.ai and the Claude apps.

[Choosing the right model](about-claude-models-choosing-a-model.md)

How to weigh capabilities, speed, and cost.

[Model IDs and versioning](about-claude-models-model-ids-and-versions.md)

How model IDs, aliases, and pinned snapshots work.



[Models API](../04-API-Reference/Endpoints/models-list.md)

How to query a model’s limits and capabilities from code.

## Additional resources



[System card](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card)

Safety evaluations and deployment decisions for Claude Sonnet 5.6.

[Announcement](../15-Claude-AI-Features/claude-opus-5-6-and-sonnet-5-6.md)

The Claude Sonnet 5.6 launch post on anthropic.com.

[PreviousClaude Opus 5.6 migration guide](models-opus-5-6-migration-guide.md)[NextWhat's new in Claude Sonnet 5.6](models-sonnet-5-6-whats-new-sonnet-5-6.md)
