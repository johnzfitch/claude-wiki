---
title: "Fallback with fast mode - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fast-mode"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:17Z"
tags: ["api", "cli"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback-reference.md)

# Fallback with fast mode

Which speed a fallback attempt runs at, and what to set for each way of falling back.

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

## Server-side fallback

An attempt runs and is billed at fast speed if the request sets `speed: "fast"` and you have [fast mode](build-with-claude-fast-mode.md#feature-availability) on that model. Otherwise, or when its fast mode rate limit is reached, it runs at standard speed. A `speed` on the entry overrides this.

| `speed` on the entry | The attempt runs at |
|----|----|
| Not set | Fast where it’s available and has room. Otherwise, standard |
| `null` | Standard, with the `server-side-fallback-2026-07-01` beta. With `server-side-fallback-2026-06-01`, it counts as not set |
| `"standard"` | Standard |
| `"fast"` | Fast only. On a model with no fast mode, the whole request returns a 400 error. If your fast mode limit on that model is 0 or reached, you get the previous refusal |

- With `fallbacks: "default"`, no entry can set `speed`. Name your models to control it.
- An attempt that’s refused at fast speed and runs at standard speed counts as two requests against that model’s requests-per-minute limit.

To send `null`, use the SDK’s form:

| SDK        | Entry with a `null` speed                                 |
|------------|-----------------------------------------------------------|
| Python     | `{"model": model, "speed": None}`                         |
| TypeScript | `{ model, speed: null }`                                  |
| C#         | `new BetaFallbackParam(model) { Speed = null }`           |
| Go         | `ExtraFields: map[string]any{"speed": nil}`               |
| Java       | `.speed(Optional.empty())`                                |
| PHP        | `BetaFallbackParam::with(model: $model)->withSpeed(null)` |
| Ruby       | `{model: model, speed: nil}`                              |
| Rust       | `Nullable::Null`                                          |

## Client-side fallback

Set `speed` to `null`, not `"standard"`, on each entry. An entry that leaves it out retries at `"fast"`, which returns a 400 error on a model with no fast mode. If that retry gets a 429 or 529 error instead, the middleware sends it once more without `speed`. An entry with `"fast"` stays fast only.

With this client, a refused fast mode request on Claude Opus 5.5 goes to Claude Opus 4.8 at standard speed.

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
        # None removes speed from the retry
        BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8", "speed": None}]),
    ],
)

response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    speed="fast",
    messages=[{"role": "user", "content": "How do I prevent buffer overflows in C?"}],
)
print("Served by", response.model)
```

## Your own retry

Delete `speed` to retry at standard speed. Keep it only where you have fast mode on the fallback model, with any beta that it needs. Deleting `speed` keeps a credit token valid, and adding it doesn’t, as [Fields that must match](build-with-claude-fallback-credit-redemption.md#fields-that-must-match) says.

## Cloud platforms

These apply to client-side fallback and to your own retry.

| Platform | What to do |
|----|----|
| Claude Models on Google Cloud (Google managed) | Don’t send the `fast-mode-2026-02-01` beta. A standard-speed request with it returns a 400 error, and the middleware’s retry would send it again. Fast mode doesn’t need it there |
| Microsoft Foundry | Fast mode has [its own model IDs](build-with-claude-fast-mode.md#fast-mode-on-microsoft-foundry). For each fallback, name a deployment of a different model, without `-fast` |

## Which speed ran

Read `usage.speed`. In a stream, it keeps the value from the first event, and no field shows the speed of a fallback model that takes over later.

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

[Fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md)

Which models can take over a refused request, and what to change in the request when they do.

## Examples



[Retrying a refused request on another model](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md)

Detect a refusal in your own code, send the request to a second model, and keep the conversation there.

[PreviousFallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md)[NextServer-side requests](build-with-claude-refusals-and-fallback-server-side-fallback-requests.md)
