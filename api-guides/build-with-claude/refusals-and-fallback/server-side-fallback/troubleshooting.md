---
title: "Server-side fallback troubleshooting"
source_url: https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback/troubleshooting
description: "Fixes for requests that didn't fall back, responses from an unexpected model, and errors on the fallbacks field."
updated: 2026-12-21
---

# Server-side fallback troubleshooting

## The response is still a refusal

Read `stop_details` and `usage.iterations` to find the cause, most likely first:

* **A `fallback_message` entry is present:** A fallback model ran and declined too. Rephrase the request.
* **`recommended_model` names a model:** That model was rate limited or overloaded. Send the request to it directly or raise its [rate limits](../../../../api-reference/rate-limits.md).
* **The request set `"default"`:** The category has no recommended model that you can access. For `reasoning_extraction`, change the prompt.
* **The category isn’t retried:** On Claude Opus 5.6 and Claude Sonnet 5.6, server-side fallback never retries a `general_harms` or `reasoning_extraction` refusal, even when you name fallback models. For `reasoning_extraction`, [change the prompt](../reference/categories.md#reasoning-extraction) instead.
* **The request is on a message thread:** The API [might skip a fallback model](../../message-threads.md#use-fallbacks-with-a-thread). To fall back to a skipped model, send the full conversation without a thread.
* **The request has a schema:** [Structured outputs and strict tool use](responses.md#structured-outputs-and-strict-tool-use) in Server-side fallback responses lists the cases that get no fallback.
* **A tool call was streaming:** A refusal while a tool-use block is open in a stream isn’t retried. Retry it yourself and redeem the [fallback credit](../../fallback-credit.md).

## The fallback model answers, and there’s no `fallback` block

Identify the turn by its `fallback_message` entry. [Sticky routing](responses.md#sticky-routing) sent it straight to the fallback model, so no model declined.

## The stream names the wrong model

Read the model from the last `fallback` block’s `to.model`. After a fallback partway through a stream, `message_start` has already named the requested model.

## The fallback answer ignored my effort or thinking setting

Set the field on the `fallbacks` entry. A value that the fallback model doesn’t support falls to that model’s default, with no error. [Settings for each attempt](requests.md#settings-for-each-attempt) has the order.

## A rate limit or overload error came back

Retry it as [Retries](../../../../api-reference/errors.md#retries) describes. Only a refusal from a safety classifier triggers a fallback.

## Errors

These are 400 `invalid_request_error` responses.

### Beta is missing

```text
fallbacks: Extra inputs are not permitted
```

* The request has no accepted `server-side-fallback` beta. Send `server-side-fallback-2026-07-01`.
* The platform doesn’t take the field. Use [client-side fallback](../client-side-fallback.md).

### Model isn’t a permitted fallback

```text
'{entry}' is not a valid fallback target for '{model}'. See this model's `allowed_fallback_models` on GET /v1/models/{model}.
```

The entry names a model outside the requested model’s list, the requested model itself, or a model that you can’t access. Name one of the [permitted fallback models](../reference/fallback-models.md#permitted-fallback-models).

### Model has no fallback models

```text
'{model}' does not support the `fallbacks` parameter.
```

The request lists fallback models for a model that has none, such as Claude Haiku 5.5. Remove `fallbacks` and retry in your client.

### Model is listed twice

```text
`fallbacks[{index}].model` '{entry}' duplicates an earlier entry in the fallback chain.
```

Two entries resolve to the same model. Remove one of them.

### List is too long

```text
fallbacks: List should have at most 3 items after validation, not {count}
```

The list has more than three entries. Keep three or fewer.

### Value isn’t a list

```text
fallbacks: Input should be a valid array
```

* The request sets `"default"` with `server-side-fallback-2026-06-01`. Send `server-side-fallback-2026-07-01` or use a list.
* The value is another string. Send `"default"` or a list of entries.

### Entry has an unsupported field

```text
fallbacks.{index}: '{field}' is not a supported field. Supported: model, max_tokens, output_config, speed, thinking.
```

An entry sets a field that only the request can set. Remove it from the entry.

### Entry sets `between_tools`

```text
fallbacks.{index}.thinking: `thinking.type` "between_tools" cannot be set on a fallback entry; set it on the top-level `thinking` instead
```

An entry’s own `thinking` has the type `between_tools`. Set it on the request or give the entry another type.

### Override isn’t valid

```text
the effective fallback request for '{entry}' is invalid with `fallbacks[].{field}` overridden: {reason}
```

The request, with the entry’s settings applied, isn’t valid for that model. Change the entry’s field as `{reason}` says.

### Batch request

```text
requests[{index}] (custom_id='{custom_id}'): The `fallbacks` parameter is not supported for batch requests.
```

A request in the batch sets `fallbacks`, so the whole batch is rejected. Remove the field and follow [Retrying refused batch requests](../examples/retrying-refused-batch-requests.md).

### Microsoft Foundry request

```text
The `fallbacks` parameter is not supported for Azure AI Foundry requests.
```

Server-side fallback is not available on Microsoft Foundry. The message uses another name for it. Use [client-side fallback](../client-side-fallback.md) or your own retry.

### Fallback block isn’t accepted

```text
messages.{i}.content.{j}: Input tag 'fallback' found using 'type' does not match any of the expected tags: {tags}
```

The history has a `fallback` block, and the request has no `server-side-fallback` beta. Keep the beta on every request of the conversation.

## Debugging tips

* **Read the attempts:** `usage.iterations` lists each model that ran, in order. The `fallback` blocks give the category of each refusal.
* **Check the list:** Retrieve the model with the beta to see its `allowed_fallback_models`.
* **Ask for help:** Send support the [request ID](../../../../api-reference/errors.md#request-id) and the response’s `stop_details`.

## More on server-side fallback

- [Server-side fallback](../server-side-fallback.md): Have the API retry a refused request on another model and return one response.
- [Server-side fallback pricing](pricing.md): How each attempt of a request is billed, and where the response reports it.

## Reference

- [Server-side fallback requests](requests.md): The rules for the fallbacks field, how each attempt’s settings resolve, and how it works with other features.
- [Server-side fallback responses](responses.md): What a response holds after a fallback, with and without streaming, and what to send back on the next turn.

## Examples

- [Streaming a response with server-side fallback](../examples/streaming-response-server-side-fallback.md): Show text as it streams, mark the point where another model takes over, and find the model that answered.

## Availability

- **Status:** beta (beta header `server-side-fallback-2026-07-01`)
- **Platforms:** Claude API (beta), Claude Models on Google Cloud (Anthropic managed) (beta)
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`
