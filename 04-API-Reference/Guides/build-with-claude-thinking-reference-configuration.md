---
title: "Thinking configuration - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/reference/configuration"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:08Z"
tags: ["agents", "api"]
---

2.  [Thinking](build-with-claude-thinking-reference.md)

# Thinking configuration

The thinking field, what each model does with each value, display defaults, and the limits that apply with thinking.

Feature  
- [Thinking](build-with-claude-thinking.md)

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

ZDR  
- Eligible

HIPAA  
- Eligible

[Availability details](build-with-claude-thinking.md#feature-availability)[Details](build-with-claude-thinking.md#feature-availability)

## Request field



thinking: optional [ThinkingConfigParam](https://platform.claude.com/docs/en/api/http/messages#thinking_config_param)

Configuration for Claude's thinking.

With `{"type": "adaptive"}`, Claude decides when and how much to think. With `{"type": "enabled"}` (manual extended thinking), you set a `budget_tokens` of at least 1,024. Thinking tokens count toward your `max_tokens` limit.

Which `type` values are accepted, and what happens when you omit `thinking`, depend on the model. See [thinking](build-with-claude-thinking.md#configuring-thinking) for each model's behavior.

One of the following:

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



ThinkingConfigDisabled object{ type: "disabled" }

type: "disabled"



ThinkingConfigBetweenTools object{ type: "between_tools" }

type: "between_tools"



ThinkingConfigAdaptive object{ type: "adaptive", display }

type: "adaptive"



display: optional "summarized" or "omitted" or null

Controls how thinking content appears in the response. When set to `summarized`, thinking is returned normally. When set to `omitted`, thinking content is redacted but a signature is returned for multi-turn continuity. The default depends on the model; see [Controlling thinking display](build-with-claude-thinking.md#controlling-thinking-display).

One of the following:

"summarized"

"omitted"

| `type` | What it does | Other fields |
|----|----|----|
| `"adaptive"` | [Adaptive thinking](build-with-claude-thinking-adaptive.md). Claude determines whether and how much to think. | `display`, `block_binding` |
| `"disabled"` | No thinking. See [Turn off thinking](build-with-claude-thinking-turn-off.md). | None |
| `"between_tools"` | No up-front thinking. Progress updates come back with text. | None |
| `"enabled"` | [Extended thinking](build-with-claude-extended-thinking.md), which is deprecated. Claude thinks against a token budget. | `budget_tokens` (required), `display`, `block_binding` |

`block_binding` is part of [preserved thinking](build-with-claude-preserved-thinking.md) and needs the `thinking-binding-controls-2026-08-01` beta. [Prefix checks on thinking blocks](build-with-claude-preserved-thinking-prefix-checks.md#preserved-thinking-controls) lists its values.

## Thinking types by model

“At `high` or lower” means that the request works at `low`, `medium`, and `high` effort and returns a 400 error at `xhigh` or `max`.

| Model | No `thinking` field | `"adaptive"` | `"disabled"` | `"enabled"` |
|----|----|----|----|----|
| [Fable 5.2](../../20-Models/models-fable-5-2-overview.md) | Adaptive | Adaptive | 400 error | 400 error |
| [Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) | Adaptive | Adaptive | 400 error | 400 error |
| [Opus 5.5](../../20-Models/models-opus-5-5-overview.md) | Adaptive | Adaptive | 400 error | 400 error |
| [Sonnet 5.5](../../20-Models/models-sonnet-5-5-overview.md) | Adaptive | Adaptive | 400 error | 400 error |
| [Haiku 5.5](../../20-Models/models-haiku-5-5-overview.md) | Adaptive | Adaptive | Off, at `high` or lower | 400 error |
| [Fable 5.1](../../20-Models/models-fable-5-1-overview.md) | Adaptive | Adaptive | 400 error | 400 error |
| [Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) | Adaptive | Adaptive | 400 error | 400 error |
| [Fable 5](../../20-Models/models-fable-5-overview.md) | Adaptive | Adaptive | 400 error | 400 error |
| [Mythos 5](../../20-Models/models-mythos-5-overview.md) | Adaptive | Adaptive | 400 error | 400 error |
| Mythos Preview | Adaptive | Adaptive | 400 error | Extended |
| [Opus 5](../../20-Models/models-opus-5-overview.md) | Adaptive | Adaptive | Off, at `high` or lower | 400 error |
| [Sonnet 5](../../20-Models/models-sonnet-5-overview.md) | Adaptive | Adaptive | Off | 400 error |
| [Opus 4.8](../../20-Models/models-opus-4-8-overview.md) | Off | Adaptive | Off | 400 error |
| [Opus 4.7](../../20-Models/models-opus-4-7-overview.md) | Off | Adaptive | Off | 400 error |
| [Opus 4.6](../../20-Models/models-opus-4-6-overview.md) | Off | Adaptive | Off | Extended, deprecated |
| [Sonnet 4.6](../../20-Models/models-sonnet-4-6-overview.md) | Off | Adaptive | Off | Extended, deprecated |
| [Opus 4.5](../../20-Models/models-opus-4-5-overview.md) | Off | 400 error | Off | Extended |
| [Haiku 4.5](../../20-Models/models-haiku-4-5-overview.md) | Off | 400 error | Off | Extended |

Only Claude Sonnet 5.5 accepts `"between_tools"`, which turns off up-front thinking at `high` or lower. Every other model returns a 400 error for it.

Where a model accepts both `"adaptive"` and `"enabled"`, use `"adaptive"`. On a model that thinks by default, sending `{"type": "adaptive"}` is the same as leaving the field out, for behavior and for caching.

To check a model in code, read [`capabilities.thinking.types`](../../20-Models/about-claude-models-overview.md#using-the-models-api) from the Models API. Read each key by itself. A supported value can still be rejected for another reason, such as the effort level.

## Display values

`display` sets which text the thinking blocks hold. It doesn’t change what Claude generates, what you’re billed, or the signature, and you can change it between requests.

| Value | Reasoning blocks | Progress update blocks | Beta header |
|----|----|----|----|
| `"summarized"` | Summary text | Summary text, with nothing that tells it from reasoning | None |
| `"omitted"` | Empty | Empty | None |
| `"updates"` | Empty | Summary text | `thinking-display-updates-2026-08-18` |

- With `"omitted"`, a stream sends no thinking text, so the answer starts sooner.
- `display` with `"disabled"` or `"between_tools"` returns a 400 error.
- When Claude skips thinking, there’s no block, whatever the value.
- A plain Ruby hash takes `display:`, and the typed Ruby class spells it `display_`.

## Display defaults by model

| Default | Models |
|----|----|
| `"omitted"` | Claude Fable 5.2, Claude Mythos 5.2, Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Mythos Preview, Claude Opus 5, Claude Sonnet 5, Claude Opus 4.8, Claude Opus 4.7 |
| `"summarized"` | Claude Opus 4.6, Claude Sonnet 4.6, Claude Opus 4.5, Claude Haiku 4.5 |

## Thinking and effort

`thinking` sets whether Claude thinks in thinking blocks. [Effort](build-with-claude-effort.md), at `output_config.effort`, sets how much work goes into the whole response.

| Goal | Change |
|----|----|
| Lower cost or latency | Lower effort. It scales down the whole response, thinking included. |
| More frequent or deeper thinking | Raise effort, then [steer thinking from the prompt](build-with-claude-thinking-adaptive.md#steer-thinking-from-the-prompt). |
| No thinking text in responses | Set `display` to `"omitted"`. |
| A hard limit on output | Set `max_tokens`. |
| A target for a whole agent loop | Set a [task budget](build-with-claude-task-budgets.md). |

## Output limit

`max_tokens` covers thinking and text together, and Claude doesn’t write past it. In a tool loop, each request has its own limit. A request with [server tools](../Agents-Tools/agents-and-tools-tool-use-server-tools.md) can call the model more than once, so its `usage.output_tokens` can be higher than `max_tokens`. The following table lists each model’s maximum, and [extended output](build-with-claude-batch-processing.md#extended-output-beta) raises it in batches.

| Model                 | Max output tokens | Batches beta ceiling |
|-----------------------|-------------------|----------------------|
| Claude Fable 5.2      | 128K              | —                    |
| Claude Mythos 5.2     | 128K              | —                    |
| Claude Fable 5.1      | 128K              | —                    |
| Claude Mythos 5.1     | 128K              | —                    |
| Claude Fable 5        | 128K              | —                    |
| Claude Mythos 5       | 128K              | —                    |
| Claude Mythos Preview | 128K              | Not available        |
| Claude Opus 5.5       | 128K              | 300K                 |
| Claude Opus 5         | 128K              | 300K                 |
| Claude Opus 4.8       | 128K              | 300K                 |
| Claude Opus 4.7       | 128K              | 300K                 |
| Claude Opus 4.6       | 128K              | 300K                 |
| Claude Opus 4.5       | 64K               | Not available        |
| Claude Sonnet 5.5     | 128K              | 300K                 |
| Claude Sonnet 5       | 128K              | 300K                 |
| Claude Sonnet 4.6     | 128K              | 300K                 |
| Claude Haiku 5.5      | 128K              | 300K                 |
| Claude Haiku 4.5      | 64K               | Not available        |

## Long requests

Expect longer response times when Claude thinks. A request with more than about 32,000 tokens of thinking can hit timeouts and connection limits, so use [batch processing](build-with-claude-batch-processing.md) for it. The SDK can also refuse a large `max_tokens` value without streaming, although the API has no such rule. The following table has the threshold for each SDK, and [Long requests](../Endpoints/errors.md#long-requests) shows how to get one complete message from a stream.

| SDK | Refuses when | Raises |
|----|----|----|
| Python | `max_tokens` is over 21,333 | `ValueError` |
| TypeScript | `max_tokens` is over 21,333 | `AnthropicError` |
| Go | `MaxTokens` is over 21,333 | An error |
| Ruby | `max_tokens` is over 21,333 | `ArgumentError` |
| Rust | `max_tokens` is over 21,333 | An error |
| C#, Java, PHP, and the CLI | Never, for the models in [Claude models](../../20-Models/about-claude-models-overview.md) | Nothing. The request runs until its timeout |

## Sampling parameters

| API version | Models | `temperature` | `top_p` | `top_k` |
|----|----|----|----|----|
| `2026-10-21` | All | None | None | None |
| `2023-06-01` | Claude 4.7 and later models, Claude Mythos Preview | Only 1 | Only 0.99 | None |
| `2023-06-01` | Claude Opus 4.6, Claude Sonnet 4.6, Claude Opus 4.5, Claude Haiku 4.5, with thinking | Only 1 | 0.95–1 | None |
| `2023-06-01` | The same four models, without thinking | 0–1 | 0–1 | 0 or more |

Any other value returns a 400 error. On Claude 4.7 and later models, a `top_p` of 1 returns the error, although the field’s description allows 0.99 or more.

A request that has both `temperature` and `top_p` returns a 400 error on every model in the table, even at the defaults. `top_k` can be combined with either one.

## Other request fields

| Field | With thinking |
|----|----|
| `temperature`, `top_p`, `top_k` | Not accepted in API version `2026-10-21`. For earlier versions, see [Sampling parameters](#sampling-parameters). |
| A final `assistant` message | Claude 4.6 and later models and Claude Mythos Preview reject [prefill](build-with-claude-working-with-messages.md#putting-words-in-claudes-mouth). On other models, the API serves a prefilled request with thinking off. |
| `stop_sequences` | Matched only outside thinking. A sequence that Claude writes while it thinks doesn’t end the response. |
| `tool_choice` | See [Tool choice](build-with-claude-thinking-reference-tool-use.md#tool-choice) in Thinking with tool use. |
| `output_config.format` | Works. The text block holds only the JSON, so thinking is where Claude works out the answer. |
| `context_management` | [Thinking block clearing](build-with-claude-context-editing.md#thinking-block-clearing) returns a 400 error when thinking is off. |
| `compaction`, or a `compact_20260112` edit | The summary call uses the request’s `thinking`, within `max_tokens`. See [Compaction on demand](build-with-claude-compaction-on-demand.md) and [Compaction at a token threshold](build-with-claude-compaction-threshold.md). |
| The advisor tool in `tools` | `thinking` applies to the executor only. See [Advisor tool](../Agents-Tools/agents-and-tools-tool-use-advisor-tool.md). |
| `thread` | `thinking` is fixed for a [message thread](build-with-claude-message-threads.md#what-to-send), apart from `display` and `block_binding`. |
| `fallbacks` | See [Server-side fallback requests](build-with-claude-refusals-and-fallback-server-side-fallback-requests.md) for the type that each fallback model uses. |
| `cache_control` | See [Prompt caching](build-with-claude-thinking-reference-context-and-caching.md#prompt-caching) in Thinking context and caching. |

## Other endpoints

- **OpenAI SDK compatibility:** `"adaptive"` returns a 400 error there. [OpenAI SDK compatibility](../Other/cli-sdks-libraries-libraries-openai-sdk.md#thinking-support) lists the values that work.

## Managed Agents

Managed Agents sets the thinking configuration, and an agent has no `thinking` field. It uses adaptive thinking, except on Claude 4.5 models, where it uses extended thinking with a fixed budget that you can’t change. A session’s `agent.thinking` event signals progress and carries no thinking text.

## More on thinking



[Thinking](build-with-claude-thinking.md)

Let Claude reason through a problem before it answers, and choose how much of that reasoning you see.

[Pricing](build-with-claude-thinking-pricing.md)

How thinking tokens are billed, where the response reports them, and how to limit what thinking costs.



[Troubleshooting](build-with-claude-thinking-troubleshooting.md)

Fix empty or missing thinking blocks, cut-off answers, lost cache hits, and errors about thinking blocks.



[FAQ](build-with-claude-thinking-faq.md)

Short answers about what thinking shows, what it costs, and what to store and send back.

## More reference



[Thinking blocks](build-with-claude-thinking-reference-blocks.md)

The thinking and redacted thinking blocks in a response, their summaries and signatures, how they stream, and how to send them back.



[Thinking with tool use](build-with-claude-thinking-reference-tool-use.md)

How thinking works in a tool loop, with the blocks to send back, changes during a turn, tool choice, and where thinking appears.



[Thinking context and caching](build-with-claude-thinking-reference-context-and-caching.md)

Which earlier thinking blocks each model keeps, how thinking counts against the context window, and what invalidates the prompt cache.

## Examples



[Streaming thinking summaries](build-with-claude-thinking-examples-streaming-thinking-summaries.md)

Show a summary of Claude’s thinking as it arrives, and then the answer.



[Build an agent that thinks across tool calls](build-with-claude-thinking-examples-think-with-tools-across-turns.md)

Build a small inventory agent that reasons between tool calls and keeps its reasoning from one turn to the next.

[PreviousThinking reference](build-with-claude-thinking-reference.md)[NextBlocks](build-with-claude-thinking-reference-blocks.md)
