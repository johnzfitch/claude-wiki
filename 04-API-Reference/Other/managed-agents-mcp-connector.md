---
title: "MCP connector - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/mcp-connector"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:01Z"
tags: ["agents", "api", "authentication", "mcp"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Agents](managed-agents-agent-setup.md)

# MCP connector

Connect MCP servers to your agents for access to external tools and data sources.



`crm`12 tools

`issues`8 tools

`calendar`5 tools

Feature  
- [Managed Agents](managed-agents-overview.md)

Status  
Beta

Models  
- All models

Platforms  
- Claude API
- Amazon Bedrock
- Claude Platform on AWS
- Google CloudAnthropic managed

Header  
- 
  Copy`managed-agents-2026-04-01`

ZDR  
- Not eligible

HIPAA  
- Not eligible

[Availability details](managed-agents-overview.md#feature-availability)[Details](managed-agents-overview.md#feature-availability)

Claude Managed Agents supports connecting [Model Context Protocol (MCP)](https://modelcontextprotocol.io) servers to your agents. This gives the agent access to external tools, data sources, and services through a standardized protocol.

MCP configuration is split across two steps:

1.  **Agent creation** declares which MCP servers the agent connects to, by name and URL.
2.  **Session creation** supplies authentication for those servers by referencing a preregistered vault (see [Authenticate with vaults](managed-agents-vaults.md)).

This separation keeps secrets out of reusable agent definitions while letting each session authenticate with its own credentials.

On Amazon Bedrock, AgentCore Gateways replace server URLs and the default permission policy differs, so read [Claude Managed Agents for Amazon Bedrock](managed-agents-amazon-bedrock.md#what-differs-from-the-other-guides) first.

## Declare MCP servers on the agent

Specify MCP servers in the `mcp_servers` array when creating an agent. Each server has a `type` of `url`, a unique `name`, and a `url`. You don’t provide authentication tokens at this stage.

Each declared server also needs a matching `mcp_toolset` entry in the `tools` array. The toolset’s `mcp_server_name` must match the server’s `name`.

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
ant apply github-assistant.md
```

github-assistant.md





```python
---
name: GitHub Assistant
model: claude-opus-5-6
mcp_servers:
  - type: url
    name: github
    url: https://api.githubcopilot.com/mcp/
tools:
  - type: agent_toolset_20260401
  - type: mcp_toolset
    mcp_server_name: github
---
```



The MCP toolset defaults to a permission policy of `always_ask`, which requires user approval before each tool call. See [Permission policies](managed-agents-permission-policies.md) to configure this behavior.

### `mcp_servers` field reference

Each entry in the `mcp_servers` array defines one connection.

| Field | Description |
|----|----|
| `type` | Required. Must be `"url"`. |
| `name` | Required. A unique name for this server within the agent (1–255 characters). Used as the `mcp_server_name` in the `tools` array and surfaced on MCP tool events in the [session event stream](managed-agents-events-and-streaming.md). |
| `url` | Required. The endpoint of the remote MCP server (up to 2,048 characters). See [Supported MCP server types](managed-agents-reference.md#supported-mcp-server-types) for transport requirements. |

Constraints:

- An agent can declare up to 20 MCP servers. Server names must be unique within the array.
- Every `mcp_servers` entry must be referenced by an `mcp_toolset` in the `tools` array, and every `mcp_toolset` must reference a declared server. The API rejects agent definitions with unreferenced servers or dangling toolsets.

## Configure which MCP tools are available

The `mcp_toolset` entry supports a `default_config` object and a `configs` array, applied to the tools the MCP server exposes. Each `configs` entry accepts only `name`, `enabled`, and `permission_policy`. Unlike entries in the built-in agent toolset, MCP tool entries do not take a `type` field, and the [web settings](managed-agents-tools-web-restrictions.md#settings) available on `web_search` and `web_fetch` do not apply to MCP tools. The `name` in each `configs` entry is the bare tool name as reported by the server.

By default, all tools that the MCP server exposes are enabled. To enable only specific tools, set `default_config.enabled` to `false` and explicitly enable the tools you want:

```python
{
  "type": "mcp_toolset",
  "mcp_server_name": "github",
  "default_config": { "enabled": false },
  "configs": [
    { "name": "get_issue", "enabled": true },
    { "name": "list_issues", "enabled": true },
    { "name": "add_issue_comment", "enabled": true }
  ]
}
```



With the Terraform provider, this entry goes in the `tools` argument of an `anthropic_beta_agent` resource:

```python
tools = [
  {
    mcp_toolset = {
      mcp_server_name = "github"
      default_config  = { enabled = false }
      configs = [
        { name = "get_issue", enabled = true },
        { name = "list_issues", enabled = true },
        { name = "add_issue_comment", enabled = true },
      ]
    }
  },
]
```



This pattern is useful when a server exposes many tools but the agent only needs a few, or when you want tools added by the server operator to stay off until you review them.

To disable specific tools while keeping the rest enabled, omit `default_config` and set `enabled: false` on individual entries:

```python
{
  "type": "mcp_toolset",
  "mcp_server_name": "github",
  "configs": [{ "name": "delete_repository", "enabled": false }]
}
```



With the Terraform provider, this entry goes in the `tools` argument of an `anthropic_beta_agent` resource:

```python
tools = [
  {
    mcp_toolset = {
      mcp_server_name = "github"
      configs = [
        { name = "delete_repository", enabled = false },
      ]
    }
  },
]
```



See [Configuring the toolset](managed-agents-tools.md#configuring-the-toolset) for the general `default_config` / `configs` pattern, and [MCP toolset permissions](managed-agents-permission-policies.md#mcp-toolset-permissions) for setting `permission_policy` on MCP tools and handling confirmation requests.

### MCP tool output handling

When an MCP tool output exceeds 100,000 characters (about 25,000 tokens), it is automatically written to a file in the sandbox. The model receives a truncated preview with the file path and can read the full content from there.

## Provide authentication at session creation

When starting a session, pass `vault_ids` to provide credentials for your MCP servers. Vaults are collections of credentials that you register once and reference by ID. See [Authenticate with vaults](managed-agents-vaults.md) for how to create vaults and manage credentials.

With `limited` networking, session creation fails with a 400 error when the agent declares an MCP server whose host is not in `allowed_hosts`. Setting `allow_mcp_servers` to `true` in the environment’s networking turns this check off. See [Networking](managed-agents-environments.md#networking) in Cloud environment setup.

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
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    vault_ids=[vault.id],
)
```

Credentials are matched by URL, so the vault must contain a credential whose `mcp_server_url` refers to the same server as the `url` declared in `mcp_servers`. Both URLs are normalized before matching (scheme and host lowercased, default ports and trailing slashes stripped), so differences in host casing, a default port, or a trailing slash don’t prevent a match; a different path, subdomain, or non-default port does. If none matches, the connection is attempted unauthenticated. See [Add a credential](managed-agents-vaults.md#add-a-credential) for the `static_bearer` and `mcp_oauth` credential types.

### Handle connection and authentication failures

Session creation does not validate MCP connectivity or credentials. It does check each declared server’s host against the environment’s networking. With `limited` networking, session creation fails with a 400 error when a host is not allowed, as described under [Provide authentication at session creation](#provide-authentication-at-session-creation). It also fails [when your organization turns off the MCP connector](#when-your-organization-turns-off-the-mcp-connector). If an MCP server is unreachable or rejects the supplied credential, the session still starts, and you can still interact with it. The session emits a [`session.error`](managed-agents-reference.md#event-types) event with the `mcp_server_name` of the affected server and a `retry_status`:

| Error type | Meaning |
|----|----|
| `mcp_connection_failed_error` | The MCP server could not be reached (network error, timeout, or non-authentication HTTP failure), or [your organization turned off the MCP connector](#when-your-organization-turns-off-the-mcp-connector). |
| `mcp_authentication_failed_error` | Authentication with the MCP server failed: the server rejected the credential from the attached vault, the server required authentication when no matching credential was configured, or an OAuth token refresh failed. |

You can decide whether to block further interaction on this error, trigger a credential rotation, or let the session continue without the affected server’s tools. The connection is retried on the next `session.status_idle` to `session.status_running` transition.

## When your organization turns off the MCP connector

An organization admin can [turn off the MCP connector](../Agents-Tools/agents-and-tools-mcp-connector.md#turn-off-the-mcp-connector-for-your-organization) in the Claude Console. With it off:

- Creating a session whose agent has MCP servers fails.
- [Updating a session](managed-agents-session-operations.md#updating-the-agent-configuration) to add an MCP server fails.
- Existing sessions continue without their MCP tools. At the start of each turn, the session emits an `mcp_connection_failed_error` for each MCP server.
- [Validating an MCP OAuth credential](managed-agents-vaults.md#diagnose-an-o-auth-refresh-failure) in a vault fails.

This Console setting is not available on Amazon Bedrock.

## Next steps



[Permission policies](managed-agents-permission-policies.md)

Control when agent and MCP tools run.



[Session event stream](managed-agents-events-and-streaming.md)

Send events, stream responses, and interrupt or redirect your session while it runs.



[Supported MCP server types](managed-agents-reference.md#supported-mcp-server-types)

Transport requirements for remote MCP servers.

[PreviousWeb tool restrictions](managed-agents-tools-web-restrictions.md)[NextSkills](managed-agents-skills.md)
