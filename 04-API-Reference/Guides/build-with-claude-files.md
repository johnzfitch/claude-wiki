---
title: "Files API - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/files"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:28:25Z"
tags: ["api", "billing", "rag"]
---

# Files API

Upload files once, reference them by file_id in Messages requests, and download outputs created by skills or the code execution tool.

report.pdfUploaded once

`file_id: file_01…`Request 1

`file_id: file_01…`Request 2

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- Claude API
- Claude Platform on AWS
- Google CloudAnthropic managed
- Microsoft FoundryHosted on Anthropic

ZDR  
- Not eligible

HIPAA  
- Not eligible

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

Refer to an uploaded file by its `file_id` in a `document`, `image` or `container_upload` block.

Managed Agents

Mount files in the session’s sandbox, or refer to a `file_id` in a `user.message` event.

The Files API lets you upload and manage files to use with the Claude API without re-uploading content with each request. This is particularly useful when using the [code execution tool](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md) to provide inputs (for example, datasets and documents) and then download outputs (for example, charts). You can [explore the API reference directly](../Endpoints/files-upload.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return., in addition to this guide.

## File type support

Referencing a `file_id` in a Messages request is supported on all models that support the given file type. [Images](build-with-claude-vision.md) are supported on all current Claude models. For [PDFs](build-with-claude-pdf-support.md) and [other file types with the code execution tool](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#availability-feature-support), see the linked pages for model support.

## How the Files API works

The Files API provides a create-once, use-many-times approach for working with files:

- **Upload files** to Anthropic’s secure storage and receive a unique `file_id`
- **Download files** that are created by skills or the code execution tool
- **Reference files** in [Messages](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. requests using the `file_id` instead of re-uploading content
- **Manage your files** with list, retrieve, and delete operations



Uploaded files are accessible to your entire workspace

Files are not scoped to an end user, conversation, or session. Any API key with access to a workspace can access any files uploaded to that workspace. Every service account, and every user whose organization role allows API access, can use the Default Workspace in addition to any workspace you add them to, so keep files that must stay separate in their own workspace and access them only with [keys scoped to that workspace](../Other/manage-claude-workspaces.md#api-keys-and-resource-scoping). Never accept `file_id` values from end users or other untrusted sources: a user-supplied file ID would let one user of your application read content that another user uploaded. Treat file IDs as server-side references, and keep the mapping between your users and their files in your application.

If you are building a multitenant application on the Files API, create a separate [workspace](../Other/manage-claude-workspaces.md) for each tenant. The workspace is the isolation boundary for files, so a workspace for each tenant gives that tenant’s data hard isolation from every other tenant. Each organization can have up to 1,000 workspaces by default. Contact your account team if you need more.

On the following platforms, your cloud provider’s IAM controls access to workspaces:

- **Claude Platform on AWS:** An IAM policy can name a workspace to grant or deny access to it.
- **Claude Models on Google Cloud (Anthropic managed):** An IAM role applies to every workspace in the Google Cloud project. Workspaces in one project don’t limit who can read, use, or manage their resources.

Before you rely on workspaces to separate tenants on these platforms, read [Access on cloud platforms](../Other/manage-claude-workspaces.md#access-on-cloud-platforms).

## How to use the Files API

### Uploading a file

Upload a file to reference in future API calls:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
uploaded = client.files.upload(
    file=("document.pdf", open("/path/to/document.pdf", "rb"), "application/pdf"),
)
file_id = uploaded.id
print(file_id)
```

The response from uploading a file includes:

Response



```python
{
  "id": "file_011CNha8iCJcU1wXNR6q4V8w",
  "type": "file",
  "filename": "document.pdf",
  "mime_type": "application/pdf",
  "size_bytes": 1024000,
  "created_at": "2025-01-01T00:00:00Z",
  "downloadable": false,
  "expires_at": null
}
```

[`downloadable`](../Endpoints/files.md#file_metadata.downloadable)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. is `false` for files you upload. Only files created by [skills](build-with-claude-skills-guide.md) or the [code execution tool](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md) can be downloaded. See [Downloading a file](#downloading-a-file).

The API reference describes every field of the file object.



FileMetadata object{ type: "file", id, created_at, 5 more }



type: "file"

Object type.

For files, this is always `"file"`.



id: string

Unique object identifier.

The format and length of IDs may change over time.



created_at: string

RFC 3339 datetime string representing when the file was created.

formatdate-time



filename: string

Original filename of the uploaded file.

minLength1

maxLength500



mime_type: string

MIME type of the file.

minLength1

maxLength255



size_bytes: number

Size of the file in bytes.

minimum0



downloadable: optional boolean

Whether the file can be downloaded.

defaultfalse



expires_at: optional string or null

RFC 3339 datetime string representing when the file will expire and become unavailable for download. Null if the file does not expire. For files uploaded with `expires_in_seconds`, this is the upload time plus that value.

formatdate-time

### Using a file in messages

Once uploaded, reference the file by passing the `id` from the upload response as `file_id`:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Please summarize this document for me."},
                {
                    "type": "document",
                    "source": {
                        "type": "file",
                        "file_id": file_id,
                    },
                },
            ],
        }
    ],
)
print(response)
```

### File types and content blocks

The Files API supports different file types that correspond to different content block types:

| File type | MIME type | Content block type | Use case |
|:---|:---|:---|:---|
| PDF | `application/pdf` | `document` | Text analysis, document processing |
| Plain text | `text/plain` | `document` | Text analysis, processing |
| Images | `image/jpeg`, `image/png`, `image/gif`, `image/webp` | `image` | Image analysis, visual tasks |
| Datasets, others (see [Upload and analyze your own files](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#upload-and-analyze-your-own-files)) | Varies | `container_upload` | Data analysis, visualization |

#### Document blocks

For PDFs and text files, use the `document` content block:

```python
{
  "type": "document",
  "source": {
    "type": "file",
    "file_id": "file_011CNha8iCJcU1wXNR6q4V8w"
  },
  "title": "Document Title", // Optional
  "context": "Context about the document", // Optional
  "citations": { "enabled": true } // Optional, enables citations
}
```



#### Image blocks

For images, use the `image` content block:

```python
{
  "type": "image",
  "source": {
    "type": "file",
    "file_id": "file_011CPMxVD3fHLUhvTqtsQA5w"
  }
}
```



#### Container upload blocks

To [send a file to the code execution tool](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#upload-and-analyze-your-own-files), use the `container_upload` content block:

```python
{
  "type": "container_upload",
  "file_id": "file_011CNha8iCJcU1wXNR6q4V8w"
}
```



### Working with other file formats

For file types that the `document` block doesn’t support (for example, .docx and .xlsx), convert the files to plain text and include the content directly in your message. Files that are already plain text, such as .csv and .md files, can either be read in this way or uploaded through the Files API with an explicit `text/plain` content type. To analyze datasets instead of reading them as text, upload them for the code execution tool using a `container_upload` block (see [Upload and analyze your own files](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#upload-and-analyze-your-own-files)).

The following examples read a text file and send its contents as plain text:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()

# Read the text file
with open("document.txt") as f:
    text_content = f.read()

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "text",
                    "text": f"""Here's the document content:

{text_content}

Please summarize this document.""",
                }
            ],
        }
    ],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```



For .docx files containing images, convert them to PDF format first, then use [PDF support](build-with-claude-pdf-support.md) to take advantage of the built-in image parsing. This allows using citations from the PDF document.

### Managing files

#### List files

Retrieve a list of your uploaded files. The endpoint is paginated: each request returns up to [`limit`](../Endpoints/files-list.md#list.limit)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. files (20 by default, and at most 1,000), and the response’s [`next_page`](../Endpoints/files-list.md#list.response.next_page)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. cursor fetches the next page when passed back as the [`page`](../Endpoints/files-list.md#list.page)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. parameter. Files are ordered newest first. See the [List Files API reference](../Endpoints/files-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. The SDK returns the first page and provides [auto-pagination](../Endpoints/overview.md#pagination) helpers.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client = anthropic.Anthropic()
files = client.files.list()
print(files)
```

To check a known set of files in one request instead of paging, pass up to 100 file IDs as `ids[]` query parameters. An `ids[]` request differs from a paged list in three ways:

- You can’t combine `ids[]` with `page` or `limit`.
- The response is always a single page (`next_page` is `null`).
- If an ID doesn’t resolve to a file in your workspace, the API leaves that ID out of `data` without returning an error. To find the IDs that the API left out, compare the returned IDs against the requested IDs.

#### Get file metadata

Retrieve information about a specific file:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
file = client.files.retrieve_metadata(file_id)
print(file)
```

#### Delete a file

Delete a file from your workspace:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
client.files.delete(file_id)
```

### Downloading a file

Download files that [skills](build-with-claude-skills-guide.md) or the [code execution tool](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md) created. Files you upload cannot be downloaded. The `file_id` of a generated file appears in the [`bash_code_execution_tool_result` content block](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#retrieve-generated-files) of the Messages response that created the file. Use that `file_id` in the download request:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
file_content = client.files.download(file_id)

file_content.write_to_file("downloaded_file.txt")
```



A file is downloadable only when its metadata shows `"downloadable": true`, which is the case for files created by skills or the code execution tool. Downloading a file you uploaded returns a 400 error.

On the Claude API, supported image, video, and audio files that Claude produces with the code execution tool, including files created by skills, carry signed C2PA Content Credentials when you download them. See [Content Credentials on generated files](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#content-credentials-on-generated-files) for what the credential contains and how to verify it.

## File storage and limits

### Storage limits

- **Maximum file size:** 500 MB for each file
- **Total storage:** 1 TB for each organization

### File lifecycle

- Files are scoped to the workspace they were uploaded in. Any request in the same workspace can reference them; never accept file IDs from untrusted sources (see the [workspace access warning](#workspace-scoped-access)).
- Files cannot be modified or renamed after upload. To change a file’s content, upload a new file and delete the old one.
- Files persist until you delete them with the `DELETE /v1/files/{file_id}` endpoint or they reach their `expires_at`.
- Deleted files cannot be recovered.
- Files are inaccessible through the API shortly after deletion, but they may persist in active Messages API calls and associated tool uses.
- Files that users delete will be deleted in accordance with Anthropic’s [data retention policy](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data).

### File expiration

To have a file expire automatically, include an [`expires_in_seconds`](../Endpoints/files-upload.md#upload.expires_in_seconds)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. form field when you upload it. The value is an integer number of seconds between 3,600 (1 hour) and 7,776,000 (90 days). The resulting [`expires_at`](../Endpoints/files.md#file_metadata.expires_at)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. timestamp (RFC 3339) appears on every file response and is `null` for files uploaded without an expiration. Expiration is set once at upload and cannot be changed.

When a file reaches its `expires_at`:

- Downloading its content (`GET /v1/files/{file_id}/content`) returns a 404 error.
- A Messages request that references the file fails before inference.
- Its metadata (`GET /v1/files/{file_id}`) remains readable for up to 30 days, with `expires_at` in the past.
- It continues to appear in list responses during that window; compare `expires_at` to the current time to filter expired files.

Deleting an expired file with `DELETE /v1/files/{file_id}` removes its metadata immediately instead of waiting for the 30-day window to elapse.



Expiration is a lifecycle feature, not a guaranteed-deletion control. After `expires_at`, file content is no longer retrievable through the API and is released from your storage quota; the underlying content may be retained for a limited period thereafter for safety review before permanent deletion, and file metadata remains visible for up to 30 days after expiration. To delete a file before its scheduled expiration, use `DELETE /v1/files/{file_id}`.

### Audit logging

Where you audit Files API requests depends on how you make them.

When your organization’s [Compliance API](../Other/manage-claude-compliance-api.md) is on, its [Activity Feed](../Other/manage-claude-compliance-activity-feed.md) records these operations from the Claude Console, a [CLI sign-in](../Other/manage-claude-authentication.md#sign-in-with-the-cli), or a [Developer API key](../Other/manage-claude-api-keys.md):

| Operation | Request | Activity type |
|:---|:---|:---|
| Upload | `POST /v1/files` | `platform_file_uploaded` |
| Content download | `GET /v1/files/{file_id}/content` | `platform_file_content_downloaded` |
| Deletion | `DELETE /v1/files/{file_id}` | `platform_file_deleted` |

The Activity Feed doesn’t record listing files or retrieving file metadata. It also doesn’t record operations that occur while the Compliance API is off, and you can’t recover those records later. Before you rely on this audit trail, turn the Compliance API on. [Set up the Compliance API](../Other/manage-claude-compliance-api-access.md) says who can do that.

On the following platforms, turn on the cloud provider’s logs to audit Files API requests:

- **[Claude Platform on AWS](build-with-claude-claude-platform-on-aws.md#monitoring-and-logging):** AWS CloudTrail data events.
- **[Claude Models on Google Cloud (Anthropic managed)](build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#monitoring-and-logging):** Data Access logs in Cloud Audit Logs. These logs can miss actions in the Claude Console. For those, turn on the Compliance API and use its Activity Feed.

## Migrate from `files-api-2025-04-14`

The Files API is out of beta and needs no beta header. Migrating off `files-api-2025-04-14` is optional: requests that send it keep working and keep returning the beta response shapes, so an existing integration keeps working until you change it. Removing the header switches those requests to the shapes documented on this page:

|  | With `files-api-2025-04-14` | Without the header |
|----|----|----|
| List response | `{ data, has_more, first_id, last_id }` | `{ data, next_page }`; pass `next_page` back as the `page` query parameter |
| List cursors | `before_id`, `after_id` | `page`, or up to 100 `ids[]` (`before_id` and `after_id` return a 400 error) |
| `expires_at` on file objects | Not returned | Always present; `null` when the file has no expiration |
| `Content-Type` on the uploaded file part | Required | Optional; the type is detected when omitted |

To migrate:

1.  **Remove the beta header.** Drop `anthropic-beta: files-api-2025-04-14` from your requests. With the SDK, call `client.files` instead of `client.beta.files`; keeping `client.beta.files` works only on the [SDK releases that no longer send the header](#sdk-beta-namespace). Earlier releases send it from `client.beta.files` even when you pass no beta names.
2.  **Update pagination.** Replace `after_id`/`before_id` loops with the `page`/`next_page` cursor, or use the SDK auto-pagination helpers shown in [Managing files](#managing-files).
3.  **Read `expires_at`.** The field appears only without the header; `null` means the file has no expiration (see [File expiration](#file-expiration)).

### SDK beta namespace

The SDK offers the Files API in two namespaces. This page uses the stable namespace, and Files features that are in beta use the beta namespace.

Starting with your SDK’s release in the following table, the beta namespace differs from the one in earlier releases in two ways:

- It no longer sends `files-api-2025-04-14`.
- It returns the same shapes as the stable namespace but under `Beta`-prefixed type names.

The table also gives each SDK’s namespace names and where the beta namespace takes betas:

| SDK | Stable namespace | Beta namespace | Beta namespace changed in | Betas go in |
|----|----|----|----|----|
| Python | `client.files` | `client.beta.files` | 1.2.0 | `betas` |
| TypeScript | `client.files` | `client.beta.files` | 0.122.0 | `betas` |
| C# | `client.Files` | `client.Beta.Files` | 12.44.0 | `Betas` |
| Go | `client.Files` | `client.Beta.Files` | 1.68.0 | `Betas` |
| Java | `client.files()` | `client.beta().files()` | 2.59.0 | `.addBeta()` |
| PHP | `$client->files` | `$client->beta->files` (classes in `Anthropic\Beta`) | 0.45.0 | `betas` |
| Ruby | `client.files` | `client.beta.files` | 1.67.0 | `betas` |
| Rust | `client.files()` | `client.beta().files()` | 0.1.0, the first release | `.add_beta()` |

For a Files feature that’s in beta, use the beta namespace and pass the feature’s beta as the table shows. For example, under a Managed Agents beta header, `scope_id` limits a file list to the files of one session. To use `scope_id`, see [Listing and downloading session files](../Other/managed-agents-files.md#listing-and-downloading-session-files).

In releases before your SDK’s release in the table, the beta namespace’s types match the shapes that `files-api-2025-04-14` returns. If you depend on those types, stay on such a release until you migrate off them.

Requests that carry `anthropic-beta: managed-agents-2026-04-01` without `files-api-2025-04-14` receive the shapes on this page with one compatibility affordance on `GET /v1/files`: `before_id` and `after_id` are still accepted (not combinable with `page` or `ids[]`), and the list response includes `has_more`, `first_id`, and `last_id` alongside `next_page`. Later Managed Agents beta versions receive the plain shape.

## Error handling

Common errors when using the Files API include:

- **File not found (404):** The specified `file_id` doesn’t exist or you don’t have access to it.
- **Invalid file type (400):** The file type doesn’t match the content block type (for example, using an image file in a document block).
- **Not downloadable (400):** Files you upload have `"downloadable": false` and cannot be downloaded. Only files created by skills or the code execution tool can be downloaded.
- **Exceeds context window size (400):** The file is larger than the context window size (for example, using a 500 MB plain text file in a `/v1/messages` request).
- **Invalid file name (400):** The file name doesn’t meet the length requirements (1–255 characters) or contains forbidden characters (`<`, `>`, `:`, `"`, `|`, `?`, `*`, `\`, `/`, or Unicode characters 0–31).
- **File too large (413):** The file exceeds the 500 MB limit.
- **Storage limit exceeded (400):** Your organization has reached the 1 TB storage limit.

Output



```python
{
  "type": "error",
  "error": {
    "type": "not_found_error",
    "message": "File `file_011CNha8iCJcU1wXNR6q4V8w` not found."
  },
  "request_id": "req_011CQFYcrRp7mCHLDsAYT8Qt"
}
```

## Usage and billing

Files API operations are free:

- Uploading files
- Downloading files
- Listing files
- Getting file metadata
- Deleting files

File content used in Messages requests is priced as input tokens.

### Rate limits

File-related API calls are limited to approximately 500 requests per minute. To request a higher limit, [contact sales](mailto:sales@anthropic.com).

## Next steps



[PDF support](build-with-claude-pdf-support.md)

Process PDFs with Claude. Extract text, analyze charts, and understand visual content from your documents.



[Code execution tool](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md)

Run Python and Bash code in a sandboxed container to analyze data, generate files, and iterate on solutions.



[Vision](build-with-claude-vision.md)

Process and analyze visual input and generate text and code from images.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

APIs  
- Messages API
- Managed Agents

Models  
- All models

Claude Platform on AWS

APIs  
- Messages API
- Managed Agents

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

APIs  
- Messages API
- Managed Agents

Models  
- All models

Microsoft Foundry (hosted on Anthropic)

API  
- Messages API

Models  
- All models

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/files`

Zero data retention  
Not eligibleFiles retained until explicitly deleted or they reach their configured expiration. [Learn more](build-with-claude-files.md#data-retention)

HIPAA  
Not eligible

[PreviousReleases](../Agents-Tools/agents-and-tools-mcp-tunnels-claude-enterprise-releases.md)[NextPDF support](build-with-claude-pdf-support.md)
