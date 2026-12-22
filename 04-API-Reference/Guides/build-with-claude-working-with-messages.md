---
title: "Using the Messages API - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/working-with-messages"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:28:34Z"
tags: ["api"]
---

2.  [Messages API](../../01-Getting-Started/get-started.md)

# Using the Messages API

Request patterns for the Messages API: a basic request, multi-turn conversations, mid-conversation system messages, prefill and its alternatives, and images.

`POST /v1/messages`200

Hello, Claude

Hello! How can I help you today? 

Models  
- All models

Platforms  
- All platforms

ZDR  
- Eligible

HIPAA  
- Eligible

[Availability details](#feature-availability)[Details](#feature-availability)

This page covers a [basic request](#basic-request-and-response), [multi-turn conversations](#multiple-conversational-turns), [mid-conversation system messages](#system-role-in-messages), [prefilling a response](#putting-words-in-claudes-mouth), [alternatives to a prefill](#alternatives-to-a-prefill), and [images in requests](#vision).

Anthropic offers two ways to build with Claude, each suited to different use cases:

|  | Messages API | Claude Managed Agents |
|----|----|----|
| **What it is** | Direct model prompting access | Pre-built, configurable agent harness that runs in managed infrastructure |
| **Best for** | Custom agent loops and fine-grained control | Long-running tasks and asynchronous work |

For complete API specifications, see the [Messages API reference](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. For the managed agent harness instead, see the [Claude Managed Agents overview](../Other/managed-agents-overview.md).

## Basic request and response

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
message = anthropic.Anthropic().messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
)
print(message)
```

Output



```python
{
  "id": "msg_01XFDUDYJgAACzvnptvVoYEL",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Hello!"
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 12,
    "output_tokens": 6
  }
}
```

Refusal responses (`stop_reason: "refusal"`) also include a `stop_details` object identifying the policy category that triggered the refusal, on every model. See [Refusal responses](build-with-claude-refusals-and-fallback-reference-responses.md) for the field reference and [Refusals and fallback](build-with-claude-refusals-and-fallback.md#what-to-do) for example handling code.

Omit `temperature`, `top_p`, and `top_k`, and use prompting to guide Claude instead. Starting with [API version `2026-10-21`](../Endpoints/migration-2026-10-21.md#sampling-parameters), sending any of them returns a 400 error on every model. On earlier versions, Claude 4.7 and later models and Claude Mythos Preview [can return a 400 error](build-with-claude-thinking-reference-configuration.md#sampling-parameters).

## Multiple conversational turns

By default, the Messages API is stateless, so you send the full conversation history with each request. To continue a conversation, add the response’s `content` to `messages` as an `assistant` message. Keep it unchanged. It can hold `thinking` and `tool_use` blocks, and during tool use, those blocks must go back as they came. Then, add the next `user` message.

Earlier `assistant` messages don’t have to come from Claude. You can write them yourself, as the following example does. In a request, `content` can be a string or an array of blocks. A response has an array of blocks. The last message is a special case. See [Prefilling Claude’s response](#putting-words-in-claudes-mouth).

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
message = anthropic.Anthropic().messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Hello, Claude"},
        {"role": "assistant", "content": "Hello!"},
        {"role": "user", "content": "Can you describe LLMs to me?"},
    ],
)
print(message)
```

Output



```python
{
  "id": "msg_018gCsTGsXkYJVqYPxTgDHBU",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Sure, I'd be happy to provide..."
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 30,
    "output_tokens": 309
  }
}
```

With [message threads](build-with-claude-message-threads.md), in beta, the API can keep the conversation so that each later request sends only the new messages. A thread is best-effort and short-lived, so your application still keeps the whole conversation. Plan for a thread to expire 5 minutes after the last response that the API stored. The API deletes every thread no more than 1 hour after its last use (see [How long a thread lasts](build-with-claude-message-threads.md#lifetime)).

### System role in messages

Where a system instruction goes depends on when it should start to apply:

- **From the first turn:** Use the top-level `system` field.
- **Partway through a conversation:** On [supported models](build-with-claude-mid-conversation-system-messages.md#feature-availability), add a message with `"role": "system"` right after a user turn (see the [placement rules](build-with-claude-mid-conversation-system-messages.md#limitations)). Leave it there in later requests.

A [mid-conversation system message](build-with-claude-mid-conversation-system-messages.md) has the same authority as the top-level field. Adding one doesn’t invalidate the [prompt cache](build-with-claude-prompt-caching.md) for what comes before it.

## Prefilling Claude’s response

A prefill is text that you write in an `assistant` message and put last in `messages`. An `assistant` message anywhere else in `messages` isn’t a prefill. Claude continues the prefilled text, and the response holds only the continuation.

Use a prefill to set how a response starts, for example, to start it in a fixed format or to skip a preamble.

Whether the API accepts a prefill depends on the model, not on the API version:

- **Claude 4.5 and earlier models:** The API accepts a prefill unless the model is retired on the platform that you use. All requests to a retired model fail. To check a model’s status, see [Model deprecations](../../20-Models/about-claude-model-deprecations.md).
- **All other models:** The API returns a 400 error (see the [Prefill not supported](../Endpoints/errors.md#prefill-not-supported) section of the Claude API errors page). Use one of the [alternatives to a prefill](#alternatives-to-a-prefill) instead.

Claude Opus 4.5 is deprecated on [Anthropic-operated platforms](../../20-Models/about-claude-model-deprecations.md#overview). Claude Sonnet 4.5 is retired on the same platforms. For retirement dates and recommended replacements, see [Deprecation history](../../20-Models/about-claude-model-deprecations.md#deprecation-history) on the Model deprecations page. [Partner-operated platforms](../../20-Models/about-claude-model-deprecations.md#overview) set their own retirement schedules.

The recommended replacements for Claude Opus 4.5 and Claude Sonnet 4.5 don’t accept a prefill.

The following example runs on Claude Opus 4.5 and sets the format of a multiple-choice answer. The prefill, `The answer is (`, ends right before the answer’s letter so that Claude writes the letter first. Because the answer is one letter, the example also sets `max_tokens` to `1`. For a longer answer, set a higher `max_tokens`.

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
message = anthropic.Anthropic().messages.create(
    model="claude-opus-4-5-20251101",
    max_tokens=1,
    messages=[
        {
            "role": "user",
            "content": "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae",
        },
        {"role": "assistant", "content": "The answer is ("},
    ],
)
print(message)
```

Output



```python
{
  "id": "msg_01Q8Faay6S7QPTvEUUQARt7h",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "C"
    }
  ],
  "model": "claude-opus-4-5-20251101",
  "stop_reason": "max_tokens",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 42,
    "output_tokens": 1
  }
}
```

Note two fields in this response:

- **`text`:** The value is `C`. It holds only the continuation, not the prefill.
- **`stop_reason`:** The value is `max_tokens` because the example ends the response after one token.

To get the full text, `The answer is (C`, join the prefill and the `text` value in your code.

On Claude 4.5 and earlier models, these limits apply to a prefill:

- **Whitespace:** If the prefill ends with whitespace, the API returns a 400 error.
- **Structured outputs:** If the request also sets `output_config.format`, the API returns a 400 error (see the [Feature compatibility](build-with-claude-structured-outputs.md#feature-compatibility) section of the Structured outputs page).
- **[Extended thinking](build-with-claude-extended-thinking.md):** If the request also sets `thinking.type` to `enabled`, the prefill causes no error. The API treats thinking as off, so the response has no `thinking` block.

The `message` in each 400 error says what caused it.

### Alternatives to a prefill

In place of a prefill, end `messages` with a `user` message. Then, choose an approach by what you want from the response:

- **JSON that follows a schema:** Use [structured outputs](build-with-claude-structured-outputs.md), which make the response follow the schema. With an `enum` in the schema, they also limit a value to fixed options, apart from [enum value capitalization](build-with-claude-structured-outputs-troubleshooting.md#enum-value-casing).
- **Another output format:** Describe the format in the system prompt, which is the request’s [`system` field](../Endpoints/messages-create.md#create.system)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return..
- **No preamble:** Ask in the system prompt for a direct answer.
- **A continuation, fewer refusals, or a consistent role:** See the [Migrating away from prefilled responses](../../10-Prompting-Guides/build-with-claude-prompt-engineering-claude-prompting-best-practices.md#migrating-away-from-prefilled-responses) section of the Prompting best practices page.

Unlike a prefill, a system prompt instruction doesn’t guarantee how the response starts, so check the response’s text in your code.

The following example asks the prefill example’s multiple-choice question with no `assistant` message. To keep any explanation out of the reply, the system prompt tells Claude to work out the answer in its [thinking](build-with-claude-thinking.md) and give only the letter. Thinking tokens count toward `max_tokens`, so the example sets that limit to `1024`, not `1`.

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
message = anthropic.Anthropic().messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    system="Answer with only the letter of the correct option. Work it out in your thinking first. The reply is plain text with no Markdown and holds nothing but the answer.",
    messages=[
        {
            "role": "user",
            "content": "What is Latin for ant? (A) Apoidea, (B) Rhopalocera, (C) Formicidae",
        }
    ],
)
answer = next(
    (block.text.strip() for block in message.content if block.type == "text"), None
)
if answer not in ("A", "B", "C"):
    raise ValueError(f"Unexpected answer: {answer}")
print(answer)
```

The API returns a response like the following. With the SDK, the example prints only the answer, `C`.

Output



```python
{
  "id": "msg_01HCDu5LRGeP2o7s2xGmxyx8",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EosnCkYICxIMMb3LzNrMu..."
    },
    {
      "type": "text",
      "text": "C"
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 95,
    "output_tokens": 31
  }
}
```

The `thinking` field is empty because the request doesn’t [ask for a summary of the thinking](build-with-claude-thinking-reference-configuration.md#display-values). Thinking is still billed as output, so this response counts 31 output tokens for a one-letter answer. To use fewer, set a lower [effort](build-with-claude-effort.md) level.

On a question this simple, Claude might skip thinking and return only the `text` block. Find that block by its `type`, not by its position. Then, trim the text’s whitespace and check that it’s `A`, `B`, or `C`.

What to do when the check fails depends on the response’s `stop_reason`:

- **`max_tokens`:** The response might have no `text` block. Raise `max_tokens` and send the request again.
- **`refusal`:** Claude declined to respond. To retry on another model, see [Refusals and fallback](build-with-claude-refusals-and-fallback.md).
- **Any other value:** Send the request again or report the failure.

The example’s model has thinking on by default. To use thinking on a Claude 4.6 or later model that has it [off by default](build-with-claude-thinking-reference-configuration.md#thinking-types-by-model), send `thinking: {"type": "adaptive"}`.

## Vision

Claude can read both text and images in requests. You can supply images using the `base64`, `url`, or `file` source types. The `file` source type references an image uploaded through the [Files API](build-with-claude-files.md). Supported media types are `image/jpeg`, `image/png`, `image/gif`, and `image/webp`. See the [Vision](build-with-claude-vision.md) guide for more details.

The following example makes two separate requests with the same image, the first as `base64` and the second as a `url`. In your own code, send only one.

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
import base64
import httpx2

# Option 1: base64-encoded image
image_url = "https://platform.claude.com/docs/images/vision-example.jpg"
image_media_type = "image/jpeg"
image_data = base64.standard_b64encode(httpx2.get(image_url).content).decode("utf-8")

message = anthropic.Anthropic().messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": image_media_type,
                        "data": image_data,
                    },
                },
                {"type": "text", "text": "What is in the above image?"},
            ],
        }
    ],
)
print(message)

# Option 2: URL-referenced image
message_from_url = anthropic.Anthropic().messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "image",
                    "source": {
                        "type": "url",
                        "url": "https://platform.claude.com/docs/images/vision-example.jpg",
                    },
                },
                {"type": "text", "text": "What is in the above image?"},
            ],
        }
    ],
)
print(message_from_url)
```

Output



```python
{
  "id": "msg_011CdKmWtV3oFx1C5yUbf5CY",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "This image is a beautiful minimalist/flat-design illustration of a sunset landscape. Here's what it contains:\n\n**Sky & Sun:**\n- A warm gradient sky transitioning from golden-yellow at the top to deep orange toward the horizon\n- A large pale yellow sun positioned in the upper-right area\n\n**Birds:**\n- Three small silhouetted birds flying in the upper-left portion of the sky, depicted as simple \"M\" or \"v\" shapes\n\n**Mountains:**\n- Multiple layered mountain peaks in purple and maroon tones\n- The mountains overlap to create depth, with varying shades of dusty purple and deep burgundy\n\n**Water:**\n- A dark purple body of water at the bottom of the image\n- A reflection of the sun shown as horizontal cream/peach colored lines in the center-bottom area\n\nThe overall style is clean, geometric, and uses a warm sunset color palette (oranges, yellows, purples, and maroons), giving it a peaceful, serene aesthetic typical of modern vector/flat design artwork."
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 1030,
    "output_tokens": 350
  }
}
```

## Next steps



[Stop reasons and fallback](build-with-claude-handling-stop-reasons.md)

Handle each `stop_reason` value and decide what to do when a response ends.



[Tool use with Claude](../Agents-Tools/agents-and-tools-tool-use-overview.md)

Give Claude tools to call external services and APIs from within the Messages API.



[Computer use tool](../Agents-Tools/agents-and-tools-tool-use-computer-use-tool.md)

Control desktop computer environments with the Messages API.

[Browser use tool](../Agents-Tools/agents-and-tools-tool-use-browser-use-tool.md)

Let Claude navigate, read, and interact with webpages in a browser you run.



[Structured outputs](build-with-claude-structured-outputs.md)

Get guaranteed, schema-validated JSON output from Claude.



[Task budgets](build-with-claude-task-budgets.md)

Set an advisory token budget across a full agentic loop with `output_config.task_budget`.

## Availability

Cloud platform  
Cloud platform: Claude API

Availability requirements for Messages API are the same across all supported platforms.

Claude API

Models  
- All models

Amazon Bedrock

Models  
- All models

Amazon Bedrock (bedrock-runtime)

Models  
- All models

Claude Platform on AWS

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

Models  
- All models

Claude Models on Google Cloud (Google managed)

Models  
- All models

Microsoft Foundry

Models  
- All models

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages`

Zero data retention  
EligibleRestrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)Standard API calls for generating Claude responses.

HIPAA  
Eligible

[PreviousMessages API](../../01-Getting-Started/get-started.md)[NextStreaming messages](build-with-claude-streaming.md)
