---
title: "Retrying a refused request on another model - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/examples/retrying-a-refused-request-on-another-model"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:14Z"
tags: ["api"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)
3.  [Examples](build-with-claude-refusals-and-fallback-examples.md)

# Retrying a refused request on another model

Detect a refusal in your own code, send the request to a second model, and keep the conversation there.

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

With [refusals and fallback](build-with-claude-refusals-and-fallback.md), a declined request returns `stop_reason: "refusal"`, and another model can usually answer it. Write the retry yourself when you need custom logic or when the model has no server-side fallback, as with Claude Haiku 5.5.

## Try each model in order

Send the same request to each model until one doesn’t refuse. Stop early on `reasoning_extraction`, which needs a different prompt.

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
client = anthropic.Anthropic()

for model in ["claude-haiku-5-5", "claude-sonnet-5-5"]:
    response = client.messages.create(
        model=model,
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": "How do I prevent buffer overflows in C?",
            }
        ],
    )
    if response.stop_reason != "refusal":
        break
    details = response.stop_details
    if details and details.category == "reasoning_extraction":
        break

# Store the model with the conversation, and use it for later turns
print(response.model, response.stop_reason)
```

## Result

When the first model declines and the second answers, the program prints the second model.

Output



```python
claude-sonnet-5-5 end_turn
```

## What you’ll notice

- **The last refusal stands:** When every model declines, the loop ends with `refusal`, and your app shows its own message.
- **Settings must fit the second model:** It validates the request as usual. [Settings to change in your own retry](build-with-claude-refusals-and-fallback-reference-fallback-models.md#settings-to-change-in-your-own-retry) lists what to check.
- **The cache starts cold:** The retry writes the prompt to the second model’s cache. On models that return a token, redeem [fallback credit](build-with-claude-fallback-credit.md) to avoid that cost.

## More on refusals and fallback



[Refusals and fallback](build-with-claude-refusals-and-fallback.md)

What a declined request looks like, and how to get an answer from another model.

[Refusals and fallback pricing](build-with-claude-refusals-and-fallback-pricing.md)

Which refusals are billed, and what a retry on another model adds.



[Refusals and fallback troubleshooting](build-with-claude-refusals-and-fallback-troubleshooting.md)

Fixes for empty responses, repeated refusals, and refusals that no fallback retried.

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

[PreviousRefusals and fallback examples](build-with-claude-refusals-and-fallback-examples.md)[NextStream with fallback](build-with-claude-refusals-and-fallback-examples-streaming-a-response-with-server-side.md)
