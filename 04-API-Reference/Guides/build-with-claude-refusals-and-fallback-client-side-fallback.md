---
title: "Client-side fallback - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/client-side-fallback"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:15Z"
tags: ["api", "cli"]
---

**Client-side fallback is in beta**The middleware handles calls to the SDK's beta Messages methods.

1.  [Build](../Other/home.md)
2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)

# Client-side fallback

Have the SDK retry a refused request on the models that you list.



First model**

Fallback model**

Your SDK retries

Feature of  
- [Classifier refusals](build-with-claude-refusals-and-fallback.md)

Status  
Beta

Models  
- All latest models
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

[Availability details](#feature-availability)[Details](#feature-availability)

/claude-api add client-side fallback to this project, as this page⁠ describes

claude.ai/codeWeb



Client-side fallback retries a refused request on the next model in your list, from inside the SDK. It’s [SDK middleware](../Other/cli-sdks-libraries-middleware.md), code that runs around each request. You set it once on the client, and your users get an answer with no retry code in your app.

## When to use client-side fallback

Use client-side fallback when you:

- Call Claude through the SDK, and the API can’t retry for your model or platform
- Want one setting to cover every request that a client sends
- Want to choose the fallback models and keep each conversation on the one that answered

Use [server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md) when it’s available to you, because it needs one request instead of two. Write the retry yourself, with [fallback credit](build-with-claude-fallback-credit.md), when you call the API over HTTP or need custom logic.

Client-side fallback is available only on the Messages API. With Managed Agents, handle the refused turn as [Refusals and fallback](build-with-claude-refusals-and-fallback.md#managed-agents) describes.

## What client-side fallback does

After a refusal, the middleware sends your original request to the next model, until one answers or the list ends. It redeems fallback credit for you, so a cached conversation isn’t billed as a second cache write. When every model declines, you get the last refusal, not an error.

As with server-side fallback, the response names the model that answered, and `fallback` blocks mark the handovers. [Non-streaming](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md#non-streaming) in Client-side fallback reference lists what differs.

## Basic usage

Add the middleware to the client with your fallback models, then call the beta Messages method. The Python, TypeScript, C#, Go, Java, PHP, and Ruby SDKs have it.

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
from anthropic import Anthropic, BetaRefusalFallbackMiddleware

client = Anthropic(
    middleware=[
        BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}]),
    ],
)

response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "How do I prevent buffer overflows in C?"}],
)
print("Served by", response.model)
```

## Keep a conversation on the fallback model

Create one state object for each conversation and pass it with every request. It records the model that took over, so later turns skip the model that declined.

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

client = Anthropic(
    middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])],
)
state = BetaFallbackState()

with state:
    response = client.beta.messages.create(
        model="claude-opus-5-5",
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": "How do I prevent buffer overflows in C?",
            }
        ],
    )
print("Served by", response.model)
```

## Stream through a fallback

Stream as usual and read the model from the final message. The middleware adds the fallback model’s events to the open stream. Some refusals aren’t retried in a stream, so still check the stop reason.^([1](#user-content-fn-haiku)) [Client-side fallback reference](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md#streaming) lists them.

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

client = Anthropic(
    middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])],
)
state = BetaFallbackState()

with (
    state,
    client.beta.messages.stream(
        model="claude-opus-5-5",
        max_tokens=1024,
        messages=[
            {
                "role": "user",
                "content": "How do I prevent buffer overflows in C?",
            }
        ],
    ) as stream,
):
    for text in stream.text_stream:
        print(text, end="", flush=True)
    response = stream.get_final_message()
print("\nServed by", response.model)
```

## Considerations

- **Cost:** Each retry is a separate request at the fallback model’s prices. [Refusals and fallback pricing](build-with-claude-refusals-and-fallback-pricing.md) says when the refusal is billed too.
- **Every category is retried:** The middleware doesn’t check the category, so it also retries `reasoning_extraction` refusals. Change those prompts, as [Reasoning extraction](build-with-claude-refusals-and-fallback-reference-categories.md#reasoning-extraction) describes.
- **Fast mode:** A retry keeps `speed: "fast"` and can fail on a model that lacks it. [Fallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md#client-side-fallback) shows how to remove it.
- **Conflicts:** A request that sets `fallbacks` raises an error, so send it from a client with no middleware.
- **Message threads:** A retry fails on a request that continues a thread, which the [tool runner](../Agents-Tools/agents-and-tools-tool-use-tool-runner.md) uses by default. [Message threads](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md#message-threads) in Client-side fallback reference has the fix.

## More on client-side fallback



[Client-side fallback troubleshooting](build-with-claude-refusals-and-fallback-client-side-fallback-troubleshooting.md)

Fixes for refusals that the middleware didn’t retry and for errors on the retry.

## Reference



[Client-side fallback reference](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md)

The middleware’s names and options in each SDK, its retry rules, and how it differs by language.

## Learn more



[Classifier fallback and billing for Claude Fable 5](https://platform.claude.com/cookbook/fable-5-fallback-billing-guide)

Detect a refused request and fall back to another model, on the server or in the SDK.

## Related topics



[SDK middleware](../Other/cli-sdks-libraries-middleware.md)

Run your own code before the SDK sends each request and after the response arrives.

## Footnotes

1.  On Claude Haiku 5.5, refusals have no credit token, so the TypeScript, C#, Java, and Ruby SDKs never retry them in a stream. The others retry only before any output, as [Client-side fallback reference](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md#streaming) shows. [↩](#user-content-fnref-haiku)

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

APIs  
- Messages API

- Managed Agents

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5

Amazon Bedrock

Status  
Beta

APIs  
- Messages API

- Managed Agents

Latest models  
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5

Amazon Bedrock (bedrock-runtime)

Status  
Beta

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5

Claude Platform on AWS

Status  
Beta

APIs  
- Messages API

- Managed Agents

Latest models  
- Claude Fable 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Opus 5

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

APIs  
- Messages API

- Managed Agents

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5

Claude Models on Google Cloud (Google managed)

Status  
Beta

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5

Microsoft Foundry (hosted on Azure)

Status  
Beta

API  
- Messages API

Latest models  
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Opus 5

Microsoft Foundry (hosted on Anthropic)

Status  
Beta

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5

[PreviousServer-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md)[NextFallback credit](build-with-claude-fallback-credit.md)
