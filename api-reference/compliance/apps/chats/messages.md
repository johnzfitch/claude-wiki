---
title: "Messages"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/chats/messages
description: "Get chat messages"
---

# Messages

## Get chat messages

**GET** `/v1/compliance/apps/chats/{claude_chat_id}/messages`

Retrieves message history and file metadata for a specific chat.

[Parameters, response and examples](messages/list.md)

## Domain types

### Message List Response

- `MessageListResponse object`

  A single message in a chat conversation.

  When the chat's `deleted_at` is set, `content` is an empty list and `files`,
  `generated_files` and `artifacts` are null.

  Fields: see [Get chat messages](messages/list.md).
