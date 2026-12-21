---
title: "Recovering from a rejected fallback credit retry - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/examples/recovering-from-a-rejected-fallback-credit-retry"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:16Z"
tags: ["api"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)
3.  [Examples](build-with-claude-refusals-and-fallback-examples.md)

# Recovering from a rejected fallback credit retry

Step down through simpler retries when the API rejects a credit token, without running server tools twice.

Feature  
- [Fallback credit](build-with-claude-fallback-credit.md)

Feature of  
- [Classifier refusals](build-with-claude-refusals-and-fallback.md)

Status  
Beta

Models  
- Claude Fable 5.2Includes Mythos
- Claude Opus 5.5
- Claude Sonnet 5.5
- [Some other models](build-with-claude-fallback-credit.md#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

Header  
- [Varies](build-with-claude-fallback-credit.md#feature-availability)

[Availability details](build-with-claude-fallback-credit.md#feature-availability)[Details](build-with-claude-fallback-credit.md#feature-availability)

[Fallback credit](build-with-claude-fallback-credit.md) bills a retry on another model at cache read prices when the retry sends the refusal’s token. Most retries redeem it the first time. When the API rejects one with a 400 error, send a simpler retry so that the user still gets an answer.

## Try three retries in order

Continue the partial response, then resend the original request with the token, then resend it with no token. Skip the last one when server tools have run.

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
    attempts: list[tuple[list[BetaMessageParam], str | None]] = []
    if token:
        if details.fallback_has_prefill_claim is not False:
            attempts.append(([*messages, continuation(response.content)], token))
        attempts.append((messages, token))
    # A retry with no token would run server tools again
    types = {block.type for block in response.content}
    if types.isdisjoint({"server_tool_use", "mcp_tool_use"}):
        attempts.append((messages, None))

    numbered = enumerate(attempts, start=1)
    for index, (retry_messages, retry_token) in numbered:
        try:
            response = send("claude-opus-4-8", retry_messages, retry_token)
            break
        except anthropic.BadRequestError:
            if index == len(attempts):
                raise
print(response.model)
```

## What you’ll notice

- **A missing flag still continues:** The code continues the response unless `fallback_has_prefill_claim` is `false`, because some [cloud platforms](build-with-claude-fallback-credit-redemption.md#cloud-platforms) can leave it out.
- **Only a 400 error steps down:** A 529 error that says redemption is temporarily unavailable keeps the token. The SDK retries it.
- **The last retry gives up the credit:** It goes through at the normal price.
- **Server tools stop the steps:** The error reaches your code, which can show the cost or ask before it runs them again.

## More on fallback credit



[Fallback credit](build-with-claude-fallback-credit.md)

Retry a refused request on another model without paying to cache the conversation twice.

[Fallback credit pricing](build-with-claude-fallback-credit-pricing.md)

What the credit takes off a retry’s bill, and where the response shows it.



[Fallback credit troubleshooting](build-with-claude-fallback-credit-troubleshooting.md)

Fixes for a missing token, a credit that didn’t apply, and each error that a retry can return.

## Reference



[Fallback credit redemption](build-with-claude-fallback-credit-redemption.md)

When a refusal has a credit token, what a retry must match, and how each mode and platform handles it.

[PreviousStream with fallback](build-with-claude-refusals-and-fallback-examples-streaming-a-response-with-server-side.md)[NextRetry batch requests](build-with-claude-refusals-and-fallback-examples-retrying-refused-batch-requests.md)
