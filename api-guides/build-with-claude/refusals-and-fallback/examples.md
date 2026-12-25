---
title: "Refusals and fallback examples"
source_url: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/examples
description: "See refusal handling and fallback in use, with a sample and its result."
updated: 2026-12-21
---

# Refusals and fallback examples

- [Retrying a refused request on another model](examples/retrying-refused-request-another-model.md): Detect a refusal in your own code, send the request to a second model, and keep the conversation there.
- [Streaming a response with server-side fallback](examples/streaming-response-server-side-fallback.md): Show text as it streams, mark the point where another model takes over, and find the model that answered.
- [Recovering from a rejected fallback credit retry](examples/recovering-rejected-fallback-credit.md): Step down through simpler retries when the API rejects a credit token, without running server tools twice.
- [Retrying refused batch requests](examples/retrying-refused-batch-requests.md): Find the refused requests in a batch’s results and send them to another model in a second batch.
- [Classifier fallback and billing for Claude Fable 5](../../../cookbook/fable-5-fallback-billing.md): Detect a refused request and fall back to another model, on the server or in the SDK.
