---
title: "Resumable Messages responses and streams"
source_url: https://platform.claude.com/docs/en/build-with-claude/resumption-responses
description: "Look up the fields of a paused response, the stop reasons of the last response, and the stream events."
updated: 2026-12-23
---

# Resumable Messages responses and streams

A request that enables [Resumable Messages](resumption.md) can pause with or without streaming.

Resumable Messages are in beta. This is a beta feature, provided under your agreement with Anthropic, such as the [Commercial Terms of Service](../../company/legal/commercial-terms.md), and the Beta Services section of the [Service Specific Terms](../../company/legal/service-specific-terms.md).

## Response fields

| Field | What it holds at `max_tokens` or the server timeout |
| --- | --- |
| `content` | The complete blocks. It’s empty when no block completed. |
| `incomplete_content` | A list that shows the incomplete block from its start, as an item whose type is `incomplete_` and the block’s type, such as `incomplete_text`. It’s empty when the response stops between blocks. |
| `stop_details.resumption` | `{"type": "available", "token": "..."}` when you can resume. The other types are [`unavailable`](resumption-requests.md#stops-with-no-token) and, at a refusal, [`available_on_other_model`](resumption-refusals.md#retry-on-another-model). New types can be added, so check for `available`. |

`incomplete_content` is for information only, and you can ignore it when you resume. Don’t send its items back in `messages`.

## Incomplete block types

An item of `incomplete_content` has one of these types, and new types can be added:

* `incomplete_text`
* `incomplete_thinking`
* `incomplete_connector_text`
* `incomplete_tool_use`
* `incomplete_server_tool_use`
* `incomplete_mcp_tool_use`

A `redacted_thinking` block has no such type, so `incomplete_content` is empty when the response stops inside one.

## Stop reasons

With Resumable Messages enabled, every response has `stop_details`. When it has no `available` token, check `stop_reason`:

* **A value such as `end_turn`:** The turn ends. Follow [Handle the last response](resumption.md#handle-the-last-response).
* **`tool_use`:** Add this response’s `content` to the turn’s `assistant` message. Then, follow [Client tools](resumption-special-cases.md#client-tools), because earlier responses can have tool calls too.
* **`refusal`:** Don’t run the response’s tool calls. Follow [Refusals and fallback with Resumable Messages](resumption-refusals.md).
* **`schema_enforcement_failed`:** In this rare case, discard the response, and don’t run its tool calls. See [Troubleshooting structured outputs](structured-outputs/troubleshooting.md#the-stop-reason-is-schema_enforcement_failed).
* **`model_context_window_exceeded`:** See [The response has no token](resumption-troubleshooting.md#the-response-has-no-token).
* **`max_tokens`, `server_timeout`, or `pause_turn`:** `stop_details.resumption` has another type, such as `unavailable`. See [Stops with no token](resumption-requests.md#stops-with-no-token) and [The response has no token](resumption-troubleshooting.md#the-response-has-no-token).

## Stream events

Two event fields tell you what to keep:

* **`incomplete` on `content_block_stop`:** `true` when the block is incomplete. Leave that block out of `content`. A stream doesn’t fill `incomplete_content`.
* **`replayed` on `content_block_delta`:** `true` when the paused response already returned this output.

The SDK’s streaming helpers move an incomplete block from `content` to `incomplete_content`.

The paused stream ends with these events. The token is in `message_delta`:

**Paused stream**

```sse
event: content_block_delta
data: {"type": "content_block_delta", "index": 1, "replayed": false, "delta": {"type": "text_delta", "text": "An ind"}}

event: content_block_stop
data: {"type": "content_block_stop", "index": 1, "incomplete": true}

event: message_delta
data: {"type": "message_delta", "delta": {"stop_reason": "max_tokens", "stop_sequence": null, "stop_details": {"type": "max_tokens", "resumption": {"type": "available", "token": "Er0BCkYIBxgC..."}}}, "usage": {"output_tokens": 32768}}

event: message_stop
data: {"type": "message_stop"}
```

The stream of the resuming request sends the incomplete block again from its start:

**Stream of the resuming request**

```sse
event: content_block_start
data: {"type": "content_block_start", "index": 0, "content_block": {"type": "text", "text": ""}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "replayed": true, "delta": {"type": "text_delta", "text": "An ind"}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "replayed": false, "delta": {"type": "text_delta", "text": "ex speeds up"}}
```

Each response starts at `index` 0, so build each response’s blocks separately, from every delta. In your display, skip a replayed delta if you already showed that output.

## More on Resumable Messages

- [Resumable Messages](resumption.md): Decide whether to use Resumable Messages, and resume a turn.
- [Resumable Messages pricing](resumption-pricing.md): See how the requests of a turn are billed.
- [Resumable Messages troubleshooting](resumption-troubleshooting.md): Continue a turn that has no token, or fix a request that fails.

## More reference

- [Resumable Messages requests and limits](resumption-requests.md): Fields that can change, token lifetime and size, and stops with no token.
- [Resumable Messages with other features](resumption-special-cases.md): Rules for the SDK, tools, message threads, and the Message Batches API.
- [Refusals and fallback with Resumable Messages](resumption-refusals.md): How another model takes over a refused turn.

## Availability

- **Status:** beta (beta header `resumption-2026-10-08`)
- **Platforms:** Claude API (beta), Claude Platform on AWS (beta), Claude Models on Google Cloud (Anthropic managed) (beta), Claude Models on Google Cloud (Google managed) (beta), Microsoft Foundry (beta), Amazon Bedrock (beta), Amazon Bedrock (bedrock-runtime) (beta)
  - Amazon Bedrock (beta): Not available in AWS GovCloud.
  - Amazon Bedrock (bedrock-runtime) (beta): Through InvokeModel only (not Converse). Not available in AWS GovCloud.
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`, `claude-opus-4-8`
