---
title: "Choosing the right model - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/about-claude/models/choosing-a-model"
category: "20-Models"
fetched_at: "2026-12-22T06:28:09Z"
tags: ["models"]
---

2.  [Claude models](about-claude-models-overview.md)

# Choosing the right model

Choosing a Claude model means balancing capabilities, speed, and cost. This guide covers the questions to ask, two ways to pick a starting model, and how to test the choice.

## Establish key criteria

Before you choose a Claude model, weigh these factors:

- **Capabilities:** Which features and capabilities does your application need?
- **Speed:** How quickly does the model need to respond in your application? [Fast mode](../04-API-Reference/Guides/build-with-claude-fast-mode.md) delivers up to 2.5x higher output speed at premium pricing on [supported models](../04-API-Reference/Guides/build-with-claude-fast-mode.md#supported-models).
- **Cost:** What’s your budget for both development and production usage?

[Several Claude models](../04-API-Reference/Guides/build-with-claude-effort.md#feature-availability) support an [effort](../04-API-Reference/Guides/build-with-claude-effort.md) parameter that trades intelligence for speed and cost. Tuning effort often works better than switching models. Start at your model’s [recommended effort level](../04-API-Reference/Guides/build-with-claude-effort.md#recommended-effort-levels), then adjust it based on your evals.

------------------------------------------------------------------------

## Choose the best model to start with

There are two general approaches you can use to start testing which Claude model best works for your needs.

### Option 1: Start efficiency-first

For many applications, starting with a faster, more cost-effective model such as Claude Haiku 5.5 can be the optimal approach:

1.  Start implementation with Claude Haiku 5.5.
2.  Test your use case thoroughly.
3.  Evaluate if performance meets your requirements.
4.  Upgrade only if necessary for specific capability gaps.

This approach allows for quick iteration and lower development costs, and is often sufficient for many common applications. This approach is best for:

- Initial prototyping and development
- Applications with tight latency requirements
- Cost-sensitive implementations
- High-volume, straightforward tasks

### Option 2: Start capability-first

For complex tasks where intelligence matters most, start with a highly capable model, then optimize for efficiency:

1.  Implement with Claude Opus 5.6.
2.  Optimize your prompts with the guidance in [Prompting Claude Opus 5.6](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5-6.md).
3.  Evaluate if performance meets your requirements.
4.  As you refine your workflow, try a lower [effort](../04-API-Reference/Guides/build-with-claude-effort.md) level or a more efficient model.
5.  If your evals at `xhigh` or `max` effort still fall short on demanding reasoning or long-horizon agentic work, move to [Claude Fable 5.2](models-fable-5-2-overview.md).

This approach is best for:

- Complex reasoning tasks
- Scientific or mathematical applications
- Tasks requiring nuanced understanding
- Applications where accuracy outweighs cost considerations
- Advanced coding and high-autonomy agentic work

The following models suit this approach:

- **Claude Opus 5.6** (`claude-opus-5-6`) is built for long-running agentic coding and knowledge work.
- **Claude Fable 5.2** (`claude-fable-5-2`) is Anthropic’s most capable model open to all customers. It’s built for demanding reasoning and long-horizon agentic work.
- **Claude Mythos 5.2** (`claude-mythos-5-2`) has the same capabilities as Claude Fable 5.2. It’s available only to organizations verified through Anthropic’s verification programs, such as the [Cyber Verification Program](../21-Account-Support/cyber-verification-program-claude-help-center.md).

All three models have [adaptive thinking](../04-API-Reference/Guides/build-with-claude-thinking.md) always on. For their context windows, output limits, and prices, see the [All models](about-claude-models-overview.md#all-models) table.

Before you move existing code to one of these models, check [Migration guides](about-claude-models-migration-guide.md) for its breaking changes. If your organization has a zero data retention (ZDR) arrangement, check the model’s [data retention requirements](../04-API-Reference/Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements) before you use it.

## Model selection matrix

Most workloads start with Claude Opus 5.6.

| When you need... | Consider starting with... | Example use cases |
|----|----|----|
| The highest available capability | Claude Fable 5.2 | Agent sessions that run for hours, multistep deep research, analysis carried through to a finished document, spreadsheet, or deck |
| Complex agentic coding and enterprise work | Claude Opus 5.6 | Multihour autonomous coding agents, large-scale refactoring, complex systems engineering, vision-heavy workflows, computer use |
| Speed and capability for well-scoped coding, agent, and enterprise workloads | Claude Sonnet 5.6 | Bug fixes, targeted code generation, data analysis, content creation, visual understanding, agentic tool use |
| The lowest latency and price | Claude Haiku 5.5 | Real-time applications, high-volume intelligent processing, cost-sensitive deployments needing strong reasoning, subagent tasks |

------------------------------------------------------------------------

## Decide whether to upgrade or change models

To decide whether to upgrade or change models:

1.  [Create benchmark tests](../04-API-Reference/Test-Evaluate/test-and-evaluate-develop-tests.md) specific to your use case. Having a good evaluation set is the most important step in the process.
2.  Test with your actual prompts and data.
3.  Compare performance across models for:
    - Accuracy of responses
    - Response quality
    - Handling of edge cases
4.  Weigh performance and cost tradeoffs.

## Combine models

Multimodel strategies pair a lower-cost model with a frontier model so that most tokens are billed at the lower rate. The two common patterns are an executor that escalates hard decisions to an advisor, and an orchestrator that delegates bulk work to lower-cost workers. See [Optimizing for cost and intelligence](about-claude-models-optimizing-for-cost-and-intelligence.md) for both strategies, measured examples, and implementation options.

## Next steps



[Model comparison chart](about-claude-models-overview.md)

See detailed specifications and pricing for the latest Claude models



[What’s new in Claude Fable 5.2](models-fable-5-2-whats-new-fable-5-2.md)

The latest Fable model: breaking changes, feature support, and pricing



[What’s new in Claude Opus 5.6](models-opus-5-6-whats-new-opus-5-6.md)

The latest Opus model: breaking changes, behavior differences, and feature support



[What’s new in Claude Sonnet 5.6](models-sonnet-5-6-whats-new-sonnet-5-6.md)

The latest Sonnet model: breaking changes, behavior differences, and feature support



[What’s new in Claude Haiku 5.5](models-haiku-5-5-whats-new-haiku-5-5.md)

The latest Haiku model: breaking changes, new features, and behavior differences



[Start building](../01-Getting-Started/get-started.md)

Get started with your first API call

[PreviousClaude Haiku 5.5 migration guide](models-haiku-5-5-migration-guide.md)[NextUpgrade between model versions](about-claude-models-migration-guide.md)
