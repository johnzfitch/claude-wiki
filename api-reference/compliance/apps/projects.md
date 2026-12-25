---
title: "Projects"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/projects
description: "Attachments, Collaborators, Delete project, Documents, List projects, Get project details"
---

# Projects

## List projects

**GET** `/v1/compliance/apps/projects`

Lists project metadata with filtering capabilities. Results
are sorted chronologically (time ascending) by created_at.

[Parameters, response and examples](projects/list.md)

## Get project details

**GET** `/v1/compliance/apps/projects/{project_id}`

Get detailed information for a specific project.

[Parameters, response and examples](projects/retrieve.md)

## Delete project

**DELETE** `/v1/compliance/apps/projects/{project_id}`

Delete a project for compliance purposes.

Hard-deletes the project and all its associated data including:

- All project documents and files
- All role assignments
- Knowledge base (if RAG is enabled)
- Sync sources

Project must have no attached chats - returns 409 if chats exist.

[Parameters, response and examples](projects/delete.md)

## Domain types

### Project Retrieve Response

- `ProjectRetrieveResponse object`

  Detailed project information for compliance responses.

  Fields: see [Get project details](projects/retrieve.md).

### Project List Response

- `ProjectListResponse object`

  Project information for compliance responses.

  Fields: see [List projects](projects/list.md).

### Project Delete Response

- `ProjectDeleteResponse object`

  Response for deleting a Claude project.

  Fields: see [Delete project](projects/delete.md).

## Projects › Attachments

### List project attachments

**GET** `/v1/compliance/apps/projects/{project_id}/attachments`

List files and documents attached to a project.

List files and project documents attached to the project referenced by project_id.
This includes the IDs of attached files, and attached project documents.

The raw binary content of attached files can be downloaded using the
GET /v1/compliance/apps/chats/files/{claude_file_id}/content endpoint.

The text content of attached project documents can be fetched using the
GET /v1/compliance/apps/projects/documents/{claude_proj_doc_id} endpoint.

[Parameters, response and examples](projects/attachments/list.md)

## Projects › Collaborators

### List project collaborators

**GET** `/v1/compliance/apps/projects/{project_id}/collaborators`

List the users, groups, and organization-wide grants on a project.

Each entry represents one active role assignment on the project. Principals
are returned as a discriminated union on `type` — an individual user, an
RBAC group, the whole organization, or all holders of an organization-level
role.

[Parameters, response and examples](projects/collaborators/list.md)

## Projects › Documents

### Get project document content

**GET** `/v1/compliance/apps/projects/documents/{document_id}`

Get detailed information for a specific project document.

[Parameters, response and examples](projects/documents/retrieve.md)

### Get project document metadata

**GET** `/v1/compliance/apps/projects/documents/{document_id}/metadata`

Returns metadata for a project document, without the content body.

Use the sibling `GET /v1/compliance/apps/projects/documents/{document_id}`
endpoint to fetch the document text. The `md5` and `size_bytes`
fields here are computed over the UTF-8 encoding of that text, so a DLP
consumer can dedupe or match hashes without downloading every document.

[Parameters, response and examples](projects/documents/metadata.md)

### Delete project document

**DELETE** `/v1/compliance/apps/projects/documents/{document_id}`

Delete a project document for compliance purposes.

Hard-deletes the project document permanently.

[Parameters, response and examples](projects/documents/delete.md)
