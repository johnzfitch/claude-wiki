---
title: "Events (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/sessions/threads/events
description: "List Session Thread Events, Stream Session Thread Events"
---

# Events (Amazon Bedrock) (Beta)

## List Session Thread Events

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/events`

Lists the thread's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](events/list.md)

## Stream Session Thread Events

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/stream`

Streams the thread's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](events/stream.md)
