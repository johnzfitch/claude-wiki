---
title: "Resumable Messages requests and limits"
source_url: https://platform.claude.com/docs/en/build-with-claude/resumption-requests
description: "Look up what a resuming request can change, the limits of a token, the server timeout, and the stops that have no token."
updated: 2026-12-23
---

# Resumable Messages requests and limits

These rules apply to a request that enables [Resumable Messages](resumption.md). They replace the steps on other features’ pages for the same stop.

Resumable Messages are in beta. This is a beta feature, provided under your agreement with Anthropic, such as the [Commercial Terms of Service](../../company/legal/commercial-terms.md), and the Beta Services section of the [Service Specific Terms](../../company/legal/service-specific-terms.md).

## Fields that can change

Apart from the appended blocks and the token, a resuming request can change only these fields:

* `max_tokens`, `stream`, [`server_timeout_minutes`](#server-timeout), `service_tier`, and `thread`
* `cache_control`, apart from the top-level value on a thread continue request
* The [`thinking.block_binding` setting](preserved-thinking/prefix-checks.md#set-prefix_mismatch_behavior)
* The authorization tokens in `mcp_servers`

Keep every other field, the beta headers, the [user profile](../manage-claude/user-profiles.md), and the complete blocks the same. The exceptions are the latest `container` ID and the changes that [Resumable Messages with other features](resumption-special-cases.md) and [Refusals and fallback with Resumable Messages](resumption-refusals.md) describe.

Keep the JSON keys in `tools` and `output_config` in the same order too. Some JSON libraries and databases reorder keys, and the request can then return `resumption_request_changed`.

A change to a field such as `thinking.block_binding` can change the blocks that Claude sees. If it does, and the token is from a stop at `max_tokens` or the server timeout, the request returns `resumption_request_changed`.

## Token lifetime, scope, and size

* **Lifetime:** A resumption token expires 24 hours after the response that returned it. An [`available_on_other_model` token](resumption-refusals.md#retry-on-another-model) expires after 5 minutes.
* **Scope:** Only the organization and workspace that received a token can use it. An `available_on_other_model` token is also bound to the platform.
* **Size:** A token grows with the incomplete block and counts toward the [request size limit](../../api-reference/overview.md#request-size-limits). Don’t store it in a column or header with a size limit.

## Server timeout

The server timeout is how long the API works on one request. It’s 60 minutes by default. To shorten it, send the beta header and set the top-level `server_timeout_minutes` field to an integer from 15 to 60.

With Resumable Messages enabled, a request that reaches the server timeout ends in a 200 response with `stop_reason: "server_timeout"`, sometimes earlier than the value. If it has a token, resume it as you resume a `max_tokens` stop. The request ends in a [`timeout_error` response](../../api-reference/errors.md#http-errors) only when it has no new output or the API can’t stop it cleanly.

## Stops with no token

At `max_tokens`, `server_timeout`, or `pause_turn`, a stop with no token has `stop_details.resumption` of type `unavailable`. These requests can pause only directly after a server tool call or result:

* Requests to a [model that can’t continue an incomplete block](resumption.md#availability)
* Requests with a [strict tool](../agents-and-tools/tool-use/strict-tool-use.md)
* Requests with an [output format](structured-outputs.md)
* Some requests with `stop_sequences`

A [compaction request](compaction-on-demand.md) never gets a token. Neither does a response whose resuming request wouldn’t fit in the request size limit or the context window. A short response might not get a token. Other conditions can also prevent a token.

To continue such a turn, see [The response has no token](resumption-troubleshooting.md#the-response-has-no-token).

## Cloud platforms

On a [cloud platform that supports Resumable Messages](resumption.md#availability), send the beta header as [Beta features on other platforms](../../api-reference/beta-headers.md#beta-features-on-other-platforms) describes. The token counts toward the platform’s [request size limit](../../api-reference/overview.md#request-size-limits).

### Amazon Bedrock (`bedrock-mantle` and `bedrock-runtime`)

* The AWS account takes the place of the organization and the workspace in the [token’s scope](#token-lifetime-scope-and-size).
* On [Amazon Bedrock (`bedrock-runtime`)](claude-on-amazon-bedrock-legacy.md), use the InvokeModel API, with or without streaming, and not the Converse API.
* A request in an Amazon Bedrock batch inference job doesn’t get a resumption token and can’t send one.
* [Message threads](message-threads.md) are not available, with or without Resumable Messages.

### Claude Models on Google Cloud (Anthropic managed)

* A request can end after 30 minutes, which is before the default server timeout, and then has no resumption token.
* Set `server_timeout_minutes` to a value from 15 to 29 so that the turn can pause first.

### Claude Models on Google Cloud (Google managed)

* [Use streaming](streaming.md) for the first request and every resuming request. Otherwise, you might not be able to resume the turn.
* Put `resumption` after `messages` in every request body. Otherwise, a resuming request can miss the prompt cache and cost more.
* The Google Cloud project takes the place of the organization and the workspace in the [token’s scope](#token-lifetime-scope-and-size).
* A request in a Google Cloud batch prediction job doesn’t get a resumption token and can’t send one.
* [Message threads](message-threads.md) are not available, with or without Resumable Messages.

## More on Resumable Messages

- [Resumable Messages](resumption.md): Decide whether to use Resumable Messages, and resume a turn.
- [Resumable Messages pricing](resumption-pricing.md): See how the requests of a turn are billed.
- [Resumable Messages troubleshooting](resumption-troubleshooting.md): Continue a turn that has no token, or fix a request that fails.

## More reference

- [Resumable Messages responses and streams](resumption-responses.md): Response fields, stop reasons, and stream events.
- [Resumable Messages with other features](resumption-special-cases.md): Rules for the SDK, tools, message threads, and the Message Batches API.
- [Refusals and fallback with Resumable Messages](resumption-refusals.md): How another model takes over a refused turn.

## Availability

- **Status:** beta (beta header `resumption-2026-10-08`)
- **Platforms:** Claude API (beta), Claude Platform on AWS (beta), Claude Models on Google Cloud (Anthropic managed) (beta), Claude Models on Google Cloud (Google managed) (beta), Microsoft Foundry (beta), Amazon Bedrock (beta), Amazon Bedrock (bedrock-runtime) (beta)
  - Amazon Bedrock (beta): Not available in AWS GovCloud.
  - Amazon Bedrock (bedrock-runtime) (beta): Through InvokeModel only (not Converse). Not available in AWS GovCloud.
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`, `claude-opus-4-8`
