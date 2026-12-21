---
title: "Retrying refused batch requests - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/examples/retrying-refused-batch-requests"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:02Z"
tags: ["api"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)
3.  [Examples](build-with-claude-refusals-and-fallback-examples.md)

# Retrying refused batch requests

Find the refused requests in a batch’s results and send them to another model in a second batch.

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

[Batch processing](build-with-claude-batch-processing.md) runs many Messages API requests asynchronously and returns one result for each. A request that a safety classifier declines comes back as `succeeded`, with the stop reason `refusal`. Batches have no server-side fallback, so collect those requests and send them to another model.

## Resubmit the refused requests

Set `MESSAGE_BATCH_ID` to the ID of a batch that has ended. Results don’t include the original request, so look it up by `custom_id`.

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
batch_id = os.environ["MESSAGE_BATCH_ID"]
prompts = {
    "question-1": "How do I prevent buffer overflows in C?",
    "question-2": "What does a firewall do?",
}

retries: list[Request] = []
for entry in client.messages.batches.results(batch_id):
    result = entry.result
    if result.type == "succeeded" and result.message.stop_reason == "refusal":
        retries.append(
            {
                "custom_id": entry.custom_id,
                "params": {
                    "model": "claude-opus-4-8",
                    "max_tokens": 1024,
                    "messages": [
                        {
                            "role": "user",
                            "content": prompts[entry.custom_id],
                        },
                    ],
                },
            }
        )

if retries:
    batch = client.messages.batches.create(requests=retries)
    print(batch.id)
```

## What you’ll notice

- **No credit token:** A batch refusal has no [fallback credit](build-with-claude-fallback-credit.md), so the retry pays to write any cache again.
- **Direct requests work too:** For a few refusals, send them as normal requests and skip the wait.
- **Settings must fit the second model:** Thinking blocks can stay in the history. [Settings to change in your own retry](build-with-claude-refusals-and-fallback-reference-fallback-models.md#settings-to-change-in-your-own-retry) lists the fields to check.
- **One category needs a new prompt:** Leave out refusals for [reasoning extraction](build-with-claude-refusals-and-fallback-reference-categories.md#reasoning-extraction), because another model isn’t the fix.

[PreviousRecover a rejected retry](build-with-claude-refusals-and-fallback-examples-recovering-from-a-rejected-fallback.md)[NextPreserved thinking](build-with-claude-preserved-thinking.md)
