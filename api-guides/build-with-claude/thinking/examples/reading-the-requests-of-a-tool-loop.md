---
title: "Reading the requests of a Messages API tool loop"
source_url: https://platform.claude.com/docs/en/build-with-claude/thinking/examples/reading-the-requests-of-a-tool-loop
description: "Follow the two requests and responses behind one tool call, field by field."
updated: 2026-12-21
---

# Reading the requests of a Messages API tool loop

The [Messages API](../../working-with-messages.md) takes a conversation and returns Claude’s next message. When Claude calls a tool, one answer takes two requests, and your code builds the second from the first response. Read the bodies when you call the API without an SDK, or debug what your code sends.

## The first request and the tool call

The request defines the tool and asks the question.

**Request**

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 4096,
  "tools": [
    {
      "name": "get_weather",
      "description": "Get the weather forecast for a city.",
      "input_schema": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"]
      }
    }
  ],
  "messages": [{ "role": "user", "content": "What should I pack for Lands End today?" }]
}
```

Claude thinks, calls the tool, and stops.

**Response**

```json
{
  "id": "msg_014p7gG3wDgGV9EUtLvnow3U",
  "role": "assistant",
  "content": [
    { "type": "thinking", "thinking": "", "signature": "EosnCkYICxIMMb3L" },
    {
      "type": "tool_use",
      "id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6",
      "name": "get_weather",
      "input": { "city": "San Francisco" }
    }
  ],
  "model": "claude-opus-5-6",
  "stop_reason": "tool_use",
  "usage": { "input_tokens": 610, "output_tokens": 74 }
}
```

## The second request and the answer

The request repeats everything, then adds the response’s content and the tool’s result.

**Request**

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 4096,
  "tools": [
    {
      "name": "get_weather",
      "description": "Get the weather forecast for a city.",
      "input_schema": {
        "type": "object",
        "properties": { "city": { "type": "string" } },
        "required": ["city"]
      }
    }
  ],
  "messages": [
    { "role": "user", "content": "What should I pack for Lands End today?" },
    {
      "role": "assistant",
      "content": [
        { "type": "thinking", "thinking": "", "signature": "EosnCkYICxIMMb3L" },
        {
          "type": "tool_use",
          "id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6",
          "name": "get_weather",
          "input": { "city": "San Francisco" }
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "tool_result",
          "tool_use_id": "toolu_01T1x1fJ34qAmk2tNTrN7Up6",
          "content": "Morning fog, then sun. High of 64°F, wind 15 mph."
        }
      ]
    }
  ]
}
```

**Response**

```json
{
  "id": "msg_018gCsTGsXkYJVqYPxTgDHBU",
  "role": "assistant",
  "content": [{ "type": "text", "text": "Bring a windbreaker, sunglasses, and water." }],
  "model": "claude-opus-5-6",
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 720, "output_tokens": 41 }
}
```

## What you’ll notice

* **The stop reason drives the loop:** `tool_use` calls for another request, and `end_turn` ends it. [Stop reasons](../../handling-stop-reasons.md) lists the rest.
* **The thinking block goes back:** Its text is empty, and it’s still required during tool use. [Thinking with tool use](../reference/tool-use.md) has the rules.
* **The IDs match:** `tool_use_id` repeats the call’s `id`, and the result is in a `user` message. [Handle tool calls](../../../agents-and-tools/tool-use/handle-tool-calls.md) has the fields.
* **Input grows:** The second request is billed for the tool, the question, the call, and the result.

## Availability

- **Zero data retention:** eligible. Restrictions apply to [Covered Models](../../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements).
- **Platforms:** Claude API, Amazon Bedrock, Amazon Bedrock (bedrock-runtime), Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Claude Models on Google Cloud (Google managed), Microsoft Foundry
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-mythos-preview`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`, `claude-haiku-4-5-20251001`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-4-5-20251101`
