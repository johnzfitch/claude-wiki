---
title: "SDK middleware - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/cli-sdks-libraries/middleware"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:06Z"
tags: ["api", "cli", "sdk"]
---

2.  [SDKs](cli-sdks-libraries-overview.md)

# SDK middleware

Intercept and modify the SDK’s requests and responses.

Your app

Middleware

API

Before requestAfter response

Models  
- All models

APIs  
- Messages API
- Managed AgentsBeta

Platforms  
- All platforms

[Availability details](#feature-availability)[Details](#feature-availability)

The Anthropic SDK provides a middleware (or interceptor) hook. The hook runs your code before the HTTP client sends a request and after the HTTP client receives the response. Use middleware for cross-cutting concerns such as logging, custom retries, request annotation, and a [fallback model](#built-in-middleware) for declined requests.

Each middleware can inspect or replace the request on the way out and the response on the way back.

Middleware runs on each attempt to send a request, so each of the SDK’s automatic retries passes through every middleware again. As a result, middleware that logs or times a request does so once for each attempt.

## Registering middleware

You can write each middleware as a function. The function’s parameters include the outgoing request and the next handler. The next handler is the next middleware. For the last middleware, the next handler sends the request with the HTTP client.

Call `call_next(request)` to forward the request to the next handler. Return that call’s response or a replacement for it. Anything before that call runs on the way out; anything after that call runs on the way back.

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
from typing import Any

from anthropic import Anthropic, APIRequest, APIResponse, CallNext


def logging_middleware(request: APIRequest, call_next: CallNext) -> APIResponse[Any]:
    # Before the request
    print(f"-> {request.method} {request.url}")

    # Forward the request to the next handler
    response = call_next(request)

    # After the request
    print(f"<- {response.status_code}")

    return response


# AsyncAnthropic accepts only async middleware. Declare the function with async def,
# await call_next(request), and use the AsyncCallNext and AsyncAPIResponse types.
client = Anthropic(middleware=[logging_middleware])
```

To register more than one middleware, pass all the middleware when you create the client (for example, `middleware=[first, second]`).

### Adding middleware for one request

You can add middleware to one request without changing the client. In this example, the client has a logging middleware. One request also runs a timing middleware, and other requests run only the logging middleware.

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
client = Anthropic(middleware=[logging_middleware])

# with_middleware() returns a copy of the client. To add more than one middleware,
# pass each as its own argument: with_middleware(first, second).
# In the copy, the client's middleware comes first, and the added middleware comes last.
# The copy shares the client's HTTP client, so don't close the copy.
message = client.with_middleware(timing_middleware).messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
)
```

## Middleware ordering

Middleware runs in the order in which you register it, and each middleware wraps the next middleware. The first middleware’s “before” code runs first, and that middleware’s “after” code runs last.

For example, register a logging middleware first and a timing middleware second. The logging middleware wraps the timing middleware, and the code runs in this order:

1.  The logging middleware’s “before” code.
2.  The timing middleware’s “before” code.
3.  The timing middleware’s “after” code.
4.  The logging middleware’s “after” code.

When you add middleware for one request, every SDK except the C# SDK puts the added middleware after the client’s middleware. As a result, the client’s middleware wraps the added middleware. In the C# SDK, you set a whole new list of handlers for that request. The handlers run in the order of that list. In the example under [Adding middleware for one request](#adding-middleware-for-one-request), the logging middleware wraps the timing middleware. The code runs in the order of steps 1 to 4.

## Replacing the HTTP client

You can replace the HTTP client by setting `http_client` when you create the client unless you use the Ruby SDK. In the Ruby SDK, `Anthropic::Client.new` takes a `proxy` option.

The [Python SDK](cli-sdks-libraries-sdks-python.md#configuring-the-http-client), [TypeScript SDK](cli-sdks-libraries-sdks-typescript.md#customizing-the-fetch-client), and [Java SDK](cli-sdks-libraries-sdks-java.md#http-client-customization) pages give the details for those SDKs.

A custom HTTP client doesn’t bypass middleware. A request reaches the HTTP client after all middleware has run its “before” code.

## Built-in middleware

The SDK includes a refusal-fallback middleware. When Claude declines a request sent through `client.beta.messages` (`stop_reason: "refusal"`), this middleware automatically sends the request again to a fallback model. That second request passes through only the middleware registered after the refusal-fallback middleware. On a streaming request, the refusal-fallback middleware can return a refusal to your code without sending the request again, even when a fallback model remains. The refusal-fallback middleware runs only if you register it.

[Refusals and fallback](../Guides/build-with-claude-refusals-and-fallback.md) lists the models whose safety classifiers can decline requests. [Client-side fallback](../Guides/build-with-claude-refusals-and-fallback-client-side-fallback.md) covers setup and gives examples for each language.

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

APIs  
- Messages API
- Managed AgentsBeta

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

[PreviousSDKs](cli-sdks-libraries-overview.md)[NextPython](cli-sdks-libraries-sdks-python.md)
