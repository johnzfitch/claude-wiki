---
title: "Tools"
source_url: https://platform.claude.com/docs/en/managed-agents/tools
description: "Configure tools available to your agent."
updated: 2026-12-14
---

# Tools

Claude Managed Agents provides a set of built-in tools that Claude can use autonomously within a [session](sessions.md). You control which tools are available by specifying them in the agent configuration.

Claude Managed Agents also supports custom, user-defined tools. Your application runs these tools separately and returns the results to Claude, which uses them to continue the task. To give the agent tools from an MCP server, use the [MCP connector](mcp-connector.md) instead.

## Available tools

The agent toolset includes the following tools. All are enabled by default when you include the toolset in the agent configuration.

| Tool | Name | Description |
| --- | --- | --- |
| Bash | `bash` | Run bash commands in a shell session |
| Read | `read` | Read a file from the sandbox filesystem |
| Write | `write` | Write a file to the sandbox filesystem |
| Edit | `edit` | Perform string replacement in a file |
| Glob | `glob` | Perform fast file pattern matching using glob patterns |
| Grep | `grep` | Search text using regex patterns |
| Web fetch | `web_fetch` | Fetch content from a URL |
| Web search | `web_search` | Search the web for information |

When a tool output exceeds 100,000 characters (about 25,000 tokens), it is automatically written to a file in the [sandbox](environments.md). The model receives a truncated preview with the file path and can read the full content from there.

In a session with [async tools](async-tools.md), the agent calls its tools from scripts, and several scripts can use the shell. See [Shell commands](async-tools-rules.md#shell-commands).

## Configuring the toolset

Enable the full toolset with `agent_toolset_20260401` when creating an agent. Use the `configs` (csharp, go: `Configs`) array to disable specific tools or override their settings. Each entry is identified by its `name` (csharp, go: `Name`), which takes a value from the Name column in [Available tools](#available-tools). An entry also accepts an optional `type` (csharp, go: `Type`) field with the same value.

Each config entry can also set a `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`). The policy controls whether the tool’s calls run without confirmation, require confirmation, or go to the server, which evaluates each call. See [Permission policies](permission-policies.md) for the available policy types.

The following example enables the toolset and disables `web_fetch`:

**cURL**

```bash
curl -fsSL https://api.anthropic.com/v1/agents \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "name": "Coding Assistant",
    "model": "claude-opus-5-6",
    "tools": [
      {
        "type": "agent_toolset_20260401",
        "configs": [
          {"name": "web_fetch", "enabled": false}
        ]
      }
    ]
  }'
```

**CLI**

```bash
ant apply agent.md
```

**`agent.md`**

```markdown
---
name: Coding Assistant
model: claude-opus-5-6
tools:
  - type: agent_toolset_20260401
    configs:
      - name: web_fetch
        enabled: false
---
```

**Python**

```python
agent = client.beta.agents.create(
    name="Coding Assistant",
    model="claude-opus-5-6",
    tools=[
        {
            "type": "agent_toolset_20260401",
            "configs": [
                {"name": "web_fetch", "enabled": False},
            ],
        },
    ],
)
```

**TypeScript**

```typescript
const agent = await client.beta.agents.create({
  name: "Coding Assistant",
  model: "claude-opus-5-6",
  tools: [
    {
      type: "agent_toolset_20260401",
      configs: [{ name: "web_fetch", enabled: false }]
    }
  ]
});
```

**C#**

```csharp
using Anthropic.Models.Beta.Agents;

var agent = await client.Beta.Agents.Create(new()
{
    Name = "Coding Assistant",
    Model = BetaManagedAgentsModel.ClaudeOpus5_6,
    Tools =
    [
        new BetaManagedAgentsAgentToolset20260401Params
        {
            Configs =
            [
                new BetaManagedAgentsWebFetchToolConfigParams { Enabled = false },
            ],
        },
    ],
});
```

**Go**

```go
agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
	Name: "Coding Assistant",
	Model: anthropic.BetaManagedAgentsModelConfigParams{
		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
	},
	Tools: []anthropic.BetaAgentNewParamsToolUnion{{
		OfAgentToolset20260401: &anthropic.BetaManagedAgentsAgentToolset20260401Params{
			Configs: []anthropic.BetaManagedAgentsAgentToolConfigParamsUnion{{
				OfWebFetch: &anthropic.BetaManagedAgentsWebFetchToolConfigParams{
					Enabled: anthropic.Bool(false),
				},
			}},
		},
	}},
})
if err != nil {
	panic(err)
}
```

**Java**

```java
import com.anthropic.models.beta.agents.*;

var agent = client.beta().agents().create(AgentCreateParams.builder()
    .name("Coding Assistant")
    .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
    .addTool(BetaManagedAgentsAgentToolset20260401Params.builder()
        .addConfig(BetaManagedAgentsWebFetchToolConfigParams.builder()
            .enabled(false)
            .build())
        .build())
    .build());
```

**PHP**

```php
use Anthropic\Beta\Agents\BetaManagedAgentsAgentToolset20260401Params;
use Anthropic\Beta\Agents\BetaManagedAgentsModel;
use Anthropic\Beta\Agents\BetaManagedAgentsWebFetchToolConfigParams;

$agent = $client->beta->agents->create(
    name: 'Coding Assistant',
    model: BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
    tools: [
        BetaManagedAgentsAgentToolset20260401Params::with(
            configs: [
                BetaManagedAgentsWebFetchToolConfigParams::with(enabled: false),
            ],
        ),
    ],
);
```

**Ruby**

```ruby
agent = client.beta.agents.create(
  name: "Coding Assistant",
  model: Anthropic::Beta::BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
  tools: [
    {
      type: :agent_toolset_20260401,
      configs: [
        {name: :web_fetch, enabled: false}
      ]
    }
  ]
)
```

**Rust**

```rust
use anthropic::{
    Client,
    types::beta::agents::{
        AgentCreateParams, BetaManagedAgentsAgentToolset20260401Params, BetaManagedAgentsModel,
        BetaManagedAgentsWebFetchToolConfigParams,
    },
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let toolset = BetaManagedAgentsAgentToolset20260401Params::new()
        .add_config(BetaManagedAgentsWebFetchToolConfigParams::new().enabled(false));
    let params = AgentCreateParams::builder()
        .name("Coding Assistant")
        .model(BetaManagedAgentsModel::ClaudeOpus5_6)
        .add_tool(toolset)
        .build();
    let agent = client.beta().agents().create(params).await?;
    Ok(())
}
```

**Terraform**

```hcl
resource "anthropic_beta_agent" "coding_assistant" {
  name  = "Coding Assistant"
  model = { id = "claude-opus-5-6" }
  tools = [
    {
      agent_toolset_20260401 = {
        configs = [
          { web_fetch = { enabled = false } },
        ]
      }
    },
  ]
}
```

### Disabling specific tools

To disable a tool, set `enabled: false` in its `configs` entry:

```json
{
  "type": "agent_toolset_20260401",
  "configs": [
    { "name": "web_fetch", "enabled": false },
    { "name": "web_search", "enabled": false }
  ]
}
```

With the Terraform provider, this entry goes in the `tools` argument of an `anthropic_beta_agent` resource:

```hcl
tools = [
  {
    agent_toolset_20260401 = {
      configs = [
        { web_fetch = { enabled = false } },
        { web_search = { enabled = false } },
      ]
    }
  },
]
```

### Enabling only specific tools

The `default_config` object sets the baseline for every tool in the set, and per-tool `configs` entries override it. To start with everything off and enable only what you need, set `default_config.enabled` to `false`:

```json
{
  "type": "agent_toolset_20260401",
  "default_config": { "enabled": false },
  "configs": [
    { "name": "bash", "enabled": true },
    { "name": "read", "enabled": true },
    { "name": "write", "enabled": true }
  ]
}
```

With the Terraform provider, this entry goes in the `tools` argument of an `anthropic_beta_agent` resource:

```hcl
tools = [
  {
    agent_toolset_20260401 = {
      default_config = { enabled = false }
      configs = [
        { bash = { enabled = true } },
        { read = { enabled = true } },
        { write = { enabled = true } },
      ]
    }
  },
]
```

### Restricting web search and web fetch

The `web_search` and `web_fetch` entries also accept domain lists, a cap on fetched content, and a search location. See [Restrict web search and web fetch domains](tools-web-restrictions.md).

### Config entry types in the SDKs

The SDK types each `configs` (csharp, go: `Configs`) entry by tool. The type is a union with one member for each built-in tool, discriminated by `type` (csharp, go: `Type`).

If your SDK takes typed values rather than plain dictionaries or hashes, the element type of `configs` (csharp, go: `Configs`) is the union itself. Build each entry from its per-tool member type.

You can omit `type` (csharp, go: `Type`) when you construct an entry, because the server infers it from `name` (csharp, go: `Name`). Responses always include it. This typing does not change the JSON that an entry serializes to. A request whose entries set only `name`, `enabled`, and `permission_policy` is valid with or without `type`.

## Custom tools

Custom tools are analogous to [user-defined client tools](../agents-and-tools/tool-use/how-tool-use-works.md#user-defined-tools-client-executed) in the Messages API. You specify what operations are available and what they return, and Claude determines when and how to call them.

Claude does not run a custom tool itself. It emits a structured request, your code runs the operation, and you return the result to the session.

The following example creates an agent with one custom tool, `get_weather`, and no built-in tools:

**cURL**

```bash
curl -fsSL https://api.anthropic.com/v1/agents \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "name": "Weather Agent",
    "model": "claude-opus-5-6",
    "tools": [
      {
        "type": "custom",
        "name": "get_weather",
        "description": "Get current weather for a location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {"type": "string", "description": "City name"}
          },
          "required": ["location"]
        }
      }
    ]
  }'
```

**CLI**

```bash
ant apply agent.md
```

**`agent.md`**

```markdown
---
name: Weather Agent
model: claude-opus-5-6
tools:
  - type: custom
    name: get_weather
    description: Get current weather for a location
    input_schema:
      type: object
      properties:
        location:
          type: string
          description: City name
      required:
        - location
---
```

**Python**

```python
agent = client.beta.agents.create(
    name="Weather Agent",
    model="claude-opus-5-6",
    tools=[
        {
            "type": "custom",
            "name": "get_weather",
            "description": "Get current weather for a location",
            "input_schema": {
                "type": "object",
                "properties": {
                    "location": {"type": "string", "description": "City name"},
                },
                "required": ["location"],
            },
        },
    ],
)
```

**TypeScript**

```typescript
const agent = await client.beta.agents.create({
  name: "Weather Agent",
  model: "claude-opus-5-6",
  tools: [
    {
      type: "custom",
      name: "get_weather",
      description: "Get current weather for a location",
      input_schema: {
        type: "object",
        properties: { location: { type: "string", description: "City name" } },
        required: ["location"]
      }
    }
  ]
});
```

**C#**

```csharp
using System.Text.Json;
using Anthropic.Models.Beta.Agents;

var agent = await client.Beta.Agents.Create(new()
{
    Name = "Weather Agent",
    Model = BetaManagedAgentsModel.ClaudeOpus5_6,
    Tools =
    [
        new BetaManagedAgentsCustomToolParams
        {
            Name = "get_weather",
            Description = "Get current weather for a location",
            InputSchema = new()
            {
                Properties = new Dictionary<string, JsonElement>
                {
                    ["location"] = JsonSerializer.SerializeToElement(
                        new { type = "string", description = "City name" }
                    ),
                },
                Required = ["location"],
            },
        },
    ],
});
```

**Go**

```go
agent, err := client.Beta.Agents.New(ctx, anthropic.BetaAgentNewParams{
	Name: "Weather Agent",
	Model: anthropic.BetaManagedAgentsModelConfigParams{
		ID: anthropic.BetaManagedAgentsModelClaudeOpus5_6,
	},
	Tools: []anthropic.BetaAgentNewParamsToolUnion{{
		OfCustom: &anthropic.BetaManagedAgentsCustomToolParams{
			Name:        "get_weather",
			Description: "Get current weather for a location",
			InputSchema: anthropic.BetaManagedAgentsCustomToolInputSchemaParam{
				Properties: map[string]any{
					"location": map[string]any{
						"type":        "string",
						"description": "City name",
					},
				},
				Required: []string{"location"},
			},
		},
	}},
})
if err != nil {
	panic(err)
}
```

**Java**

```java
import com.anthropic.core.JsonValue;
import com.anthropic.models.beta.agents.*;
import java.util.Map;

var agent = client.beta().agents().create(AgentCreateParams.builder()
    .name("Weather Agent")
    .model(BetaManagedAgentsModel.CLAUDE_OPUS_5_6)
    .addTool(BetaManagedAgentsCustomToolParams.builder()
        .name("get_weather")
        .description("Get current weather for a location")
        .inputSchema(BetaManagedAgentsCustomToolInputSchema.builder()
            .properties(BetaManagedAgentsCustomToolInputSchema.Properties.builder()
                .putAdditionalProperty("location", JsonValue.from(Map.of(
                    "type", "string",
                    "description", "City name")))
                .build())
            .addRequired("location")
            .build())
        .build())
    .build());
```

**PHP**

```php
use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolInputSchema;
use Anthropic\Beta\Agents\BetaManagedAgentsCustomToolParams;
use Anthropic\Beta\Agents\BetaManagedAgentsModel;

$agent = $client->beta->agents->create(
    name: 'Weather Agent',
    model: BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
    tools: [
        BetaManagedAgentsCustomToolParams::with(
            name: 'get_weather',
            description: 'Get current weather for a location',
            inputSchema: BetaManagedAgentsCustomToolInputSchema::with(
                properties: ['location' => ['type' => 'string', 'description' => 'City name']],
                required: ['location'],
            ),
        ),
    ],
);
```

**Ruby**

```ruby
agent = client.beta.agents.create(
  name: "Weather Agent",
  model: Anthropic::Beta::BetaManagedAgentsModel::CLAUDE_OPUS_5_6,
  tools: [
    {
      type: :custom,
      name: "get_weather",
      description: "Get current weather for a location",
      input_schema: {
        type: :object,
        properties: {location: {type: "string", description: "City name"}},
        required: ["location"]
      }
    }
  ]
)
```

**Rust**

```rust
use anthropic::{
    Client,
    types::beta::agents::{
        AgentCreateParams, BetaManagedAgentsCustomToolInputSchema,
        BetaManagedAgentsCustomToolParams, BetaManagedAgentsModel,
    },
};
use serde_json::json;

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let schema = BetaManagedAgentsCustomToolInputSchema::try_from(json!({
        "type": "object",
        "properties": { "location": { "type": "string", "description": "City name" } },
        "required": ["location"],
    }))?;
    let tool = BetaManagedAgentsCustomToolParams::builder()
        .name("get_weather")
        .description("Get current weather for a location")
        .input_schema(schema)
        .build();

    let params = AgentCreateParams::builder()
        .name("Weather Agent")
        .model(BetaManagedAgentsModel::ClaudeOpus5_6)
        .add_tool(tool)
        .build();
    let agent = client.beta().agents().create(params).await?;
    Ok(())
}
```

**Terraform**

```hcl
resource "anthropic_beta_agent" "weather_agent" {
  name  = "Weather Agent"
  model = { id = "claude-opus-5-6" }
  tools = [
    {
      custom = {
        name        = "get_weather"
        description = "Get current weather for a location"
        input_schema = jsonencode({
          type = "object"
          properties = {
            location = {
              type        = "string"
              description = "City name"
            }
          }
          required = ["location"]
        })
      }
    },
  ]
}
```

New custom tool names can’t start with `mcp__` or `ant__`, or match the name of a built-in agent tool. A request that breaks this rule returns a 400 error. However, an existing custom tool might start with `ant__`. An agent with such a tool accepts an update only if the update sends `tools` (csharp, go: `Tools`) without that name, so rename or remove the tool in your next update. A new session is refused with a 400 error if such a tool is on its agent (after any [overrides](sessions.md#override-agent-configuration-for-a-session)), on an agent in the `predefined_agents` (java, php: `predefinedAgents`; csharp, go: `PredefinedAgents`) list of `subagents` (csharp, go: `Subagents`), or on an agent in the `predefined_agents` (java, php: `predefinedAgents`; csharp, go: `PredefinedAgents`) list of `workflows` (csharp, go: `Workflows`). Sessions that already exist aren’t affected.

The agent calls its custom tools during a session. To receive the calls and return results, see [Answer tool calls that pause the session](events-and-streaming.md#answer-tool-calls-that-pause-the-session).

To have the server check each call to a custom tool, set its `permission_policy` (java, php: `permissionPolicy`; csharp, go: `PermissionPolicy`) to `{"type": "auto"}` and [run only the calls that are allowed](permission-policies.md#act-on-the-outcome-of-each-call).

For sessions that run in a self-hosted sandbox, the environment worker can [serve custom tools from the sandbox](self-hosted-sandboxes-custom-tools.md). These can include tools that wrap an MCP server inside your network.

### Best practices for custom tool definitions

* **Provide extremely detailed descriptions.** This is by far the most important factor in tool performance. The more context you can give Claude about your tools, the better it is at determining when and how to use them. Aim for three to four sentences for each tool description, more if the tool is complex. Your descriptions should cover:

  * What the tool does
  * When to use it, and when not to
  * What each parameter means and how it affects the tool’s behavior
  * Any important caveats or limitations

* **Consolidate related operations into fewer tools.** Group actions such as `create_pr`, `review_pr`, and `merge_pr` into a single tool with an `action` parameter. Fewer, more capable tools reduce selection ambiguity and make your tool surface easier for Claude to navigate.

* **Use meaningful namespacing in tool names.** When your tools span multiple services or resources, prefix names with the resource (for example, `db_query` or `storage_read`). This makes tool selection unambiguous as your library grows.

* **Design tool responses to return only high-signal information.** Return semantic, stable identifiers (for example, slugs or UUIDs) rather than opaque internal references. Include only the fields Claude needs to determine its next step. Bloated responses waste context and make it harder for Claude to extract what matters.

## Next steps

- [Restrict web search and web fetch domains](tools-web-restrictions.md): Control which sites the web tools can reach, cap fetched content, and localize search results.
- [MCP connector](mcp-connector.md): Connect MCP servers to your agents for access to external tools and data sources.
- [Permission policies](permission-policies.md): Control when agent and MCP tools run.
- [Session event stream](events-and-streaming.md): Send events, stream responses, and interrupt or redirect your session while it runs.

## Availability

Agent toolset is in beta on every model.

### API support

#### Claude API, [Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta | [All models](../models/overview.md) |

#### [Amazon Bedrock](../build-with-claude/claude-in-amazon-bedrock.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta<sup>1</sup> | All models |

1. On Amazon Bedrock, the web fetch and web search tools are not available. For web search, an agent can use AWS’s Web Search Tool through Amazon Bedrock AgentCore Gateway: see [Claude Managed Agents for Amazon Bedrock](amazon-bedrock.md).

### Required beta headers

[Beta headers overview](../../api-reference/beta-headers.md)

Beta headers allow you to access experimental features and new model capabilities before they become part of the standard API.

* `managed-agents-2026-04-01`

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
