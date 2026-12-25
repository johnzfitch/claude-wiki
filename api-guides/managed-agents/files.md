---
title: "Adding files"
source_url: https://platform.claude.com/docs/en/managed-agents/files
description: "Upload files and mount them in your sandbox for reading and processing."
---

# Adding files

You can provide files to your agent by uploading them through the Files API and mounting them in the session’s sandbox.

On Amazon Bedrock, sessions get files without the Files API, as [Claude Managed Agents for Amazon Bedrock](amazon-bedrock.md#what-differs-from-the-other-guides) explains.

## Uploading files

First, upload a file using the [Files API](../build-with-claude/files.md):

**cURL**

```bash
curl --fail-with-body -sS https://api.anthropic.com/v1/files \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -F file=@data.csv
```

**CLI**

```bash
ant files upload --file data.csv
```

**Python**

```python
file = client.files.upload(file=Path("data.csv"))
print(f"File ID: {file.id}")
```

**TypeScript**

```typescript
const file = await client.files.upload({
  file: await toFile(readFile("data.csv"), "data.csv", { type: "text/csv" })
});
console.log(`File ID: ${file.id}`);
```

**C#**

```csharp
await using var stream = File.OpenRead(csvPath);
var file = await client.Files.Upload(new() { File = stream });
Console.WriteLine($"File ID: {file.ID}");
```

**Go**

```go
csvFile, err := os.Open("data.csv")
if err != nil {
	panic(err)
}
defer csvFile.Close()

file, err := client.Files.Upload(ctx, anthropic.FileUploadParams{
	File: csvFile,
})
if err != nil {
	panic(err)
}
fmt.Printf("File ID: %s\n", file.ID)
```

**Java**

```java
var file = client.files().upload(
    FileUploadParams.builder()
        .file(dataCsv)
        .build()
);
IO.println("File ID: " + file.id());
```

**PHP**

```php
$file = $client->files->upload(
    file: FileParam::fromResource(fopen($csvPath, 'r'), filename: 'data.csv', contentType: 'text/csv'),
);
echo "File ID: {$file->id}\n";
```

**Ruby**

```ruby
file = client.files.upload(file: Pathname(csv_path))
puts "File ID: #{file.id}"
```

**Rust**

```rust
let upload = Upload::from_path("data.csv").await?;
let file = client.files().upload(upload).await?;
println!("File ID: {}", file.id);
```

## Mounting files in a session

Mount uploaded files into the sandbox by adding them to the `resources` (csharp, go: `Resources`) array when creating a session:

> [!TIP]
> The `mount_path` (java, php: `mountPath`; csharp, go: `MountPath`) is optional, but make sure the uploaded file has a descriptive name so the agent can identify it.

**cURL**

```bash
curl --fail-with-body -sS https://api.anthropic.com/v1/sessions \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "agent": "'"$AGENT_ID"'",
    "environment_id": "'"$ENVIRONMENT_ID"'",
    "resources": [
      {
        "type": "file",
        "file_id": "'"$FILE_ID"'",
        "mount_path": "/data.csv"
      }
    ]
  }'
```

**CLI**

```bash
ant beta:sessions create \
  --agent "$AGENT_ID" \
  --environment-id "$ENVIRONMENT_ID" <<EOF
resources:
  - type: file
    file_id: $FILE_ID
    mount_path: /data.csv
EOF
```

**Python**

```python
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    resources=[
        {
            "type": "file",
            "file_id": file.id,
            "mount_path": "/data.csv",
        },
    ],
)
```

**TypeScript**

```typescript
const session = await client.beta.sessions.create({
  agent: agent.id,
  environment_id: environment.id,
  resources: [
    {
      type: "file",
      file_id: file.id,
      mount_path: "/data.csv"
    }
  ]
});
```

**C#**

```csharp
var session = await client.Beta.Sessions.Create(new()
{
    Agent = agent.ID,
    EnvironmentID = environment.ID,
    Resources =
    [
        new BetaManagedAgentsFileResourceParams
        {
            FileID = file.ID,
            MountPath = "/data.csv",
        },
    ],
});
```

**Go**

```go
session, err := client.Beta.Sessions.New(ctx, anthropic.BetaSessionNewParams{
	Agent: anthropic.BetaSessionNewParamsAgentUnion{
		OfString: anthropic.String(agent.ID),
	},
	EnvironmentID: environment.ID,
	Resources: []anthropic.BetaSessionNewParamsResourceUnion{{
		OfFile: &anthropic.BetaManagedAgentsFileResourceParams{
			FileID:    file.ID,
			MountPath: anthropic.String("/data.csv"),
		},
	}},
})
if err != nil {
	panic(err)
}
```

**Java**

```java
var session = client.beta().sessions().create(
    SessionCreateParams.builder()
        .agent(agent.id())
        .environmentId(environment.id())
        .addResource(
            BetaManagedAgentsFileResourceParams.builder()
                .fileId(file.id())
                .mountPath("/data.csv")
                .build()
        )
        .build()
);
```

**PHP**

```php
$session = $client->beta->sessions->create(
    agent: $agent->id,
    environmentID: $environment->id,
    resources: [
        BetaManagedAgentsFileResourceParams::with(
            fileID: $file->id,
            mountPath: '/data.csv',
        ),
    ],
);
```

**Ruby**

```ruby
session = client.beta.sessions.create(
  agent: agent.id,
  environment_id: environment.id,
  resources: [
    {
      type: "file",
      file_id: file.id,
      mount_path: "/data.csv"
    }
  ]
)
```

**Rust**

```rust
let params = SessionCreateParams::builder()
    .agent(&agent.id)
    .environment_id(&environment.id)
    .add_resource(BetaManagedAgentsFileResourceParams::new(&file.id).mount_path("/data.csv"))
    .build();
let session = client.beta().sessions().create(params).await?;
```

With the preceding `mount_path` (java, php: `mountPath`; csharp, go: `MountPath`), the agent reads the file at `/mnt/session/uploads/data.csv` (see [File paths](#file-paths)).

A new `file_id` (java: `fileId`; php: `fileID`; csharp, go: `FileID`) is created that references the instance of the file in the session. These copies do not count against your [storage limits](../build-with-claude/files.md).

## Multiple files

Mount multiple files by adding entries to the `resources` (csharp, go: `Resources`) array:

**cURL**

```bash
curl -fsSL https://api.anthropic.com/v1/sessions \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "agent": "agent_01J8XkN5uT3vHpLqRfWdY2",
    "environment_id": "env_01K2mPsT7hNwR4jXuLvCqD8",
    "resources": [
      {
        "type": "file",
        "file_id": "file_011CNha8iCJcU1wXNR6q4V8w",
        "mount_path": "/data.csv"
      },
      {
        "type": "file",
        "file_id": "file_011CPMxVD3fHLUhvTqtsQA5w",
        "mount_path": "/config.json"
      },
      {
        "type": "file",
        "file_id": "file_011CRb3kQ7tWx9ZsLmDe2Vh4",
        "mount_path": "/src/main.py"
      }
    ]
  }'
```

**CLI**

```bash
ant beta:sessions create \
  --agent agent_01J8XkN5uT3vHpLqRfWdY2 \
  --environment-id env_01K2mPsT7hNwR4jXuLvCqD8 <<YAML
resources:
  - type: file
    file_id: file_011CNha8iCJcU1wXNR6q4V8w
    mount_path: /data.csv
  - type: file
    file_id: file_011CPMxVD3fHLUhvTqtsQA5w
    mount_path: /config.json
  - type: file
    file_id: file_011CRb3kQ7tWx9ZsLmDe2Vh4
    mount_path: /src/main.py
YAML
```

**Python**

```python
resources = [
    {"type": "file", "file_id": "file_abc123", "mount_path": "/data.csv"},
    {"type": "file", "file_id": "file_def456", "mount_path": "/config.json"},
    {"type": "file", "file_id": "file_ghi789", "mount_path": "/src/main.py"},
]
```

**TypeScript**

```typescript
resources: [
  { type: "file", file_id: "file_abc123", mount_path: "/data.csv" },
  { type: "file", file_id: "file_def456", mount_path: "/config.json" },
  { type: "file", file_id: "file_ghi789", mount_path: "/src/main.py" }
]
```

**C#**

```csharp
using Anthropic.Models.Beta.Sessions;

var resources = new[]
{
    new BetaManagedAgentsFileResourceParams { FileID = "file_abc123", MountPath = "/data.csv" },
    new BetaManagedAgentsFileResourceParams { FileID = "file_def456", MountPath = "/config.json" },
    new BetaManagedAgentsFileResourceParams { FileID = "file_ghi789", MountPath = "/src/main.py" },
};
```

**Go**

```go
resources := []anthropic.BetaSessionNewParamsResourceUnion{
	{OfFile: &anthropic.BetaManagedAgentsFileResourceParams{Type: "file", FileID: "file_abc123", MountPath: anthropic.String("/data.csv")}},
	{OfFile: &anthropic.BetaManagedAgentsFileResourceParams{Type: "file", FileID: "file_def456", MountPath: anthropic.String("/config.json")}},
	{OfFile: &anthropic.BetaManagedAgentsFileResourceParams{Type: "file", FileID: "file_ghi789", MountPath: anthropic.String("/src/main.py")}},
}
```

**Java**

```java
import com.anthropic.models.beta.sessions.*;
import java.util.List;

var resources = List.of(
    BetaManagedAgentsFileResourceParams.builder()
        .fileId("file_abc123")
        .mountPath("/data.csv")
        .build(),
    BetaManagedAgentsFileResourceParams.builder()
        .fileId("file_def456")
        .mountPath("/config.json")
        .build(),
    BetaManagedAgentsFileResourceParams.builder()
        .fileId("file_ghi789")
        .mountPath("/src/main.py")
        .build()
);
```

**PHP**

```php
$resources = [
    ['type' => 'file', 'fileID' => 'file_abc123', 'mountPath' => '/data.csv'],
    ['type' => 'file', 'fileID' => 'file_def456', 'mountPath' => '/config.json'],
    ['type' => 'file', 'fileID' => 'file_ghi789', 'mountPath' => '/src/main.py'],
];
```

**Ruby**

```ruby
resources = [
  {type: "file", file_id: "file_abc123", mount_path: "/data.csv"},
  {type: "file", file_id: "file_def456", mount_path: "/config.json"},
  {type: "file", file_id: "file_ghi789", mount_path: "/src/main.py"}
]
```

**Rust**

```rust
use anthropic::types::beta::sessions::BetaManagedAgentsFileResourceParams;

let resources = [
    BetaManagedAgentsFileResourceParams::new("file_abc123").mount_path("/data.csv"),
    BetaManagedAgentsFileResourceParams::new("file_def456").mount_path("/config.json"),
    BetaManagedAgentsFileResourceParams::new("file_ghi789").mount_path("/src/main.py"),
];
```

A maximum of 500 files is supported for each session.

## Managing files on a running session

You can add or remove files from a session after creation using the session resources API. Each resource has an `id` (csharp, go: `ID`) returned when it is added (or listed), which you use for deletes.

**cURL**

```bash
curl --fail-with-body -sS "https://api.anthropic.com/v1/sessions/$SESSION_ID/resources" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "type": "file",
    "file_id": "'"$FILE_ID"'"
  }'
```

**CLI**

```bash
ant beta:sessions:resources add \
  --session-id "$SESSION_ID" \
  --type file \
  --file-id "$FILE_ID"
```

**Python**

```python
resource = client.beta.sessions.resources.add(
    session.id,
    type="file",
    file_id=file.id,
)
print(resource.id)  # "sesrsc_01ABC..."
```

**TypeScript**

```typescript
const resource = await client.beta.sessions.resources.add(session.id, {
  type: "file",
  file_id: file.id
});
if (resource.type !== "file") {
  throw new Error(`Unexpected resource type: ${resource.type}`);
}
console.log(resource.id); // "sesrsc_01ABC..."
```

**C#**

```csharp
var resource = await client.Beta.Sessions.Resources.Add(session.ID, new()
{
    FileID = file.ID,
});
Console.WriteLine(resource.ID);  // "sesrsc_01ABC..."
```

**Go**

```go
resource, err := client.Beta.Sessions.Resources.Add(ctx, session.ID, anthropic.BetaSessionResourceAddParams{
	BetaManagedAgentsFileResourceParams: anthropic.BetaManagedAgentsFileResourceParams{
		FileID: file.ID,
	},
})
if err != nil {
	panic(err)
}
fmt.Println(resource.ID) // "sesrsc_01ABC..."
```

**Java**

```java
var resource = client.beta().sessions().resources().add(
    session.id(),
    ResourceAddParams.builder()
        .betaManagedAgentsFileResourceParams(
            BetaManagedAgentsFileResourceParams.builder()
                .fileId(file.id())
                .build()
        )
        .build()
);
IO.println(resource.id()); // "sesrsc_01ABC..."
```

**PHP**

```php
$resource = $client->beta->sessions->resources->add(
    $session->id,
    fileID: $file->id,
);
echo "{$resource->id}\n";  // "sesrsc_01ABC..."
```

**Ruby**

```ruby
resource = client.beta.sessions.resources.add(
  session.id,
  type: "file",
  file_id: file.id
)
puts resource.id # "sesrsc_01ABC..."
```

**Rust**

```rust
let params = ResourceAddParams::builder()
    .session_id(&session.id)
    .body(ResourceAddBody::file(&file.id))
    .build();
let resource = client.beta().sessions().resources().add(params).await?;
println!("{}", resource.id); // "sesrsc_01ABC..."
```

List all resources on a session with `GET /v1/sessions/{session_id}/resources` (python, typescript, ruby: `client.beta.sessions.resources.list()`; go, csharp: `client.Beta.Sessions.Resources.List()`; java, rust: `client.beta().sessions().resources().list()`; php: `$client->beta->sessions->resources->list()`; cli: `ant beta:sessions:resources list`). To remove a file, call `DELETE /v1/sessions/{session_id}/resources/{resource_id}` (python, typescript, ruby: `client.beta.sessions.resources.delete()`; go, csharp: `client.Beta.Sessions.Resources.Delete()`; java, rust: `client.beta().sessions().resources().delete()`; php: `$client->beta->sessions->resources->delete()`; cli: `ant beta:sessions:resources delete`) with the resource ID:

**cURL**

```bash
curl --fail-with-body -sS "https://api.anthropic.com/v1/sessions/$SESSION_ID/resources" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"

curl --fail-with-body -sS -X DELETE "https://api.anthropic.com/v1/sessions/$SESSION_ID/resources/$RESOURCE_ID" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
ant beta:sessions:resources list --session-id "$SESSION_ID"

ant beta:sessions:resources delete \
  --session-id "$SESSION_ID" \
  --resource-id "$RESOURCE_ID"
```

**Python**

```python
listed = client.beta.sessions.resources.list(session.id)
for entry in listed.data:
    print(entry.id, entry.type)

client.beta.sessions.resources.delete(resource.id, session_id=session.id)
```

**TypeScript**

```typescript
const listed = await client.beta.sessions.resources.list(session.id);
for (const entry of listed.data) {
  if (entry.type !== "memory_store") {
    console.log(entry.id, entry.type);
  }
}

await client.beta.sessions.resources.delete(resource.id, {
  session_id: session.id
});
```

**C#**

```csharp
var listed = await client.Beta.Sessions.Resources.List(session.ID);
await foreach (var entry in listed.Paginate())
{
    Console.WriteLine($"{entry.ID} {entry.Type.Raw()}");
}

await client.Beta.Sessions.Resources.Delete(resource.ID, new() { SessionID = session.ID });
```

**Go**

```go
listed, err := client.Beta.Sessions.Resources.List(ctx, session.ID, anthropic.BetaSessionResourceListParams{})
if err != nil {
	panic(err)
}
for _, entry := range listed.Data {
	fmt.Println(entry.ID, entry.Type)
}

if _, err := client.Beta.Sessions.Resources.Delete(ctx, resource.ID, anthropic.BetaSessionResourceDeleteParams{
	SessionID: session.ID,
}); err != nil {
	panic(err)
}
```

**Java**

```java
var listed = client.beta().sessions().resources().list(session.id());
for (var entry : listed.data()) {
    switch (entry.type().value()) {
        case FILE -> {
            var fileResource = entry.asFile();
            IO.println(fileResource.id() + " " + fileResource._type());
        }
        case GITHUB_REPOSITORY -> {
            var repoResource = entry.asGitHubRepository();
            IO.println(repoResource.id() + " " + repoResource._type());
        }
    }
}

client.beta().sessions().resources().delete(
    resource.id(),
    ResourceDeleteParams.builder()
        .sessionId(session.id())
        .build()
);
```

**PHP**

```php
$listed = $client->beta->sessions->resources->list($session->id);
foreach ($listed->data as $entry) {
    echo "{$entry->id} {$entry->type}\n";
}

$client->beta->sessions->resources->delete($resource->id, sessionID: $session->id);
```

**Ruby**

```ruby
listed = client.beta.sessions.resources.list(session.id)
listed.data.each { puts "#{it.id} #{it.type}" }

client.beta.sessions.resources.delete(resource.id, session_id: session.id)
```

**Rust**

```rust
let resources = client.beta().sessions().resources();
let listed = resources.list(&session.id).await?;
for entry in listed.data {
    println!("{} {}", entry.id().unwrap_or_default(), entry.kind());
}

let params = ResourceDeleteParams::builder()
    .session_id(&session.id)
    .resource_id(&resource.id)
    .build();
resources.delete(params).await?;
```

## Listing and downloading session files

Use the [Files API](../build-with-claude/files.md) to list files scoped to a session and download them. Files the agent writes to `/mnt/session/outputs/` appear in the list shortly after the agent finishes writing them, sometimes a few seconds after the session goes idle. If an output file you expect is missing, list again after a short delay; once it appears in the list, its upload is complete.

Filtering by `scope_id` (java: `scopeId`; php: `scopeID`; csharp, go: `ScopeID`) requires the `managed-agents-2026-04-01` beta header, so the list examples call `GET /v1/files` (python, typescript, ruby: `client.beta.files.list()`; go, csharp: `client.Beta.Files.List()`; java, rust: `client.beta().files().list()`; php: `$client->beta->files->list()`; cli: `ant beta:files list`) and pass that header explicitly.

**cURL**

```bash
# List files associated with a session
curl -fsSL "https://api.anthropic.com/v1/files?scope_id=sesn_abc123" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"

# Download a file
curl -fsSL "https://api.anthropic.com/v1/files/$FILE_ID/content" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -o output.txt
```

**CLI**

```bash
# List files associated with a session
ant beta:files list --scope-id sesn_abc123 --beta managed-agents-2026-04-01

# Download a file
ant files download --file-id "$FILE_ID" --output output.txt
```

**Python**

```python
# List files associated with a session
files = client.beta.files.list(
    scope_id="sesn_abc123",
    betas=["managed-agents-2026-04-01"],
)
for file in files:
    print(file.id, file.filename)

# Download a file
content = client.files.download(files.data[0].id)
content.write_to_file("output.txt")
```

**TypeScript**

```typescript
import { writeFile } from "node:fs/promises";

// List files associated with a session
const files = await client.beta.files.list({
  scope_id: "sesn_abc123",
  betas: ["managed-agents-2026-04-01"]
});
for (const file of files.data) {
  console.log(file.id, file.filename);
}

// Download a file
const content = await client.files.download(files.data[0].id);
await writeFile("output.txt", new Uint8Array(await content.arrayBuffer()));
```

**C#**

```csharp
// List files associated with a session
var files = await client.Beta.Files.List(new()
{
    ScopeID = "sesn_abc123",
    Betas = ["managed-agents-2026-04-01"],
});

// Download a file
using var content = await client.Files.Download(files.Items[0].ID);
await using var output = File.Create("output.txt");
await (await content.ReadAsStream()).CopyToAsync(output);
```

**Go**

```go
// List files associated with a session
files, err := client.Beta.Files.List(ctx, anthropic.BetaFileListParams{
	ScopeID: anthropic.String("sesn_abc123"),
	Betas:   []anthropic.AnthropicBeta{"managed-agents-2026-04-01"},
})
if err != nil {
	panic(err)
}

// Download a file
resp, err := client.Files.Download(ctx, files.Data[0].ID, anthropic.FileDownloadParams{})
if err != nil {
	panic(err)
}
defer resp.Body.Close()
out, err := os.Create("output.txt")
if err != nil {
	panic(err)
}
defer out.Close()
if _, err := io.Copy(out, resp.Body); err != nil {
	panic(err)
}
```

**Java**

```java
// List files associated with a session
var files = client.beta().files().list(FileListParams.builder()
    .scopeId("sesn_abc123")
    .addBeta(AnthropicBeta.of("managed-agents-2026-04-01"))
    .build());

// Download a file
try (HttpResponse response = client.files().download(files.data().get(0).id())) {
    try (InputStream body = response.body()) {
        Files.copy(body, Path.of("output.txt"), StandardCopyOption.REPLACE_EXISTING);
    }
}
```

**PHP**

```php
// List files associated with a session
$files = $client->beta->files->list(
    scopeID: 'sesn_abc123',
    betas: ['managed-agents-2026-04-01'],
);
foreach ($files->getItems() as $file) {
    echo "{$file->id} {$file->filename}\n";
}

// Download a file
$content = $client->files->download($files->getItems()[0]->id);
file_put_contents('output.txt', $content);
```

**Ruby**

```ruby
# List files associated with a session
files = client.beta.files.list(
  scope_id: "sesn_abc123",
  betas: ["managed-agents-2026-04-01"]
)

# Download a file
content = client.files.download(files.data[0].id)
File.binwrite("output.txt", content.read)
```

**Rust**

```rust
// List files associated with a session
let params = FileListParams::new()
    .scope_id("sesn_abc123")
    .add_beta(AnthropicBeta::ManagedAgents2026_04_01);
let files = client.beta().files().list(params).await?;
for file in &files.data {
    println!("{} {}", file.id, file.filename);
}

// Download a file
if let Some(file) = files.data.first() {
    let content = client.files().download(&file.id).await?;
    content.save_to("output.txt").await?;
}
```

## Supported file types

The agent can work with any file type, including:

* Source code (`.py`, `.js`, `.ts`, `.go`, `.rs`, and others)
* Data files (`.csv`, `.json`, `.xml`, `.yaml`)
* Documents (`.txt`, `.md`)
* Archives (`.zip`, `.tar.gz`) - the agent can extract these using bash
* Binary files - the agent can process these with appropriate tools

## File paths

> [!NOTE]
> Files mounted in the sandbox are read-only copies. The agent can read them but cannot modify the original uploaded file. To work with modified versions, the agent writes to new paths within the sandbox.

* The path you specify is rooted under the session’s uploads directory: a `mount_path` (java, php: `mountPath`; csharp, go: `MountPath`) of `/data.csv` places the file at `/mnt/session/uploads/data.csv` in the sandbox.
* If you omit `mount_path` (java, php: `mountPath`; csharp, go: `MountPath`), the file is placed at `/mnt/session/uploads/<file_id>`.
* Parent directories are created automatically.
* Paths should be absolute (starting with `/`).
* Files the agent writes to `/mnt/session/outputs/` become available through the Files API, scoped to the session; see [Listing and downloading session files](#listing-and-downloading-session-files).

## Availability

- **Status:** beta (beta header `managed-agents-2026-04-01`)
- **Zero data retention:** not eligible. Not eligible for ZDR, except for self-hosted Managed Agents under Legacy ZDR. Sessions are stateful resources; transcripts persist until you delete them.
- **Platforms:** Claude API (beta), Amazon Bedrock (beta), Claude Platform on AWS (beta), Claude Models on Google Cloud (Anthropic managed) (beta)
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-mythos-preview`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`, `claude-haiku-4-5-20251001`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-4-5-20251101`
