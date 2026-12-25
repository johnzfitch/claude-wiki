---
title: "Refusal responses"
source_url: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/responses
description: "The fields of a refusal, when it arrives, and how it shows in batches, threads, compaction, and Managed Agents."
updated: 2026-12-21
---

# Refusal responses

## Stop details

A refusal is a 200 response with `stop_reason: "refusal"`.

(See `refusal_stop_details.category` on `messages` in [the API reference](../../../../api-reference/messages.md#refusal_stop_details.category).)

(See `refusal_stop_details.explanation` on `messages` in [the API reference](../../../../api-reference/messages.md#refusal_stop_details.explanation).)

(See `beta_refusal_stop_details.recommended_model` on `beta/messages` in [the API reference](../../../../api-reference/beta/messages.md#beta_refusal_stop_details.recommended_model).)

* To detect a refusal, check `stop_reason`, not `content`, `category`, or `explanation`.
* `category` and `explanation` are both `null` when the refusal maps to no named category. That’s a final value, not a placeholder.
* `explanation` is for display. Don’t parse it.
* `category` is for your code. Accept values that you don’t recognize. [Refusal categories](categories.md) says how to handle each.
* `stop_details` is `null` for every other stop reason.
* `fallback_credit_token` and `fallback_has_prefill_claim` are present with one of the [fallback credit betas](../../fallback-credit/redemption.md#betas).
* `recommended_model` is present only on requests that set `fallbacks`. It’s a hint, and the request might not be valid for that model.

With [Resumable Messages](../../resumption.md) turned on, every response has `stop_details`, and its `type` repeats `stop_reason`. [Resumable Messages responses and streams](../../resumption-responses.md#stop-reasons) has the fields.

## When a refusal arrives

| Arrives | `content` | What to do with it |
| --- | --- | --- |
| Before any output | Empty | Nothing to keep |
| Partway through | The blocks produced before the refusal | Discard them. They’re incomplete |

* Don’t run a tool call from a refused response. A refusal can come after a complete `tool_use` block, and it then replaces `stop_reason: "tool_use"`.
* In a stream, `stop_reason` and `stop_details` arrive in the `delta` of the `message_delta` event.
* A refused request counts against rate limits in both cases. [Refusals and fallback pricing](../pricing.md) says which ones are billed.

## Kinds of decline

| Kind | Response | Triggers fallback |
| --- | --- | --- |
| A safety classifier declines | 200, with `stop_reason: "refusal"` | Yes |
| Claude declines in its own words | 200, with ordinary text | No |
| Input or copyright validation rejects the request | 400 error | No |
| Rate limit, overload, or server error | 429, 529, or 500 error | No |

## Continuing after a refusal

Sending the same request to the same model usually returns another refusal. So does adding turns to a conversation that still holds the declined turn. Do one of these:

* Remove the turn that was declined, rephrase it, or clear the history.
* Send the request to one of the [fallback models](fallback-models.md) and keep the conversation on the model that answered.

A `reasoning_extraction` refusal takes the first option only. Budget retries for each request, because one user turn can produce several refusals, such as from an agent and its subagents.

## Batch requests

* A refused request has `result.type: "succeeded"`, and its message has `stop_reason: "refusal"` and the same `stop_details` object.
* Batches don’t take `fallbacks`. With a `server-side-fallback` beta, creating the batch fails with a 400 error that names the request. Without one, that request comes back as an errored result.

[Fallback credit redemption](../../fallback-credit/redemption.md#when-a-refusal-has-a-token) covers credit tokens, and [Retrying refused batch requests](../examples/retrying-refused-batch-requests.md) shows the retry.

## Message threads

Start another thread after a refusal. The SDK’s thread helper does this for you. [Message threads](../../message-threads.md#after-a-refusal) has the rules, the exception for a declined summary, and server-side fallback in a thread.

## Compaction

Safeguards apply to the call that writes a summary. When they decline it, `stop_reason` is `refusal` and there’s no summary, so keep the original messages. With [threshold compaction](../../compaction-threshold.md), the response has a `compaction` block whose `content` is `null`. No fallback runs for a declined summary.

## Structured outputs

A refusal takes precedence over the schema, so the output might not match it. Check `stop_reason` before you parse. A schema field that asks for Claude’s reasoning can lead to a refusal for [reasoning extraction](categories.md#reasoning-extraction).

## Managed Agents

A refusal ends the turn, and the session goes idle. The [`session.status_idle` event](../../../../api-reference/beta/sessions/events/stream.md) reports it.

(See `beta_managed_agents_session_refusal` on `beta/sessions/events` in [the API reference](../../../../api-reference/beta/sessions/events.md#beta-managed-agents-session-refusal).)

(See `beta_managed_agents_session_refusal_stop_details` on `beta/sessions/events` in [the API reference](../../../../api-reference/beta/sessions/events.md#beta-managed-agents-session-refusal-stop-details).)

* Treat the turn as refused when `stop_reason.type` or `stop_details.type` is `refusal`. Either one can be the only sign.
* `stop_details` is `null` on every turn that wasn’t refused.
* On self-hosted Managed Agents, your server can request a fallback model for you, as [Model fallback](../../../managed-agents/self-hosted/inference-provider/feature-support.md#model-fallback) describes.
* With async tools, later idle events can repeat a refusal. [Script and thread rules for async tools](../../../managed-agents/async-tools-rules.md) has those rules.

## More on refusals and fallback

- [Refusals and fallback](../../refusals-and-fallback.md): What a declined request looks like, and how to get an answer from another model.
- [Refusals and fallback pricing](../pricing.md): Which refusals are billed, and what a retry on another model adds.
- [Refusals and fallback troubleshooting](../troubleshooting.md): Fixes for empty responses, repeated refusals, and refusals that no fallback retried.

## More reference

- [Refusal categories](categories.md): What each value of the refusal category covers, which models return it, and how to handle it.
- [Fallback models](fallback-models.md): Which models can take over a refused request, and what to change in the request when they do.
- [Fallback with fast mode](fast-mode.md): Which speed a fallback attempt runs at, and what to set for each way of falling back.

## Examples

- [Retrying a refused request on another model](../examples/retrying-refused-request-another-model.md): Detect a refusal in your own code, send the request to a second model, and keep the conversation there.

## Availability

- **Platforms:** Claude API, Amazon Bedrock, Amazon Bedrock (bedrock-runtime), Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Claude Models on Google Cloud (Google managed), Microsoft Foundry
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-haiku-5-5`
