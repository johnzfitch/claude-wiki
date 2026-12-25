---
title: "Attachments"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/projects/attachments
description: "List project attachments"
---

# Attachments

## List project attachments

**GET** `/v1/compliance/apps/projects/{project_id}/attachments`

List files and documents attached to a project.

List files and project documents attached to the project referenced by project_id.
This includes the IDs of attached files, and attached project documents.

The raw binary content of attached files can be downloaded using the
GET /v1/compliance/apps/chats/files/{claude_file_id}/content endpoint.

The text content of attached project documents can be fetched using the
GET /v1/compliance/apps/projects/documents/{claude_proj_doc_id} endpoint.

[Parameters, response and examples](attachments/list.md)

## Domain types

### Attachment List Response

- `AttachmentListResponse = ProjectFile or ProjectDoc`

  Fields: see [List project attachments](attachments/list.md).
