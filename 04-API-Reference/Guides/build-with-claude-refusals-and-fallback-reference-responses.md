---
title: "Refusal responses - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/responses"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:15Z"
tags: ["agents", "api", "cli"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback-reference.md)

# Refusal responses

The fields of a refusal, when it arrives, and how it shows in batches, threads, compaction, and Managed Agents.

Feature  
- [Classifier refusals](build-with-claude-refusals-and-fallback.md)

Models  
- All latest models
- [Some other models](build-with-claude-refusals-and-fallback.md#feature-availability)

APIs  
- Messages API
- Managed AgentsBeta

Platforms  
- All platforms

[Availability details](build-with-claude-refusals-and-fallback.md#feature-availability)[Details](build-with-claude-refusals-and-fallback.md#feature-availability)

## Stop details

A refusal is a 200 response with `stop_reason: "refusal"`.



category: "cyber" or "bio" or "frontier_llm" or 3 more or null

The policy category that triggered the refusal.

`null` when the refusal doesn't map to a named category.

One of the following:

"cyber"

The request could enable cyber harm, such as malware or exploit development. Benign cybersecurity work can also trigger this category.

"bio"

The request could enable biological harm, such as dangerous lab methods. Beneficial life sciences work can also trigger this category.

"frontier_llm"

The request may involve work that could speed up frontier AI development. Adjacent AI research work can also trigger this category.

"reasoning_extraction"

The request asks the model to reproduce its internal reasoning in the response text. To get reasoning in a structured form instead, use [adaptive thinking](build-with-claude-thinking-steering-and-cost.md).

"general_harms"

The request could be related to an area that was determined as harmful. Benign work might sometimes trigger this category.

"cryptanalysis"

The request could help with research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes, or at solving the math problems that this cryptography relies on. Benign math and cybersecurity work can also trigger this category.



explanation: string or null

Human-readable explanation of the refusal.

This text is not guaranteed to be stable. `null` when no explanation is available for the category.

recommended_model: string or null

⁠



The server's suggested retry target for this refusal. Populated when a fallback attempt could not be made (the fallback model's rate limit was exhausted, or it was overloaded); names the fallback model the caller can retry directly. Null otherwise.

- To detect a refusal, check `stop_reason`, not `content`, `category`, or `explanation`.
- `category` and `explanation` are both `null` when the refusal maps to no named category. That’s a final value, not a placeholder.
- `explanation` is for display. Don’t parse it.
- `category` is for your code. Accept values that you don’t recognize. [Refusal categories](build-with-claude-refusals-and-fallback-reference-categories.md) says how to handle each.
- `stop_details` is `null` for every other stop reason.
- `fallback_credit_token` and `fallback_has_prefill_claim` are present with one of the [fallback credit betas](build-with-claude-fallback-credit-redemption.md#betas).
- `recommended_model` is present only on requests that set `fallbacks`. It’s a hint, and the request might not be valid for that model.

## When a refusal arrives

| Arrives | `content` | What to do with it |
|----|----|----|
| Before any output | Empty | Nothing to keep |
| Partway through | The blocks produced before the refusal | Discard them. They’re incomplete |

- Don’t run a tool call from a refused response. A refusal can come after a complete `tool_use` block, and it then replaces `stop_reason: "tool_use"`.
- In a stream, `stop_reason` and `stop_details` arrive in the `delta` of the `message_delta` event.
- A refused request counts against rate limits in both cases. [Refusals and fallback pricing](build-with-claude-refusals-and-fallback-pricing.md) says which ones are billed.

## Kinds of decline

| Kind | Response | Triggers fallback |
|----|----|----|
| A safety classifier declines | 200, with `stop_reason: "refusal"` | Yes |
| Claude declines in its own words | 200, with ordinary text | No |
| Input or copyright validation rejects the request | 400 error | No |
| Rate limit, overload, or server error | 429, 529, or 500 error | No |

## Continuing after a refusal

Sending the same request to the same model usually returns another refusal. So does adding turns to a conversation that still holds the declined turn. Do one of these:

- Remove the turn that was declined, rephrase it, or clear the history.
- Send the request to one of the [fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md) and keep the conversation on the model that answered.

A `reasoning_extraction` refusal takes the first option only. Budget retries for each request, because one user turn can produce several refusals, such as from an agent and its subagents.

## Batch requests

- A refused request has `result.type: "succeeded"`, and its message has `stop_reason: "refusal"` and the same `stop_details` object.
- Batches don’t take `fallbacks`. With a `server-side-fallback` beta, creating the batch fails with a 400 error that names the request. Without one, that request comes back as an errored result.

[Fallback credit redemption](build-with-claude-fallback-credit-redemption.md#when-a-refusal-has-a-token) covers credit tokens, and [Retrying refused batch requests](build-with-claude-refusals-and-fallback-examples-retrying-refused-batch-requests.md) shows the retry.

## Message threads

Start another thread after a refusal. The SDK’s thread helper does this for you. [Message threads](build-with-claude-message-threads.md#after-a-refusal) has the rules, the exception for a declined summary, and server-side fallback in a thread.

## Compaction

Safeguards apply to the call that writes a summary. When they decline it, `stop_reason` is `refusal` and there’s no summary, so keep the original messages. With [threshold compaction](build-with-claude-compaction-threshold.md), the response has a `compaction` block whose `content` is `null`. No fallback runs for a declined summary.

## Structured outputs

A refusal takes precedence over the schema, so the output might not match it. Check `stop_reason` before you parse. A schema field that asks for Claude’s reasoning can lead to a refusal for [reasoning extraction](build-with-claude-refusals-and-fallback-reference-categories.md#reasoning-extraction).

## Managed Agents

A refusal ends the turn, and the session goes idle. The [`session.status_idle` event](../Endpoints/beta-sessions-events-stream.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. reports it.



BetaManagedAgentsSessionRefusal object{ type: "refusal" }

The turn ended because the model's response was refused, for example by a safety classifier.

type: "refusal"



BetaManagedAgentsSessionRefusalStopDetails object{ type: "refusal", category, explanation }

Structured information about a refusal.

type: "refusal"



category: "cyber" or "bio" or "frontier_llm" or 3 more or null

The policy category that triggered the refusal, or `null` when there is no named category. New values can be added over time.

One of the following:

"cyber"

"bio"

"frontier_llm"

"reasoning_extraction"

"general_harms"

"cryptanalysis"

explanation: string or null

Human-readable explanation of the refusal, or `null` when none is available. The wording can change, so do not parse it.

- Treat the turn as refused when `stop_reason.type` or `stop_details.type` is `refusal`. Either one can be the only sign.
- `stop_details` is `null` on every turn that wasn’t refused.
- On self-hosted Managed Agents, your server can request a fallback model for you, as [Model fallback](../Other/managed-agents-self-hosted-inference-provider-feature-support.md#model-fallback) describes.
- With async tools, later idle events can repeat a refusal. [Script and thread rules for async tools](../Other/managed-agents-async-tools-rules.md) has those rules.

## More on refusals and fallback



[Refusals and fallback](build-with-claude-refusals-and-fallback.md)

What a declined request looks like, and how to get an answer from another model.

[Refusals and fallback pricing](build-with-claude-refusals-and-fallback-pricing.md)

Which refusals are billed, and what a retry on another model adds.



[Refusals and fallback troubleshooting](build-with-claude-refusals-and-fallback-troubleshooting.md)

Fixes for empty responses, repeated refusals, and refusals that no fallback retried.

## More reference



[Refusal categories](build-with-claude-refusals-and-fallback-reference-categories.md)

What each value of the refusal category covers, which models return it, and how to handle it.



[Fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md)

Which models can take over a refused request, and what to change in the request when they do.



[Fallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md)

Which speed a fallback attempt runs at, and what to set for each way of falling back.

## Examples



[Retrying a refused request on another model](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md)

Detect a refusal in your own code, send the request to a second model, and keep the conversation there.

[PreviousRefusals and fallback reference](build-with-claude-refusals-and-fallback-reference.md)[NextCategories](build-with-claude-refusals-and-fallback-reference-categories.md)
