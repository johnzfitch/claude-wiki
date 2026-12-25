---
title: "Refusals and fallback pricing"
source_url: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing
description: "Which refusals are billed, and what a retry on another model adds."
updated: 2026-12-21
---

# Refusals and fallback pricing

## Rates

Refusals and fallback have no charge of their own. A billed refusal costs what any other request costs, at the [model prices](../../about-claude/pricing.md#model-pricing) of the model that ran it. These rules apply on every platform.

| Refusal | Billed |
| --- | --- |
| Partway through the response, in any category | Yes: the input, and the output up to the refusal |
| Before any output, in `bio`, `frontier_llm`, or `reasoning_extraction` | Yes |
| Before any output, in `cyber`, `cryptanalysis`, or `general_harms` | No |
| Before any output, with a `null` category | No |

The billed categories can change. [Refusal categories](reference/categories.md) describes each one.

## How usage is counted

A refusal reports its tokens in `usage` whether or not it’s billed, and no field says which applies. Work it out from `stop_details.category` and from whether the model produced output.

A retry on another model is a separate charge, at that model’s prices. It’s added to any charge for the refusal. Prompt caches belong to one model, so the retry writes the conversation to the fallback model’s cache. [Fallback credit](../fallback-credit.md) bills the part that was already cached at the read price instead. [Server-side fallback pricing](server-side-fallback/pricing.md) shows how one response reports each attempt.

## Worked example

Suppose Claude Opus 5.5 declines a request of 20,000 uncached input tokens, and Claude Opus 4.8 then answers it in 1,000 tokens. Assume that the input comes to the same count on both models. Prices are in USD.

| Charge | Before any output, not billed | Before any output, billed |
| --- | --- | --- |
| Refusal: 20,000 input tokens at $4 per million | $0 | $0.08 |
| Retry: 20,000 input tokens at $5 per million | $0.10 | $0.10 |
| Retry: 1,000 output tokens at $25 per million | $0.025 | $0.025 |
| Total | $0.125 | $0.205 |

## Controlling spend

* **Stay on the fallback model:** After a fallback, send the conversation’s later turns to the model that answered. That saves an attempt that’s likely to be declined again, and you give up the first model for those turns.
* **Redeem fallback credit:** When you write the retry, send the token from the refusal. Server-side and client-side fallback apply the credit for you.
* **Fix prompts that ask for reasoning:** A `reasoning_extraction` refusal is billed each time, and another model isn’t the fix. [Reasoning extraction](reference/categories.md#reasoning-extraction) lists what to ask for instead.

## More on refusals and fallback

- [Refusals and fallback](../refusals-and-fallback.md): What a declined request looks like, and how to get an answer from another model.
- [Refusals and fallback troubleshooting](troubleshooting.md): Fixes for empty responses, repeated refusals, and refusals that no fallback retried.

## Reference

- [Refusal responses](reference/responses.md): The fields of a refusal, when it arrives, and how it shows in batches, threads, compaction, and Managed Agents.
- [Refusal categories](reference/categories.md): What each value of the refusal category covers, which models return it, and how to handle it.
- [Fallback models](reference/fallback-models.md): Which models can take over a refused request, and what to change in the request when they do.
- [Fallback with fast mode](reference/fast-mode.md): Which speed a fallback attempt runs at, and what to set for each way of falling back.

## Examples

- [Retrying a refused request on another model](examples/retrying-refused-request-another-model.md): Detect a refusal in your own code, send the request to a second model, and keep the conversation there.

## Availability

- **Platforms:** Claude API, Amazon Bedrock, Amazon Bedrock (bedrock-runtime), Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Claude Models on Google Cloud (Google managed), Microsoft Foundry
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-haiku-5-5`
