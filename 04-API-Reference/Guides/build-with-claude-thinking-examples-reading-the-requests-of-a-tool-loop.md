---
title: "Reading the requests of a Messages API tool loop - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/examples/reading-the-requests-of-a-tool-loop"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:29Z"
tags: ["api"]
---

2.  [Thinking](build-with-claude-thinking.md)
3.  [Examples](build-with-claude-thinking-examples.md)

# Reading the requests of a Messages API tool loop

Follow the two requests and responses behind one tool call, field by field.

Feature  
- [Thinking](build-with-claude-thinking.md)

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

ZDR  
- Eligible

HIPAA  
- Eligible

[Availability details](build-with-claude-thinking.md#feature-availability)[Details](build-with-claude-thinking.md#feature-availability)

The [Messages API](build-with-claude-working-with-messages.md) takes a conversation and returns Claude’s next message. When Claude calls a tool, one answer takes two requests, and your code builds the second from the first response. Read the bodies when you call the API without an SDK, or debug what your code sends.

## The first request and the tool call

The request defines the tool and asks the question.

Request



```python
{
  "model": "claude-opus-5-5",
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

Response



```python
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
  "model": "claude-opus-5-5",
  "stop_reason": "tool_use",
  "usage": { "input_tokens": 610, "output_tokens": 74 }
}
```

## The second request and the answer

The request repeats everything, then adds the response’s content and the tool’s result.

Request



```python
{
  "model": "claude-opus-5-5",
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

Response



```python
{
  "id": "msg_018gCsTGsXkYJVqYPxTgDHBU",
  "role": "assistant",
  "content": [{ "type": "text", "text": "Bring a windbreaker, sunglasses, and water." }],
  "model": "claude-opus-5-5",
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 720, "output_tokens": 41 }
}
```

## What you’ll notice

- **The stop reason drives the loop:** `tool_use` calls for another request, and `end_turn` ends it. [Stop reasons](build-with-claude-handling-stop-reasons.md) lists the rest.
- **The thinking block goes back:** Its text is empty, and it’s still required during tool use. [Thinking with tool use](build-with-claude-thinking-reference-tool-use.md) has the rules.
- **The IDs match:** `tool_use_id` repeats the call’s `id`, and the result is in a `user` message. [Handle tool calls](../Agents-Tools/agents-and-tools-tool-use-handle-tool-calls.md) has the fields.
- **Input grows:** The second request is billed for the tool, the question, the call, and the result.

[PreviousCompare effort levels](build-with-claude-thinking-examples-comparing-effort-levels.md)[NextEffort](build-with-claude-effort.md)
