---
title: "Using agent memory"
source_url: https://platform.claude.com/docs/en/managed-agents/memory
description: "Give your agents persistent memory that survives across sessions using memory stores."
updated: 2026-12-06
---

# Using agent memory

Each Managed Agents session starts with a fresh context by default. When a session ends, any state the agent built up is gone. Memory stores let the agent carry information across sessions: user preferences, project conventions, prior mistakes, and domain context.

> [!NOTE]
> Don’t combine `agent-memory-2026-07-22` with `managed-agents-2026-04-01` on a memory store request: sending both returns a `400` error. If your code sets beta headers explicitly, replace `managed-agents-2026-04-01` with `agent-memory-2026-07-22` on memory store calls rather than adding a second beta. Session endpoints, including attaching a memory store to a session, use `managed-agents-2026-04-01`. On Amazon Bedrock, memory store requests use `managed-agents-2026-04-01` too. Don’t send `agent-memory-2026-07-22` there.
>
> `GET /v1/memory_stores/{memory_store_id}/memories` behaves the same under either header: results come back in a stable, server-defined order, and `path_prefix` and `depth` apply the same way.

## Overview

A **memory store** is a workspace-scoped collection of text documents optimized for Claude. When you attach a store to a session, it is mounted as a directory inside the session’s sandbox. The agent reads and writes it with the same file tools it uses for the rest of the filesystem, and a note describing each mount is automatically added to the system prompt, telling the agent where to look. The [agent toolset](tools.md) is required for these interactions; make sure to enable it during [agent creation](agent-setup.md). On [self-hosted sandboxes](self-hosted-sandboxes-memory.md), that directory is not a live mount. Instead, your environment worker downloads each attached store into your sandbox before the agent’s tools run and keeps that copy in sync with the store.

Each **memory** in a store is addressed by a path and can be read and edited directly through the API or the Claude Console, allowing for tuning, importing, and exporting.

Every change to a memory creates an immutable **memory version**, giving you an audit trail and point-in-time recovery for everything the agent writes.

## Create a memory store

Give the store a `name` (csharp, go: `Name`) and a `description` (csharp, go: `Description`). The description is passed to the agent, telling it what the store contains.

**cURL**

```bash
curl -s https://api.anthropic.com/v1/memory_stores \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22" \
  -H "content-type: application/json" \
  -d '{
    "name": "User Preferences",
    "description": "Per-user preferences and project context."
  }'
```

**CLI**

```bash
ant apply memory_store.yaml
```

**`memory_store.yaml`**

```yaml
# yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/memory_store.json
name: User Preferences
description: Per-user preferences and project context.
```

**Python**

```python
store = client.beta.memory_stores.create(
    name="User Preferences",
    description="Per-user preferences and project context.",
)
print(store.id)  # memstore_01Hx...
```

**TypeScript**

```typescript
const store = await client.beta.memoryStores.create({
  name: "User Preferences",
  description: "Per-user preferences and project context."
});
console.log(store.id); // memstore_01Hx...
```

**C#**

```csharp
var store = await client.Beta.MemoryStores.Create(new()
{
    Name = "User Preferences",
    Description = "Per-user preferences and project context.",
});
Console.WriteLine(store.ID);  // memstore_01Hx...
```

**Go**

```go
store, err := client.Beta.MemoryStores.New(ctx, anthropic.BetaMemoryStoreNewParams{
	Name:        "User Preferences",
	Description: anthropic.String("Per-user preferences and project context."),
})
if err != nil {
	panic(err)
}
fmt.Println(store.ID) // memstore_01Hx...
```

**Java**

```java
var store = client.beta().memoryStores().create(
    MemoryStoreCreateParams.builder()
        .name("User Preferences")
        .description("Per-user preferences and project context.")
        .build()
);
IO.println(store.id());  // memstore_01Hx...
```

**PHP**

```php
use Anthropic\Client;

$client = new Client();

$store = $client->beta->memoryStores->create(
    name: 'User Preferences',
    description: 'Per-user preferences and project context.',
);
echo "{$store->id}\n"; // memstore_01Hx...
```

**Ruby**

```ruby
require "anthropic"

client = Anthropic::Client.new

store = client.beta.memory_stores.create(
  name: "User Preferences",
  description: "Per-user preferences and project context."
)
puts store.id # memstore_01Hx...
```

**Rust**

```rust
let params = MemoryStoreCreateParams::new("User Preferences")
    .description("Per-user preferences and project context.");
let store = client.beta().memory_stores().create(params).await?;
println!("{}", store.id); // memstore_01Hx...
```

**Terraform**

```hcl
resource "anthropic_beta_memory_store" "user_preferences" {
  name        = "User Preferences"
  description = "Per-user preferences and project context."
}
```

The memory store `id` (csharp, go: `ID`) (`memstore_...`) is what you pass when attaching the store to a session.

### Seed it with content (optional)

Pre-load a store with reference material before any agent runs:

**cURL**

```bash
curl -s "https://api.anthropic.com/v1/memory_stores/$store_id/memories" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22" \
  -H "content-type: application/json" \
  -d '{
    "path": "/formatting_standards.md",
    "content": "All reports use GAAP formatting. Dates are ISO-8601..."
  }'
```

**CLI**

```bash
ant beta:memory-stores:memories create \
  --memory-store-id "$store_id" \
  --path "/formatting_standards.md" \
  --content "All reports use GAAP formatting. Dates are ISO-8601..."
```

**Python**

```python
client.beta.memory_stores.memories.create(
    store.id,
    path="/formatting_standards.md",
    content="All reports use GAAP formatting. Dates are ISO-8601...",
)
```

**TypeScript**

```typescript
await client.beta.memoryStores.memories.create(store.id, {
  path: "/formatting_standards.md",
  content: "All reports use GAAP formatting. Dates are ISO-8601..."
});
```

**C#**

```csharp
await client.Beta.MemoryStores.Memories.Create(store.ID, new()
{
    Path = "/formatting_standards.md",
    Content = "All reports use GAAP formatting. Dates are ISO-8601...",
});
```

**Go**

```go
_, err = client.Beta.MemoryStores.Memories.New(ctx, store.ID, anthropic.BetaMemoryStoreMemoryNewParams{
	Path:    "/formatting_standards.md",
	Content: anthropic.String("All reports use GAAP formatting. Dates are ISO-8601..."),
})
if err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().memoryStores().memories().create(
    store.id(),
    MemoryCreateParams.builder()
        .path("/formatting_standards.md")
        .content("All reports use GAAP formatting. Dates are ISO-8601...")
        .build()
);
```

**PHP**

```php
$client->beta->memoryStores->memories->create(
    $store->id,
    path: '/formatting_standards.md',
    content: 'All reports use GAAP formatting. Dates are ISO-8601...',
);
```

**Ruby**

```ruby
client.beta.memory_stores.memories.create(
  store.id,
  path: "/formatting_standards.md",
  content: "All reports use GAAP formatting. Dates are ISO-8601..."
)
```

**Rust**

```rust
let memories = client.beta().memory_stores().memories();
let params = MemoryCreateParams::builder()
    .memory_store_id(&store.id)
    .path("/formatting_standards.md")
    .content("All reports use GAAP formatting. Dates are ISO-8601...")
    .build();
memories.create(params).await?;
```

**Terraform**

```hcl
resource "anthropic_beta_memory" "formatting_standards" {
  memory_store_id = anthropic_beta_memory_store.user_preferences.id
  path            = "/formatting_standards.md"
  content         = "All reports use GAAP formatting. Dates are ISO-8601..."

  # Agents edit memories during sessions; keep their changes.
  lifecycle {
    ignore_changes = [content]
  }
}
```

> [!TIP]
> Individual memories within the store are capped at 100 kB (\~25k tokens). A store holds a maximum of 10,000 memories. Structure memory as many small focused files, not a few large ones.

## Attach a memory store to a session

Memory stores are attached in the session’s `resources` (csharp, go: `Resources`) array when the [session is created](sessions.md#creating-a-session). Unlike file resources, memory stores can only be attached at session creation time; adding or removing one from a running session is not supported. You attach memory stores the same way for sessions on cloud and [self-hosted environments](self-hosted-sandboxes-memory.md); self-hosted environments accept only `memory_store` resources.

Optionally include `instructions` (csharp, go: `Instructions`) to provide session-specific guidance for how the agent should use this store. It is shown to the agent alongside the store’s `name` (csharp, go: `Name`) and `description` (csharp, go: `Description`), and is capped at 4,096 characters.

You can configure `access` (csharp, go: `Access`) as well. It defaults to `read_write` (shown explicitly in the following example), but `read_only` is also supported.

**cURL**

```bash
curl -s https://api.anthropic.com/v1/sessions \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "agent": "'"$agent_id"'",
    "environment_id": "'"$environment_id"'",
    "resources": [
      {
        "type": "memory_store",
        "memory_store_id": "'"$store_id"'",
        "access": "read_write",
        "instructions": "User preferences and project context. Check before starting any task."
      }
    ]
  }'
```

**CLI**

```bash
ant beta:sessions create <<YAML
agent: $agent_id
environment_id: $environment_id
resources:
  - type: memory_store
    memory_store_id: $store_id
    access: read_write
    instructions: User preferences and project context. Check before starting any task.
YAML
```

**Python**

```python
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    resources=[
        {
            "type": "memory_store",
            "memory_store_id": store.id,
            "access": "read_write",
            "instructions": "User preferences and project context. Check before starting any task.",
        }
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
      type: "memory_store",
      memory_store_id: store.id,
      access: "read_write",
      instructions: "User preferences and project context. Check before starting any task."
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
        new BetaManagedAgentsMemoryStoreResourceParam
        {
            MemoryStoreID = store.ID,
            Access = "read_write",
            Instructions = "User preferences and project context. Check before starting any task.",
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
		OfMemoryStore: &anthropic.BetaManagedAgentsMemoryStoreResourceParam{
			MemoryStoreID: store.ID,
			Access:        anthropic.BetaManagedAgentsMemoryStoreResourceParamAccessReadWrite,
			Instructions:  anthropic.String("User preferences and project context. Check before starting any task."),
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
            BetaManagedAgentsMemoryStoreResourceParam.builder()
                .memoryStoreId(store.id())
                .access(BetaManagedAgentsMemoryStoreResourceParam.Access.READ_WRITE)
                .instructions("User preferences and project context. Check before starting any task.")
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
        [
            'type' => 'memory_store',
            'memory_store_id' => $store->id,
            'access' => 'read_write',
            'instructions' => 'User preferences and project context. Check before starting any task.',
        ],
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
      type: "memory_store",
      memory_store_id: store.id,
      access: "read_write",
      instructions: "User preferences and project context. Check before starting any task."
    }
  ]
)
```

**Rust**

```rust
let resource = BetaManagedAgentsMemoryStoreResourceParam::new(&store.id)
    .access(BetaManagedAgentsMountMode::ReadWrite)
    .instructions("User preferences and project context. Check before starting any task.");
let params = SessionCreateParams::builder()
    .agent(&agent.id)
    .environment_id(&environment.id)
    .add_resource(resource)
    .build();
let session = client.beta().sessions().create(params).await?;
```

> [!WARNING]
> Memory stores attach with `read_write` access by default. If the agent processes untrusted input (user-supplied prompts, fetched web content, or third-party tool output), a successful prompt injection could write malicious content into the store. Later sessions then read that content as trusted memory. Use `read_only` for reference material, shared lookups, and any store the agent does not need to modify.

A maximum of **8 memory stores** is supported for each session. Attach multiple stores when different parts of memory have different owners or access rules. Common reasons:

* **Shared reference material:** one read-only store attached to many sessions (standards, conventions, domain knowledge), kept separate from each session’s own read-write store
* **Mapping to your product’s structure:** one store for each end user, team, or project, while sharing a single agent configuration
* **Different lifecycles:** a store that outlives any single session, or one you want to archive on its own schedule

### How the agent accesses memory

Each attached store is mounted inside the session’s sandbox as a directory under `/mnt/memory/`. The directory name is the store’s display name sanitized to a filesystem-safe slug (lowercased, with each non-alphanumeric run replaced by a single hyphen), so a store named “Demo Memory” mounts at `/mnt/memory/demo-memory/`. The exact path is returned in the `mount_path` (java, php: `mountPath`; csharp, go: `MountPath`) field on the session’s memory-store resource; read it from there rather than constructing it yourself. The agent reads and writes the store with the standard [agent toolset](tools.md). Writes under the mount path are persisted back to the store and stay in sync across sessions that share it; writes to any other path under `/mnt/memory/` fail, because the sandbox mounts that parent directory read-only. A short description of each mount (display name, mount path, access mode, store `description` (csharp, go: `Description`), and any `instructions` (csharp, go: `Instructions`)) is automatically added to the system prompt.

`access` (csharp, go: `Access`) is enforced at the filesystem level: a `read_only` mount rejects writes, whereas writes to a `read_write` mount produce [memory versions](#audit-memory-changes) attributed to the session.

> [!NOTE]
> On self-hosted sandboxes, each store’s directory is a local copy that the worker syncs with the store, not a live mount. A change reaches the store, and other sessions, only at a sync. See [How the worker handles memory](self-hosted-sandboxes-memory.md#how-the-worker-handles-memory) and [Read-only stores and conflicts](self-hosted-sandboxes-memory.md#read-only-stores-and-conflicts).

The agent’s reads and writes appear in the [event stream](events-and-streaming.md) as ordinary `agent.tool_use` and `agent.tool_result` events for whichever tool touched the mount.

## View and edit memories

Memory stores can be managed directly through the API. Use this for building review workflows, correcting bad memories, or seeding stores before any session runs.

### List memories

List the memories in a store. Results are returned in a stable, server-defined order.

* `path_prefix` scopes the list to one directory. It must end with `/` and matches whole path segments, so `path_prefix=/notes/` returns `/notes/todo.md` but not `/notes-archive/todo.md`.
* `depth` controls how deep the list goes below `path_prefix`: omit it (or pass `0`) to list the whole subtree, or pass `1` to list only the immediate children. Other values return a `400` error.

**cURL**

```bash
curl -s "https://api.anthropic.com/v1/memory_stores/$store_id/memories?path_prefix=/" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22"
```

**CLI**

```bash
ant beta:memory-stores:memories list \
  --memory-store-id "$store_id" \
  --path-prefix "/"
```

**Python**

```python
page = client.beta.memory_stores.memories.list(
    store.id,
    path_prefix="/",
)
for item in page.data:
    print(item.type, item.path)
```

**TypeScript**

```typescript
const page = await client.beta.memoryStores.memories.list(store.id, {
  path_prefix: "/"
});
for (const item of page.data) {
  console.log(item.type, item.path);
}
```

**C#**

```csharp
var page = await client.Beta.MemoryStores.Memories.List(store.ID, new()
{
    PathPrefix = "/",
});
await foreach (var item in page.Paginate())
{
    var line = item.Match(
        memoryItem => $"memory  {memoryItem.Path}",
        prefixItem => $"memory_prefix  {prefixItem.Path}");
    Console.WriteLine(line);
}
```

**Go**

```go
page, err := client.Beta.MemoryStores.Memories.List(ctx, store.ID, anthropic.BetaMemoryStoreMemoryListParams{
	PathPrefix: anthropic.String("/"),
})
if err != nil {
	panic(err)
}
for _, item := range page.Data {
	fmt.Println(item.Type, item.Path)
}
```

**Java**

```java
var page = client.beta().memoryStores().memories().list(
    store.id(),
    MemoryListParams.builder()
        .pathPrefix("/")
        .build()
);
for (var item : page.data()) {
    item.memory().ifPresent(memoryItem -> IO.println("memory  " + memoryItem.path()));
    item.memoryPrefix().ifPresent(prefixItem -> IO.println("memory_prefix  " + prefixItem.path()));
}
```

**PHP**

```php
$page = $client->beta->memoryStores->memories->list(
    $store->id,
    pathPrefix: '/',
);
foreach ($page->data as $item) {
    echo "{$item->type}  {$item->path}\n";
}
```

**Ruby**

```ruby
page = client.beta.memory_stores.memories.list(
  store.id,
  path_prefix: "/"
)
page.data.each do |entry|
  puts "#{entry.type}  #{entry.path}"
end
```

**Rust**

```rust
let memories = client.beta().memory_stores().memories();
let params = MemoryListParams::new(&store.id).path_prefix("/");
let page = memories.list(params).await?;
for item in page.data {
    println!("{} {}", item.kind(), item.path().unwrap_or_default());
}
```

See the [List memories](../../api-reference/beta/memory-stores/memories/list.md) reference for full parameters and response schema.

### Read a memory

Fetching an individual memory returns the full content.

**cURL**

```bash
curl -s "https://api.anthropic.com/v1/memory_stores/$store_id/memories/$mem_id" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22"
```

**CLI**

```bash
ant beta:memory-stores:memories retrieve \
  --memory-store-id "$store_id" \
  --memory-id "$mem_id"
```

**Python**

```python
retrieved = client.beta.memory_stores.memories.retrieve(
    mem.id,
    memory_store_id=store.id,
)
print(retrieved.content)
```

**TypeScript**

```typescript
const retrieved = await client.beta.memoryStores.memories.retrieve(mem.id, {
  memory_store_id: store.id
});
console.log(retrieved.content);
```

**C#**

```csharp
var retrieved = await client.Beta.MemoryStores.Memories.Retrieve(mem.ID, new()
{
    MemoryStoreID = store.ID,
});
Console.WriteLine(retrieved.Content);
```

**Go**

```go
retrieved, err := client.Beta.MemoryStores.Memories.Get(ctx, mem.ID, anthropic.BetaMemoryStoreMemoryGetParams{
	MemoryStoreID: store.ID,
})
if err != nil {
	panic(err)
}
fmt.Println(retrieved.Content)
```

**Java**

```java
var retrieved = client.beta().memoryStores().memories().retrieve(
    mem.id(),
    MemoryRetrieveParams.builder()
        .memoryStoreId(store.id())
        .build()
);
IO.println(retrieved.content().orElseThrow());
```

**PHP**

```php
$retrieved = $client->beta->memoryStores->memories->retrieve($mem->id, memoryStoreID: $store->id);
echo "{$retrieved->content}\n";
```

**Ruby**

```ruby
retrieved = client.beta.memory_stores.memories.retrieve(
  mem.id,
  memory_store_id: store.id
)
puts retrieved.content
```

**Rust**

```rust
let memories = client.beta().memory_stores().memories();
let params = MemoryRetrieveParams::builder()
    .memory_store_id(&store.id)
    .memory_id(&memory.id)
    .build();
let retrieved = memories.retrieve(params).await?;
println!("{}", retrieved.content.unwrap_or_default());
```

See the [Retrieve a memory](../../api-reference/beta/memory-stores/memories/retrieve.md) reference for full parameters and response schema.

### Create a memory

`POST /v1/memory_stores/{memory_store_id}/memories` (python, ruby: `client.beta.memory_stores.memories.create()`; typescript: `client.beta.memoryStores.memories.create()`; go: `client.Beta.MemoryStores.Memories.New()`; java: `client.beta().memoryStores().memories().create()`; csharp: `client.Beta.MemoryStores.Memories.Create()`; php: `$client->beta->memoryStores->memories->create()`; cli: `ant beta:memory-stores:memories create`; rust: `client.beta().memory_stores().memories().create()`) creates a memory at a given `path` (csharp, go: `Path`). Create does not overwrite; to [update an existing memory](#update-a-memory), use `POST /v1/memory_stores/{memory_store_id}/memories/{memory_id}` (python, ruby: `client.beta.memory_stores.memories.update()`; typescript: `client.beta.memoryStores.memories.update()`; go, csharp: `client.Beta.MemoryStores.Memories.Update()`; java: `client.beta().memoryStores().memories().update()`; php: `$client->beta->memoryStores->memories->update()`; cli: `ant beta:memory-stores:memories update`; rust: `client.beta().memory_stores().memories().update()`).

**cURL**

```bash
curl -s "https://api.anthropic.com/v1/memory_stores/$store_id/memories" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22" \
  -H "content-type: application/json" \
  -d '{
    "path": "/preferences/formatting.md",
    "content": "Always use tabs, not spaces."
  }'
```

**CLI**

```bash
ant beta:memory-stores:memories create \
  --memory-store-id "$store_id" \
  --path "/preferences/formatting.md" \
  --content "Always use tabs, not spaces."
```

**Python**

```python
mem = client.beta.memory_stores.memories.create(
    store.id,
    path="/preferences/formatting.md",
    content="Always use tabs, not spaces.",
)
```

**TypeScript**

```typescript
const mem = await client.beta.memoryStores.memories.create(store.id, {
  path: "/preferences/formatting.md",
  content: "Always use tabs, not spaces."
});
```

**C#**

```csharp
var mem = await client.Beta.MemoryStores.Memories.Create(store.ID, new()
{
    Path = "/preferences/formatting.md",
    Content = "Always use tabs, not spaces.",
});
```

**Go**

```go
mem, err := client.Beta.MemoryStores.Memories.New(ctx, store.ID, anthropic.BetaMemoryStoreMemoryNewParams{
	Path:    "/preferences/formatting.md",
	Content: anthropic.String("Always use tabs, not spaces."),
})
if err != nil {
	panic(err)
}
```

**Java**

```java
var mem = client.beta().memoryStores().memories().create(
    store.id(),
    MemoryCreateParams.builder()
        .path("/preferences/formatting.md")
        .content("Always use tabs, not spaces.")
        .build()
);
```

**PHP**

```php
$mem = $client->beta->memoryStores->memories->create(
    $store->id,
    path: '/preferences/formatting.md',
    content: 'Always use tabs, not spaces.',
);
```

**Ruby**

```ruby
mem = client.beta.memory_stores.memories.create(
  store.id,
  path: "/preferences/formatting.md",
  content: "Always use tabs, not spaces."
)
```

**Rust**

```rust
let memories = client.beta().memory_stores().memories();
let params = MemoryCreateParams::builder()
    .memory_store_id(&store.id)
    .path("/preferences/formatting.md")
    .content("Always use tabs, not spaces.")
    .build();
let memory = memories.create(params).await?;
```

See the [Create a memory](../../api-reference/beta/memory-stores/memories/create.md) reference for full parameters and response schema.

### Update a memory

`POST /v1/memory_stores/{memory_store_id}/memories/{memory_id}` (python, ruby: `client.beta.memory_stores.memories.update()`; typescript: `client.beta.memoryStores.memories.update()`; go, csharp: `client.Beta.MemoryStores.Memories.Update()`; java: `client.beta().memoryStores().memories().update()`; php: `$client->beta->memoryStores->memories->update()`; cli: `ant beta:memory-stores:memories update`; rust: `client.beta().memory_stores().memories().update()`) modifies an existing memory by ID. You can change `content` (csharp, go: `Content`), `path` (csharp, go: `Path`) (a rename), or both. The example renames a memory to an archive path:

**cURL**

```bash
curl -s -X POST "https://api.anthropic.com/v1/memory_stores/$store_id/memories/$mem_id" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22" \
  -H "content-type: application/json" \
  -d '{"path": "/archive/2026_q1_formatting.md"}'
```

**CLI**

```bash
ant beta:memory-stores:memories update \
  --memory-store-id "$store_id" \
  --memory-id "$mem_id" \
  --path "/archive/2026_q1_formatting.md"
```

**Python**

```python
client.beta.memory_stores.memories.update(
    mem.id,
    memory_store_id=store.id,
    path="/archive/2026_q1_formatting.md",
)
```

**TypeScript**

```typescript
await client.beta.memoryStores.memories.update(mem.id, {
  memory_store_id: store.id,
  path: "/archive/2026_q1_formatting.md"
});
```

**C#**

```csharp
await client.Beta.MemoryStores.Memories.Update(mem.ID, new()
{
    MemoryStoreID = store.ID,
    Path = "/archive/2026_q1_formatting.md",
});
```

**Go**

```go
_, err = client.Beta.MemoryStores.Memories.Update(ctx, mem.ID, anthropic.BetaMemoryStoreMemoryUpdateParams{
	MemoryStoreID: store.ID,
	Path:          anthropic.String("/archive/2026_q1_formatting.md"),
})
if err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().memoryStores().memories().update(
    mem.id(),
    MemoryUpdateParams.builder()
        .memoryStoreId(store.id())
        .path("/archive/2026_q1_formatting.md")
        .build()
);
```

**PHP**

```php
$client->beta->memoryStores->memories->update(
    $mem->id,
    memoryStoreID: $store->id,
    path: '/archive/2026_q1_formatting.md',
);
```

**Ruby**

```ruby
client.beta.memory_stores.memories.update(
  mem.id,
  memory_store_id: store.id,
  path: "/archive/2026_q1_formatting.md"
)
```

**Rust**

```rust
let memories = client.beta().memory_stores().memories();
let params = MemoryUpdateParams::builder()
    .memory_store_id(&store.id)
    .memory_id(&memory.id)
    .path("/archive/2026_q1_formatting.md")
    .build();
memories.update(params).await?;
```

See the [Update a memory](../../api-reference/beta/memory-stores/memories/update.md) reference for full parameters and response schema.

#### Safe content edits (optimistic concurrency)

To avoid overwriting a concurrent write, pass a `content_sha256` precondition. The update only applies if the stored content hash still matches the one you read; on mismatch, re-read the memory and retry against the fresh state.

**cURL**

```bash
curl -s -X POST "https://api.anthropic.com/v1/memory_stores/$store_id/memories/$mem_id" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22" \
  -H "content-type: application/json" \
  -d '{
    "content": "CORRECTED: Always use 2-space indentation.",
    "precondition": {"type": "content_sha256", "content_sha256": "'"$mem_sha"'"}
  }'
```

**CLI**

```bash
ant beta:memory-stores:memories update \
  --memory-store-id "$store_id" \
  --memory-id "$mem_id" \
  --content "CORRECTED: Always use 2-space indentation." \
  --precondition "{type: content_sha256, content_sha256: $mem_sha}"
```

**Python**

```python
client.beta.memory_stores.memories.update(
    memory_id=mem.id,
    memory_store_id=store.id,
    content="CORRECTED: Always use 2-space indentation.",
    precondition={"type": "content_sha256", "content_sha256": mem.content_sha256},
)
```

**TypeScript**

```typescript
await client.beta.memoryStores.memories.update(mem.id, {
  memory_store_id: store.id,
  content: "CORRECTED: Always use 2-space indentation.",
  precondition: { type: "content_sha256", content_sha256: mem.content_sha256 }
});
```

**C#**

```csharp
await client.Beta.MemoryStores.Memories.Update(mem.ID, new()
{
    MemoryStoreID = store.ID,
    Content = "CORRECTED: Always use 2-space indentation.",
    Precondition = new BetaManagedAgentsPrecondition { ContentSha256 = mem.ContentSha256 },
});
```

**Go**

```go
_, err = client.Beta.MemoryStores.Memories.Update(ctx, mem.ID, anthropic.BetaMemoryStoreMemoryUpdateParams{
	MemoryStoreID: store.ID,
	Content:       anthropic.String("CORRECTED: Always use 2-space indentation."),
	Precondition: anthropic.BetaManagedAgentsPreconditionParam{
		ContentSha256: anthropic.String(mem.ContentSha256),
	},
})
if err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().memoryStores().memories().update(
    mem.id(),
    MemoryUpdateParams.builder()
        .memoryStoreId(store.id())
        .content("CORRECTED: Always use 2-space indentation.")
        .precondition(
            BetaManagedAgentsPrecondition.builder()
                .contentSha256(mem.contentSha256())
                .build()
        )
        .build()
);
```

**PHP**

```php
$client->beta->memoryStores->memories->update(
    $mem->id,
    memoryStoreID: $store->id,
    content: 'CORRECTED: Always use 2-space indentation.',
    precondition: ['type' => 'content_sha256', 'content_sha256' => $mem->contentSha256],
);
```

**Ruby**

```ruby
client.beta.memory_stores.memories.update(
  mem.id,
  memory_store_id: store.id,
  content: "CORRECTED: Always use 2-space indentation.",
  precondition: {type: "content_sha256", content_sha256: mem.content_sha256}
)
```

**Rust**

```rust
let memories = client.beta().memory_stores().memories();
let precondition = BetaManagedAgentsPrecondition::content_sha256(&memory.content_sha256);
let params = MemoryUpdateParams::builder()
    .memory_store_id(&store.id)
    .memory_id(&memory.id)
    .content("CORRECTED: Always use 2-space indentation.")
    .precondition(precondition)
    .build();
memories.update(params).await?;
```

### Delete a memory

**cURL**

```bash
curl -s -X DELETE "https://api.anthropic.com/v1/memory_stores/$store_id/memories/$mem_id" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22"
```

**CLI**

```bash
ant beta:memory-stores:memories delete \
  --memory-store-id "$store_id" \
  --memory-id "$mem_id"
```

**Python**

```python
client.beta.memory_stores.memories.delete(
    mem.id,
    memory_store_id=store.id,
)
```

**TypeScript**

```typescript
await client.beta.memoryStores.memories.delete(mem.id, {
  memory_store_id: store.id
});
```

**C#**

```csharp
await client.Beta.MemoryStores.Memories.Delete(mem.ID, new()
{
    MemoryStoreID = store.ID,
});
```

**Go**

```go
_, err = client.Beta.MemoryStores.Memories.Delete(ctx, mem.ID, anthropic.BetaMemoryStoreMemoryDeleteParams{
	MemoryStoreID: store.ID,
})
if err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().memoryStores().memories().delete(
    mem.id(),
    MemoryDeleteParams.builder()
        .memoryStoreId(store.id())
        .build()
);
```

**PHP**

```php
$client->beta->memoryStores->memories->delete($mem->id, memoryStoreID: $store->id);
```

**Ruby**

```ruby
client.beta.memory_stores.memories.delete(
  mem.id,
  memory_store_id: store.id
)
```

**Rust**

```rust
let memories = client.beta().memory_stores().memories();
let params = MemoryDeleteParams::builder()
    .memory_store_id(&store.id)
    .memory_id(&memory.id)
    .build();
memories.delete(params).await?;
```

See the [Delete a memory](../../api-reference/beta/memory-stores/memories/delete.md) reference for full parameters and response schema.

## Audit memory changes

Every mutation to a memory creates an immutable **memory version** (`memver_...`). Use the version endpoints to audit who changed what and when, to inspect or restore a prior snapshot, and to scrub sensitive content out of history with redact.

Versions belong to the store, not the individual memory. Deleting a memory doesn’t delete its versions, so the audit trail also covers deleted memories. Each version is kept for 30 days after it’s written. However, the recent versions of a live memory are always kept, whatever their age. So, memories that change infrequently might retain history beyond 30 days. The live `GET /v1/memory_stores/{memory_store_id}/memories/{memory_id}` (python, ruby: `client.beta.memory_stores.memories.retrieve()`; typescript: `client.beta.memoryStores.memories.retrieve()`; go: `client.Beta.MemoryStores.Memories.Get()`; java: `client.beta().memoryStores().memories().retrieve()`; csharp: `client.Beta.MemoryStores.Memories.Retrieve()`; php: `$client->beta->memoryStores->memories->retrieve()`; cli: `ant beta:memory-stores:memories retrieve`; rust: `client.beta().memory_stores().memories().retrieve()`) call always returns the latest version. The version endpoints give you the retained history.

There is no dedicated restore endpoint; to roll back, retrieve the version you want and write its `content` (csharp, go: `Content`) back with `POST /v1/memory_stores/{memory_store_id}/memories/{memory_id}` (python, ruby: `client.beta.memory_stores.memories.update()`; typescript: `client.beta.memoryStores.memories.update()`; go, csharp: `client.Beta.MemoryStores.Memories.Update()`; java: `client.beta().memoryStores().memories().update()`; php: `$client->beta->memoryStores->memories->update()`; cli: `ant beta:memory-stores:memories update`; rust: `client.beta().memory_stores().memories().update()`) (or `POST /v1/memory_stores/{memory_store_id}/memories` (python, ruby: `client.beta.memory_stores.memories.create()`; typescript: `client.beta.memoryStores.memories.create()`; go: `client.Beta.MemoryStores.Memories.New()`; java: `client.beta().memoryStores().memories().create()`; csharp: `client.Beta.MemoryStores.Memories.Create()`; php: `$client->beta->memoryStores->memories->create()`; cli: `ant beta:memory-stores:memories create`; rust: `client.beta().memory_stores().memories().create()`) if the parent memory has been deleted, provided the version you want is still retained).

Past memory versions might be deleted after 30 days. To preserve memory history for longer, export versions through the API.

### List versions

List version history for a store, newest first. The example filters to a single memory’s history:

**cURL**

```bash
curl -s "https://api.anthropic.com/v1/memory_stores/$store_id/memory_versions?memory_id=$mem_id" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22"
```

**CLI**

```bash
ant beta:memory-stores:memory-versions list \
  --memory-store-id "$store_id" \
  --memory-id "$mem_id" \
  --format json
```

**Python**

```python
versions = client.beta.memory_stores.memory_versions.list(
    store.id,
    memory_id=mem.id,
)
for version in versions:
    print(f"{version.id}: {version.operation}")

version_id = versions.data[1].id
```

**TypeScript**

```typescript
const versions = await client.beta.memoryStores.memoryVersions.list(store.id, {
  memory_id: mem.id
});
for await (const memoryVersion of versions) {
  console.log(`${memoryVersion.id}: ${memoryVersion.operation}`);
}

const versionId = versions.data[1].id;
```

**C#**

```csharp
var versions = await client.Beta.MemoryStores.MemoryVersions.List(store.ID, new()
{
    MemoryID = mem.ID,
});
var versionIds = new List<string>();
await foreach (var memoryVersion in versions.Paginate())
{
    Console.WriteLine($"{memoryVersion.ID}: {memoryVersion.Operation.Raw()}");
    versionIds.Add(memoryVersion.ID);
}

var versionId = versionIds[1];
```

**Go**

```go
versions := client.Beta.MemoryStores.MemoryVersions.ListAutoPaging(ctx, store.ID, anthropic.BetaMemoryStoreMemoryVersionListParams{
	MemoryID: anthropic.String(mem.ID),
})
for versions.Next() {
	memoryVersion := versions.Current()
	fmt.Printf("%s: %s\n", memoryVersion.ID, memoryVersion.Operation)
}
if err := versions.Err(); err != nil {
	panic(err)
}

vpage, err := client.Beta.MemoryStores.MemoryVersions.List(ctx, store.ID, anthropic.BetaMemoryStoreMemoryVersionListParams{
	MemoryID: anthropic.String(mem.ID),
})
if err != nil {
	panic(err)
}
versionID := vpage.Data[1].ID
```

**Java**

```java
var versions = client.beta().memoryStores().memoryVersions().list(
    store.id(),
    MemoryVersionListParams.builder()
        .memoryId(mem.id())
        .build()
);
for (var memoryVersion : versions.autoPager()) {
    IO.println(memoryVersion.id() + ": " + memoryVersion.operation());
}

var versionId = versions.data().get(1).id();
```

**PHP**

```php
$versions = $client->beta->memoryStores->memoryVersions->list(
    $store->id,
    memoryID: $mem->id,
);
foreach ($versions->pagingEachItem() as $memoryVersion) {
    echo "{$memoryVersion->id}: {$memoryVersion->operation}\n";
}

$versionId = $versions->data[1]->id;
```

**Ruby**

```ruby
versions = client.beta.memory_stores.memory_versions.list(
  store.id,
  memory_id: mem.id
)
versions.auto_paging_each do |version|
  puts "#{version.id}: #{version.operation}"
end

version_id = versions.data[1].id
```

**Rust**

```rust
let memory_versions = client.beta().memory_stores().memory_versions();
let params = MemoryVersionListParams::new(&store.id).memory_id(&memory.id);
let mut versions = memory_versions.list(params).auto_pager();
let mut version_ids = Vec::new();
while let Some(version) = versions.try_next().await? {
    println!("{}: {}", version.id, version.operation);
    version_ids.push(version.id);
}

let version_id = &version_ids[1];
```

See the [List memory versions](../../api-reference/beta/memory-stores/memory-versions/list.md) reference for full parameters and response schema.

### Retrieve a version

Fetching an individual version returns the same fields as the list response plus the full `content` (csharp, go: `Content`) body.

**cURL**

```bash
curl -s "https://api.anthropic.com/v1/memory_stores/$store_id/memory_versions/$version_id" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22"
```

**CLI**

```bash
ant beta:memory-stores:memory-versions retrieve \
  --memory-store-id "$store_id" \
  --memory-version-id "$version_id"
```

**Python**

```python
version = client.beta.memory_stores.memory_versions.retrieve(
    version_id,
    memory_store_id=store.id,
)
print(version.content)
```

**TypeScript**

```typescript
const version = await client.beta.memoryStores.memoryVersions.retrieve(versionId, {
  memory_store_id: store.id
});
console.log(version.content);
```

**C#**

```csharp
var version = await client.Beta.MemoryStores.MemoryVersions.Retrieve(versionId, new()
{
    MemoryStoreID = store.ID,
});
Console.WriteLine(version.Content);
```

**Go**

```go
version, err := client.Beta.MemoryStores.MemoryVersions.Get(ctx, versionID, anthropic.BetaMemoryStoreMemoryVersionGetParams{
	MemoryStoreID: store.ID,
})
if err != nil {
	panic(err)
}
fmt.Println(version.Content)
```

**Java**

```java
var version = client.beta().memoryStores().memoryVersions().retrieve(
    versionId,
    MemoryVersionRetrieveParams.builder()
        .memoryStoreId(store.id())
        .build()
);
IO.println(version.content().orElseThrow());
```

**PHP**

```php
$version = $client->beta->memoryStores->memoryVersions->retrieve(
    $versionId,
    memoryStoreID: $store->id,
);
echo "{$version->content}\n";
```

**Ruby**

```ruby
version = client.beta.memory_stores.memory_versions.retrieve(
  version_id,
  memory_store_id: store.id
)
puts version.content
```

**Rust**

```rust
let memory_versions = client.beta().memory_stores().memory_versions();
let params = MemoryVersionRetrieveParams::builder()
    .memory_store_id(&store.id)
    .memory_version_id(version_id)
    .build();
let version = memory_versions.retrieve(params).await?;
println!("{}", version.content.unwrap_or_default());
```

See the [Retrieve a memory version](../../api-reference/beta/memory-stores/memory-versions/retrieve.md) reference for full parameters and response schema.

### Redact a version

Redact scrubs content out of a historical version while preserving the audit trail (who did what, when). Use it for compliance workflows such as removing leaked secrets or PII, or fulfilling user deletion requests.

A version that is the current head of a live memory cannot be redacted. Write a new version first (or delete the memory), then redact the old one.

**cURL**

```bash
curl -s -X POST "https://api.anthropic.com/v1/memory_stores/$store_id/memory_versions/$version_id/redact" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22" \
  -H "content-type: application/json" \
  -d '{}'
```

**CLI**

```bash
ant beta:memory-stores:memory-versions redact \
  --memory-store-id "$store_id" \
  --memory-version-id "$version_id"
```

**Python**

```python
client.beta.memory_stores.memory_versions.redact(
    version_id,
    memory_store_id=store.id,
)
```

**TypeScript**

```typescript
await client.beta.memoryStores.memoryVersions.redact(versionId, {
  memory_store_id: store.id
});
```

**C#**

```csharp
await client.Beta.MemoryStores.MemoryVersions.Redact(versionId, new()
{
    MemoryStoreID = store.ID,
});
```

**Go**

```go
_, err = client.Beta.MemoryStores.MemoryVersions.Redact(ctx, versionID, anthropic.BetaMemoryStoreMemoryVersionRedactParams{
	MemoryStoreID: store.ID,
})
if err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().memoryStores().memoryVersions().redact(
    versionId,
    MemoryVersionRedactParams.builder()
        .memoryStoreId(store.id())
        .build()
);
```

**PHP**

```php
$client->beta->memoryStores->memoryVersions->redact(
    $versionId,
    memoryStoreID: $store->id,
);
```

**Ruby**

```ruby
client.beta.memory_stores.memory_versions.redact(
  version_id,
  memory_store_id: store.id
)
```

**Rust**

```rust
let memory_versions = client.beta().memory_stores().memory_versions();
let params = MemoryVersionRedactParams::builder()
    .memory_store_id(&store.id)
    .memory_version_id(version_id)
    .build();
memory_versions.redact(params).await?;
```

See the [Redact a memory version](../../api-reference/beta/memory-stores/memory-versions/redact.md) reference for full parameters and response schema.

## Manage memory stores

In addition to [`create`](../../api-reference/beta/memory-stores/create.md), memory stores support [`retrieve`](../../api-reference/beta/memory-stores/retrieve.md), [`update`](../../api-reference/beta/memory-stores/update.md), [`list`](../../api-reference/beta/memory-stores/list.md), [`archive`](../../api-reference/beta/memory-stores/archive.md), and [`delete`](../../api-reference/beta/memory-stores/delete.md).

### List stores

List stores in the workspace. Archived stores are excluded by default; set `include_archived` (java, php: `includeArchived`; csharp, go: `IncludeArchived`) to `true` to include them.

**cURL**

```bash
curl -s "https://api.anthropic.com/v1/memory_stores?include_archived=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22"
```

**CLI**

```bash
ant beta:memory-stores list --include-archived
```

**Python**

```python
for memory_store in client.beta.memory_stores.list(include_archived=True):
    print(memory_store.id, memory_store.name, memory_store.archived_at)
```

**TypeScript**

```typescript
for await (const memoryStore of client.beta.memoryStores.list({ include_archived: true })) {
  console.log(memoryStore.id, memoryStore.name, memoryStore.archived_at);
}
```

**C#**

```csharp
var stores = await client.Beta.MemoryStores.List(new() { IncludeArchived = true });
await foreach (var memoryStore in stores.Paginate())
{
    Console.WriteLine($"{memoryStore.ID} {memoryStore.Name} {memoryStore.ArchivedAt}");
}
```

**Go**

```go
stores := client.Beta.MemoryStores.ListAutoPaging(ctx, anthropic.BetaMemoryStoreListParams{
	IncludeArchived: anthropic.Bool(true),
})
for stores.Next() {
	memoryStore := stores.Current()
	fmt.Println(memoryStore.ID, memoryStore.Name, memoryStore.ArchivedAt)
}
if err := stores.Err(); err != nil {
	panic(err)
}
```

**Java**

```java
for (var memoryStore : client.beta().memoryStores().list(
    MemoryStoreListParams.builder()
        .includeArchived(true)
        .build()
).autoPager()) {
    IO.println(memoryStore.id() + " " + memoryStore.name() + " " + memoryStore.archivedAt());
}
```

**PHP**

```php
foreach ($client->beta->memoryStores->list(includeArchived: true)->pagingEachItem() as $memoryStore) {
    // archivedAt is only set on archived stores.
    $archivedAt = isset($memoryStore->archivedAt) ? $memoryStore->archivedAt->format(DATE_ATOM) : '';
    echo "{$memoryStore->id} {$memoryStore->name} {$archivedAt}\n";
}
```

**Ruby**

```ruby
client.beta.memory_stores.list(include_archived: true).auto_paging_each do |memory_store|
  puts "#{memory_store.id} #{memory_store.name} #{memory_store.archived_at}"
end
```

**Rust**

```rust
let params = MemoryStoreListParams::new().include_archived(true);
let mut stores = client.beta().memory_stores().list(params).auto_pager();
while let Some(store) = stores.try_next().await? {
    println!("{} {} {:?}", store.id, store.name, store.archived_at);
}
```

See the [List memory stores](../../api-reference/beta/memory-stores/list.md) reference for full parameters and response schema.

### Archive a store

Archiving makes a store read-only and prevents it from being attached to new sessions. Archiving is one-way; there is no unarchive.

**cURL**

```bash
curl -s -X POST "https://api.anthropic.com/v1/memory_stores/$store_id/archive" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: agent-memory-2026-07-22"
```

**CLI**

```bash
ant beta:memory-stores archive --memory-store-id "$store_id"
```

**Python**

```python
client.beta.memory_stores.archive(store.id)
```

**TypeScript**

```typescript
await client.beta.memoryStores.archive(store.id);
```

**C#**

```csharp
await client.Beta.MemoryStores.Archive(store.ID);
```

**Go**

```go
_, err = client.Beta.MemoryStores.Archive(ctx, store.ID, anthropic.BetaMemoryStoreArchiveParams{})
if err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().memoryStores().archive(store.id());
```

**PHP**

```php
$client->beta->memoryStores->archive($store->id);
```

**Ruby**

```ruby
client.beta.memory_stores.archive(store.id)
```

**Rust**

```rust
client.beta().memory_stores().archive(&store.id).await?;
```

See the [Archive a memory store](../../api-reference/beta/memory-stores/archive.md) reference for full parameters and response schema.

To [permanently delete a store](../../api-reference/beta/memory-stores/delete.md) along with all of its memories and versions, call `DELETE /v1/memory_stores/{memory_store_id}` (python, ruby: `client.beta.memory_stores.delete()`; typescript: `client.beta.memoryStores.delete()`; go, csharp: `client.Beta.MemoryStores.Delete()`; java: `client.beta().memoryStores().delete()`; php: `$client->beta->memoryStores->delete()`; cli: `ant beta:memory-stores delete`; rust: `client.beta().memory_stores().delete()`).

## Best practices for memory management

When a store reaches its 10,000-memory limit, writes to new memories fail: both direct `POST /v1/memory_stores/{memory_store_id}/memories` (python, ruby: `client.beta.memory_stores.memories.create()`; typescript: `client.beta.memoryStores.memories.create()`; go: `client.Beta.MemoryStores.Memories.New()`; java: `client.beta().memoryStores().memories().create()`; csharp: `client.Beta.MemoryStores.Memories.Create()`; php: `$client->beta->memoryStores->memories->create()`; cli: `ant beta:memory-stores:memories create`; rust: `client.beta().memory_stores().memories().create()`) calls and the agent’s file writes to unmapped paths. Existing memories remain readable and editable. The following practices help you stay well under the limit and recover gracefully if you reach it.

* **Use focused stores.** Rather than one large general-purpose store, use smaller purpose-built stores: one for each user, one for shared domain knowledge, and one for project-specific context. Each store has its own 10,000-memory limit, so keeping stores scoped reduces the chance any single one fills up.

* **Condense or prune before the store fills up.** Delete stale or redundant memories with `DELETE /v1/memory_stores/{memory_store_id}/memories/{memory_id}` (python, ruby: `client.beta.memory_stores.memories.delete()`; typescript: `client.beta.memoryStores.memories.delete()`; go, csharp: `client.Beta.MemoryStores.Memories.Delete()`; java: `client.beta().memoryStores().memories().delete()`; php: `$client->beta->memoryStores->memories->delete()`; cli: `ant beta:memory-stores:memories delete`; rust: `client.beta().memory_stores().memories().delete()`). You can also run a [dreaming session](dreams.md), which consolidates fragmented content into a separate new output store rather than modifying the original. Switch your sessions over to that output store, then archive or delete the original.

* **Attach a new store when it makes sense.** If a store has grown beyond its useful scope, attach a fresh one for new content and attach the original with `read_only` access. The agent can read from both while only writing to the new one.

* **Limit write access where appropriate.** Sessions that only read shared reference material don’t need `read_write`. Keeping write access scoped to sessions that actually add new memories makes it easier to track where growth is coming from.

## Availability

Memory stores are in beta on every model.

### API support

#### Claude API

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta<sup>1</sup> | [All models](../models/overview.md) |

1. Sending `managed-agents-2026-04-01` together with `agent-memory-2026-07-22` on a memory store call returns a 400 error.

#### [Amazon Bedrock](../build-with-claude/claude-in-amazon-bedrock.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta<sup>1</sup> | All models |

1. On Amazon Bedrock, memory store requests use the `managed-agents-2026-04-01` beta header, not `agent-memory-2026-07-22`. The agent reaches a store through memory tools that the service runs, not through a directory mounted in the sandbox. To set this up, follow AWS’s documentation.

#### [Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta<sup>1</sup> | All models |

1. On Claude Platform on AWS, sessions on self-hosted environments can’t attach memory stores. Sending `managed-agents-2026-04-01` together with `agent-memory-2026-07-22` on a memory store call returns a 400 error.

#### [Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta<sup>1</sup> | All models |

1. On Claude Models on Google Cloud (Anthropic managed), memory stores aren’t supported for sessions on self-hosted environments. Sending `managed-agents-2026-04-01` together with `agent-memory-2026-07-22` on a memory store call returns a 400 error.

### Required beta headers

[Beta headers overview](../../api-reference/beta-headers.md)

Beta headers allow you to access experimental features and new model capabilities before they become part of the standard API.

| Header | Cloud platforms |
| --- | --- |
| `agent-memory-2026-07-22` | Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) |
| `managed-agents-2026-04-01` | Amazon Bedrock |

### Data handling

[Data handling overview](../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Not eligible | Not eligible |
| Details | Not eligible for ZDR, except for self-hosted Managed Agents under Legacy ZDR. Sessions are stateful resources; transcripts persist until you delete them. [Learn more](self-hosted-data-and-access.md#how-long-data-is-kept) | Not eligible for HIPAA. Applies to all Managed Agents sub-features. |

Applicable endpoints:

* `/v1/agents`
* `/v1/sessions`
* `/v1/environments`
