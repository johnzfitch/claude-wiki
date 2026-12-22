---
title: "Thinking troubleshooting - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking-troubleshooting"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:28:33Z"
tags: ["agents", "api", "sdk"]
---

2.  [Thinking](build-with-claude-thinking.md)

# Thinking troubleshooting

Fix empty or missing thinking blocks, cut-off answers, lost cache hits, and errors about thinking blocks.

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

## The thinking field is empty

Set `display` to `"summarized"` in `thinking`. Many models default to `"omitted"`, which returns thinking blocks with a signature and no text. [Display defaults by model](build-with-claude-thinking-reference-configuration.md#display-defaults-by-model), in Thinking configuration, lists them. With `"titles"`, only streaming requests get [thinking titles](build-with-claude-thinking-titles.md), and not every block gets one.

With `"summarized"`, Claude Opus 5.6 and Claude Sonnet 5.6 can still [return an empty block](build-with-claude-thinking-reference-blocks.md#missing-summary), even in a response that ends normally. Check the stop reason to see whether [a refusal](build-with-claude-refusals-and-fallback.md) or [the output limit](#stopped-at-max-tokens) cut the reasoning off.

An empty block is still valid if it has a signature. Send it back like any other block.

## Thinking text arrives late in a stream

Keep the stream open. On Claude Opus 5.6 and Claude Sonnet 5.6, [each summary arrives after the reasoning ends](build-with-claude-thinking-reference-blocks.md#summaries-that-dont-stream), and no request setting changes that. To show progress while Claude thinks, stream an [estimated token count](build-with-claude-thinking-reference-blocks.md#showing-progress), which is in beta. To show what Claude is working on, request [thinking titles](build-with-claude-thinking-titles.md), also in beta, in place of summaries.

## A stream times out while Claude thinks

Reset your client’s or proxy’s timer on every event, or raise its timeout. [Avoid timeouts while Claude thinks](build-with-claude-thinking-reference-blocks.md#avoiding-timeouts), in Thinking blocks, has the steps.

## Code fails on the first content block

Pick blocks by `type` and read the answer from `text` blocks. A response that includes thinking starts with a `thinking` block, so `content[0]` has no `text` field.

## Some responses have no thinking block

Raise [effort](build-with-claude-effort.md) if those requests needed more reasoning. Check these causes, the most likely first:

- **Claude didn’t need to think:** With [adaptive thinking](build-with-claude-thinking-adaptive.md), Claude skips thinking on requests that it can answer directly. No effort level guarantees a block.
- **The model doesn’t think by default:** On some models, thinking is off until you set `thinking`. [Thinking types by model](build-with-claude-thinking-reference-configuration.md#thinking-types-by-model), in Thinking configuration, shows which.
- **You forced a tool call:** With `tool_choice` set to `any` or a named tool, the response starts with the call. Use `auto` and say in the prompt when to call the tool.
- **The setting changed during a tool loop:** The API can drop thinking for that request, with no error. Change the setting between turns. [Changes during a turn](build-with-claude-thinking-reference-tool-use.md#changes-during-a-turn), in Thinking with tool use, has the rule.

## The agent goes quiet between tool calls

Show [progress updates](build-with-claude-thinking-progress-updates.md). On the models that write them, notes between tool calls come back as thinking blocks, which are empty by default.

## Costs went up after a model switch

Lower effort and compare `usage.output_tokens_details.thinking_tokens` before and after. Claude 5 and later models think by default, and thinking is billed as output. Code from a model where thinking is off by default pays for thinking on these models.

## The response stops before the answer is done

Raise `max_tokens` if the request needed the reasoning, or lower effort if it didn’t. A `stop_reason` of `max_tokens` means that thinking and text together reached the limit. A limit that fits an answer alone is often too small once Claude thinks about a hard request.

## The SDK refuses a large `max_tokens` value

Stream the request and collect the final message with the SDK’s helper. The SDK can refuse a request that could run longer than 10 minutes without streaming. [Long requests](build-with-claude-thinking-reference-configuration.md#long-requests) has the threshold for each SDK.

## Cache hits drop after a settings change

Keep `thinking.type` and the top-level effort the same for the whole conversation. Both are part of the prompt that’s cached, so a change can make cached content stop matching. To change effort partway and keep the cache, use [per-message effort](build-with-claude-effort-per-message.md).

## Output tokens are higher than the visible text

Read `usage.output_tokens_details.thinking_tokens` to see the share that went to thinking. Output tokens count the full thinking, and the response shows a summary or nothing. [Thinking pricing](build-with-claude-thinking-pricing.md#how-usage-is-counted) has an example.

## Claude refuses to write its reasoning in the answer

Read the thinking summary instead of asking for the reasoning in the response text. Claude can refuse such a request, with `reasoning_extraction` as the `stop_details.category`. [Refusal categories](build-with-claude-refusals-and-fallback-reference-categories.md) says which models do and what to ask for.

## Errors

Errors about `"enabled"` are in [Extended thinking troubleshooting](build-with-claude-extended-thinking-troubleshooting.md), and errors about `"disabled"` and `"between_tools"` are in [Turn off thinking troubleshooting](build-with-claude-thinking-turn-off-troubleshooting.md). For an error that includes `The block is bound to a different conversation`, see [Fix a thinking block bound to a different conversation](build-with-claude-preserved-thinking-fix-bound-to-a-different-conversation.md).

One cause of that error is an [async tool call](../Agents-Tools/agents-and-tools-tool-use-async-tools.md) that was running during [compaction at a token threshold](build-with-claude-compaction-threshold.md) and that you later edited or removed. Leave the call and its latest result as they are in `messages`, and send later results in new blocks. [Preserved thinking](../Agents-Tools/agents-and-tools-tool-use-async-tools-with-other-features.md#preserved-thinking), in Async tools with other features, has the rule.

These errors are 400 `invalid_request_error` responses.

### Thinking blocks were modified

```
messages.{i}.content.{j}: `thinking` or `redacted_thinking` blocks in the latest assistant message cannot be modified. These blocks must remain as they were in the original response.
```



A thinking block was edited, reordered, or dropped from a run of blocks. It can be in any assistant turn, although the message says `latest`. Send each assistant turn back exactly as it came, with `redacted_thinking` blocks too.

### Invalid signature

```
messages.{i}.content.{j}: Invalid `signature` in `thinking` block
```



The signature was cut short, changed, or sent empty. Store the whole signature. When you stream, build the message with the SDK’s helper so that the `signature_delta` event is kept.

### Missing signature

```
messages.{i}.content.{j}.thinking.signature: Field required
```



The block was rebuilt without its signature. Send back the block from the response. A thinking block can’t be written by hand.

### Thinking block in a user message

```
messages.{i}.content: thinking blocks may only be in `assistant` messages
```



A thinking block is in a `user` message. Move the block back to the assistant message that it came from.

### Cache breakpoint on a thinking block

```
messages.{i}.content.{j}.thinking.cache_control: Extra inputs are not permitted
```



A thinking block has a cache breakpoint. Put `cache_control` on a later block. The thinking before it is cached with it.

### Request ends with thinking

```
messages.{i}: The final block in an assistant message cannot be `thinking`.
```



The request ends with an assistant message whose last block is thinking, often from a response that was cut off. Add a `user` message after it or remove the cut-off message and send the request again with a higher `max_tokens`.

### Adaptive thinking not supported

```
adaptive thinking is not supported on this model
```



The model has only extended thinking, which is deprecated. Move to a model that has adaptive thinking or use [extended thinking](build-with-claude-extended-thinking.md) until you do.

### Budget with adaptive thinking

```
thinking.adaptive.budget_tokens: Extra inputs are not permitted
```



Adaptive thinking takes no token budget. Remove `budget_tokens` and set [effort](build-with-claude-effort.md).

### Display value not accepted

```
thinking.{type}.display: Input should be 'summarized', 'omitted'
```



The `display` value is unknown, or it’s `"updates"` and the request lacks the beta. Send a listed value, or the `thinking-display-updates-2026-08-18` beta for [progress updates](build-with-claude-thinking-progress-updates.md). The value `"titles"` needs the `thinking-display-titles-2026-12-01` beta for [thinking titles](build-with-claude-thinking-titles.md).

## Debugging tips

- **See whether Claude thought:** Look for `thinking` blocks in `content` and read `usage.output_tokens_details.thinking_tokens`.
- **Read the reasoning:** Send the request again with `display` set to `"summarized"` to see where Claude misread the prompt.
- **Check the model:** Read `capabilities.thinking.types` from the [Models API](../../20-Models/about-claude-models-overview.md#using-the-models-api) to see which values it accepts.
- **Ask for help:** Send support the `request-id` header of the response and the whole error message.

## More on thinking



[Thinking](build-with-claude-thinking.md)

Let Claude reason through a problem before it answers, and choose how much of that reasoning you see.

[Pricing](build-with-claude-thinking-pricing.md)

How thinking tokens are billed, where the response reports them, and how to limit what thinking costs.



[FAQ](build-with-claude-thinking-faq.md)

Short answers about what thinking shows, what it costs, and what to store and send back.

## Reference



[Thinking configuration](build-with-claude-thinking-reference-configuration.md)

The `thinking` field, what each model does with each value, display defaults, and the limits that apply with thinking.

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
