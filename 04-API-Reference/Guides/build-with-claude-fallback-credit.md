---
title: "Fallback credit - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/fallback-credit"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:26:59Z"
tags: ["api"]
---

**Fallback credit is in beta**Send the `fallback-credit-2026-07-01` beta on the first request and on the retry.

1.  [Build](../Other/home.md)
2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)

# Fallback credit

Retry a refused request on another model without paying to cache the conversation twice.

Cache write, first modelBilled

Cache write, retryCredited

Pay for the cache write once

Feature of  
- [Classifier refusals](build-with-claude-refusals-and-fallback.md)

Status  
Beta

Models  
- Claude Fable 5.2Includes Mythos
- Claude Opus 5.6
- Claude Sonnet 5.6
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

Header  
- [Varies](#feature-availability)

[Availability details](#feature-availability)[Details](#feature-availability)

/claude-api redeem fallback credit in this project's refusal retries, as this page⁠ describes

claude.ai/codeWeb



Fallback credit lowers the cost of retrying a refused request on another model. The refusal returns a token, and a retry that sends it is billed as if the conversation had been on that model from the start. The token can also let the second model finish a partial answer.

## When to use fallback credit

Use fallback credit when you:

- Write your own retry after a refusal
- Cache long conversations or system prompts
- Want the second model to continue an answer instead of starting over

Use [server-side fallback](build-with-claude-refusals-and-fallback-server-side-fallback.md) or [client-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md) when you don’t need custom logic. Both apply the credit for you.

Fallback credit is available only on the Messages API. With Managed Agents, handle the refused turn as [Refusals and fallback](build-with-claude-refusals-and-fallback.md#managed-agents) describes.

## What fallback credit does

Each model has its own prompt cache. A retry on another model writes the conversation to that model’s cache, and writes cost more than reads. With the token, the part that the first model read from its cache is billed at the read price.

Suppose 100,000 tokens were cached, and the fallback model’s input price is \$5 USD per million tokens. Caching them again costs \$0.625 USD without the token and \$0.05 USD with it. The refusal and the retry’s other tokens are billed as usual.

See [Availability](#feature-availability) for the supported models.

## Basic usage

Send the beta on both requests. On a refusal, send the same request to a [permitted fallback model](build-with-claude-refusals-and-fallback-reference-fallback-models.md#permitted-fallback-models) within 5 minutes, with the token from `stop_details`. The token is `null` when there’s nothing to credit, and the retry then goes without it.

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
messages: list[BetaMessageParam] = [
    {"role": "user", "content": "How do I prevent buffer overflows in C?"}
]


def send(
    model: str, messages: list[BetaMessageParam], token: str | None = None
) -> BetaMessage:
    return client.beta.messages.create(
        model=model,
        max_tokens=1024,
        cache_control={"type": "ephemeral"},
        messages=messages,
        fallback_credit_token=token or anthropic.omit,
        betas=["fallback-credit-2026-07-01"],
    )


response = send("claude-opus-5-5", messages)
details = response.stop_details
if details and details.type == "refusal":
    token = details.fallback_credit_token
    response = send("claude-opus-4-8", messages, token)
print(response.model)
```

## Continue a partial response

When `fallback_has_prefill_claim` is `true`, add the refused `content` as one assistant message at the end. The fallback model continues from there, and server tools that already ran don’t run again. Leave out tool calls that have no result, then trim the trailing whitespace.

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
messages: list[BetaMessageParam] = [
    {"role": "user", "content": "How do I prevent buffer overflows in C?"}
]


def send(
    model: str, messages: list[BetaMessageParam], token: str | None = None
) -> BetaMessage:
    return client.beta.messages.create(
        model=model,
        max_tokens=1024,
        cache_control={"type": "ephemeral"},
        messages=messages,
        fallback_credit_token=token or anthropic.omit,
        betas=["fallback-credit-2026-07-01"],
    )


def continuation(content: list[BetaContentBlock]) -> BetaMessageParam:
    blocks = [block for block in content if block.type != "tool_use"]
    if blocks and blocks[-1].type == "text":
        blocks[-1] = blocks[-1].model_copy(update={"text": blocks[-1].text.rstrip()})
    return {"role": "assistant", "content": blocks}


response = send("claude-opus-5-5", messages)
details = response.stop_details
if details and details.type == "refusal":
    token = details.fallback_credit_token
    if details.fallback_has_prefill_claim:
        messages = [*messages, continuation(response.content)]
    response = send("claude-opus-4-8", messages, token)
print(response.model)
```

## Check that the credit applied

Read `usage.fallback_credit` on the retry. When it’s `redeemed`, the credited tokens have moved from `cache_creation_input_tokens` to `cache_read_input_tokens`.

Response



```python
{
  "usage": {
    "input_tokens": 32,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 100000,
    "output_tokens": 264,
    "fallback_credit": { "status": { "type": "redeemed" } }
  }
}
```

## Serve the retry when the token fails

A token that fails returns a 400 error by default. To get the answer at the normal price instead, send `{"token": token, "mode": "best_effort"}` in place of the string. [Redemption modes](build-with-claude-fallback-credit-redemption.md#redemption-modes) compares the two. To handle the error in your own code, follow [Recovering from a rejected fallback credit retry](build-with-claude-refusals-and-fallback-examples-recovering-from-a-rejected-fallback.md).

## Considerations

- **Matching request:** The retry must repeat the prompt, tools, and thinking blocks exactly. [Fields that must match](build-with-claude-fallback-credit-redemption.md#fields-that-must-match) lists what can change.
- **Server tools:** After server tools have run, the token works only when you continue the response. A retry without it runs and bills those tools again.
- **Cost:** The credit covers only what was read from the cache. [Fallback credit pricing](build-with-claude-fallback-credit-pricing.md) has the details.
- **Conflicts:** The retry can’t set `fallbacks`, and [batch processing](build-with-claude-batch-processing.md) neither returns nor redeems tokens.

## More on fallback credit

[Fallback credit pricing](build-with-claude-fallback-credit-pricing.md)

What the credit takes off a retry’s bill, and where the response shows it.



[Fallback credit troubleshooting](build-with-claude-fallback-credit-troubleshooting.md)

Fixes for a missing token, a credit that didn’t apply, and each error that a retry can return.

## Reference



[Fallback credit redemption](build-with-claude-fallback-credit-redemption.md)

When a refusal has a credit token, what a retry must match, and how each mode and platform handles it.

## Examples



[Recovering from a rejected fallback credit retry](build-with-claude-refusals-and-fallback-examples-recovering-from-a-rejected-fallback.md)

Step down through simpler retries when the API rejects a credit token, without running server tools twice.

## Related topics



[Prompt caching](build-with-claude-prompt-caching.md)

Reuse the start of a prompt across requests, so that repeated content costs less and responses start sooner.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta headers  
Requires either `fallback-credit-2026-07-01`, `server-side-fallback-2026-07-01`, `fallback-credit-2026-06-01`, or `server-side-fallback-2026-06-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Amazon Bedrock

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta headers  
Requires either `fallback-credit-2026-07-01` or `fallback-credit-2026-06-01`

Models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Note  
On Claude Models on Google Cloud (Google managed) and Amazon Bedrock, the token is bound to your caller identity (there are no workspaces).

Amazon Bedrock (bedrock-runtime)

Status  
Beta

API  
- Messages API

Beta headers  
Requires either `fallback-credit-2026-07-01` or `fallback-credit-2026-06-01`

Latest models  
- Claude Fable 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6

Note  
On Claude Models on Google Cloud (Google managed) and Amazon Bedrock, the token is bound to your caller identity (there are no workspaces).

Claude Platform on AWS

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta headers  
Requires either `fallback-credit-2026-07-01`, `server-side-fallback-2026-07-01`, `fallback-credit-2026-06-01`, or `server-side-fallback-2026-06-01`

Latest models  
- Claude Fable 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta headers  
Requires either `fallback-credit-2026-07-01`, `server-side-fallback-2026-07-01`, `fallback-credit-2026-06-01`, or `server-side-fallback-2026-06-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Claude Models on Google Cloud (Google managed)

Status  
Beta

API  
- Messages API

Beta headers  
Requires either `fallback-credit-2026-07-01` or `fallback-credit-2026-06-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Note  
On Claude Models on Google Cloud (Google managed) and Amazon Bedrock, the token is bound to your caller identity (there are no workspaces).

Microsoft Foundry (hosted on Azure)

Status  
Beta

API  
- Messages API

Beta headers  
Requires either `fallback-credit-2026-07-01`, `server-side-fallback-2026-07-01`, `fallback-credit-2026-06-01`, or `server-side-fallback-2026-06-01`

Latest models  
- Claude Sonnet 5.6

Additional models  
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

Microsoft Foundry (hosted on Anthropic)

Status  
Beta

API  
- Messages API

Beta headers  
Requires either `fallback-credit-2026-07-01`, `server-side-fallback-2026-07-01`, `fallback-credit-2026-06-01`, or `server-side-fallback-2026-06-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5
- Claude Sonnet 5.5

[PreviousClient-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md)[NextRefusals and fallback examples](build-with-claude-refusals-and-fallback-examples.md)
