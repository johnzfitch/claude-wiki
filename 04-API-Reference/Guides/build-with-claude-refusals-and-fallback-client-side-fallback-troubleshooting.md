---
title: "Client-side fallback troubleshooting - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/client-side-fallback/troubleshooting"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:02Z"
tags: ["api", "cli", "sdk"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)
3.  [Client-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md)

# Client-side fallback troubleshooting

Fixes for refusals that the middleware didn’t retry and for errors on the retry.

Feature  
- [Client-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md)

Feature of  
- [Classifier refusals](build-with-claude-refusals-and-fallback.md)

Status  
Beta

Models  
- All latest models
- [Some other models](build-with-claude-refusals-and-fallback-client-side-fallback.md#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

[Availability details](build-with-claude-refusals-and-fallback-client-side-fallback.md#feature-availability)[Details](build-with-claude-refusals-and-fallback-client-side-fallback.md#feature-availability)

## The middleware never retries

Call the beta Messages method, such as `client.beta.messages.create`. Calls outside the beta namespace pass through untouched. An empty fallback list also turns the middleware off.

## A stream ended in a refusal, with fallback models left

Retry the request without streaming or handle the refusal yourself. In a stream, the middleware needs a credit token to continue, and some refusals have none. [Client-side fallback reference](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md#streaming) lists the cases for each SDK.

## Every turn goes to the first model again

Pass the same state object with each request of the conversation. Without it, nothing records which model answered.

## The SDK says that `fallbacks` isn’t supported with the middleware

Remove `fallbacks` from the request or send it from a client with no middleware. The two do the same job, so the SDK raises an error before it sends the request.

## The retry fails with a 400 error

On the fallback entry, give the field that the error names another value, or `null` to remove it. The retry sends your original settings, and the fallback model might not accept them. `speed: "fast"` is a common cause, and [Fallback with fast mode](build-with-claude-refusals-and-fallback-reference-fast-mode.md#client-side-fallback) has the fix. For `thread_fingerprint_mismatch`, follow [Message threads](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md#message-threads) in Client-side fallback reference.

## An entry’s settings are ignored in a stream

Set the value on the request or turn off streaming for it. The TypeScript, C#, Java, and Ruby SDKs apply only `model` and `speed` from an entry in a stream.

## The SDK says that the state’s index is out of bounds

Use a separate state for each client. The state was shared with a middleware that has a longer list.

## Debugging tips

- **Read the response:** `model` and the `fallback` blocks show which models ran.
- **Read the usage:** To [check that the credit applied](build-with-claude-fallback-credit.md#check-that-the-credit-applied), read `usage.fallback_credit` on a non-streaming response.
- **Log each attempt:** [SDK middleware](../Other/cli-sdks-libraries-middleware.md) that’s registered after this one sees every request.

## More on client-side fallback



[Client-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md)

Have the SDK retry a refused request on the models that you list.

## Reference



[Client-side fallback reference](build-with-claude-refusals-and-fallback-client-side-fallback-reference.md)

The middleware’s names and options in each SDK, its retry rules, and how it differs by language.
