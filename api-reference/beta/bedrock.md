---
title: "Bedrock (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock
description: "Agents, Memory Stores, Sessions"
---

# Bedrock (Beta)

## Bedrock › Agents

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../../api-guides/managed-agents/amazon-bedrock.md).

### Create Agent

**POST** `/anthropic/v1/agents`

Create Agent

[Parameters, response and examples](bedrock/agents/create.md)

### List Agents

**GET** `/anthropic/v1/agents`

List Agents

[Parameters, response and examples](bedrock/agents/list.md)

### Get Agent

**GET** `/anthropic/v1/agents/{agent_id}`

Get Agent

[Parameters, response and examples](bedrock/agents/retrieve.md)

### Update Agent

**POST** `/anthropic/v1/agents/{agent_id}`

Update Agent

[Parameters, response and examples](bedrock/agents/update.md)

### Archive Agent

**POST** `/anthropic/v1/agents/{agent_id}/archive`

Archive Agent

[Parameters, response and examples](bedrock/agents/archive.md)

## Bedrock › Agents › Versions

### List Agent Versions

**GET** `/anthropic/v1/agents/{agent_id}/versions`

List Agent Versions

[Parameters, response and examples](bedrock/agents/versions/list.md)

## Bedrock › Sessions

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../../api-guides/managed-agents/amazon-bedrock.md).

### Create Session

**POST** `/anthropic/v1/sessions`

Creates a session. In a session that has an `s3_mount` or `s3_object` resource, a request with `initial_events` tries to start the sandbox and does not wait for it: if the sandbox does not start, the session is still created. In such a session, `session.error` events report a failed mount or copy, or a `working_directory` that cannot be created, and can report other causes. Messages the session accepted in `initial_events` are kept if the sandbox does not start, so do not send them again. In a session with no S3 resource and no S3 skills folder, a request with `initial_events` can wait for the sandbox and fail if it does not start.

[Parameters, response and examples](bedrock/sessions/create.md)

### List Sessions

**GET** `/anthropic/v1/sessions`

List Sessions

[Parameters, response and examples](bedrock/sessions/list.md)

### Get Session

**GET** `/anthropic/v1/sessions/{session_id}`

Get Session

[Parameters, response and examples](bedrock/sessions/retrieve.md)

### Update Session

**POST** `/anthropic/v1/sessions/{session_id}`

Update Session

[Parameters, response and examples](bedrock/sessions/update.md)

### Delete Session

**DELETE** `/anthropic/v1/sessions/{session_id}`

Delete Session

[Parameters, response and examples](bedrock/sessions/delete.md)

### Archive Session

**POST** `/anthropic/v1/sessions/{session_id}/archive`

Archive Session

[Parameters, response and examples](bedrock/sessions/archive.md)

## Bedrock › Sessions › Events

### List Events

**GET** `/anthropic/v1/sessions/{session_id}/events`

Lists the session's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](bedrock/sessions/events/list.md)

### Send Events

**POST** `/anthropic/v1/sessions/{session_id}/events`

Sends events to the session. Unless it holds only `user.interrupt` events, the request tries to start the session's sandbox if none is running. In a session that has an `s3_mount` or `s3_object` resource, the request does not wait for the sandbox: if the sandbox does not start, the request still succeeds. In such a session, `session.error` events report a failed mount or copy, or a `working_directory` that cannot be created, and can report other causes. Messages the session accepted are kept if the sandbox does not start, so do not send them again. In a session with no S3 resource and no S3 skills folder, the request can wait for the sandbox and fail if it does not start.

[Parameters, response and examples](bedrock/sessions/events/send.md)

### Stream Events

**GET** `/anthropic/v1/sessions/{session_id}/events/stream`

Streams the session's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](bedrock/sessions/events/stream.md)

## Bedrock › Sessions › Threads

### List Session Threads

**GET** `/anthropic/v1/sessions/{session_id}/threads`

List Session Threads

[Parameters, response and examples](bedrock/sessions/threads/list.md)

### Get Session Thread

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}`

Get Session Thread

[Parameters, response and examples](bedrock/sessions/threads/retrieve.md)

### Archive Session Thread

**POST** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/archive`

Archive Session Thread

[Parameters, response and examples](bedrock/sessions/threads/archive.md)

## Bedrock › Sessions › Threads › Events

### List Session Thread Events

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/events`

Lists the thread's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](bedrock/sessions/threads/events/list.md)

### Stream Session Thread Events

**GET** `/anthropic/v1/sessions/{session_id}/threads/{thread_id}/stream`

Streams the thread's events. The result of a built-in tool call can be a `user.tool_result` event or an `agent.tool_result` event, so handle both.

[Parameters, response and examples](bedrock/sessions/threads/events/stream.md)

## Bedrock › Memory Stores

To set up the client, see [Claude Managed Agents for Amazon Bedrock](../../api-guides/managed-agents/amazon-bedrock.md).

### Create a Memory Store

**POST** `/anthropic/v1/memory_stores`

Create a Memory Store

[Parameters, response and examples](bedrock/memory-stores/create.md)

### List Memory Stores

**GET** `/anthropic/v1/memory_stores`

List Memory Stores

[Parameters, response and examples](bedrock/memory-stores/list.md)

### Retrieve a Memory Store

**GET** `/anthropic/v1/memory_stores/{memory_store_id}`

Retrieve a Memory Store

[Parameters, response and examples](bedrock/memory-stores/retrieve.md)

### Update a Memory Store

**POST** `/anthropic/v1/memory_stores/{memory_store_id}`

Update a Memory Store

[Parameters, response and examples](bedrock/memory-stores/update.md)

### Delete a Memory Store

**DELETE** `/anthropic/v1/memory_stores/{memory_store_id}`

Delete a Memory Store

[Parameters, response and examples](bedrock/memory-stores/delete.md)

### Archive a Memory Store

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/archive`

Archive a Memory Store

[Parameters, response and examples](bedrock/memory-stores/archive.md)

## Bedrock › Memory Stores › Memories

### Create a Memory

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memories`

Create a Memory

[Parameters, response and examples](bedrock/memory-stores/memories/create.md)

### List Memories

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memories`

List Memories

[Parameters, response and examples](bedrock/memory-stores/memories/list.md)

### Retrieve a Memory

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Retrieve a Memory

[Parameters, response and examples](bedrock/memory-stores/memories/retrieve.md)

### Update a Memory

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Update a Memory

[Parameters, response and examples](bedrock/memory-stores/memories/update.md)

### Delete a Memory

**DELETE** `/anthropic/v1/memory_stores/{memory_store_id}/memories/{memory_id}`

Delete a Memory

[Parameters, response and examples](bedrock/memory-stores/memories/delete.md)

## Bedrock › Memory Stores › Memory Versions

### List Memory Versions

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions`

List Memory Versions

[Parameters, response and examples](bedrock/memory-stores/memory-versions/list.md)

### Retrieve a Memory Version

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}`

Retrieve a Memory Version

[Parameters, response and examples](bedrock/memory-stores/memory-versions/retrieve.md)

### Redact a Memory Version

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact`

Redact a Memory Version

[Parameters, response and examples](bedrock/memory-stores/memory-versions/redact.md)
