---
title: "Fallback models - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:27Z"
tags: ["api"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback-reference.md)

# Fallback models

Which models can take over a refused request, and what to change in the request when they do.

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

## Permitted fallback models

Two things need a permitted fallback model of the model that you requested: an entry in a `fallbacks` list and a retry that redeems fallback credit. A retry with no token can go to any model.

| Requested model   | Permitted fallback models                              |
|-------------------|--------------------------------------------------------|
| Claude Fable 5.2  | `claude-fable-5-1`, `claude-opus-5`, `claude-opus-4-8` |
| Claude Fable 5.1  | `claude-opus-5`, `claude-opus-4-8`                     |
| Claude Fable 5    | `claude-opus-5`, `claude-opus-4-8`                     |
| Claude Opus 5.5   | `claude-opus-5`, `claude-opus-4-8`                     |
| Claude Opus 5     | `claude-opus-4-8`                                      |
| Claude Sonnet 5.5 | `claude-sonnet-5`                                      |
| Claude Haiku 5.5  | None                                                   |

- Every entry of a list is checked against the requested model’s row, not the previous entry’s.
- A model that you can’t access counts as not permitted.
- On Amazon Bedrock and Claude Models on Google Cloud (Google managed), Claude Fable 5.1 accepts only the credit from a `cryptanalysis` refusal.
- Claude Haiku 5.5 has no server-side fallback and no fallback credit. With `fallbacks: "default"`, a declined request stays declined, and a list returns a 400 error. A retry after its refusal pays the full price of writing the fallback model’s cache.

## Look up the list

On the Claude API, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed), the [Models API](../../20-Models/about-claude-models-overview.md#using-the-models-api) returns the list. Send a `server-side-fallback` beta on the request. A `fallback-credit` beta alone leaves the field out.

allowed_fallback_models: array of string or null

⁠



Model IDs this model accepts as `fallbacks[i].model` on the Messages API. An empty list means the `fallbacks` parameter is not supported for this model as primary.

The Models API doesn’t publish the routing that `fallbacks: "default"` uses. For Claude Sonnet 5.5, it retries `cyber` and `frontier_llm` refusals on Claude Sonnet 5, and no other category.

## Thinking blocks

No permitted fallback model can read the thinking of the model that declined, so it answers without that reasoning. The API drops the blocks that a model can’t read, returns no error, and doesn’t bill them.

| Retry | Earlier `thinking` and `redacted_thinking` blocks |
|----|----|
| Server-side or client-side fallback | Handled for you |
| Your own retry, with a credit token | Send them unchanged. Removing them fails the match |
| Your own retry, with no token | Leave them in or remove them. Leave them in when the fallback model can read them |

[Which model switches keep the reasoning](build-with-claude-preserved-thinking.md#which-model-switches-keep-reasoning) lists which models read which blocks. For example, some models read Claude Haiku 5.5’s blocks.

## Settings to change in your own retry

The fallback model validates the retry as it would any request, so check the fields that depend on the model. For example, Claude Haiku 5.5 accepts forced tool use, and Claude Sonnet 5.5 rejects it.

| Setting | Change |
|----|----|
| `model` | The fallback model’s ID on your platform |
| `thinking: {"type": "between_tools"}` | Only Claude Sonnet 5.5 accepts it. Leave out `thinking` or set a type that the fallback model accepts. A credit token survives only the first, and only if the refused request sent `server-side-fallback-2026-07-01` |
| No `thinking` field | Claude Opus 4.8 then runs without thinking. To keep it, send `{"type": "adaptive"}` on the first request too, because adding it only on the retry fails a credit token’s match |
| `speed: "fast"` | Delete it, unless you have fast mode on the fallback model. [Fallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md) has the rules |
| `output_config.effort` | Use one of the fallback model’s [effort levels](build-with-claude-effort.md#effort-levels) |
| `fallbacks` | Remove it when you send a credit token |
| `system` messages in `messages` | Claude Sonnet 5 doesn’t support them. Leave them out of the retry, send no credit token, and [keep them in your history](build-with-claude-preserved-thinking.md#unchosen-switches-details) |
| [Per-message effort](build-with-claude-effort-per-message.md#feature-availability) | Claude Opus 4.8 and Claude Sonnet 5 lack it. With no credit token, leave the message out of the retry. With one, leave it in for Claude Opus 4.8. For Claude Sonnet 5, or if the retry returns a 400 error for the message, leave out the message and the token |
| [Async tools](../Agents-Tools/agents-and-tools-tool-use-async-tools.md) | The fallback model must support them |

When you redeem a credit, change only what [Fields that must match](build-with-claude-fallback-credit-redemption.md#fields-that-must-match) allows.

## Later turns

Keep the conversation on the model that answered. Server-side fallback does this with [sticky routing](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md#sticky-routing), and client-side fallback does it with its [fallback state](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md#state). Back on the model that you first requested, Claude reads both models’ thinking, apart from the pairs that work only on the [cloud platforms](build-with-claude-preserved-thinking.md#account-bound-thinking) that Preserved thinking lists.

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

[Refusal responses](build-with-claude-refusals-and-fallback-reference-responses.md)

The fields of a refusal, when it arrives, and how it shows in batches, threads, compaction, and Managed Agents.



[Refusal categories](build-with-claude-refusals-and-fallback-reference-categories.md)

What each value of the refusal category covers, which models return it, and how to handle it.



[Fallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md)

Which speed a fallback attempt runs at, and what to set for each way of falling back.

## Examples



[Retrying a refused request on another model](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md)

Detect a refusal in your own code, send the request to a second model, and keep the conversation there.

[PreviousCategories](build-with-claude-refusals-and-fallback-reference-categories.md)[NextFallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md)
