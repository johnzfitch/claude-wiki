---
title: "Chats"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/chats
description: "Delete chat, Files, Generated Files, List chats, Messages"
---

# Chats

## List chats

**GET** `/v1/compliance/apps/chats`

Lists chat metadata with filtering capabilities for targeted
compliance review. Results are sorted chronologically (time ascending)
by the `order_by` key, with ties broken by id.

Incremental polling with `order_by=updated_at` returns a chat again
after it receives a new message, is moved into or out of a project, or
is deleted in claude.ai. A chat is not guaranteed to be returned again
after other edits, such as a rename.

**Deprecation notice:** Combining `user_ids[]` with any `updated_at.*`
filter is deprecated and will be rejected with HTTP 400 after
2026-09-22. For incremental polling by update time, omit `user_ids[]`
and set `order_by=updated_at` with `after_id` cursor pagination —
this returns the same chats across the whole organization in a single
request stream. For per-user listing, use `created_at.*` filters (or
no time filter) with the default `order_by`. `user_ids[]` with
`order_by=updated_at` is already rejected.

[Parameters, response and examples](chats/list.md)

## Delete chat

**DELETE** `/v1/compliance/apps/chats/{claude_chat_id}`

Permanently deletes a chat and all associated messages and
files. This is a destructive operation that cannot be undone.

A chat's remote sessions are deleted first. If that deletion cannot be
confirmed, the request returns a 503 with error code
`chat_delete_remote_sessions_unconfirmed` and leaves the chat unchanged.
You can retry the request.

[Parameters, response and examples](chats/delete.md)

## Domain types

### Chat List Response

- `ChatListResponse object`

  Chat metadata for listing chats (without messages).

  Fields: see [List chats](chats/list.md).

### Chat Delete Response

- `ChatDeleteResponse object`

  Response for deleting a Claude chat.

  Fields: see [Delete chat](chats/delete.md).

## Chats › Messages

### Get chat messages

**GET** `/v1/compliance/apps/chats/{claude_chat_id}/messages`

Retrieves message history and file metadata for a specific chat.

[Parameters, response and examples](chats/messages/list.md)

## Chats › Files

### Get file metadata

**GET** `/v1/compliance/apps/chats/files/{claude_file_id}`

Retrieves metadata for a file referenced in chat messages, without
downloading the file content. Use the sibling `/content` endpoint to
download the bytes.

[Parameters, response and examples](chats/files/retrieve.md)

### Delete file

**DELETE** `/v1/compliance/apps/chats/files/{claude_file_id}`

Permanently deletes a specific file. This is a destructive
operation that cannot be undone.

[Parameters, response and examples](chats/files/delete.md)

### Download file content

**GET** `/v1/compliance/apps/chats/files/{claude_file_id}/content`

Downloads the binary content of a file referenced in chat messages.

An image file created on or after December 15, 2026 (UTC) downloads as the original
file, in its own format, with any embedded metadata such as location or Content
Credentials. An older image file, or one whose original is unavailable, usually
downloads as a JPEG copy, which may be resized and has no such metadata.

[Parameters, response and examples](chats/files/download.md)

## Chats › Generated Files

### Get Claude-generated file metadata

**GET** `/v1/compliance/apps/chats/generated-files/{claude_gen_file_id}`

Returns metadata for a file the assistant created via tool use.

Use the sibling `/content` endpoint to download the bytes.

[Parameters, response and examples](chats/generated-files/retrieve.md)

### Download a Claude-generated file

**GET** `/v1/compliance/apps/chats/generated-files/{claude_gen_file_id}/content`

Downloads the binary content of a file the assistant created via tool use.

[Parameters, response and examples](chats/generated-files/download.md)
