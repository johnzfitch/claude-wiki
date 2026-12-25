---
title: "Dreams (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/dreams
description: "Archive a Dream, Cancel a Dream, Create a Dream, List Dreams, Get a Dream"
---

# Dreams (Beta)

## Create a Dream

**POST** `/v1/dreams`

Start an asynchronous job that uses past sessions to produce a reorganized version of a memory store and get back the dream to poll for the result.

By default the dream writes its result to a new memory store and doesn't change the input memory store. The response has `status` set to `pending` and an empty `outputs` array. Poll the dream until `status` is `completed`, `failed`, or `canceled`.

See the [Dreams guide](../../api-guides/managed-agents/dreams.md#create-a-dream) to learn more about creating dreams.

[Parameters, response and examples](dreams/create.md)

## List Dreams

**GET** `/v1/dreams`

List the dreams in the workspace, newest first.

Archived dreams are left out unless `include_archived` is `true`.

See the [Dreams guide](../../api-guides/managed-agents/dreams.md#list-dreams) for how to page through dreams.

[Parameters, response and examples](dreams/list.md)

## Get a Dream

**GET** `/v1/dreams/{dream_id}`

Get a dream by ID to check its status, output memory store, and token usage.

Archived dreams are returned too.

See the [Dreams guide](../../api-guides/managed-agents/dreams.md#track-progress) for how to poll a dream and what each status means.

[Parameters, response and examples](dreams/retrieve.md)

## Cancel a Dream

**POST** `/v1/dreams/{dream_id}/cancel`

Stop a `pending` or `running` dream.

The response shows `status` as `canceled`, unless the dream reached `completed` or `failed` first. `usage` can keep changing after the response. Canceling a `canceled` dream returns it unchanged. Canceling a `completed` or `failed` dream returns a 400 error.

See the [Dreams guide](../../api-guides/managed-agents/dreams.md#cancel-a-dream) to learn more about canceling dreams.

[Parameters, response and examples](dreams/cancel.md)

## Archive a Dream

**POST** `/v1/dreams/{dream_id}/archive`

Hide a `completed`, `failed`, or `canceled` dream from the default list of dreams.

Archiving a `pending` or `running` dream returns a 400 error, so cancel it first. Archiving an archived dream returns it unchanged. An archived dream can still be fetched by ID. Archiving can't be undone.

See the [Dreams guide](../../api-guides/managed-agents/dreams.md#archive-a-dream) to learn more about archiving dreams.

[Parameters, response and examples](dreams/archive.md)

## Domain types

### Beta Dream

- `BetaDream object`

  An asynchronous job that reads a memory store and past sessions, then writes a reorganized version of that memory store.

  By default the dream writes its result to a new memory store and doesn't change the input memory store. With `output_behavior` set to `update_existing`, it writes its result into the input memory store instead.

  The Dreams API is in research preview: the request and response shapes are volatile and may change without the deprecation period that applies to stable endpoints.

  See the [Dreams guide](../../api-guides/managed-agents/dreams.md#how-it-works) for what a dream reads and produces.

  - `type: "dream"`
  - `id: string`

    The unique ID of the dream (`drm_...`).

  - `archived_at: string or null`

    When the dream was archived, in RFC 3339, or `null` if it hasn't been archived.

    format: date-time

  - `created_at: string`

    When the dream was created, in RFC 3339.

    Lists of dreams are sorted by this time, newest first.

    format: date-time

  - `ended_at: string or null`

    When the dream reached `completed`, `failed`, or `canceled`, in RFC 3339, or `null` if it is still `pending` or `running`.

    format: date-time

  - `error: BetaDreamErrorObject or null`

    Why the dream failed, or `null` if `status` isn't `failed`.

    - `type: string`

      A code for why the dream failed, such as `timeout` or `internal_error`.

      The [Dreams guide](../../api-guides/managed-agents/dreams.md#errors) lists common error codes and when they occur.

    - `message: string`

      A human-readable explanation of why the dream failed.

  - `inputs: array of BetaDreamInput`

    The sources that the dream reads, from the request that created it.

    - `BetaDreamMemoryStoreInput object`

      The memory store that a dream reads, given as an entry in `inputs`.

      With `output_behavior` set to `update_existing`, the dream writes its result into this memory store. Otherwise the dream doesn't change it.

      - `type: "memory_store"`
      - `memory_store_id: string`

        The ID of the memory store for the dream to read (`memstore_...`).

        The memory store must be in the same workspace as the dream and must not be archived.

        minLength: 1

    - `BetaDreamSessionsInput object`

      The sessions that a dream reads, given as an entry in `inputs`.

      - `type: "sessions"`
      - `session_ids: array of string`

        The IDs of the sessions whose transcripts the dream reads (`sesn_...`).

        Give 1 to 100 IDs, with no duplicates. Each session must be in the same workspace as the dream. Responses list the IDs in sorted order.

  - `instructions: string or null`

    The guidance given when the dream was created, or `null` if none was given.

  - `model: BetaDreamModelConfig`

    The model that runs a dream, from the request that created it.

    The dream uses this model for all of its work. The response always gives the model as an object, even if the request gave only a model ID.

    - `id: string`

      The ID of the model that runs the dream, as given in the request that created it.

      minLength: 1, maxLength: 256

    - `speed: optional "standard" or "fast"`

      How fast the model generates output for the dream. Always `standard`.

      - `"standard"`
      - `"fast"`
  - `output_behavior: BetaOutputBehavior`

    Where the dream writes its result, as set in the request that created the dream. If that request left out `output_behavior`, the dream used the `create_new` behavior.

    - `BetaOutputBehaviorCreateNew object`

      Write the result to a new memory store that starts as a copy of the input memory store. This is the default.

      The new memory store is in the same workspace as the dream. The dream doesn't change the input memory store.

      - `type: "create_new"`
    - `BetaOutputBehaviorUpdateExisting object`

      Write the result into the input memory store instead of a new memory store.

      The credential must be allowed to write memory stores, or the request returns a 403 error. While another `update_existing` dream on the same memory store hasn't fully stopped, the request returns a 409 error.

      - `type: "update_existing"`
      - `memory_store_id: string`

        The ID of the memory store for the dream to write its result to (`memstore_...`). It must be the memory store in the `memory_store` entry of `inputs`.

        minLength: 1

  - `outputs: array of BetaDreamOutput`

    The memory store that holds the dream's result, as a one-item array, or an empty array until the dream records that memory store.

    The array is empty while the dream is `pending` and for a short time after it starts `running`. It can stay empty if the dream fails or is canceled before then. The memory store holds the complete result only once `status` is `completed`.

    See the [Dreams guide](../../api-guides/managed-agents/dreams.md#use-the-output) for how to review and use the result.

    - `type: "memory_store"`
    - `memory_store_id: string`

      The ID of the memory store that the dream writes its result to (`memstore_...`).

      With `output_behavior` set to `create_new`, this is a new memory store. With `update_existing`, it is the input memory store.

  - `session_id: string or null`

    The ID of the session that runs the dream (`sesn_...`), or `null` if that session hasn't started.

    Stream that session's events to follow what the dream reads and writes.

    See the [Dreams guide](../../api-guides/managed-agents/dreams.md#watch-the-pipeline-run) for how to watch a running dream.

  - `status: BetaDreamStatus`

    Where a dream is in its lifecycle.

    `completed`, `failed`, and `canceled` are final: once a dream has one of these statuses, its status doesn't change again.

    See the [Dreams guide](../../api-guides/managed-agents/dreams.md#lifecycle) for what each status means.

    - `"pending"`

      The dream is waiting to start and hasn't read its inputs yet.

      `outputs` is empty and every `usage` count is zero.

    - `"running"`

      The dream is reading its inputs and writing its result.

      `usage` updates while the dream has this status.

    - `"completed"`

      The dream finished and its output memory store holds the complete result.

    - `"failed"`

      The dream stopped with an error, which `error` describes.

      If `outputs` references a memory store, that memory store keeps what the dream wrote before it stopped.

    - `"canceled"`

      A cancel request stopped the dream before it reached `completed` or `failed`.

      If `outputs` references a memory store, that memory store keeps what the dream wrote. `usage` can keep changing after the cancel.

  - `usage: BetaDreamUsage`

    The dream's token counts, which stop changing once its `status` is `completed` or `failed`. After a cancel, they can keep changing.

    - `cache_creation_input_tokens: number`

      The dream's input tokens that were written to the prompt cache, for both the 5-minute and 1-hour cache durations.

      format: int32

    - `cache_read_input_tokens: number`

      The dream's input tokens that were read from the prompt cache.

      format: int32

    - `input_tokens: number`

      The dream's input tokens that weren't read from or written to the prompt cache.

      format: int32

    - `output_tokens: number`

      The tokens that the model generated for the dream.

      format: int32

### Beta Dream Error Object

- `BetaDreamErrorObject object`

  Failure detail for a Dream whose `status` is `failed`.

  - `type: string`

    A code for why the dream failed, such as `timeout` or `internal_error`.

    The [Dreams guide](../../api-guides/managed-agents/dreams.md#errors) lists common error codes and when they occur.

  - `message: string`

    A human-readable explanation of why the dream failed.

### Beta Dream Input

- `BetaDreamInput = BetaDreamMemoryStoreInput or BetaDreamSessionsInput`

  A source that a dream reads, such as a memory store or a set of sessions.

  - `BetaDreamMemoryStoreInput object`, described above
  - `BetaDreamSessionsInput object`, described above

### Beta Dream Memory Store Input

- `BetaDreamMemoryStoreInput object`, described above

### Beta Dream Memory Store Output

- `BetaDreamMemoryStoreOutput object`

  The memory store that holds a dream's result, as an entry in `outputs`.

  - `type: "memory_store"`
  - `memory_store_id: string`

    The ID of the memory store that the dream writes its result to (`memstore_...`).

    With `output_behavior` set to `create_new`, this is a new memory store. With `update_existing`, it is the input memory store.

### Beta Dream Model Config

- `BetaDreamModelConfig object`

  The model that runs a dream, from the request that created it.

  The dream uses this model for all of its work. The response always gives the model as an object, even if the request gave only a model ID.

  - `id: string`

    The ID of the model that runs the dream, as given in the request that created it.

    minLength: 1, maxLength: 256

  - `speed: optional "standard" or "fast"`

    How fast the model generates output for the dream. Always `standard`.

    - `"standard"`
    - `"fast"`

### Beta Dream Model Config Param

- `BetaDreamModelConfigParam object`

  The object form of `model` in a request to create a dream.

  - `id: string`

    The ID of the model to run the dream with.

    The ID can be 1 to 256 characters long.

    The [Availability section of the Dreams guide](../../api-guides/managed-agents/dreams.md#availability) lists the supported models.

    minLength: 1, maxLength: 256

  - `speed: optional "standard" or "fast" or null`

    How fast the model generates output for the dream. Defaults to `standard`.

    Dreams accept only `standard`.

    - `"standard"`
    - `"fast"`

### Beta Dream Output

- `BetaDreamOutput object`

  An entry in a dream's `outputs` that references the memory store holding its result.

  - `type: "memory_store"`
  - `memory_store_id: string`

    The ID of the memory store that the dream writes its result to (`memstore_...`).

    With `output_behavior` set to `create_new`, this is a new memory store. With `update_existing`, it is the input memory store.

### Beta Dream Sessions Input

- `BetaDreamSessionsInput object`, described above

### Beta Dream Status

- `BetaDreamStatus = "pending" or "running" or "completed" or 2 more`

  Where a dream is in its lifecycle.

  `completed`, `failed`, and `canceled` are final: once a dream has one of these statuses, its status doesn't change again.

  See the [Dreams guide](../../api-guides/managed-agents/dreams.md#lifecycle) for what each status means.

  - `"pending"`

    The dream is waiting to start and hasn't read its inputs yet.

    `outputs` is empty and every `usage` count is zero.

  - `"running"`

    The dream is reading its inputs and writing its result.

    `usage` updates while the dream has this status.

  - `"completed"`

    The dream finished and its output memory store holds the complete result.

  - `"failed"`

    The dream stopped with an error, which `error` describes.

    If `outputs` references a memory store, that memory store keeps what the dream wrote before it stopped.

  - `"canceled"`

    A cancel request stopped the dream before it reached `completed` or `failed`.

    If `outputs` references a memory store, that memory store keeps what the dream wrote. `usage` can keep changing after the cancel.

### Beta Dream Usage

- `BetaDreamUsage object`

  The tokens that a dream has used so far.

  The counts are zero while the dream is `pending` and update while it is `running`. They can keep changing after a cancel.

  See the [Dreams guide](../../api-guides/managed-agents/dreams.md#billing) for how dreams are billed. See the [prompt caching guide](../../api-guides/build-with-claude/prompt-caching.md#tracking-cache-performance) for how the input token counts add up.

  - `cache_creation_input_tokens: number`

    The dream's input tokens that were written to the prompt cache, for both the 5-minute and 1-hour cache durations.

    format: int32

  - `cache_read_input_tokens: number`

    The dream's input tokens that were read from the prompt cache.

    format: int32

  - `input_tokens: number`

    The dream's input tokens that weren't read from or written to the prompt cache.

    format: int32

  - `output_tokens: number`

    The tokens that the model generated for the dream.

    format: int32

### Beta Dreaming Error Object

- `BetaDreamingErrorObject = BetaInvalidRequestErrorObject or BetaAuthenticationErrorObject or BetaBillingErrorObject or 7 more`
  - `BetaInvalidRequestErrorObject object`
    - `type: "invalid_request_error"`

      The broad category of the error.

      default: invalid_request_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Invalid request

  - `BetaAuthenticationErrorObject object`
    - `type: "authentication_error"`

      The broad category of the error.

      default: authentication_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Authentication error

  - `BetaBillingErrorObject object`
    - `type: "billing_error"`

      The broad category of the error.

      default: billing_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Billing error

  - `BetaPermissionErrorObject object`
    - `type: "permission_error"`

      The broad category of the error.

      default: permission_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Permission denied

  - `BetaNotFoundErrorObject object`
    - `type: "not_found_error"`

      The broad category of the error.

      default: not_found_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Not found

  - `BetaRateLimitErrorObject object`
    - `type: "rate_limit_error"`

      The broad category of the error.

      default: rate_limit_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Rate limited

  - `BetaGatewayTimeoutErrorObject object`
    - `type: "timeout_error"`

      The broad category of the error.

      default: timeout_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Request timeout

  - `BetaAPIErrorObject object`
    - `type: "api_error"`

      The broad category of the error.

      default: api_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Internal server error

  - `BetaOverloadedErrorObject object`
    - `type: "overloaded_error"`

      The broad category of the error.

      default: overloaded_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Overloaded

  - `BetaTargetStoreHeldErrorObject object`

    Returned with status 409 when a request to create a dream sets `output_behavior` to `update_existing` and another dream that writes into the same memory store hasn't fully stopped.

    The other dream is `pending` or `running`, or it has just stopped and is still finishing its last writes. `message` gives the ID of the other dream when the server can identify it. If that dream has already reached `completed`, `failed`, or `canceled`, retry after a short wait. Otherwise, wait for the other dream to end or cancel it, then retry. The response sets the `x-should-retry` header to `false`.

    - `type: "conflict_error"`
    - `message: optional string`

### Beta Output Behavior

- `BetaOutputBehavior = BetaOutputBehaviorCreateNew or BetaOutputBehaviorUpdateExisting`

  Which memory store a dream writes its result to. Defaults to `create_new` when left out of a create request.

  - `BetaOutputBehaviorCreateNew object`

    Write the result to a new memory store that starts as a copy of the input memory store. This is the default.

    The new memory store is in the same workspace as the dream. The dream doesn't change the input memory store.

    - `type: "create_new"`
  - `BetaOutputBehaviorUpdateExisting object`, described above

### Beta Output Behavior Create New

- `BetaOutputBehaviorCreateNew object`

  Write the result to a new memory store that starts as a copy of the input memory store. This is the default.

  The new memory store is in the same workspace as the dream. The dream doesn't change the input memory store.

  - `type: "create_new"`

### Beta Output Behavior Update Existing

- `BetaOutputBehaviorUpdateExisting object`, described above

### Beta Target Store Held Error Object

- `BetaTargetStoreHeldErrorObject object`

  Returned with status 409 when a request to create a dream sets `output_behavior` to `update_existing` and another dream that writes into the same memory store hasn't fully stopped.

  The other dream is `pending` or `running`, or it has just stopped and is still finishing its last writes. `message` gives the ID of the other dream when the server can identify it. If that dream has already reached `completed`, `failed`, or `canceled`, retry after a short wait. Otherwise, wait for the other dream to end or cancel it, then retry. The response sets the `x-should-retry` header to `false`.

  - `type: "conflict_error"`
  - `message: optional string`
