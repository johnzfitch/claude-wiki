---
title: "Files"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/chats/files
description: "Delete file, Download file content, Get file metadata"
---

# Files

## Get file metadata

**GET** `/v1/compliance/apps/chats/files/{claude_file_id}`

Retrieves metadata for a file referenced in chat messages, without
downloading the file content. Use the sibling `/content` endpoint to
download the bytes.

[Parameters, response and examples](files/retrieve.md)

## Delete file

**DELETE** `/v1/compliance/apps/chats/files/{claude_file_id}`

Permanently deletes a specific file. This is a destructive
operation that cannot be undone.

[Parameters, response and examples](files/delete.md)

## Download file content

**GET** `/v1/compliance/apps/chats/files/{claude_file_id}/content`

Downloads the binary content of a file referenced in chat messages.

An image file created on or after December 15, 2026 (UTC) downloads as the original
file, in its own format, with any embedded metadata such as location or Content
Credentials. An older image file, or one whose original is unavailable, usually
downloads as a JPEG copy, which may be resized and has no such metadata.

[Parameters, response and examples](files/download.md)

## Domain types

### File Retrieve Response

- `FileRetrieveResponse object`

  File metadata for GET /v1/compliance/apps/chats/files/{claude_file_id}.

  Returns metadata only. Use the sibling `/content` endpoint to download
  the file bytes.

  Fields: see [Get file metadata](files/retrieve.md).

### File Delete Response

- `FileDeleteResponse object`

  Response for deleting a compliance file.

  Fields: see [Delete file](files/delete.md).
