---
title: "Extended thinking reference - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/extended-thinking/reference"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:13Z"
tags: ["api", "prompting"]
---

2.  [Thinking](build-with-claude-thinking-reference.md)

# Extended thinking reference

Budget rules, model support, interleaving, turn structure, and caching for extended thinking.

Feature  
- [Extended thinking](build-with-claude-extended-thinking.md)

Feature of  
- [Thinking](build-with-claude-thinking.md)

Status  
Legacy

Models  
- [Some models](build-with-claude-extended-thinking.md#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

[Availability details](build-with-claude-extended-thinking.md#feature-availability)[Details](build-with-claude-extended-thinking.md#feature-availability)

Extended thinking is deprecated. Its blocks, display, streaming, and billing follow the same rules as adaptive thinking, in [Thinking blocks](build-with-claude-thinking-reference-blocks.md).

## Request fields



ThinkingConfigEnabled object{ type: "enabled", budget_tokens, display }

type: "enabled"



budget_tokens: number

Determines how many tokens Claude can use for its internal reasoning process. Larger budgets can enable more thorough analysis for complex problems, improving response quality.

Must be ≥1024 and less than `max_tokens`.

See [extended thinking](build-with-claude-extended-thinking.md) for details.

minimum1024



display: optional "summarized" or "omitted" or null

Controls how thinking content appears in the response. When set to `summarized`, thinking is returned normally. When set to `omitted`, thinking content is redacted but a signature is returned for multi-turn continuity. The default depends on the model; see [Controlling thinking display](build-with-claude-thinking.md#controlling-thinking-display).

One of the following:

"summarized"

"omitted"

## Budget limits

| Limit | Value | At the limit |
|----|----|----|
| Minimum `budget_tokens` | 1,024 tokens | A smaller value returns a 400 error. |
| Maximum | Less than `max_tokens` | An equal or larger value returns a 400 error. |
| Maximum with interleaving | The model’s context window | A larger value returns a 400 error. |
| Budget used up | The value that you set | Not enforced. Use can fall short of it or go over, and `max_tokens` is the hard limit. |

With interleaving, the budget covers all the thinking blocks of one assistant turn, so it can be larger than `max_tokens`.

## Models

| Model | Extended thinking | Adaptive thinking | Effort |
|----|----|----|----|
| Claude Mythos Preview | Yes | Yes | Yes |
| Claude Opus 4.6 | Yes, deprecated | Yes | Yes |
| Claude Sonnet 4.6 | Yes, deprecated | Yes | Yes |
| Claude Opus 4.5 | Yes | No | Yes, together with the budget |
| Claude Haiku 4.5 | Yes | No | No |

All other models in [Thinking types by model](build-with-claude-thinking-reference-configuration.md#thinking-types-by-model), in Thinking configuration, return a 400 error for `"enabled"`. Claude Sonnet 4.5, Claude Opus 4.1, Claude Opus 4, and Claude Sonnet 4 have only extended thinking on platforms that still serve them. [Model deprecations](../../20-Models/about-claude-model-deprecations.md) has their status.

## Interleaving by model

With extended thinking, Claude thinks between tool calls only with the `interleaved-thinking-2025-05-14` beta.

| Model | With the beta |
|----|----|
| Claude Opus 4.5, Claude Haiku 4.5 | Interleaves |
| Claude Sonnet 4.5, Claude Opus 4.1, Claude Opus 4, Claude Sonnet 4 | Interleaves |
| Claude Sonnet 4.6 | Interleaves. This use is deprecated, so use adaptive thinking. |
| Claude Opus 4.6 | No effect. Only adaptive thinking interleaves. |
| Models that reject `"enabled"` | No effect. Adaptive thinking interleaves with no beta. |

The Claude API, Amazon Bedrock (`bedrock-mantle`), Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), and Claude Models on Google Cloud (Google managed) accept the beta on any model, and ignore it where it has no effect. On Amazon Bedrock (`bedrock-runtime`), send it in the `anthropic_beta` array of the request body.

## Turn structure

- Claude thinks at the start of each assistant turn that you don’t prefill.
- The final assistant turn of the request has to start with a thinking block. If it doesn’t, the API serves the request with thinking off.
- The rules in [Thinking with tool use](build-with-claude-thinking-reference-tool-use.md) apply too.

## Other request fields

| Field | With extended thinking |
|----|----|
| `tool_choice` | Only `auto` and `none` |
| `max_tokens: 0` | 400 error, so [cache pre-warming](build-with-claude-prompt-caching.md#pre-warming-the-cache) isn’t possible |
| `temperature`, `top_p`, `top_k` | Limited while thinking is on. See [Sampling parameters](build-with-claude-thinking-reference-configuration.md#sampling-parameters) in Thinking configuration. |
| A prefilled response | Served with thinking off, on models that accept prefill |

## Prompt caching

A change to `budget_tokens` makes cached messages miss and can make cached tools and system prompts miss too. These counts come from a conversation on Claude Sonnet 4.6 with a breakpoint in the first message:

| Request | Budget | Written to the cache | Read from the cache |
|---------|--------|----------------------|---------------------|
| 1       | 4,000  | 1,370                | 0                   |
| 2       | 4,000  | 0                    | 1,370               |
| 3       | 8,000  | 1,370                | 0                   |

## More on extended thinking



[Extended thinking](build-with-claude-extended-thinking.md)

A deprecated setting for earlier models. Set a fixed thinking budget with `budget_tokens` where adaptive thinking isn’t available.



[Migration](build-with-claude-extended-thinking-migration.md)

Move requests that set `budget_tokens` to adaptive thinking and effort.



[Troubleshooting](build-with-claude-extended-thinking-troubleshooting.md)

Fix errors about `budget_tokens` and `"enabled"`, and thinking that’s missing between tool calls.

[PreviousProgress updates reference](build-with-claude-thinking-progress-updates-reference.md)[NextRefusals and fallback reference](build-with-claude-refusals-and-fallback-reference.md)
