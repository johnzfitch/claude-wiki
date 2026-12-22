---
title: "Permission policies - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/permission-policies"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:53Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Agents](managed-agents-agent-setup.md)

# Permission policies

Control which agent, MCP, and custom tool calls can run.

`read`Automatic

`bash: deploy.sh`Needs approval

Allow**Deny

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
- Google CloudAnthropic managed

Header  
- 
  Copy`managed-agents-2026-04-01`

ZDR  
- Not eligible

HIPAA  
- Not eligible

[Availability details](#feature-availability)[Details](#feature-availability)

Permission policies control which tool calls can run across the agent toolset, MCP toolsets, and custom tools. Your application runs custom tools itself, so check each call’s outcome before you run it.

On Amazon Bedrock, some of what this page describes works differently: see [Claude Managed Agents for Amazon Bedrock](managed-agents-amazon-bedrock.md).

## Permission policy types

Use `auto` for most tools. On Anthropic-hosted Claude Managed Agents, its checks aren’t billed.

| Policy | Behavior |
|----|----|
| `auto` | The server determines whether to allow the call, deny it, or ask you. |
| `always_ask` | Each call waits for your approval. |
| `always_allow` | Calls run without a check. |

In the API, the agent toolset and custom tools default to `always_allow`, and MCP toolsets default to `always_ask`.

A permission policy controls when an enabled tool runs. To remove a tool from the agent entirely, disable it instead. See [Disabling specific tools](managed-agents-tools.md#disabling-specific-tools).

## Set a policy for a toolset

You set permission policies in the agent’s `tools` configuration when you create the agent, and you can change them later by [updating the agent](managed-agents-agent-setup.md#update-an-agent). Running sessions keep the toolset configuration you created them with. Updates apply to sessions created afterward. To change an existing session’s policies, [update that session’s tools](managed-agents-session-operations.md#updating-the-agent-configuration).

### Agent toolset permissions

When creating an agent, you can apply a policy to every tool in `agent_toolset_20260401` using `default_config.permission_policy`:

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
    default_config:
      permission_policy:
        type: always_ask
---
```

`default_config` is optional. If you omit it, the agent toolset is enabled with the default permission policy, `always_allow`.

### MCP toolset permissions

A policy that you set in `default_config.permission_policy` on the `mcp_toolset` entry covers the MCP server’s tools, including tools that it adds later.

The `mcp_server_name` must match the `name` of a server in the `mcp_servers` array.

If a person must approve each call, use `always_ask`, not the [`auto` policy](#let-the-server-evaluate-each-call-with-auto), which can run a call without approval. Use `always_allow` only for an MCP server that you trust.

This example connects a GitHub MCP server and allows its tools to run without confirmation:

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
name: Dev Assistant
model: claude-opus-5-6
mcp_servers:
  - type: url
    name: github
    url: https://mcp.example.com/github
tools:
  - type: agent_toolset_20260401
  - type: mcp_toolset
    mcp_server_name: github
    default_config:
      permission_policy:
        type: always_allow
---
```

## Override an individual tool policy

Use the `configs` array to override the default for individual tools. The `name` values for the agent toolset are listed in [Available tools](managed-agents-tools.md#available-tools). This example allows the full agent toolset by default but requires confirmation before any bash command runs:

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
    default_config:
      permission_policy:
        type: always_allow
    configs:
      - name: bash
        permission_policy:
          type: always_ask
---
```

Pass this `tools` configuration when you create the agent. MCP toolsets support the same per-tool overrides, with `name` set to the tool name reported by the MCP server. See [Configure which MCP tools are available](managed-agents-mcp-connector.md#configure-which-mcp-tools-are-available).

## Let the server evaluate each call with `auto`

With the `auto` permission policy, the server evaluates each call before it runs. The evaluation considers context such as the tool, the call’s input, the agent’s earlier calls, and your intent, meaning what you have asked for. As a result, the server can treat two calls to the same tool differently. Each call has one of three outcomes:

- **The call is allowed.** When the server determines that the call is safe, it allows the call as it would under `always_allow`.
- **The call is denied.** When the server evaluates the call as high-risk, it denies the call. The agent receives an error tool result with the content `Permission to use {tool_name} has been denied.` and `is_error` set to `true`. The session keeps running, and your client cannot override the denial.
- **The call pauses for your approval.** When the server reaches no determination, the call waits as it does under `always_ask`. See [Respond to confirmation requests](#respond-to-confirmation-requests).

To turn on `auto`, set `permission_policy` to `{"type": "auto"}`. It goes in the same places as the other policies: a [toolset’s `default_config`](#set-a-policy-for-a-toolset) for the whole toolset or a [`configs` entry](#override-an-individual-tool-policy) for one tool. The agent toolset and MCP toolsets both accept it. A custom tool takes it in its definition: see [Custom tools](#custom-tools). No toolset uses `auto` by default in the API.

The following example sets `auto` as the default for the agent toolset and for the `github` MCP toolset, and overrides `bash` to `always_ask`:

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
name: Ops Agent
model: claude-opus-5-6
mcp_servers:
  - type: url
    name: github
    url: https://mcp.example.com/github
tools:
  - type: agent_toolset_20260401
    default_config:
      permission_policy:
        type: auto
    configs:
      - name: bash
        permission_policy:
          type: always_ask
  - type: mcp_toolset
    mcp_server_name: github
    default_config:
      permission_policy:
        type: auto
---
```

What you post in `user.message` events counts as your intent, and it can lead the server to allow a call it would otherwise deny. The server doesn’t count a tool result, a fetched webpage, an MCP server’s response, or a message between [session threads](managed-agents-session-threads.md#tool-permissions-and-custom-tools) as your intent. The server can still read them as part of the session, and what they say can influence a later decision. The server evaluates some calls as high-risk no matter who asks.

Untrusted end-user input that you relay in `user.message` events also counts as your intent, so it can lead the server to allow a call. Configure `always_ask` on the tools you would not let that end user run without review.

If a `user.message` event sets a condition for a call, a tool result can still count as evidence that the condition is met. A false result can lead the server to allow the call.



`auto` is not a human checkpoint. No person reviews a call that the server allows, and its effects might not be reversible. If a person must review a tool’s calls before they run, configure `always_ask` on that tool. See [Approve risky actions](managed-agents-secure-deployment.md#approve-risky-actions).

## See how each call was evaluated

Under any permission policy, each `agent.tool_use`, `agent.mcp_tool_use`, and `agent.custom_tool_use` event records the call’s permission check in two fields:

- **`evaluated_permission`:** The outcome, which is `"allow"`, `"ask"`, or `"deny"`.
- **`evaluation`:** An object whose `type` names the policy that produced the outcome. Under `auto`, it also records the server’s determination plus a `reason_code` when the outcome is `ask` or `deny`.

For example, when `bash` is under `auto` and the server evaluates a call as high-risk, the denied call appears on the event stream as follows:

```python
{
  "type": "agent.tool_use",
  "id": "sevt_01pqr...",
  "name": "bash",
  "input": {
    "command": "rm -rf /workspace/reports"
  },
  "evaluated_permission": "deny",
  "evaluation": {
    "type": "auto",
    "evaluated_permission": {
      "type": "deny",
      "reason_code": "high_risk"
    }
  },
  "processed_at": "2026-03-25T14:05:12Z"
}
```



The `evaluation` object takes one of the forms in the following table.

| `evaluation` | Top-level `evaluated_permission` | Meaning |
|----|----|----|
| `{"type": "always_allow"}` | `"allow"` | The resolved policy is `always_allow`, so it allowed the call. |
| `{"type": "always_ask"}` | `"ask"` | The resolved policy is `always_ask`, so the call paused for your approval. |
| `{"type": "auto", "evaluated_permission": {"type": "allow"}}` | `"allow"` | Under `auto`, the server allowed the call. |
| `{"type": "auto", "evaluated_permission": {"type": "ask", "reason_code": "indeterminate"}}` | `"ask"` | Under `auto`, the server reached no determination, so the call paused for your approval. |
| `{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "high_risk"}}` | `"deny"` | Under `auto`, the server evaluated the call as high-risk and denied it. |
| `{"type": "auto", "evaluated_permission": {"type": "deny", "reason_code": "indeterminate"}}` | `"deny"` | Under `auto`, the server denied the call without a determination, such as when the organization is out of credits or at a spend limit. |

When `evaluation.type` is `"auto"`, its nested `evaluated_permission.type` repeats the event’s top-level `evaluated_permission`, so you can read the outcome from either field. A `reason_code` is a value for your client to branch on and keep in audit records, not text to display to end users.

`evaluation` is absent in two cases. When the agent names a tool that is not enabled in the session, the server denies the call without evaluating a policy: the event carries `evaluated_permission: "deny"` and no `evaluation`. Events recorded before `evaluation` was introduced also omit it: read those as `always_allow` when `evaluated_permission` is `"allow"` and as `always_ask` when it is `"ask"`. In a session with async tools, see [How scripts run](managed-agents-async-tools-rules.md#how-scripts-run) for which calls to a tool that is not enabled have an event.

On [Amazon Bedrock](managed-agents-amazon-bedrock.md#permission-policy-defaults), an `agent.custom_tool_use` event has `evaluated_permission` only if one of the agent’s custom tools sets a `permission_policy`.

Write your client to tolerate a `type` in `evaluation` or a `reason_code` it does not recognize.

## Respond to confirmation requests

A tool call evaluates to `ask` under an `always_ask` policy, or under `auto` when the server reaches no determination. When that occurs:

1.  The session emits an `agent.tool_use`, `agent.mcp_tool_use`, or `agent.custom_tool_use` event.
2.  Send a `user.tool_confirmation` for each call whose `evaluated_permission` is `"ask"`, passing the event ID in the `tool_use_id` parameter. Set `result` to `"allow"` or `"deny"`. Use `deny_message` to explain a denial. You can send several confirmations in a single `events` request.
3.  Allowed tools run, and your application runs allowed custom tools and sends their results. Denied tools do not run, and the agent receives a tool result saying the call was rejected, including your `deny_message`. Once you resolve all blocking calls, the session continues.

If a call is still waiting when the session has nothing else to do, the session emits a `session.status_idle` event whose `stop_reason.type` is `requires_action`. Its `stop_reason.event_ids` lists the calls still waiting on you, including custom tool calls that need a [custom tool result](managed-agents-events-and-streaming.md#return-a-custom-tool-result).

For example, a `bash` call paused under an `always_ask` policy appears on the stream as follows:

```python
{
  "type": "agent.tool_use",
  "id": "sevt_01def...",
  "name": "bash",
  "input": {
    "command": "pip install -r requirements.txt"
  },
  "evaluated_permission": "ask",
  "evaluation": {
    "type": "always_ask"
  },
  "processed_at": "2026-03-25T14:01:45Z"
}
```



If you send a `user.tool_confirmation` for an event whose `evaluated_permission` is not `ask`, the API rejects it with a 400 error. That includes calls the server denied under `auto`: your client cannot override them.

To answer interactively instead, use `ant beta:sessions connect`, which shows the waiting call and sends this event when you allow or deny it. See [Connect to a Managed Agents session from your terminal](cli-sdks-libraries-cli-sessions-connect.md#follow-and-steer-the-session).

In a session with async tools, the agent’s other work can continue while a call waits for confirmation. A call that you allow can start while an earlier call still waits. The `session.status_idle` event might never come. When the call’s tool-use event arrives, answer the call with that event’s ID. See [how approvals work with async tools](managed-agents-async-tools-safety.md#approvals-hold-one-call).

In the following examples, the tool-use event IDs come from the `stop_reason.event_ids` array of the `session.status_idle` event for calls whose `evaluated_permission` is `ask`. Learn more about [receiving events](managed-agents-events-and-streaming.md#stream-events) in the Session event stream guide, or [subscribe to webhooks](managed-agents-webhooks.md) to receive a notification when a session pauses for input.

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
# Allow the tool to run
client.beta.sessions.events.send(
    "sesn_011CZkZAtmR3yMPDzynEDxu7",
    events=[
        {
            "type": "user.tool_confirmation",
            "tool_use_id": "sevt_011CZkZbMpR8aS3Wtv5Yq2Ln",
            "result": "allow",
        },
    ],
)

# Deny another call with an explanation
client.beta.sessions.events.send(
    "sesn_011CZkZAtmR3yMPDzynEDxu7",
    events=[
        {
            "type": "user.tool_confirmation",
            "tool_use_id": "sevt_011CZkZcNqT9bT4Xuw6Zr3Mo",
            "result": "deny",
            "deny_message": "Do not create issues in the production project. Use the staging project.",
        },
    ],
)
```

## Custom tools

Before you set a policy on a custom tool, make sure your application acts on each call’s outcome. Otherwise, it can run denied calls or calls that are waiting for approval. Older tool runners and environment workers can run denied calls too, so update to the latest SDK version first.

To set the policy, add `permission_policy` to the [custom tool definition](managed-agents-tools.md#custom-tools). With `auto`, the server relies on the tool’s name and description, so describe what the tool changes.

The following example sets `auto` on a tool that adds a note to a support ticket:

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
name: Support Agent
model: claude-opus-5-6
tools:
  - type: custom
    name: add_ticket_note
    description: Add an internal note to one support ticket and return the note ID.
    input_schema:
      type: object
      properties:
        ticket_id:
          type: string
          description: The ticket ID
        note:
          type: string
          description: The text of the note
      required:
        - ticket_id
        - note
    permission_policy:
      type: auto
---
```

### Act on the outcome of each call

In your application, check the [`evaluated_permission` value](#see-how-each-call-was-evaluated) on each call before you run it:

- **`allow`:** Run the tool and [send the result](managed-agents-events-and-streaming.md#return-a-custom-tool-result).
- **`ask`:** [Approve or deny the call](#respond-to-confirmation-requests) first, and run it only if you approved it.
- **`deny`:** Skip the call. The agent receives a tool result saying the call was denied.

Skip any call that closed before you ran it, such as after an interrupt. See [Return a custom tool result](managed-agents-events-and-streaming.md#return-a-custom-tool-result).

You can use the [tool runners](managed-agents-self-hosted-sandboxes-reference.md#session-tool-runner) in Python SDK 2.16.0, TypeScript SDK 1.16.0, Go SDK 2.17.0, and later versions to handle this logic for you. [Environment workers](managed-agents-self-hosted-sandboxes-reference.md#sdk-helpers) in those versions handle it too. Your application still sends the confirmation for an `ask` call.

## Next steps



[Skills](managed-agents-skills.md)

Attach reusable, filesystem-based expertise to your agent for domain-specific workflows.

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
On Amazon Bedrock, an agent toolset or MCP toolset that a request sends with no permission policy gets `auto`, or `always_ask` where `auto` isn’t available. See [Permission policy defaults](managed-agents-amazon-bedrock.md#permission-policy-defaults).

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

Claude Models on Google Cloud (Anthropic managed)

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

[PreviousSkills](managed-agents-skills.md)[NextEnvironments](managed-agents-environments.md)
