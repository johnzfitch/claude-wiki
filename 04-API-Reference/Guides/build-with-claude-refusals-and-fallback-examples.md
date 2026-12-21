---
title: "Refusals and fallback examples - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/examples"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:26Z"
tags: ["api"]
---

2.  [Refusals and fallback](build-with-claude-refusals-and-fallback.md)

# Refusals and fallback examples

See refusal handling and fallback in use, with a sample and its result.



[Retrying a refused request on another model](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md)

Detect a refusal in your own code, send the request to a second model, and keep the conversation there.



[Streaming a response with server-side fallback](build-with-claude-refusals-and-fallback-examples-streaming-a-response-with-server-side.md)

Show text as it streams, mark the point where another model takes over, and find the model that answered.



[Recovering from a rejected fallback credit retry](build-with-claude-refusals-and-fallback-examples-recovering-from-a-rejected-fallback.md)

Step down through simpler retries when the API rejects a credit token, without running server tools twice.



[Retrying refused batch requests](build-with-claude-refusals-and-fallback-examples-retrying-refused-batch-requests.md)

Find the refused requests in a batch’s results and send them to another model in a second batch.



[Classifier fallback and billing for Claude Fable 5](https://platform.claude.com/cookbook/fable-5-fallback-billing-guide)

Detect a refused request and fall back to another model, on the server or in the SDK.

[PreviousFallback credit](build-with-claude-fallback-credit.md)[NextRetry on another model](build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md)
