---
title: "Refusals and fallback troubleshooting - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/troubleshooting"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:28Z"
tags: ["api", "cli"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)

# Refusals and fallback troubleshooting

Fixes for empty responses, repeated refusals, and refusals that no fallback retried.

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

## The response is empty, and no error was raised

Check `stop_reason` for `refusal` before you read `content`. A refusal is a 200 response, and one that comes before any output has an empty `content` array.

## A benign request was declined

Retry it on another model, with [server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md), [client-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md), or your own code, as in [Retrying a refused request on another model](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md). Benign work in security, life sciences, machine learning, and math can fall under one of the [refusal categories](build-with-claude-refusals-and-fallback-reference-categories.md). If that blocks your organization’s work, [Security and life sciences work](build-with-claude-refusals-and-fallback-reference-categories.md#security-and-life-sciences-work) links the programs to apply to.

## Every later turn of the conversation is declined

Remove the turn that was declined, rephrase it, or continue on the model that answered the retry. A conversation that still holds the declined turn keeps getting refusals from the same model. In a message thread, start another thread, as [Message threads](build-with-claude-message-threads.md#after-a-refusal) describes.

## Requests are declined with `reasoning_extraction`

Remove instructions that ask Claude to put its reasoning in the response, then read [thinking](build-with-claude-thinking.md) summaries instead. Check system prompts, Skills, tool descriptions, output schemas, and examples. [Reasoning extraction](build-with-claude-refusals-and-fallback-reference-categories.md#reasoning-extraction) lists the wording that leads to this category.

## `category` and `explanation` are `null`

Branch on `stop_reason` and show a message of your own. A refusal that maps to no named category has `null` in both fields, and that doesn’t change on a retry.

## Fallback is set up, and a refusal still came back

Find the cause in the response, then retry on another model yourself if the category allows it. The likely causes, most common first:

- **Every model declined:** The response is the last model’s refusal, and `model` names it.
- **No fallback serves the category:** With server-side fallback set to `"default"`, some categories have no recommended model.
- **The fallback model couldn’t run:** `stop_details.recommended_model` names a model when it was rate limited or overloaded. [When no fallback runs](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md#when-no-fallback-runs) lists the other cases.
- **The request skipped the fallback:** A retry handler, a background worker, or a subagent sent it without fallback. The client-side middleware handles only calls to the beta Messages methods.

## Batch results show no errors, and some have no answer

Check `stop_reason` on each succeeded result. A refused batch request has the result type `succeeded`. [Retrying refused batch requests](build-with-claude-refusals-and-fallback-examples-retrying-refused-batch-requests.md) shows how to collect and resend them.

## Debugging tips

- **Log the category:** Record `stop_details.category` and `model` for each refusal, to see which prompts and models produce them.
- **Read traces:** With [API tracing](../Other/manage-claude-opentelemetry-api.md), a request’s span has the refusal category and the model that served the request.
- **Ask for help:** If a reworded request is still declined, [contact support](../../15-Claude-AI-Features/how-to-get-support.md) and include the [request ID](../Endpoints/errors.md#request-id).

## More on refusals and fallback



[Refusals and fallback](build-with-claude-refusals-and-fallback.md)

What a declined request looks like, and how to get an answer from another model.

[Refusals and fallback pricing](build-with-claude-refusals-and-fallback-pricing.md)

Which refusals are billed, and what a retry on another model adds.

## Reference



[Refusal responses](build-with-claude-refusals-and-fallback-reference-responses.md)

The fields of a refusal, when it arrives, and how it shows in batches, threads, compaction, and Managed Agents.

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
