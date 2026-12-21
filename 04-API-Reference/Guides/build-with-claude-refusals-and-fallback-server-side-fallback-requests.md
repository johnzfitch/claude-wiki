---
title: "Server-side fallback requests - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback/requests"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:18Z"
tags: ["api"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback-reference.md)

# Server-side fallback requests

The rules for the fallbacks field, how each attempt’s settings resolve, and how it works with other features.

Feature  
- [Server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md)

Feature of  
- [Classifier refusals](build-with-claude-refusals-and-fallback.md)

Status  
Beta

Models  
- Claude Fable 5.2Includes Mythos
- Claude Opus 5.5
- Claude Sonnet 5.5
- [Some other models](build-with-claude-refusals-and-fallback-server-side-fallback.md#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- Claude API
- Google CloudAnthropic managed

Header  
- [Varies](build-with-claude-refusals-and-fallback-server-side-fallback.md#feature-availability)

[Availability details](build-with-claude-refusals-and-fallback-server-side-fallback.md#feature-availability)[Details](build-with-claude-refusals-and-fallback-server-side-fallback.md#feature-availability)

## The `fallbacks` field



fallbacks: optional [BetaFallbacksParam](../Endpoints/platform-claude-com-http-beta-messages.md#beta_fallbacks_param) or null

⁠



Opt-in server-side retry on one or more substitute models when the requested model declines for policy reasons. Tried in order: if the first entry also declines, the second is tried, and so on. Some models don't support fallbacks; on those models, a list of fallback models returns a 400 error. See [Server-side fallback](build-with-claude-refusals-and-fallback.md#server-side-fallback). The string "default" requests the requested model's server-defined default fallback configuration. On a model that doesn't support fallbacks, the request runs on the requested model alone, so a declined request stays declined.

One of the following:



array of [BetaFallbackParam](../Endpoints/platform-claude-com-http-beta-messages.md#beta_fallback_param) { model, max_tokens, output_config, 2 more }



model: [Model](https://platform.claude.com/docs/en/api/http/messages#model)

The model that will complete your prompt.

See [models](https://docs.anthropic.com/en/docs/models-overview) for additional details and options.

One of the following:

"claude-fable-5-2"

Built for the most ambitious work in coding, enterprise workflows, and the sciences

"claude-mythos-5-2"

Built for the most demanding cybersecurity and life sciences research, available through verification programs

"claude-haiku-5-5"

Fastest model for high-volume, real-time tasks

"claude-sonnet-5-5"

Efficient model for coding and agents

"claude-fable-5-1"

Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

"claude-opus-5-5"

Powerful intelligence for coding, knowledge work, and long-running agents

"claude-mythos-5-1"

Our most capable model for cybersecurity and biology research, available through trusted access programs

"claude-sonnet-5"

Efficient model for coding and agents

"claude-fable-5"

Next generation of intelligence for the hardest knowledge work and coding problems

"claude-mythos-5"

Most capable model for cybersecurity and biology research

"claude-opus-5"

Powerful intelligence for long-running agents and coding

"claude-opus-4-8"

Powerful intelligence for long-running agents and coding

"claude-opus-4-7"

Powerful intelligence for long-running agents and coding

"claude-opus-4-6"

Powerful intelligence for long-running agents and coding

"claude-sonnet-4-6"

Best combination of speed and intelligence

"claude-haiku-4-5"

"claude-haiku-4-5-20251001"



"claude-opus-4-5"⁠Deprecated

Powerful intelligence for long-running agents and coding

Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit <https://docs.anthropic.com/en/docs/resources/model-deprecations> for more information.



"claude-opus-4-5-20251101"⁠Deprecated

Powerful intelligence for long-running agents and coding

Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit <https://docs.anthropic.com/en/docs/resources/model-deprecations> for more information.

string



max_tokens: optional number or null

The `max_tokens` for the fallback attempt that uses this `fallbacks` entry's `model`, in place of the request's `max_tokens`. If you leave it out or set it to `null`, the attempt uses the request's `max_tokens`.

See the [refusals and fallback guide](build-with-claude-refusals-and-fallback.md#naming-your-own-fallback-models) to learn more about fallback entries.



output_config: optional [BetaOutputConfig](../Endpoints/platform-claude-com-http-beta-messages.md#beta_output_config) { effort, format, task_budget } or null

Output parameters for the fallback attempt that uses this `fallbacks` entry's `model`, combined with the request's `output_config` one field at a time.

- `format`: If you leave it out, the attempt uses the request's `format`. If you set it to `null`, the attempt runs without a format.
- `effort`: If you leave it out, the attempt uses the request's `effort` when `model` supports that level with the attempt's `thinking`. If the request doesn't set `effort`, if `model` doesn't support the level, or if you set `effort` to `null`, the attempt runs at the default effort of `model`.
- `task_budget`: If you leave it out, the attempt uses the request's `task_budget` when `model` accepts a task budget of that size. If the request doesn't set `task_budget`, if `model` doesn't accept it, or if you set `task_budget` to `null`, the attempt runs without a task budget.

Set `output_config` to `null` to run the attempt without a format or a task budget, at the default effort of `model`.

These rules apply with the `server-side-fallback-2026-07-01` beta header.



speed: optional "standard" or "fast" or null

The inference speed mode for the fallback attempt that uses this `fallbacks` entry's `model`. If you leave it out, the attempt runs at `fast` speed only when the request sets `speed` to `fast` and your organization can use fast mode on `model`.

Otherwise, or when you set this field to `null`, the attempt runs at `standard` speed.

These rules apply with the `server-side-fallback-2026-07-01` beta header.

One of the following:

"standard"

"fast"



thinking: optional [BetaThinkingConfigEnabled](../Endpoints/platform-claude-com-http-beta-messages.md#beta_thinking_config_enabled) or [BetaThinkingConfigDisabled](../Endpoints/platform-claude-com-http-beta-messages.md#beta_thinking_config_disabled) or [BetaThinkingConfigBetweenTools](../Endpoints/platform-claude-com-http-beta-messages.md#beta_thinking_config_between_tools) or [BetaThinkingConfigAdaptive](../Endpoints/platform-claude-com-http-beta-messages.md#beta_thinking_config_adaptive) or null

The thinking configuration for the fallback attempt that uses this `fallbacks` entry's `model`. If you leave it out, the attempt uses the request's `thinking` when `model` supports that thinking `type`.

If you leave it out and the request's thinking `type` is `between_tools` but `model` doesn't support `between_tools`, the attempt uses `disabled` if `model` supports it. Otherwise, if `model` doesn't support the request's thinking `type`, if the request doesn't set `thinking`, or if you set this field to `null`, the attempt uses the thinking `type` that `model` uses when a request leaves out `thinking`. The request's `thinking.display` still applies where `model` allows it.

These rules apply with the `server-side-fallback-2026-07-01` beta header.

One of the following:



BetaThinkingConfigEnabled object{ type: "enabled", budget_tokens, block_binding, display }



BetaThinkingConfigDisabled object{ type: "disabled" }

type: "disabled"



BetaThinkingConfigBetweenTools object{ type: "between_tools" }

type: "between_tools"



BetaThinkingConfigAdaptive object{ type: "adaptive", block_binding, display }

type: "adaptive"



block_binding: optional [BetaThinkingBlockBinding](../Endpoints/platform-claude-com-http-beta-messages.md#beta_thinking_block_binding) { prefix_mismatch_behavior } or null

⁠



Controls for block binding: what happens when a thinking block this request sends back fails the conversation check. `null`, absent or an empty object means every default.



prefix_mismatch_behavior: optional [BetaThinkingPrefixMismatchBehavior](../Endpoints/platform-claude-com-http-beta-messages.md#beta_thinking_prefix_mismatch_behavior) or null

"error" (default) \| "drop_block". What happens when a thinking block in `messages` fails the conversation check (it was created in a different conversation, or the messages before it have changed since). "error" fails the request with a 400 error. "drop_block" removes the failing blocks and the request proceeds; each removal is reported in `input_transformations`.

One of the following:

"error"

"drop_block"



display: optional "summarized" or "omitted" or "updates" or null

Controls how thinking content appears in the response. When set to `summarized`, thinking is returned normally. When set to `omitted`, thinking content is redacted but a signature is returned for multi-turn continuity. The default depends on the model; see [Controlling thinking display](build-with-claude-thinking.md#controlling-thinking-display).

One of the following:

"summarized"

"omitted"

"updates"

⁠



"default"

Only a refusal from a safety classifier triggers a fallback. The beta alone changes nothing: a request without `fallbacks` doesn’t fall back.

## Default routing

With `"default"`, the refusal’s category selects the model. Anthropic sets the routing for each model and can change it.

- The routing is one level deep. If the selected model declines too, its refusal is the response.
- A category with no recommended model returns the refusal. `reasoning_extraction` has none.
- A model that you can’t access is dropped with no error. If that leaves no model for the category, the refusal stands.
- On a model with no fallback models, the request runs on that model alone.
- No entry exists to set, so name your models to control their settings.

## Lists

| Limit                   | Value | At the limit        |
|-------------------------|-------|---------------------|
| Entries                 | 1–3   | 400 error           |
| Attempts for each entry | 1     | The next entry runs |

- Entries run in order. Each must differ from the requested model and from the other entries, after aliases resolve.
- Each must be one of the requested model’s [permitted fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md#permitted-fallback-models).
- An entry takes `model`, `max_tokens`, `thinking`, `output_config`, and `speed`. Any other key returns a 400 error.
- The API validates the request against every named model before the first one runs. The request must be valid as a direct request to each, after the settings resolve.
- `fallbacks` covers one request. It doesn’t carry over to model calls that your tools make.

## Settings for each attempt

Each attempt starts from the original request, plus its own entry. Attempts never inherit from each other. `messages`, `system`, `tools`, `tool_choice`, and the other fields carry over unchanged.

With the `server-side-fallback-2026-07-01` beta, `output_config.effort`, `output_config.task_budget`, `thinking`, and `speed` resolve in this order:

1.  The entry’s own value.
2.  The request’s value, if the fallback model supports it.
3.  The fallback model’s default, with no error.

The rows of the [`fallbacks` field](#the-fallbacks-field) give the test for each setting.

- `null` on an entry skips step 2, so the attempt gets the model’s default.
- Each attempt’s `max_tokens` limits only its own output, so a stream’s total can be higher.
- A client library that sends unset fields as `null` clears these settings on every entry. The SDK leaves unset fields out.
- An entry’s `thinking` can’t have the type `between_tools`.
- When a Claude Sonnet 5.5 request with `between_tools` falls back to Claude Sonnet 5, the attempt runs with `thinking: {"type": "disabled"}` and returns no thinking text.
- An invalid value on a supported field still returns a 400 error, such as an entry’s `speed: "fast"` on a model with no fast mode.
- The response doesn’t report what an attempt resolved to, apart from `usage.speed`. [Fallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md) covers speed.

## Betas

|  | `server-side-fallback-2026-07-01` | `server-side-fallback-2026-06-01` |
|----|----|----|
| `"default"` | Accepted | 400 error |
| List | Accepted | Accepted |
| Unsupported `thinking`, effort, or task budget | Falls to the model’s default | 400 error. Set the whole field on the entry |
| Unsupported `speed: "fast"` from the request | Standard speed | Standard speed |
| `output_config` on an entry | Combines field by field | Replaces the whole object |
| `null` on an entry | Unsets the value. For `max_tokens`, counts as not set | Counts as not set |

With any other `server-side-fallback` beta, `fallbacks` returns a 400 error. Both are also [fallback credit betas](build-with-claude-fallback-credit-redemption.md#betas), so a refusal has the token fields.

## Other features

| Feature | With `fallbacks` |
|----|----|
| [Batch processing](build-with-claude-batch-processing.md) | Not accepted |
| [Fallback credit](build-with-claude-fallback-credit.md) token | Not accepted in the same request. A refusal can still return a token |
| [Client-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md) | The SDK raises an error. Use a client with no middleware |
| [Prompt caching](build-with-claude-prompt-caching.md) | Caches belong to one model, so the fallback model doesn’t read the first model’s cache |
| [Server tools](../Agents-Tools/agents-and-tools-tool-use-server-tools.md), [MCP connector](../Agents-Tools/agents-and-tools-mcp-connector.md), [advisor tool](../Agents-Tools/agents-and-tools-tool-use-advisor-tool.md) | Carried over. The fallback model can call them |
| [Forced tool use](../Agents-Tools/agents-and-tools-tool-use-implement-tool-use.md#forcing-tool-use) | Each listed model must accept it |
| [Async tools](../Agents-Tools/agents-and-tools-tool-use-async-tools-with-other-features.md#fallback-models) | Each listed model must support them. Default routing skips models that don’t |
| [Mid-conversation changes](build-with-claude-mid-conversation-system-messages.md#feature-availability) | Each listed model must support `system` messages. Claude Sonnet 5 doesn’t |
| [Per-message effort](build-with-claude-effort-per-message.md) | Claude Opus 4.8 ignores it, with no error. It’s a `system` message, so the rule for mid-conversation changes applies |
| [Structured outputs](build-with-claude-structured-outputs.md) | The format carries over. With `server-side-fallback-2026-07-01`, a `null` `output_config` or `format` on an entry clears it. With `server-side-fallback-2026-06-01`, an entry’s `output_config` with no `format` clears it. After a refusal partway through a stream, unfinished JSON can come before the `fallback` block, so read the last `text` block |
| [Tool runner](../Agents-Tools/agents-and-tools-tool-use-tool-runner.md) | Works without streaming. A stream can fail after a fallback |
| [Message threads](build-with-claude-message-threads.md#fallbacks) | Send `fallbacks` on every request of a thread or on none. A turn that a fallback model wrote isn’t stored |
| [Compaction](build-with-claude-compaction.md), [context editing](build-with-claude-context-editing.md) | Carried over. A declined summary doesn’t fall back |
| [Preserved thinking](build-with-claude-preserved-thinking.md) | The fallback model answers without the [thinking blocks](build-with-claude-refusals-and-fallback-reference-fallback-models.md#thinking-blocks) that it can’t read |
| Images with `"oversized_image": "error"` | Checked up front against every listed model, and the error’s target size fits all of them. Default routing drops a model that would [resize the image](build-with-claude-vision-coordinates.md#oversized-image-error) |
| [Token counting](build-with-claude-token-counting.md) | Not accepted. Count with each model’s ID |
| [Service tiers](../Endpoints/service-tiers.md) | Each attempt uses the request’s `service_tier` |
| [Images from MCP tools](../Agents-Tools/agents-and-tools-mcp-connector.md#handle-images-that-the-api-leaves-out) | Left out after a fallback model takes over, with no error |

## More on server-side fallback



[Server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md)

Have the API retry a refused request on another model and return one response.

[Server-side fallback pricing](build-with-claude-refusals-and-fallback-server-side-fallback-pricing.md)

How each attempt of a request is billed, and where the response reports it.



[Server-side fallback troubleshooting](build-with-claude-refusals-and-fallback-server-side-fallback-troubleshooting.md)

Fixes for requests that didn’t fall back, responses from an unexpected model, and errors on the fallbacks field.

## More reference



[Server-side fallback responses](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md)

What a response holds after a fallback, with and without streaming, and what to send back on the next turn.

## Examples



[Streaming a response with server-side fallback](build-with-claude-refusals-and-fallback-examples-streaming-a-response-with-server-side.md)

Show text as it streams, mark the point where another model takes over, and find the model that answered.

[PreviousFallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md)[NextServer-side responses](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md)
