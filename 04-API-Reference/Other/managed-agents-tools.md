---
title: "Tools - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/tools"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:05Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Agents](managed-agents-agent-setup.md)

# Tools

Configure tools available to your agent.

`bash``read``write``edit``glob``grep``web_fetch``web_search`











Feature of  
- [Managed Agents](managed-agents-overview.md)

Status  
Beta

Models  
- All models

Platforms  
- Claude API
- Amazon Bedrock
- Claude Platform on AWS

Header  
- 
  Copy`managed-agents-2026-04-01`

ZDR  
- Not eligible

HIPAA  
- Not eligible

[Availability details](#feature-availability)[Details](#feature-availability)

Claude Managed Agents provides a set of built-in tools that Claude can use autonomously within a [session](managed-agents-sessions.md). You control which tools are available by specifying them in the agent configuration.

Claude Managed Agents also supports custom, user-defined tools. Your application runs these tools separately and returns the results to Claude, which uses them to continue the task. To give the agent tools from an MCP server, use the [MCP connector](managed-agents-mcp-connector.md) instead.

## Available tools

The agent toolset includes the following tools. All are enabled by default when you include the toolset in the agent configuration.

| Tool | Name | Description |
|----|----|----|
| Bash | `bash` | Run bash commands in a shell session |
| Read | `read` | Read a file from the sandbox filesystem |
| Write | `write` | Write a file to the sandbox filesystem |
| Edit | `edit` | Perform string replacement in a file |
| Glob | `glob` | Perform fast file pattern matching using glob patterns |
| Grep | `grep` | Search text using regex patterns |
| Web fetch | `web_fetch` | Fetch content from a URL |
| Web search | `web_search` | Search the web for information |

When a tool output exceeds 100,000 characters (about 25,000 tokens), it is automatically written to a file in the [sandbox](managed-agents-environments.md). The model receives a truncated preview with the file path and can read the full content from there.

In a session with [async tools](managed-agents-async-tools.md), the agent calls its tools from scripts, and several scripts can use the shell. See [Shell commands](managed-agents-async-tools-rules.md#shell-commands).

## Configuring the toolset

Enable the full toolset with `agent_toolset_20260401` when creating an agent. Use the `configs` array to disable specific tools or override their settings. Each entry is identified by its `name`, which takes a value from the Name column in [Available tools](#available-tools). An entry also accepts an optional `type` field with the same value.

Each config entry can also set a `permission_policy`. The policy controls whether the tool’s calls run without confirmation, require confirmation, or go to the server, which evaluates each call. See [Permission policies](managed-agents-permission-policies.md) for the available policy types.

The following example enables the toolset and disables `web_fetch`:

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

Terraform

LanguageCLI

CLI



```python
ant apply agent.md
```

agent.md





```python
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

### Disabling specific tools

To disable a tool, set `enabled: false` in its `configs` entry:

```python
{
  "type": "agent_toolset_20260401",
  "configs": [
    { "name": "web_fetch", "enabled": false },
    { "name": "web_search", "enabled": false }
  ]
}
```



With the Terraform provider, this entry goes in the `tools` argument of an `anthropic_beta_agent` resource:

```python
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



### Enabling only specific tools

The `default_config` object sets the baseline for every tool in the set, and per-tool `configs` entries override it. To start with everything off and enable only what you need, set `default_config.enabled` to `false`:

```python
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



With the Terraform provider, this entry goes in the `tools` argument of an `anthropic_beta_agent` resource:

```python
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



### Restricting web search and web fetch

The `web_search` and `web_fetch` entries also accept domain lists, a cap on fetched content, and a search location. See [Restrict web search and web fetch domains](managed-agents-tools-web-restrictions.md).

### Config entry types in the SDKs

The SDK types each `configs` entry by tool. The type is a union with one member for each built-in tool, discriminated by `type`.

If your SDK takes typed values rather than plain dictionaries or hashes, the element type of `configs` is the union itself. Build each entry from its per-tool member type.

You can omit `type` when you construct an entry, because the server infers it from `name`. Responses always include it. This typing does not change the JSON that an entry serializes to. A request whose entries set only `name`, `enabled`, and `permission_policy` is valid with or without `type`.

## Custom tools

Custom tools are analogous to [user-defined client tools](../Agents-Tools/agents-and-tools-tool-use-how-tool-use-works.md#user-defined-tools-client-executed) in the Messages API. You specify what operations are available and what they return, and Claude determines when and how to call them.

Claude does not run a custom tool itself. It emits a structured request, your code runs the operation, and you return the result to the session.

The following example creates an agent with one custom tool, `get_weather`, and no built-in tools:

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

Terraform

LanguageCLI

CLI



```python
ant apply agent.md
```

agent.md





```python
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

New custom tool names can’t start with `mcp__` or `ant__`, or match the name of a built-in agent tool. A request that breaks this rule returns a 400 error. However, an existing custom tool might start with `ant__`. An agent with such a tool accepts an update only if the update sends `tools` without that name, so rename or remove the tool in your next update. A new session is refused with a 400 error if such a tool is on its agent (after any [overrides](managed-agents-sessions.md#override-agent-configuration-for-a-session)), on an agent in the `predefined_agents` list of `subagents`, or on an agent in the `predefined_agents` list of `workflows`. Sessions that already exist aren’t affected.

The agent calls its custom tools during a session. To receive the calls and return results, see [Answer tool calls that pause the session](managed-agents-events-and-streaming.md#handling-custom-tool-calls).

To have the server check each call to a custom tool, set its `permission_policy` to `{"type": "auto"}` and [run only the calls that are allowed](managed-agents-permission-policies.md#act-on-the-outcome-of-each-call).

For sessions that run in a self-hosted sandbox, the environment worker can [serve custom tools from the sandbox](managed-agents-self-hosted-sandboxes-custom-tools.md). These can include tools that wrap an MCP server inside your network.

### Best practices for custom tool definitions

- **Provide extremely detailed descriptions.** This is by far the most important factor in tool performance. The more context you can give Claude about your tools, the better it is at determining when and how to use them. Aim for three to four sentences for each tool description, more if the tool is complex. Your descriptions should cover:
  - What the tool does
  - When to use it, and when not to
  - What each parameter means and how it affects the tool’s behavior
  - Any important caveats or limitations
- **Consolidate related operations into fewer tools.** Group actions such as `create_pr`, `review_pr`, and `merge_pr` into a single tool with an `action` parameter. Fewer, more capable tools reduce selection ambiguity and make your tool surface easier for Claude to navigate.
- **Use meaningful namespacing in tool names.** When your tools span multiple services or resources, prefix names with the resource (for example, `db_query` or `storage_read`). This makes tool selection unambiguous as your library grows.
- **Design tool responses to return only high-signal information.** Return semantic, stable identifiers (for example, slugs or UUIDs) rather than opaque internal references. Include only the fields Claude needs to determine its next step. Bloated responses waste context and make it harder for Claude to extract what matters.

## Next steps



[Restrict web search and web fetch domains](managed-agents-tools-web-restrictions.md)

Control which sites the web tools can reach, cap fetched content, and localize search results.



[MCP connector](managed-agents-mcp-connector.md)

Connect MCP servers to your agents for access to external tools and data sources.



[Permission policies](managed-agents-permission-policies.md)

Control when agent and MCP tools run.



[Session event stream](managed-agents-events-and-streaming.md)

Send events, stream responses, and interrupt or redirect your session while it runs.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

API  
- Managed Agents

Beta header  
- 
  Copy`managed-agents-2026-04-01`

Models  
- All models

Amazon Bedrock

Status  
Beta

API  
- Managed Agents

Beta header  
- 
  Copy`managed-agents-2026-04-01`

Models  
- All models

Note  
On Amazon Bedrock, the web fetch and web search tools are not available. For web search, an agent can use AWS’s Web Search Tool through Amazon Bedrock AgentCore Gateway: see [Claude Managed Agents for Amazon Bedrock](managed-agents-amazon-bedrock.md).

Claude Platform on AWS

Status  
Beta

API  
- Managed Agents

Beta header  
- 
  Copy`managed-agents-2026-04-01`

Models  
- All models

### Data handling

[Data handling overview](manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/agents`
- `/v1/sessions`
- `/v1/environments`

Zero data retention  
Not eligibleNot eligible for ZDR, except for self-hosted Managed Agents under Legacy ZDR. Sessions are stateful resources; transcripts persist until you delete them. [Learn more](managed-agents-self-hosted-data-and-access.md#how-long-data-is-kept)

HIPAA  
Not eligibleNot eligible for HIPAA. Applies to all Managed Agents sub-features.

[PreviousAgents](managed-agents-agent-setup.md)[NextWeb tool restrictions](managed-agents-tools-web-restrictions.md)
