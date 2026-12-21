---
title: "Streaming a response with server-side fallback - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/examples/streaming-a-response-with-server-side-fallback"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:26Z"
tags: ["api"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)
3.  [Examples](build-with-claude-refusals-and-fallback-examples.md)

# Streaming a response with server-side fallback

Show text as it streams, mark the point where another model takes over, and find the model that answered.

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

[Server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md) retries a refused request on another model inside the same API call. In a stream, the second model can take over after text has already arrived. Watch for the handover when your app labels or logs which model wrote a response.

## Track the model through the stream

Start with the model in `message_start` and update it at each `fallback` block.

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

stream = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    fallbacks="default",
    messages=[
        {
            "role": "user",
            "content": "How do I prevent buffer overflows in C?",
        },
    ],
    betas=["server-side-fallback-2026-07-01"],
    stream=True,
)

model = None
for event in stream:
    match event.type:
        case "message_start":
            model = event.message.model
        case "content_block_start":
            block = event.content_block
            if block.type == "fallback":
                model = block.to.model
        case "content_block_delta":
            delta = event.delta
            if delta.type == "text_delta":
                print(delta.text, end="", flush=True)
        case "message_delta":
            print(f"\n{model} {event.delta.stop_reason}")
```

## Result

At a handover partway through, the open block closes and the `fallback` block arrives with no deltas. `FALLBACK_MODEL_ID` stands for the model that takes over.

Stream



```python
event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"fallback","from":{"model":"claude-opus-5-5"},"to":{"model":"FALLBACK_MODEL_ID"},"trigger":{"type":"refusal","category":"cyber"}}}

event: content_block_stop
data: {"type":"content_block_stop","index":1}

event: content_block_start
data: {"type":"content_block_start","index":2,"content_block":{"type":"text","text":""}}
```

## What you’ll notice

- **Text stays on screen:** The fallback model continues from the text that already streamed, so nothing needs to be removed.
- **The first event can name either model:** After a refusal before any output or with [sticky routing](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md#sticky-routing), `message_start` already names the fallback model.
- **A refusal is still possible:** When the stop reason is `refusal`, no model answered, so discard the text.

## More on server-side fallback



[Server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md)

Have the API retry a refused request on another model and return one response.

[Server-side fallback pricing](build-with-claude-refusals-and-fallback-server-side-fallback-pricing.md)

How each attempt of a request is billed, and where the response reports it.



[Server-side fallback troubleshooting](build-with-claude-refusals-and-fallback-server-side-fallback-troubleshooting.md)

Fixes for requests that didn’t fall back, responses from an unexpected model, and errors on the fallbacks field.

## Reference



[Server-side fallback requests](build-with-claude-refusals-and-fallback-server-side-fallback-requests.md)

The rules for the fallbacks field, how each attempt’s settings resolve, and how it works with other features.



[Server-side fallback responses](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md)

What a response holds after a fallback, with and without streaming, and what to send back on the next turn.

[PreviousRetry on another model](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md)[NextRecover a rejected retry](build-with-claude-refusals-and-fallback-examples-recovering-from-a-rejected-fallback.md)
