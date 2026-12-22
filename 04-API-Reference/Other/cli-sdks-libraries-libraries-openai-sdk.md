---
title: "OpenAI SDK compatibility - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/cli-sdks-libraries/libraries/openai-sdk"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:35Z"
tags: ["api", "sdk"]
---

2.  [SDKs](cli-sdks-libraries-overview.md)

# OpenAI SDK compatibility

Anthropic provides a compatibility layer that lets you use the OpenAI SDK to test the Claude API. With a few code changes, you can evaluate Anthropic model capabilities.

client = OpenAI(

\+ base_url="…anthropic.com/v1/",

)

\+ model="claude-…"

Feature of  
- [Messages API](../Guides/build-with-claude-working-with-messages.md)

Models  
- All models

Platforms  
- Claude API

[Availability details](#feature-availability)[Details](#feature-availability)



This compatibility layer is primarily intended to test and compare model capabilities, and is not considered a long-term or production-ready solution for most use cases. Although it is intended to remain fully functional and not have breaking changes, the priority is the reliability and effectiveness of the [Claude API](../Endpoints/overview.md).

For more information on known compatibility limitations, see [Important OpenAI compatibility limitations](#important-openai-compatibility-limitations).

If you encounter any issues with the OpenAI SDK compatibility feature, share your feedback through this [compatibility feedback form](https://forms.gle/oQV4McQNiuuNbz9n8).



For the best experience and access to the full Claude API feature set ([PDF processing](../Guides/build-with-claude-pdf-support.md), [citations](../Guides/build-with-claude-citations.md), [thinking](../Guides/build-with-claude-thinking.md), and [prompt caching](../Guides/build-with-claude-prompt-caching.md)), use the native [Claude API](../Endpoints/overview.md).

## Getting started with the OpenAI SDK

To use the OpenAI SDK compatibility feature, you need to:

1.  Use an official OpenAI SDK.
2.  Change the following:
    - Update your base URL to point to the Claude API.
    - Replace your OpenAI key with a [Developer API key](platform-claude-com-playground.md) from the Claude Console.
    - If your key is a [personal or service account key](manage-claude-api-keys.md#key-types) scoped to the organization, also send the `anthropic-workspace-id` header on every request. For example, set it as a default header on the client. See [Select a workspace](manage-claude-api-keys.md#select-a-workspace) on the Developer API keys page.
    - Update your model name to use a [Claude model](../../20-Models/about-claude-models-overview.md).
3.  Review the following sections for what features are supported.

### Quick start example

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
import os

from openai import OpenAI

client = OpenAI(
    api_key=os.environ.get("ANTHROPIC_API_KEY"),  # Your Developer API key
    base_url="https://api.anthropic.com/v1/",  # the Claude API endpoint
)

response = client.chat.completions.create(
    model="claude-opus-5-6",  # Claude model name
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Who are you?"},
    ],
)

print(response.choices[0].message.content)
```

## Important OpenAI compatibility limitations

### API behavior

Here are the most substantial differences from using OpenAI:

- The Responses API (`POST /v1/responses`) is not supported. Use Chat Completions (`POST /v1/chat/completions`).
- The `strict` parameter for function calling is ignored, which means the tool use JSON is not guaranteed to follow the supplied schema. For schema enforcement, use the native [Claude API with structured outputs](../Guides/build-with-claude-structured-outputs.md).
- `response_format` accepts only `json_schema` with `strict: true`. A request that sets `json_object` or `text` returns a 400 error.
- On [models later than Claude 5.5](../Guides/build-with-claude-structured-outputs-later-models.md), a request with `response_format` ends with `finish_reason: "length"` if the [output never matches the schema](../Guides/build-with-claude-structured-outputs-output-that-never-matches.md). A response that reaches the token limit ends with the same value. The JSON can be cut short or absent, so discard it and send the request again with a higher `max_tokens` or `max_completion_tokens`. If it ends the same way, stop resending and check that your prompt and your schema ask for the same keys and values.
- On models later than Claude 5.5, a `response_format` schema can’t have a [keyword that isn’t part of JSON Schema](../Guides/build-with-claude-structured-outputs-later-models.md#schema-keywords), such as a custom `x-order`. Such a request returns a 400 error. `nullable` is the exception: this layer accepts it on strings, numbers, booleans, arrays, and enums. It returns a 400 error on objects, next to `anyOf`, `allOf`, or `$ref`, and inside `allOf`.
- On Claude 4.7 and later models and Claude Mythos Preview, a `temperature` below 1 or a `top_p` other than `0.99` returns a 400 error. Omit both fields.
- On [some models](../Agents-Tools/agents-and-tools-tool-use-implement-tool-use.md#forcing-tool-use), a `tool_choice` that forces a tool call (`"required"` or a named function) returns a 400 error. Use `"auto"` instead.
- `reasoning_effort` is ignored. For how thinking works through the compatibility layer, see [Thinking support](#thinking-support).
- Audio and file inputs are not supported. A request that includes an `input_audio` or `file` content part returns a 400 error.
- Prompt caching is not supported. To use prompt caching, use the native [Claude API](../Endpoints/overview.md).
- System/developer messages are hoisted and concatenated into the top-level `system` field, wherever they appear in the conversation. To add system instructions partway through a conversation, use [mid-conversation system messages](../Guides/build-with-claude-mid-conversation-system-messages.md) in the native Claude API.
- Depending on the model, text generated for a request that sets `temperature` or `top_p` to a value other than the Claude API’s default might not carry the [text watermark](../Guides/build-with-claude-text-watermark.md#sampling-settings). If you rely on the watermark, omit both parameters.

Most other unsupported fields are ignored without an error. [Request fields](#request-fields) says how each field behaves.

### Output quality considerations

If you’ve adjusted your prompt extensively, it’s likely to be well-tuned to OpenAI specifically. Consider reworking it for Claude using the [Prompting best practices](../../10-Prompting-Guides/build-with-claude-prompt-engineering-claude-prompting-best-practices.md) guide.

### System / developer message hoisting

Most of the inputs to the OpenAI SDK clearly map directly to Claude API parameters, but one distinct difference is the handling of system / developer prompts. These two prompts can be put throughout a chat conversation in the OpenAI API. The compatibility layer takes all system/developer messages and concatenates them together with a single newline (`\n`) in between them. This full string is then supplied as the top-level `system` field, ahead of every message.

### Thinking support

How you use [thinking](../Guides/build-with-claude-thinking.md) depends on the model:

- **Claude 5 and later models and Claude Mythos Preview:** Omit the `thinking` field. Thinking is on by default.
- **Other models:** Set `thinking` to `{"type": "enabled", "budget_tokens": N}`. `N` must be at least 1,024 and less than `max_tokens` or `max_completion_tokens`, whichever you set.

The OpenAI SDK has no `thinking` parameter, so the following Claude Sonnet 4.6 example sends it as an extra field in the request body.

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
response = client.chat.completions.create(
    model="claude-sonnet-4-6",
    messages=[{"role": "user", "content": "Who are you?"}],
    extra_body={"thinking": {"type": "enabled", "budget_tokens": 2000}},
)
```

Thinking works differently in the compatibility layer than in the native Claude API:

- The response doesn’t include Claude’s thinking. The native Claude API can return [summarized thinking](../Guides/build-with-claude-thinking-reference-blocks.md#summaries).
- Setting `thinking` to `{"type": "adaptive"}` returns a 400 error.
- On [models that reject `enabled`](../Guides/build-with-claude-thinking-reference-configuration.md#thinking-types-by-model) in the native Claude API, the compatibility layer converts `enabled` to adaptive thinking. On those models, `budget_tokens` is required but has no effect.

## Rate limits

Rate limits follow Anthropic’s [standard limits](../Endpoints/rate-limits.md) for the `/v1/messages` endpoint.

## Detailed OpenAI compatible API support

### Request fields

#### Simple fields

| Field | Support status |
|----|----|
| `model` | Use Claude model names |
| `max_tokens` | Fully supported |
| `max_completion_tokens` | Fully supported |
| `stream` | Fully supported |
| `stream_options` | Fully supported |
| `top_p` | Passed through to the model. Claude 4.7 and later models and Claude Mythos Preview return a 400 error for any value other than `0.99`, the default, so omit it. A request that sets both `temperature` and `top_p` also returns a 400 error. See [Using the Messages API](../Guides/build-with-claude-working-with-messages.md). |
| `parallel_tool_calls` | Fully supported |
| `tool_choice` | Supported with limits. On [some models](../Agents-Tools/agents-and-tools-tool-use-implement-tool-use.md#forcing-tool-use), forcing a tool call with `"required"` or a named function returns a 400 error. Use `"auto"` on those models. |
| `stop` | All non-whitespace stop sequences work |
| `temperature` | Between 0 and 1 (inclusive). Values greater than 1 are capped at 1. On Claude 4.7 and later models and Claude Mythos Preview, any value below 1 returns a 400 error, so omit it. See [Using the Messages API](../Guides/build-with-claude-working-with-messages.md). |
| `n` | Must be exactly 1. Any other value returns a 400 error. |
| `response_format` | Supported with limits. Only `json_schema` with `strict: true` is accepted, and the structured outputs [JSON Schema limitations](../Guides/build-with-claude-structured-outputs-schema-rules.md#json-schema-limitations) apply. Any other value, including `json_object` and `text`, returns a 400 error. |
| `response_format.json_schema.description` | Ignored. Put the text in a `description` inside `schema` instead. |
| `logprobs` | Ignored |
| `metadata` | Ignored |
| `prediction` | Ignored |
| `presence_penalty` | Ignored |
| `frequency_penalty` | Ignored |
| `seed` | Ignored |
| `service_tier` | Ignored |
| `audio` | Ignored |
| `logit_bias` | Ignored |
| `store` | Ignored |
| `user` | Ignored |
| `modalities` | Ignored |
| `top_logprobs` | Ignored |
| `reasoning_effort` | Ignored |

#### `tools` / `functions` fields

### Show fields

ToolsTools

FunctionsFunctions

Tools

`tools[n].function` fields

| Field | Support status |
|----|----|
| `name` | Fully supported |
| `description` | Fully supported |
| `parameters` | Fully supported |
| `strict` | Ignored. Use [structured outputs](../Guides/build-with-claude-structured-outputs.md) with the native Claude API for strict schema validation. |

Functions

`functions[n]` fields



OpenAI has deprecated the `functions` field and recommends using `tools` instead.

| Field | Support status |
|----|----|
| `name` | Fully supported |
| `description` | Fully supported |
| `parameters` | Fully supported |
| `strict` | Ignored. Use [structured outputs](../Guides/build-with-claude-structured-outputs.md) with the native Claude API for strict schema validation. |

#### `messages` array fields

### Show fields

Developer roleDeveloper role

System roleSystem role

User roleUser role

Assistant roleAssistant role

Tool roleTool role

Function roleFunction role

Developer role

Fields for `messages[n].role == "developer"`



Developer messages are hoisted to the beginning of the conversation as part of the initial system message.

| Field     | Support status               |
|-----------|------------------------------|
| `content` | Fully supported, but hoisted |
| `name`    | Ignored                      |

System role

Fields for `messages[n].role == "system"`



System messages are hoisted to the beginning of the conversation as part of the initial system message.

| Field     | Support status               |
|-----------|------------------------------|
| `content` | Fully supported, but hoisted |
| `name`    | Ignored                      |

User role

Fields for `messages[n].role == "user"`

| Field     | Variant                          | Sub-field | Support status      |
|-----------|----------------------------------|-----------|---------------------|
| `content` | `string`                         |           | Fully supported     |
|           | `array`, `type == "text"`        |           | Fully supported     |
|           | `array`, `type == "image_url"`   | `url`     | Fully supported     |
|           |                                  | `detail`  | Ignored             |
|           | `array`, `type == "input_audio"` |           | Returns a 400 error |
|           | `array`, `type == "file"`        |           | Returns a 400 error |
| `name`    |                                  |           | Ignored             |

Assistant role

Fields for `messages[n].role == "assistant"`

| Field           | Variant                      | Support status  |
|-----------------|------------------------------|-----------------|
| `content`       | `string`                     | Fully supported |
|                 | `array`, `type == "text"`    | Fully supported |
|                 | `array`, `type == "refusal"` | Ignored         |
| `tool_calls`    |                              | Fully supported |
| `function_call` |                              | Fully supported |
| `audio`         |                              | Ignored         |
| `refusal`       |                              | Ignored         |

Tool role

Fields for `messages[n].role == "tool"`

| Field          | Variant                   | Support status  |
|----------------|---------------------------|-----------------|
| `content`      | `string`                  | Fully supported |
|                | `array`, `type == "text"` | Fully supported |
| `tool_call_id` |                           | Fully supported |
| `name`         |                           | Ignored         |

Function role

Fields for `messages[n].role == "function"`

| Field     | Variant  | Support status                     |
|-----------|----------|------------------------------------|
| `content` | `string` | Fully supported                    |
| `name`    |          | Required, but the value is ignored |

### Response fields

| Field                             | Support status           |
|-----------------------------------|--------------------------|
| `id`                              | Fully supported          |
| `choices[]`                       | Always has a length of 1 |
| `choices[].finish_reason`         | Fully supported          |
| `choices[].index`                 | Fully supported          |
| `choices[].message.role`          | Fully supported          |
| `choices[].message.content`       | Fully supported          |
| `choices[].message.tool_calls`    | Fully supported          |
| `object`                          | Fully supported          |
| `created`                         | Fully supported          |
| `model`                           | Fully supported          |
| `usage.completion_tokens`         | Fully supported          |
| `usage.prompt_tokens`             | Fully supported          |
| `usage.total_tokens`              | Fully supported          |
| `usage.completion_tokens_details` | Always empty             |
| `usage.prompt_tokens_details`     | Always empty             |
| `choices[].message.refusal`       | Always empty             |
| `choices[].message.audio`         | Always empty             |
| `logprobs`                        | Always empty             |
| `service_tier`                    | Always empty             |
| `system_fingerprint`              | Always empty             |

### Error message compatibility

The compatibility layer maintains consistent error formats with the OpenAI API. However, the detailed error messages are not equivalent. Only use the error messages for logging and debugging.

### Header compatibility

If your code reads or sets headers directly, the following table shows how the Claude API handles OpenAI’s headers.

| Header | Support status |
|----|----|
| `x-ratelimit-limit-requests` | Not returned. The request limit is in `x-ratelimit-requests`. |
| `x-ratelimit-limit-tokens` | Not returned. The token limit is in `x-ratelimit-tokens`. |
| `x-ratelimit-remaining-requests` | Fully supported |
| `x-ratelimit-remaining-tokens` | Fully supported |
| `x-ratelimit-reset-requests` | Fully supported |
| `x-ratelimit-reset-tokens` | Fully supported |
| `retry-after` | Fully supported |
| `x-request-id` | Fully supported. Carries the Claude API [request ID](../Endpoints/errors.md#request-id) in place of the `request-id` header. |
| `openai-version` | Not returned |
| `openai-processing-ms` | Not returned |
| `authorization` | Fully supported |

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

API  
- Messages API

Models  
- All models

[PreviousApple Foundation Models](cli-sdks-libraries-libraries-apple-foundation-models.md)[NextTerraform provider](cli-sdks-libraries-sdks-terraform.md)
