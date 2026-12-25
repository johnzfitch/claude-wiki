---
title: "Generated Files"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/chats/generated_files
description: "Download a Claude-generated file, Get Claude-generated file metadata"
---

# Generated Files

## Get Claude-generated file metadata

**GET** `/v1/compliance/apps/chats/generated-files/{claude_gen_file_id}`

Returns metadata for a file the assistant created via tool use.

Use the sibling `/content` endpoint to download the bytes.

[Parameters, response and examples](generated-files/retrieve.md)

## Download a Claude-generated file

**GET** `/v1/compliance/apps/chats/generated-files/{claude_gen_file_id}/content`

Downloads the binary content of a file the assistant created via tool use.

[Parameters, response and examples](generated-files/download.md)

## Domain types

### Generated File Retrieve Response

- `GeneratedFileRetrieveResponse object`

  Metadata for GET /v1/compliance/apps/chats/generated-files/{claude_gen_file_id}.

  Returns metadata only. Use the sibling `/content` endpoint to download
  the bytes. To find the message that produced the file, when
  `claude_chat_id` is set, fetch
  `/v1/compliance/apps/chats/{claude_chat_id}/messages` and match on
  `generated_files[].id`.

  Fields: see [Get Claude-generated file metadata](generated-files/retrieve.md).
