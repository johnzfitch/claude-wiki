---
title: "Files (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/files
description: "Delete File, Download File, List Files, Get File Metadata, Upload File"
---

# Files (Beta)

## Upload File

**POST** `/v1/files`

Upload File

[Parameters, response and examples](files/upload.md)

## List Files

**GET** `/v1/files`

List Files

[Parameters, response and examples](files/list.md)

## Download File

**GET** `/v1/files/{file_id}/content`

Download File

[Parameters, response and examples](files/download.md)

## Get File Metadata

**GET** `/v1/files/{file_id}`

Get File Metadata

[Parameters, response and examples](files/retrieve-metadata.md)

## Delete File

**DELETE** `/v1/files/{file_id}`

Delete File

[Parameters, response and examples](files/delete.md)

## Domain types

### Beta Deleted File

- `BetaDeletedFile object`
  - `type: optional "file_deleted"`

    Deleted object type.

    For file deletion, this is always `"file_deleted"`.

    default: file_deleted

  - `id: string`

    ID of the deleted file.

### Beta File Metadata

- `BetaFileMetadata object`
  - `type: "file"`

    Object type.

    For files, this is always `"file"`.

  - `id: string`

    Unique object identifier.

    The format and length of IDs may change over time.

  - `created_at: string`

    RFC 3339 datetime string representing when the file was created.

    format: date-time

  - `filename: string`

    Original filename of the uploaded file.

    minLength: 1, maxLength: 500

  - `mime_type: string`

    MIME type of the file.

    minLength: 1, maxLength: 255

  - `size_bytes: number`

    Size of the file in bytes.

    minimum: 0

  - `downloadable: optional boolean`

    Whether the file can be downloaded.

    default: false

  - `expires_at: optional string or null`

    RFC 3339 datetime string representing when the file will expire and become unavailable for download. Null if the file does not expire. For files uploaded with `expires_in_seconds`, this is the upload time plus that value.

    format: date-time

  - `scope: optional BetaFileScope or null`

    The scope of this file, indicating the context in which it was created (e.g., a session).

    - `type: "session"`

      The type of scope (e.g., `"session"`).

    - `id: string`

      The ID of the scoping resource (e.g., the session ID).

### Beta File Scope

- `BetaFileScope object`
  - `type: "session"`

    The type of scope (e.g., `"session"`).

  - `id: string`

    The ID of the scoping resource (e.g., the session ID).
