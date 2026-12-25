---
title: "Documents"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/projects/documents
description: "Delete project document, Get project document metadata, Get project document content"
---

# Documents

## Get project document content

**GET** `/v1/compliance/apps/projects/documents/{document_id}`

Get detailed information for a specific project document.

[Parameters, response and examples](documents/retrieve.md)

## Get project document metadata

**GET** `/v1/compliance/apps/projects/documents/{document_id}/metadata`

Returns metadata for a project document, without the content body.

Use the sibling `GET /v1/compliance/apps/projects/documents/{document_id}`
endpoint to fetch the document text. The `md5` and `size_bytes`
fields here are computed over the UTF-8 encoding of that text, so a DLP
consumer can dedupe or match hashes without downloading every document.

[Parameters, response and examples](documents/metadata.md)

## Delete project document

**DELETE** `/v1/compliance/apps/projects/documents/{document_id}`

Delete a project document for compliance purposes.

Hard-deletes the project document permanently.

[Parameters, response and examples](documents/delete.md)

## Domain types

### Document Retrieve Response

- `DocumentRetrieveResponse object`

  Project document information for compliance responses.

  Fields: see [Get project document content](documents/retrieve.md).

### Document Delete Response

- `DocumentDeleteResponse object`

  Response for deleting a project document.

  Fields: see [Delete project document](documents/delete.md).

### Document Metadata Response

- `DocumentMetadataResponse object`

  Project document metadata for GET /v1/compliance/apps/projects/documents/{document_id}/metadata.

  Returns metadata only. Use the sibling endpoint (without `/metadata`)
  to fetch the document text content.

  Fields: see [Get project document metadata](documents/metadata.md).
