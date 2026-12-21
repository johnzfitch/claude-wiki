---
title: "Server-side fallback - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:04Z"
tags: ["api"]
---

**Server-side fallback is in beta**Send the `server-side-fallback-2026-07-01` beta with each request.

1.  [Build](../Other/home.md)
2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)

# Server-side fallback

Have the API retry a refused request on another model and return one response.

One API call









Feature of  
- [Classifier refusals](build-with-claude-refusals-and-fallback.md)

Status  
Beta

Models  
- Claude Fable 5.2Includes Mythos
- Claude Opus 5.5
- Claude Sonnet 5.5
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- Claude API
- Google CloudAnthropic managed

Header  
- [Varies](#feature-availability)

[Availability details](#feature-availability)[Details](#feature-availability)

/claude-api add server-side fallback to this project, as this page⁠ describes

claude.ai/codeWeb



Server-side fallback retries a refused request on another model, inside the same API call. Your user gets an answer in one round trip, and your code has no retry to write. The response names the model that answered.

## When to use server-side fallback

Use server-side fallback when you:

- Want an answer from one request, even when the first model declines
- Don’t want to keep a list of fallback models up to date
- Have tested a specific model and want it to take over
- Call the API over HTTP or from a language with no SDK

Use [client-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md) when you want the SDK to retry or when [Availability](#feature-availability) doesn’t list your model or platform. When the choice of model depends on your app’s logic, follow [Retrying a refused request on another model](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md).

Server-side fallback is available only on the Messages API. With Managed Agents, handle the refused turn as [Refusals and fallback](build-with-claude-refusals-and-fallback.md#managed-agents) describes.

## What server-side fallback does

When a safety classifier declines the request, the API runs it again on a fallback model. A rate limit, an overload, or a server error on the first model comes back as usual, with no fallback.

For about 1 hour, later requests in that conversation can go straight to the fallback model. This [sticky routing](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md#sticky-routing) skips an attempt that’s likely to be declined.

Available on models including Claude Opus 5.5 and Claude Fable 5.2. See [Availability](#feature-availability) for all supported models.

## Basic usage

Set `fallbacks` to `"default"` to retry on the model that Anthropic recommends for the refusal’s category. A category with no recommended model stays refused.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    fallbacks="default",
    messages=[
        {
            "role": "user",
            "content": "How do I prevent buffer overflows in C?",
        }
    ],
    betas=["server-side-fallback-2026-07-01"],
)
print(response.model)
```

## Name your own fallback models

List up to three models, and the API runs them in order until one answers. Each must be one of the requested model’s [permitted fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md#permitted-fallback-models). An entry can also change the [settings for each attempt](build-with-claude-refusals-and-fallback-server-side-fallback-requests.md#settings-for-each-attempt), such as `max_tokens`.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    fallbacks=[
        {"model": "claude-opus-5"},
        {"model": "claude-opus-4-8"},
    ],
    messages=[
        {
            "role": "user",
            "content": "How do I prevent buffer overflows in C?",
        }
    ],
    betas=["server-side-fallback-2026-07-01"],
)
print(response.model)
```

## Check which model answered

Look for a `fallback_message` entry in `usage.iterations`, which means that a fallback model ran. It answered when `stop_reason` isn’t `refusal`. A `fallback` block marks where one model handed over to the next. In this response, `FALLBACK_MODEL_ID` stands for that model’s ID.

Response



```python
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "model": "FALLBACK_MODEL_ID",
  "content": [
    {
      "type": "fallback",
      "from": { "model": "claude-opus-5-5" },
      "to": { "model": "FALLBACK_MODEL_ID" },
      "trigger": { "type": "refusal", "category": "cyber" }
    },
    {
      "type": "text",
      "text": "Start with bounds checks on every copy into a buffer."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 412,
    "output_tokens": 264,
    "iterations": [
      {
        "type": "message",
        "model": "claude-opus-5-5",
        "input_tokens": 535,
        "output_tokens": 0,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      },
      {
        "type": "fallback_message",
        "model": "FALLBACK_MODEL_ID",
        "input_tokens": 412,
        "output_tokens": 264,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0
      }
    ]
  }
}
```

For a stream, follow [Streaming a response with server-side fallback](build-with-claude-refusals-and-fallback-examples-streaming-a-response-with-server-side.md).

## Continue the conversation

Send the assistant turn back with its `fallback` block in place. Keep the beta and `fallbacks` on later requests. When the first model wrote part of a streamed response, leave out the blocks that [Send the turn back](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md#send-the-turn-back) lists.

## Considerations

- **Cost:** Each attempt is billed at its own model’s prices. [Server-side fallback pricing](build-with-claude-refusals-and-fallback-server-side-fallback-pricing.md) shows how to read them.
- **Rate limits:** Each attempt counts against its own model’s limits. If the fallback model has no room, you get the refusal, so size its limits for the refusals that you expect.
- **Latency:** After a refusal before any output, the time to first byte includes the declined attempt.
- **Changed settings:** A fallback model that lacks your effort level, thinking type, or fast mode uses its own default, with no error.
- **Conflicts:** A request can’t combine `fallbacks` with [batch processing](build-with-claude-batch-processing.md), a [fallback credit](build-with-claude-fallback-credit.md) token, or the client-side fallback middleware.

## More on server-side fallback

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

## Examples



[Streaming a response with server-side fallback](build-with-claude-refusals-and-fallback-examples-streaming-a-response-with-server-side.md)

Show text as it streams, mark the point where another model takes over, and find the model that answered.

## Learn more



[Classifier fallback and billing for Claude Fable 5](https://platform.claude.com/cookbook/fable-5-fallback-billing-guide)

Detect a refused request and fall back to another model, on the server or in the SDK.

## Availability

Cloud platform  
Cloud platform: Claude API

Availability requirements for Server-side fallback are the same across all supported platforms.

Claude API

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta headers  
Requires either `server-side-fallback-2026-07-01` or `server-side-fallback-2026-06-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta headers  
Requires either `server-side-fallback-2026-07-01` or `server-side-fallback-2026-06-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5

[PreviousStreaming refusals](../Test-Evaluate/test-and-evaluate-strengthen-guardrails-handle-streaming-refusals.md)[NextClient-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md)
