---
title: "Server-side fallback pricing - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback/pricing"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:28Z"
tags: ["api"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)
3.  [Server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md)

# Server-side fallback pricing

How each attempt of a request is billed, and where the response reports it.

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

## Rates

Server-side fallback has no extra charge. Each attempt is billed at the [model prices](../../17-Billing-Plans/about-claude-pricing.md#model-pricing) of the model that ran it.

| Attempt | Billed |
|----|----|
| Answered the request | Yes |
| Declined partway through its output | Yes, including output that a non-streaming response leaves out |
| Declined before any output | Only in the [billed categories](build-with-claude-refusals-and-fallback-pricing.md#rates) |
| Skipped by [sticky routing](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md#sticky-routing) or couldn’t start | No |

## How usage is counted

`usage.iterations` is the record of each attempt. The top-level `usage` counts describe only the attempt that produced the returned message and never add tokens from different models. Here, `FALLBACK_MODEL_ID` stands for the model that answered.

Response



```python
{
  "usage": {
    "input_tokens": 412,
    "output_tokens": 264,
    "iterations": [
      {
        "type": "message",
        "model": "claude-fable-5",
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

- A declined attempt reports its tokens whether or not it’s billed. Read its category from `trigger.category` on the `fallback` block that follows it.
- In a stream, text that the first model wrote counts in its output tokens and again in the fallback model’s input tokens.
- The API applies [fallback credit](build-with-claude-fallback-credit.md) for you. It shows as cache reads in place of cache writes on the fallback attempt’s entry, and it can be zero. A turn that sticky routing served gets none.
- An attempt that runs in fast mode follows [Fast mode pricing](../../17-Billing-Plans/about-claude-pricing.md#fast-mode-pricing).

## Controlling spend

- **Keep `fallbacks` on later turns:** Sticky routing then skips the first model, so you don’t pay for an attempt that’s likely to be declined.
- **Name your models:** A list tells you in advance which prices can apply. You then keep that list current yourself.
- **Cap an attempt:** Set `max_tokens` or `output_config.effort` on an entry to limit what a fallback model writes.
- **Set the speed:** Set `speed` to `null` on an entry to run it at standard speed and prices.

## More on server-side fallback



[Server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md)

Have the API retry a refused request on another model and return one response.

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
