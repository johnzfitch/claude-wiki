---
title: "Files API"
source_url: https://platform.claude.com/docs/en/build-with-claude/files
description: "Upload files once, reference them by file_id in Messages requests, and download outputs created by skills or the code execution tool."
updated: 2026-12-06
---

# Files API

**API support**: Usage differs by product.

* **Messages API**: Refer to an uploaded file by its `file_id` in a `document`, `image` or `container_upload` block.
* **Managed Agents**: Mount files in the session’s sandbox, or refer to a `file_id` in a `user.message` event.

The Files API lets you upload and manage files to use with the Claude API without re-uploading content with each request. This is particularly useful when using the [code execution tool](../agents-and-tools/tool-use/code-execution-tool.md) to provide inputs (for example, datasets and documents) and then download outputs (for example, charts). You can [explore the API reference directly](../../api-reference/files/upload.md), in addition to this guide.

## File type support

Referencing a `file_id` in a Messages request is supported on all models that support the given file type. [Images](vision.md) are supported on all current Claude models. For [PDFs](pdf-support.md) and [other file types with the code execution tool](../agents-and-tools/tool-use/code-execution-tool.md#availability), see the linked pages for model support.

## How the Files API works

The Files API provides a create-once, use-many-times approach for working with files:

* **Upload files** to Anthropic’s secure storage and receive a unique `file_id`
* **Download files** that are created by skills or the code execution tool
* **Reference files** in [Messages](../../api-reference/messages/create.md) requests using the `file_id` instead of re-uploading content
* **Manage your files** with list, retrieve, and delete operations

> [!WARNING]
> **Uploaded files are accessible to your entire workspace**
>
> Files are not scoped to an end user, conversation, or session. Any API key with access to a workspace can access any files uploaded to that workspace. Every service account, and every user whose organization role allows API access, can use the Default Workspace in addition to any workspace you add them to, so keep files that must stay separate in their own workspace and access them only with [keys scoped to that workspace](../manage-claude/workspaces.md#api-keys-and-resource-scoping). Never accept `file_id` values from end users or other untrusted sources: a user-supplied file ID would let one user of your application read content that another user uploaded. Treat file IDs as server-side references, and keep the mapping between your users and their files in your application.

If you are building a multitenant application on the Files API, create a separate [workspace](../manage-claude/workspaces.md) for each tenant. The workspace is the isolation boundary for files, so a workspace for each tenant gives that tenant’s data hard isolation from every other tenant. Each organization can have up to 1,000 workspaces by default. Contact your account team if you need more.

On the following platforms, your cloud provider’s IAM controls access to workspaces:

* **Claude Platform on AWS:** An IAM policy can name a workspace to grant or deny access to it.
* **Claude Models on Google Cloud (Anthropic managed):** An IAM role applies to every workspace in the Google Cloud project. Workspaces in one project don’t limit who can read, use, or manage their resources.

Before you rely on workspaces to separate tenants on these platforms, read [Access on cloud platforms](../manage-claude/workspaces.md#access-on-cloud-platforms).

## How to use the Files API

### Uploading a file

Upload a file to reference in future API calls:

**cURL**

```bash
curl -X POST https://api.anthropic.com/v1/files \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -F "file=@/path/to/document.pdf"
```

**CLI**

```bash
ant files upload --file /path/to/document.pdf
```

**Python**

```python
uploaded = client.files.upload(
    file=("document.pdf", open("/path/to/document.pdf", "rb"), "application/pdf"),
)
file_id = uploaded.id
print(file_id)
```

**TypeScript**

```typescript
const uploaded = await client.files.upload({
  file: await toFile(createReadStream("/path/to/document.pdf"), undefined, {
    type: "application/pdf"
  })
});
console.log(uploaded.id);
```

**C#**

```csharp
var uploaded = await client.Files.Upload(
    new FileUploadParams
    {
        File = new BinaryContent
        {
            Stream = File.OpenRead("/path/to/document.pdf"),
            FileName = "document.pdf",
            ContentType = new("application/pdf")
        }
    });

var fileId = uploaded.ID;
Console.WriteLine(fileId);
```

**Go**

```go
f, err := os.Open("/path/to/document.pdf")
if err != nil {
	log.Fatal(err)
}
defer f.Close()

response, err := client.Files.Upload(context.Background(),
	anthropic.FileUploadParams{
		File: anthropic.File(f, "document.pdf", "application/pdf"),
	})
if err != nil {
	log.Fatal(err)
}

fileID := response.ID
fmt.Println(fileID)
```

**Java**

```java
FileMetadata file = client.files().upload(
    FileUploadParams.builder()
        .file(MultipartField.<InputStream>builder()
            .value(Files.newInputStream(Path.of("/path/to/document.pdf")))
            .filename("document.pdf")
            .contentType("application/pdf")
            .build())
        .build()
);

String fileId = file.id();
IO.println(fileId);
```

**PHP**

```php
$document = fopen('/path/to/document.pdf', 'rb')
    ?: throw new \RuntimeException('Could not open /path/to/document.pdf.');

$file = $client->files->upload(
    file: FileParam::fromResource($document, contentType: 'application/pdf'),
);

$fileId = $file->id;
echo $fileId;
```

**Ruby**

```ruby
file = client.files.upload(
  file: Anthropic::FilePart.new(
    Pathname("/path/to/document.pdf"),
    content_type: "application/pdf"
  )
)

file_id = file.id
puts file_id
```

**Rust**

```rust
let upload = Upload::from_path("/path/to/document.pdf")
    .await?
    .content_type("application/pdf");
let uploaded = client.files().upload(upload).await?;
let file_id = uploaded.id;
println!("{file_id}");
```

The response from uploading a file includes:

**Response**

```json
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

[`downloadable`](../../api-reference/files.md#file_metadata.downloadable) is `false` for files you upload. Only files created by [skills](skills-guide.md) or the [code execution tool](../agents-and-tools/tool-use/code-execution-tool.md) can be downloaded. See [Downloading a file](#downloading-a-file).

The API reference describes every field of the file object.

(See `file_metadata` on `files` in [the API reference](../../api-reference/files.md#file-metadata).)

### Using a file in messages

Once uploaded, reference the file by passing the `id` from the upload response as `file_id`:

**cURL**

```bash
curl -X POST https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "messages": [
      {
        "role": "user",
        "content": [
          {
            "type": "text",
            "text": "Please summarize this document for me."
          },
          {
            "type": "document",
            "source": {
              "type": "file",
              "file_id": "'"$FILE_ID"'"
            }
          }
        ]
      }
    ]
  }'
```

**CLI**

```bash
ant messages create <<YAML
model: claude-opus-5-6
max_tokens: 1024
messages:
  - role: user
    content:
      - type: text
        text: Please summarize this document for me.
      - type: document
        source:
          type: file
          file_id: $FILE_ID
YAML
```

**Python**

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

**TypeScript**

```typescript
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content: [
        {
          type: "text",
          text: "Please summarize this document for me."
        },
        {
          type: "document",
          source: {
            type: "file",
            file_id: uploaded.id
          }
        }
      ]
    }
  ]
});

console.log(response);
```

**C#**

```csharp
var response = await client.Messages.Create(
    new MessageCreateParams
    {
        Model = Model.ClaudeOpus5_6,
        MaxTokens = 1024,
        Messages =
        [
            new UserMessageParam
            {
                Content = new List<ContentBlockParam>
                {
                    new TextBlockParam { Text = "Please summarize this document for me." },
                    new DocumentBlockParam
                    {
                        Source = new FileDocumentSource { FileID = fileId }
                    }
                }
            }
        ]
    });

Console.WriteLine(response);
```

**Go**

```go
msg, err := client.Messages.New(context.Background(),
	anthropic.MessageNewParams{
		Model:     anthropic.ModelClaudeOpus5_6,
		MaxTokens: 1024,
		Messages: []anthropic.MessageParam{
			anthropic.NewUserMessage(
				anthropic.NewTextBlock("Please summarize this document for me."),
				anthropic.NewDocumentBlock(anthropic.FileDocumentSourceParam{
					FileID: fileID,
				}),
			),
		},
	})
if err != nil {
	log.Fatal(err)
}

fmt.Println(msg)
```

**Java**

```java
MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(1024)
    .addUserMessageOfContentBlockParams(List.of(
        ContentBlockParam.ofText(TextBlockParam.builder()
            .text("Please summarize this document for me.")
            .build()),
        ContentBlockParam.ofDocument(DocumentBlockParam.builder()
            .fileSource(fileId)
            .build())
    ))
    .build();

Message message = client.messages().create(params);
IO.println(message);
```

**PHP**

```php
$response = $client->messages->create(
    maxTokens: 1024,
    messages: [
        [
            'role' => 'user',
            'content' => [
                ['type' => 'text', 'text' => 'Please summarize this document for me.'],
                [
                    'type' => 'document',
                    'source' => [
                        'type' => 'file',
                        'fileID' => $fileId,
                    ],
                ],
            ],
        ],
    ],
    model: Model::CLAUDE_OPUS_5_6,
);

echo $response;
```

**Ruby**

```ruby
response = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content: [
        { type: "text", text: "Please summarize this document for me." },
        {
          type: "document",
          source: {
            type: "file",
            file_id: file_id
          }
        }
      ]
    }
  ]
)

puts response
```

**Rust**

```rust
let question = MessageParam::user([
    ContentBlockParam::text("Please summarize this document for me."),
    DocumentBlockParam::from_file_id(&file_id).into(),
]);
let params = MessageCreateParams::builder()
    .model(Model::ClaudeOpus5_6)
    .max_tokens(1024)
    .messages([question])
    .build();
let response = client.messages().create(params).await?;
println!("{response:#?}");
```

### File types and content blocks

The Files API supports different file types that correspond to different content block types:

| File type | MIME type | Content block type | Use case |
| --- | --- | --- | --- |
| PDF | `application/pdf` | `document` | Text analysis, document processing |
| Plain text | `text/plain` | `document` | Text analysis, processing |
| Images | `image/jpeg`, `image/png`, `image/gif`, `image/webp` | `image` | Image analysis, visual tasks |
| Datasets, others (see [Upload and analyze your own files](../agents-and-tools/tool-use/code-execution-tool.md#upload-and-analyze-your-own-files)) | Varies | `container_upload` | Data analysis, visualization |

#### Document blocks

For PDFs and text files, use the `document` content block:

```json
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

#### Image blocks

For images, use the `image` content block:

```json
{
  "type": "image",
  "source": {
    "type": "file",
    "file_id": "file_011CPMxVD3fHLUhvTqtsQA5w"
  }
}
```

#### Container upload blocks

To [send a file to the code execution tool](../agents-and-tools/tool-use/code-execution-tool.md#upload-and-analyze-your-own-files), use the `container_upload` content block:

```json
{
  "type": "container_upload",
  "file_id": "file_011CNha8iCJcU1wXNR6q4V8w"
}
```

### Working with other file formats

For file types that the `document` block doesn’t support (for example, .docx and .xlsx), convert the files to plain text and include the content directly in your message. Files that are already plain text, such as .csv and .md files, can either be read in this way or uploaded through the Files API with an explicit `text/plain` content type. To analyze datasets instead of reading them as text, upload them for the code execution tool using a `container_upload` block (see [Upload and analyze your own files](../agents-and-tools/tool-use/code-execution-tool.md#upload-and-analyze-your-own-files)).

The following examples read a text file and send its contents as plain text:

**cURL**

```bash
# Encode the text of the file as a JSON string so that quotes and line breaks are safe
TEXT_JSON=$(jq -Rs . document.txt)

curl https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d @- <<EOF
{
  "model": "claude-opus-5-6",
  "max_tokens": 1024,
  "messages": [
    {
      "role": "user",
      "content": [
        {"type": "text", "text": "Here's the document content:"},
        {"type": "text", "text": ${TEXT_JSON}},
        {"type": "text", "text": "Please summarize this document."}
      ]
    }
  ]
}
EOF
```

**CLI**

```bash
# The "@./path" reference inlines the file contents directly into the field.
ant messages create --model claude-opus-5-6 --max-tokens 1024 <<'YAML'
messages:
  - role: user
    content:
      - type: text
        text: "Here's the document content:"
      - type: text
        text: "@./document.txt"
      - type: text
        text: "Please summarize this document."
YAML
```

**Python**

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

**TypeScript**

```typescript
import fs from "node:fs/promises";
// ...
const client = new Anthropic();

// Read the text file
const textContent = await fs.readFile("document.txt", "utf-8");

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content: [
        {
          type: "text",
          text: `Here's the document content:

${textContent}

Please summarize this document.`
        }
      ]
    }
  ]
});

const textBlock = response.content.find((block) => block.type === "text");
console.log(textBlock?.text);
```

**C#**

```csharp
AnthropicClient client = new();

// Read the text file
string textContent = await File.ReadAllTextAsync("document.txt");

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 1024,
    Messages = [new UserMessageParam
    {
        Content = $"""
            Here's the document content:

            {textContent}

            Please summarize this document.
            """
    }]
};

var message = await client.Messages.Create(parameters);
foreach (var block in message.Content)
{
    if (block.TryPickText(out var textBlock))
    {
        Console.WriteLine(textBlock.Text);
    }
}
```

**Go**

```go
client := anthropic.NewClient()

// Read the text file
textContent, err := os.ReadFile("document.txt")
if err != nil {
	log.Fatal(err)
}

response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 1024,
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock(
			fmt.Sprintf("Here's the document content:\n\n%s\n\nPlease summarize this document.", string(textContent)),
		)),
	},
})
if err != nil {
	log.Fatal(err)
}

for _, block := range response.Content {
	if textBlock, ok := block.AsAny().(anthropic.TextBlock); ok {
		fmt.Println(textBlock.Text)
	}
}
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

// Read the text file
String textContent = Files.readString(Path.of("document.txt"));

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(1024L)
    .addUserMessage(
        """
        Here's the document content:

        %s

        Please summarize this document.""".formatted(textContent)
    )
    .build();

Message response = client.messages().create(params);
response.content().stream()
    .flatMap(block -> block.text().stream())
    .forEach(textBlock -> IO.println(textBlock.text()));
```

**PHP**

```php
$client = new Client();

// Read the text file
$textContent = file_get_contents('document.txt')
    ?: throw new \RuntimeException('Could not read document.txt.');

$message = $client->messages->create(
    maxTokens: 1024,
    messages: [
        [
            'role' => 'user',
            'content' => [
                [
                    'type' => 'text',
                    'text' => <<<TEXT
                        Here's the document content:

                        {$textContent}

                        Please summarize this document.
                        TEXT
                ]
            ]
        ]
    ],
    model: Model::CLAUDE_OPUS_5_6,
);

foreach ($message->content as $block) {
    if ($block instanceof \Anthropic\Messages\TextBlock) {
        echo $block->text, PHP_EOL;
    }
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

# Read the text file
text_content = File.read("document.txt")

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  messages: [
    {
      role: "user",
      content: [
        {
          type: "text",
          text: <<~TEXT.chomp
            Here's the document content:

            #{text_content}

            Please summarize this document.
          TEXT
        }
      ]
    }
  ]
)

message.content.each do |block|
  puts block.text if block.is_a?(Anthropic::Models::TextBlock)
end
```

**Rust**

```rust
#[tokio::main]
async fn main() -> anthropic::Result<()> {
    // ...
    let client = Client::from_env()?;

    // Read the text file
    let text_content = tokio::fs::read_to_string("document.txt").await?;

    let question = MessageParam::user(format!(
        "\
Here's the document content:

{text_content}

Please summarize this document."
    ));
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(1024)
        .messages([question])
        .build();
    let response = client.messages().create(params).await?;
    println!("{}", response.text());
    Ok(())
}
```

> [!NOTE]
> For .docx files containing images, convert them to PDF format first, then use [PDF support](pdf-support.md) to take advantage of the built-in image parsing. This allows using citations from the PDF document.

### Managing files

#### List files

Retrieve a list of your uploaded files. The endpoint is paginated: each request returns up to [`limit`](../../api-reference/files/list.md#query-parameters) files (20 by default, and at most 1,000), and the response’s [`next_page`](../../api-reference/files/list.md#returns) cursor fetches the next page when passed back as the [`page`](../../api-reference/files/list.md#query-parameters) parameter. Files are ordered newest first. See the [List Files API reference](../../api-reference/files/list.md). The SDK returns the first page and provides [auto-pagination](../../api-reference/overview.md#pagination) helpers.

**cURL**

```bash
curl https://api.anthropic.com/v1/files \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21"
```

**CLI**

```bash
# List commands auto-paginate, so --max-items limits the total
ant files list --max-items 10
```

**Python**

```python
client = anthropic.Anthropic()
files = client.files.list()
print(files)
```

**TypeScript**

```typescript
const client = new Anthropic();
const files = await client.files.list();
console.log(files);
```

**C#**

```csharp
AnthropicClient client = new();

var files = await client.Files.List();
Console.WriteLine(files);
```

**Go**

```go
client := anthropic.NewClient()

files, err := client.Files.List(context.TODO(), anthropic.FileListParams{})
if err != nil {
	log.Fatal(err)
}
fmt.Println(files)
```

**Java**

```java
import com.anthropic.models.files.FileListPage;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    FileListPage files = client.files().list();
    IO.println(files);
}
```

**PHP**

```php
$client = new Client();

$files = $client->files->list();
echo $files;
```

**Ruby**

```ruby
client = Anthropic::Client.new

files = client.files.list
puts files
```

**Rust**

```rust
let client = Client::from_env()?;

let files = client.files().list(FileListParams::new()).await?;
println!("{files:#?}");
```

To check a known set of files in one request instead of paging, pass up to 100 file IDs as `ids[]` query parameters. An `ids[]` request differs from a paged list in three ways:

* You can’t combine `ids[]` with `page` or `limit`.
* The response is always a single page (`next_page` is `null`).
* If an ID doesn’t resolve to a file in your workspace, the API leaves that ID out of `data` without returning an error. To find the IDs that the API left out, compare the returned IDs against the requested IDs.

#### Get file metadata

Retrieve information about a specific file:

**cURL**

```bash
curl "https://api.anthropic.com/v1/files/$FILE_ID" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21"
```

**CLI**

```bash
ant files retrieve-metadata --file-id "$FILE_ID"
```

**Python**

```python
file = client.files.retrieve_metadata(file_id)
print(file)
```

**TypeScript**

```typescript
const file = await client.files.retrieveMetadata(uploaded.id);
console.log(file);
```

**C#**

```csharp
var file = await client.Files.RetrieveMetadata(fileId);
Console.WriteLine(file);
```

**Go**

```go
metadata, err := client.Files.GetMetadata(context.TODO(), fileID, anthropic.FileGetMetadataParams{})
if err != nil {
	log.Fatal(err)
}

fmt.Println(metadata)
```

**Java**

```java
FileMetadata metadata = client.files().retrieveMetadata(fileId);

IO.println(metadata);
```

**PHP**

```php
$file = $client->files->retrieveMetadata($fileId);
echo $file;
```

**Ruby**

```ruby
file = client.files.retrieve_metadata(file_id)
puts file
```

**Rust**

```rust
let file = client.files().retrieve_metadata(&file_id).await?;
println!("{file:#?}");
```

#### Delete a file

Delete a file from your workspace:

**cURL**

```bash
curl -X DELETE "https://api.anthropic.com/v1/files/$FILE_ID" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21"
```

**CLI**

```bash
ant files delete --file-id "$FILE_ID"
```

**Python**

```python
client.files.delete(file_id)
```

**TypeScript**

```typescript
await client.files.delete(uploaded.id);
```

**C#**

```csharp
await client.Files.Delete(fileId);
```

**Go**

```go
_, err = client.Files.Delete(context.TODO(), fileID, anthropic.FileDeleteParams{})
if err != nil {
	log.Fatal(err)
}
```

**Java**

```java
client.files().delete(fileId);
```

**PHP**

```php
$client->files->delete($fileId);
```

**Ruby**

```ruby
client.files.delete(file_id)
```

**Rust**

```rust
client.files().delete(&file_id).await?;
```

### Downloading a file

Download files that [skills](skills-guide.md) or the [code execution tool](../agents-and-tools/tool-use/code-execution-tool.md) created. Files you upload cannot be downloaded. The `file_id` of a generated file appears in the [`bash_code_execution_tool_result` content block](../agents-and-tools/tool-use/code-execution-tool.md#retrieve-generated-files) of the Messages response that created the file. Use that `file_id` in the download request:

**cURL**

```bash
curl -X GET "https://api.anthropic.com/v1/files/$FILE_ID/content" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -o downloaded_file.txt
```

**CLI**

```bash
ant files download --file-id "$FILE_ID" --output downloaded_file.txt
```

**Python**

```python
file_content = client.files.download(file_id)

file_content.write_to_file("downloaded_file.txt")
```

**TypeScript**

```typescript
const content = await client.files.download(fileId);

await writeFile("downloaded_file.txt", content.body!);
```

**C#**

```csharp
using var fileContent = await client.Files.Download(fileId);
await using var source = await fileContent.ReadAsStream();
await using var destination = File.Create("downloaded_file.txt");
await source.CopyToAsync(destination);
```

**Go**

```go
func downloadFile(client anthropic.Client, fileID string) error {
	resp, err := client.Files.Download(context.TODO(), fileID, anthropic.FileDownloadParams{})
	if err != nil {
		return err
	}
	defer resp.Body.Close()

	out, err := os.Create("downloaded_file.txt")
	if err != nil {
		return err
	}
	defer out.Close()

	_, err = io.Copy(out, resp.Body)
	return err
}
```

**Java**

```java
try (HttpResponse response = client.files().download(fileId)) {
    try (InputStream body = response.body()) {
        Files.copy(body, Path.of("downloaded_file.txt"),
            StandardCopyOption.REPLACE_EXISTING);
    }
}
```

**PHP**

```php
$fileContent = $client->files->download($fileId);

file_put_contents('downloaded_file.txt', $fileContent);
```

**Ruby**

```ruby
file_content = client.files.download(file_id)

IO.copy_stream(file_content, "downloaded_file.txt")
```

**Rust**

```rust
let file_content = client.files().download(&file_id).await?;

file_content.save_to("downloaded_file.txt").await?;
```

> [!NOTE]
> A file is downloadable only when its metadata shows `"downloadable": true`, which is the case for files created by skills or the code execution tool. Downloading a file you uploaded returns a 400 error.

On the Claude API, supported image, video, and audio files that Claude produces with the code execution tool, including files created by skills, carry signed C2PA Content Credentials when you download them. See [Content Credentials on generated files](../agents-and-tools/tool-use/code-execution-tool.md#content-credentials-on-generated-files) for what the credential contains and how to verify it.

## File storage and limits

### Storage limits

* **Maximum file size:** 500 MB for each file
* **Total storage:** 1 TB for each organization

### File lifecycle

* Files are scoped to the workspace they were uploaded in. Any request in the same workspace can reference them; never accept file IDs from untrusted sources (see the [workspace access warning](#how-the-files-api-works)).
* Files cannot be modified or renamed after upload. To change a file’s content, upload a new file and delete the old one.
* Files persist until you delete them with the `DELETE /v1/files/{file_id}` endpoint or they reach their `expires_at`.
* Deleted files cannot be recovered.
* Files are inaccessible through the API shortly after deletion, but they may persist in active Messages API calls and associated tool uses.
* Files that users delete will be deleted in accordance with Anthropic’s [data retention policy](../../help/privacy-center/how-long-we-store-data-commercial.md).

### File expiration

To have a file expire automatically, include an [`expires_in_seconds`](../../api-reference/files/upload.md#upload.expires_in_seconds) form field when you upload it. The value is an integer number of seconds between 3,600 (1 hour) and 7,776,000 (90 days). The resulting [`expires_at`](../../api-reference/files.md#file_metadata.expires_at) timestamp (RFC 3339) appears on every file response and is `null` for files uploaded without an expiration. Expiration is set once at upload and cannot be changed.

When a file reaches its `expires_at`:

* Downloading its content (`GET /v1/files/{file_id}/content`) returns a 404 error.
* A Messages request that references the file fails before inference.
* Its metadata (`GET /v1/files/{file_id}`) remains readable for up to 30 days, with `expires_at` in the past.
* It continues to appear in list responses during that window; compare `expires_at` to the current time to filter expired files.

Deleting an expired file with `DELETE /v1/files/{file_id}` removes its metadata immediately instead of waiting for the 30-day window to elapse.

> [!NOTE]
> Expiration is a lifecycle feature, not a guaranteed-deletion control. After `expires_at`, file content is no longer retrievable through the API and is released from your storage quota; the underlying content may be retained for a limited period thereafter for safety review before permanent deletion, and file metadata remains visible for up to 30 days after expiration. To delete a file before its scheduled expiration, use `DELETE /v1/files/{file_id}`.

### Audit logging

Where you audit Files API requests depends on how you make them.

When your organization’s [Compliance API](../manage-claude/compliance-api.md) is on, its [Activity Feed](../manage-claude/compliance-activity-feed.md) records these operations from the Claude Console, a [CLI sign-in](../manage-claude/authentication.md#sign-in-with-the-cli), or a [Developer API key](../manage-claude/api-keys.md):

| Operation | Request | Activity type |
| --- | --- | --- |
| Upload | `POST /v1/files` | `platform_file_uploaded` |
| Content download | `GET /v1/files/{file_id}/content` | `platform_file_content_downloaded` |
| Deletion | `DELETE /v1/files/{file_id}` | `platform_file_deleted` |

The Activity Feed doesn’t record listing files or retrieving file metadata. It also doesn’t record operations that occur while the Compliance API is off, and you can’t recover those records later. Before you rely on this audit trail, turn the Compliance API on. [Set up the Compliance API](../manage-claude/compliance-api-access.md) says who can do that.

On the following platforms, turn on the cloud provider’s logs to audit Files API requests:

* **[Claude Platform on AWS](claude-platform-on-aws.md#monitoring-and-logging):** AWS CloudTrail data events.
* **[Claude Models on Google Cloud (Anthropic managed)](google-cloud/anthropic-managed.md#monitoring-and-logging):** Data Access logs in Cloud Audit Logs. These logs can miss actions in the Claude Console. For those, turn on the Compliance API and use its Activity Feed.

## Migrate from `files-api-2025-04-14`

The Files API is out of beta and needs no beta header. Migrating off `files-api-2025-04-14` is optional: requests that send it keep working and keep returning the beta response shapes, so an existing integration keeps working until you change it. Removing the header switches those requests to the shapes documented on this page:

|  | With `files-api-2025-04-14` | Without the header |
| --- | --- | --- |
| List response | `{ data, has_more, first_id, last_id }` | `{ data, next_page }`; pass `next_page` back as the `page` query parameter |
| List cursors | `before_id`, `after_id` | `page`, or up to 100 `ids[]` (`before_id` and `after_id` return a 400 error) |
| `expires_at` on file objects | Not returned | Always present; `null` when the file has no expiration |
| `Content-Type` on the uploaded file part | Required | Optional; the type is detected when omitted |

To migrate:

1. **Remove the beta header.** Drop `anthropic-beta: files-api-2025-04-14` from your requests. With the SDK, call `client.files` (csharp, go: `client.Files`; java, rust: `client.files()`; php: `$client->files`) instead of `client.beta.files` (csharp, go: `client.Beta.Files`; java, rust: `client.beta().files()`; php: `$client->beta->files`); keeping `client.beta.files` (csharp, go: `client.Beta.Files`; java, rust: `client.beta().files()`; php: `$client->beta->files`) works only on the [SDK releases that no longer send the header](#sdk-beta-namespace). Earlier releases send it from `client.beta.files` (csharp, go: `client.Beta.Files`; java, rust: `client.beta().files()`; php: `$client->beta->files`) even when you pass no beta names.
2. **Update pagination.** Replace `after_id`/`before_id` loops with the `page`/`next_page` cursor, or use the SDK auto-pagination helpers shown in [Managing files](#managing-files).
3. **Read `expires_at`.** The field appears only without the header; `null` means the file has no expiration (see [File expiration](#file-expiration)).

### SDK beta namespace

The SDK offers the Files API in two namespaces. This page uses the stable namespace, and Files features that are in beta use the beta namespace.

Starting with your SDK’s release in the following table, the beta namespace differs from the one in earlier releases in two ways:

* It no longer sends `files-api-2025-04-14`.
* It returns the same shapes as the stable namespace but under `Beta`-prefixed type names.

The table also gives each SDK’s namespace names and where the beta namespace takes betas:

| SDK | Stable namespace | Beta namespace | Beta namespace changed in | Betas go in |
| --- | --- | --- | --- | --- |
| Python | `client.files` | `client.beta.files` | 1.2.0 | `betas` |
| TypeScript | `client.files` | `client.beta.files` | 0.122.0 | `betas` |
| C# | `client.Files` | `client.Beta.Files` | 12.44.0 | `Betas` |
| Go | `client.Files` | `client.Beta.Files` | 1.68.0 | `Betas` |
| Java | `client.files()` | `client.beta().files()` | 2.59.0 | `.addBeta()` |
| PHP | `$client->files` | `$client->beta->files` (classes in `Anthropic\Beta`) | 0.45.0 | `betas` |
| Ruby | `client.files` | `client.beta.files` | 1.67.0 | `betas` |
| Rust | `client.files()` | `client.beta().files()` | 0.1.0, the first release | `.add_beta()` |

For a Files feature that’s in beta, use the beta namespace and pass the feature’s beta as the table shows. For example, under a Managed Agents beta header, `scope_id` limits a file list to the files of one session. To use `scope_id`, see [Listing and downloading session files](../managed-agents/files.md#listing-and-downloading-session-files).

In releases before your SDK’s release in the table, the beta namespace’s types match the shapes that `files-api-2025-04-14` returns. If you depend on those types, stay on such a release until you migrate off them.

Requests that carry `anthropic-beta: managed-agents-2026-04-01` without `files-api-2025-04-14` receive the shapes on this page with one compatibility affordance on `GET /v1/files`: `before_id` and `after_id` are still accepted (not combinable with `page` or `ids[]`), and the list response includes `has_more`, `first_id`, and `last_id` alongside `next_page`. Later Managed Agents beta versions receive the plain shape.

## Error handling

Common errors when using the Files API include:

* **File not found (404):** The specified `file_id` doesn’t exist or you don’t have access to it.
* **Invalid file type (400):** The file type doesn’t match the content block type (for example, using an image file in a document block).
* **Not downloadable (400):** Files you upload have `"downloadable": false` and cannot be downloaded. Only files created by skills or the code execution tool can be downloaded.
* **Exceeds context window size (400):** The file is larger than the context window size (for example, using a 500 MB plain text file in a `/v1/messages` request).
* **Invalid file name (400):** The file name doesn’t meet the length requirements (1–255 characters) or contains forbidden characters (`<`, `>`, `:`, `"`, `|`, `?`, `*`, `\`, `/`, or Unicode characters 0–31).
* **File too large (413):** The file exceeds the 500 MB limit.
* **Storage limit exceeded (400):** Your organization has reached the 1 TB storage limit.

**Output**

```json
{
  "type": "error",
  "error": {
    "type": "not_found_error",
    "message": "File `file_011CNha8iCJcU1wXNR6q4V8w` not found."
  },
  "request_id": "req_011CQFYcrRp7mCHLDsAYT8Qt"
}
```

## Usage and billing

Files API operations are free:

* Uploading files
* Downloading files
* Listing files
* Getting file metadata
* Deleting files

File content used in Messages requests is priced as input tokens.

### Rate limits

File-related API calls are limited to approximately 500 requests per minute. To request a higher limit, [contact sales](mailto:sales@anthropic.com).

## Next steps

- [PDF support](pdf-support.md): Process PDFs with Claude. Extract text, analyze charts, and understand visual content from your documents.
- [Code execution tool](../agents-and-tools/tool-use/code-execution-tool.md): Run Python and Bash code in a sandboxed container to analyze data, generate files, and iterate on solutions.
- [Vision](vision.md): Process and analyze visual input and generate text and code from images.

## Availability

The Files API is available on every model.

### API support

* **[Messages API](working-with-messages.md)**: Refer to an uploaded file by its `file_id` in a `document`, `image` or `container_upload` block.
* **[Managed Agents](../managed-agents/overview.md)**: Mount uploaded files in the session’s sandbox as session resources (read-only, under `/mnt/session/uploads`), or refer to a `file_id` in an `image` or `document` block of a `user.message` event. Files the agent writes to `/mnt/session/outputs/` can be downloaded with the Files API.

#### Claude API, [Claude Platform on AWS](claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | [All models](../models/overview.md) |
| [Managed Agents](../managed-agents/overview.md) | Available | All models |

#### [Microsoft Foundry (hosted on Anthropic)](claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Available | All models |

### Data handling

[Data handling overview](../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Not eligible | Not eligible |
| Details | Files retained until explicitly deleted or they reach their configured expiration. [Learn more](#file-lifecycle) | — |

Applicable endpoints:

* `/v1/files`
