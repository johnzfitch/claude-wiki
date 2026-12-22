---
title: "Fast mode - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/fast-mode"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:27:00Z"
tags: ["api"]
---

# Fast mode

Get up to 2.5x higher output tokens per second from supported Claude models.

Output tokens per second

Fast

Standard

**Up to 2.5×**

Models  
- Claude Fable 5.2Includes Mythos
- Claude Opus 5.6
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- Claude API
- Google Cloud
- Microsoft Foundry

ZDR  
- Eligible

HIPAA  
- Eligible

Pricing  
- [See rates](#pricing)

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

Set `speed: "fast"` on the request.

Managed Agents

Set `speed` on the agent’s model object, for example `{"id": "claude-opus-5-5", "speed": "fast"}`.

Fast mode delivers up to 2.5x higher output tokens per second at premium pricing. Set `speed: "fast"` on your request to opt in.

Fast mode is available for Claude Fable 5.2, Claude Mythos 5.2, and Claude Opus 5.5. For Claude Opus 5.6, it’s available on Claude Models on Google Cloud (Anthropic managed) and Claude Models on Google Cloud (Google managed). It’s in research preview for Claude Opus 5. [Availability](#feature-availability) lists the platforms for each model.

## How fast mode works

Fast mode runs the same model with a faster inference configuration. There is no change to intelligence or capabilities.

- Up to 2.5x higher output tokens per second compared to standard speed
- Speed benefits apply to output tokens per second (OTPS), not time to first token (TTFT)
- Compatible with [Streaming messages](build-with-claude-streaming.md), where the OTPS gain is most visible

## Basic usage

Choose a model that [Availability](#feature-availability) lists for your platform, and check there whether it needs a beta header. Then, set the speed on your request:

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

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=4096,
    speed="fast",
    messages=[
        {"role": "user", "content": "Refactor this module to use dependency injection"}
    ],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

### Fast mode on Microsoft Foundry

On [Claude in Microsoft Foundry](build-with-claude-claude-in-microsoft-foundry.md), fast mode has its own model IDs, and the deployment sets the speed. Send fast mode requests to a deployment of the fast mode model, and leave out `speed`:

| Model             | Fast mode model ID       |
|-------------------|--------------------------|
| Claude Fable 5.2  | `claude-fable-5-2-fast`  |
| Claude Mythos 5.2 | `claude-mythos-5-2-fast` |
| Claude Opus 5.5   | `claude-opus-5-5-fast`   |

A deployment returns an error for a `speed` value it does not support, even if the model supports that speed. For example, a `claude-opus-5-5` deployment rejects `"fast"`, so use `claude-opus-5-5-fast` instead.

## Rate limits

Fast mode has a dedicated rate limit that is separate from standard rate limits. When you exceed your fast mode rate limit, the API returns a `429` error with a `retry-after` header that says when capacity is available. On [Claude Models on Google Cloud (Google managed)](build-with-claude-claude-models-on-google-cloud-google-managed.md#rate-limits), Google Cloud manages rate limits and quotas.

Claude Fable 5.2, Claude Mythos 5.2, and Claude Opus 5.5 have a default fast mode rate limit. The default limit applies in the Start, Build, and Scale [usage tiers](../Endpoints/rate-limits.md). You don’t need to request fast mode access for these models. Organizations in the Evaluation tier can use fast mode with these models once they move to the Start, Build, or Scale tier.

Claude Opus 5.6 and Claude Opus 5.5 share one fast mode rate limit on [platforms where both have fast mode](#feature-availability).

The response includes headers that indicate your fast mode rate limit status:

| Header | Description |
|:---|:---|
| `anthropic-fast-input-tokens-limit` | Maximum fast mode input tokens per minute |
| `anthropic-fast-input-tokens-remaining` | Remaining fast mode input tokens |
| `anthropic-fast-input-tokens-reset` | Time when the fast mode input token limit resets |
| `anthropic-fast-output-tokens-limit` | Maximum fast mode output tokens per minute |
| `anthropic-fast-output-tokens-remaining` | Remaining fast mode output tokens |
| `anthropic-fast-output-tokens-reset` | Time when the fast mode output token limit resets |

To see your fast mode rate limits, go to the [Rate limits](../Other/platform-claude-com-playground.md) page in the Claude Console.

Fast mode also has its own [ramp limits](../Endpoints/rate-limits.md#ramp-limits). After a sharp increase in fast mode usage, requests can return a `429` error even while you’re under your fast mode rate limit.

## Checking which speed was used

The response `usage` object includes a `speed` field that shows whether the request ran at `"fast"` or `"standard"` speed:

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

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    speed="fast",
    messages=[{"role": "user", "content": "Hello"}],
)

print(response.usage.speed)  # "fast" or "standard"
```

Output



```python
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  // ...
  "usage": {
    "input_tokens": 8,
    "output_tokens": 12,
    "speed": "fast"
  }
}
```

A request with `speed: "fast"` can have these outcomes:

- **Supported model:** When the request runs at fast speed, `usage.speed` is `"fast"`.
- **Unsupported model:** A request to a [model that doesn’t support fast mode](#feature-availability) returns an error.
- **Limits or capacity exceeded:** A request that exceeds fast mode’s rate limits, ramp limits, or capacity returns a `429` or `529` error.
- **Claude Opus 4.6 with the beta header:** Claude Opus 4.6 doesn’t support fast mode. Instead of returning an error, a request with the `fast-mode-2026-02-01` beta header succeeds but runs at standard speed, and `usage.speed` shows `"standard"`. On Claude Models on Google Cloud (Anthropic managed), the request returns a `400` error even with the header.

To track fast mode usage and costs across your organization, see the [Usage and Cost Analytics API](../Other/manage-claude-usage-cost-analytics-api.md).

## Retries and fallbacks

### Automatic retries

The SDK automatically retries fast mode `429` errors up to two times by default (configurable with `max_retries`). Before each retry, it waits for the delay in the `retry-after` header. Because fast mode rate limits use continuous token replenishment, their `retry-after` delay is typically short, and requests succeed once capacity is available.

### Falling back to standard speed

If you’d prefer to fall back to standard speed rather than wait for fast mode capacity, catch the rate limit error and retry without `speed: "fast"`. On Claude in Microsoft Foundry, the deployment sets the speed, so retry on a deployment of the standard model instead. Set `max_retries` to `0` on the initial fast request to skip automatic retries and fail immediately on rate limit errors.



Falling back from fast to standard speed results in a [prompt cache](build-with-claude-prompt-caching.md) miss. Requests at different speeds do not share cached prefixes.

If Claude refuses a fast mode request, [Fallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md) shows how to fall back at standard speed.

Because setting `max_retries` to `0` also disables retries for other transient errors (overloaded, internal server errors), the following examples resend the request after those errors.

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


def create_message_with_fast_fallback(max_retries=0, max_attempts=3, **params):
    try:
        return client.with_options(max_retries=max_retries).messages.create(**params)
    except anthropic.RateLimitError:
        if params.get("speed") == "fast":
            del params["speed"]
            return create_message_with_fast_fallback(max_retries=max_retries, **params)
        raise
    except (
        anthropic.APIStatusError,
        anthropic.APIConnectionError,
    ) as error:
        if isinstance(error, anthropic.APIStatusError) and error.status_code < 500:
            raise
        if max_attempts > 1:
            return create_message_with_fast_fallback(
                max_retries=max_retries, max_attempts=max_attempts - 1, **params
            )
        raise


message = create_message_with_fast_fallback(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello"}],
    speed="fast",
    max_retries=0,
)
```

## Considerations

- **Batch API:** Fast mode is not available with the [Batch API](build-with-claude-batch-processing.md).
- **Priority Tier:** Fast mode is not available with a [Priority Tier](../Endpoints/service-tiers.md) commitment.

## Pricing

Fast mode is priced at a multiplier on standard rates across the full context window, including requests over 200k input tokens:

| Model             | Input           | Output          |
|-------------------|-----------------|-----------------|
| Claude Fable 5.2  | \$16 USD / MTok | \$80 USD / MTok |
| Claude Mythos 5.2 | \$16 USD / MTok | \$80 USD / MTok |
| Claude Opus 5.6   | \$8 USD / MTok  | \$40 USD / MTok |
| Claude Opus 5.5   | \$8 USD / MTok  | \$40 USD / MTok |
| Claude Opus 5     | \$10 USD / MTok | \$50 USD / MTok |

[Prompt caching multipliers](../../17-Billing-Plans/about-claude-pricing.md#prompt-caching) and the [data residency multiplier](../../17-Billing-Plans/about-claude-pricing.md#data-residency-pricing) apply on top of fast mode prices. For complete pricing details, see the [Pricing](../../17-Billing-Plans/about-claude-pricing.md#fast-mode-pricing) page.

On Claude Models on Google Cloud (Google managed), Google Cloud sets fast mode prices. For those prices, see [Cloud platform pricing](../../17-Billing-Plans/about-claude-pricing.md#cloud-platform-pricing).

## Availability

To access fast mode on Claude Opus 5, contact your account manager.

Cloud platform  
Cloud platform: Claude API

Claude API

Messages API  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Opus 5Research preview, requires `fast-mode-2026-02-01`

Managed Agents  
- Claude Opus 5.5
- Claude Opus 5Research preview

Claude Models on Google Cloud (Anthropic managed)

Messages API  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6, Opus 5.5

Managed Agents  
- Claude Opus 5.6, Opus 5.5

Claude Models on Google Cloud (Google managed)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6

Microsoft Foundry (hosted on Azure)

API  
- Messages API

Model  
- Claude Opus 5.5

Note  
On Microsoft Foundry, fast mode has its own model IDs, which end in `-fast`. Send requests to a deployment of the fast mode model, and leave out `speed`.

Microsoft Foundry (hosted on Anthropic)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2

Note  
On Microsoft Foundry, fast mode has its own model IDs, which end in `-fast`. Send requests to a deployment of the fast mode model, and leave out `speed`.

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages` with `speed: "fast"`

Zero data retention  
EligibleRestrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)Same Messages API endpoint with faster inference. ZDR applies regardless of speed setting.

HIPAA  
Eligible

## Next steps



[Structured outputs](build-with-claude-structured-outputs.md)

Get validated JSON results from agent workflows.

[Pricing](../../17-Billing-Plans/about-claude-pricing.md#fast-mode-pricing)

Learn about Anthropic’s pricing structure for models and features.



[Effort](build-with-claude-effort.md)

Control how many tokens Claude uses when responding with the effort parameter, trading off between response thoroughness and token efficiency.



[Streaming messages](build-with-claude-streaming.md)

Stream Messages API responses incrementally with server-sent events, including text, tool use, and extended thinking deltas.

[PreviousBuild an orchestration mode](build-with-claude-mid-conversation-effort-example.md)[NextPrompt caching](build-with-claude-prompt-caching.md)
