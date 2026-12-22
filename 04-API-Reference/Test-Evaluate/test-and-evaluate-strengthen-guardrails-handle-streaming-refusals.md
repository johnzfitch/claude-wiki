---
title: "Streaming refusals - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals"
category: "04-API-Reference/Test-Evaluate"
fetched_at: "2026-12-22T06:28:34Z"
tags: ["agents", "api"]
---

2.  [Refusals and fallback](../Guides/build-with-claude-refusals-and-fallback.md)

# Streaming refusals

How a stream ends when a safety classifier stops it, and what to do with the text that you already showed.

Here is the first part of the

`stop_reason: "refusal"`

Models  
- All models

APIs  
- Messages API
- Managed AgentsBeta

Platforms  
- All platforms

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

The stream ends with `stop_reason` `"refusal"`, and `stop_details` (`category` and `explanation`) arrives on the `message_delta` event.

Managed Agents

A refused turn ends, and the session goes idle. Treat a turn as refused if `stop_details.type` or `stop_reason.type` is `"refusal"`.

Safety classifiers check a response while it streams and can stop it for a possible policy violation. The stream then ends as a refusal, sometimes after your app has shown part of the text. Your stream handler needs to detect the refusal and discard that text.

## When streaming refusals affect you

Streaming refusals matter when you:

- Show text to users as it arrives
- Act on partial output, such as a tool call, before the response ends
- Keep a conversation going after a stream stopped early
- Follow the events of a Managed Agents session

## What streaming refusals do

A streaming refusal closes the stream in the normal way, with no error event. The events that you already received stay as they were, so the API can’t take back text that’s on screen. The stop reason comes only at the end.

The declined turn affects the rest of the conversation. While it stays in the history, later requests to the same model keep getting refusals.

## What you’ll see

The `message_delta` event has the stop reason and its details. Then, `message_stop` ends the stream.

Stream



```python
event: content_block_stop
data: {"type":"content_block_stop","index":0}

event: message_delta
data: {"type":"message_delta","delta":{"stop_reason":"refusal","stop_sequence":null,"stop_details":{"type":"refusal","category":"cyber","explanation":"This request was declined because it could enable cyber harm."}},"usage":{"output_tokens":18}}

event: message_stop
data: {"type":"message_stop"}
```

## What to do

Check the stop reason when the stream ends. On a refusal, replace the partial text with a message and remove the declined turn from the history.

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
messages: list[anthropic.types.MessageParam] = [
    {"role": "user", "content": "How do I prevent buffer overflows in C?"}
]

with client.messages.stream(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=messages,
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
    response = stream.get_final_message()

if response.stop_reason == "refusal":
    messages.pop()
    print("\n[This response was stopped. Try rephrasing your message.]")
else:
    messages.append({"role": "assistant", "content": response.content})
```

To get an answer instead, continue on another model. [Server-side fallback](../Guides/build-with-claude-refusals-and-fallback-server-side-fallback.md) retries inside the API, and [client-side fallback](../Guides/build-with-claude-refusals-and-fallback-client-side-fallback.md) retries in the SDK. Both add the second model’s events to the stream that’s already open.^([1](#user-content-fn-haiku)) A refusal for [reasoning extraction](../Guides/build-with-claude-refusals-and-fallback-reference-categories.md#reasoning-extraction) needs a different prompt, not a different model.

## Managed Agents

In Managed Agents, a refused turn ends with a `session.status_idle` event in the session’s stream. Check both `stop_reason.type` and `stop_details.type` for `refusal`, as [Refusal responses](../Guides/build-with-claude-refusals-and-fallback-reference-responses.md#managed-agents) describes.

## Considerations

- **Tool calls:** A refusal can come after a tool call has streamed. Wait for the stop reason before you run a tool that changes anything.
- **Cost:** A refusal partway through a stream bills the input and the output so far. [Refusals and fallback pricing](../Guides/build-with-claude-refusals-and-fallback-pricing.md) covers a refusal before any output.
- **Missing details:** `category` and `explanation` can be `null`, so have a message of your own ready.

## Learn more



[Classifier fallback and billing for Claude Fable 5](https://platform.claude.com/cookbook/fable-5-fallback-billing-guide)

Detect a refused request and fall back to another model, on the server or in the SDK.

## Related topics



[Streaming messages](../Guides/build-with-claude-streaming.md)

Receive a Messages API response piece by piece while Claude writes it.

## Footnotes

1.  On Claude Haiku 5.5, server-side fallback isn’t available, and client-side fallback retries only some refusals in a stream. [Client-side fallback reference](../Guides/build-with-claude-refusals-and-fallback-client-side-fallback-reference.md#streaming) lists them for each SDK. [↩](#user-content-fnref-haiku)

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

APIs  
- Messages API
- Managed AgentsBeta

Models  
- All models

Amazon Bedrock

API  
- Messages API

Models  
- All models

Amazon Bedrock (bedrock-runtime)

API  
- Messages API

Models  
- All models

Claude Platform on AWS

APIs  
- Messages API
- Managed AgentsBeta

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

API  
- Messages API

Models  
- All models

Claude Models on Google Cloud (Google managed)

API  
- Messages API

Models  
- All models

Microsoft Foundry

API  
- Messages API

Models  
- All models

[PreviousRefusals and fallback](../Guides/build-with-claude-refusals-and-fallback.md)[NextServer-side fallback](../Guides/build-with-claude-refusals-and-fallback-server-side-fallback.md)
