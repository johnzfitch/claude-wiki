---
title: "Claude Managed Agents for Amazon Bedrock - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/amazon-bedrock"
category: "04-API-Reference/Other"
fetched_at: "2026-12-20T06:23:15Z"
tags: ["agents", "api", "bedrock", "sdk"]
---

# Claude Managed Agents for Amazon Bedrock

Set up the SDK to call Claude Managed Agents on Amazon Bedrock, and see what differs from the other guides.

[Claude Managed Agents](managed-agents-overview.md) is available in beta on Amazon Bedrock, where AWS operates and bills it. You send requests to Amazon Bedrock and sign them with your AWS credentials.

The other Claude Managed Agents guides describe the Claude API, so check [what differs on Amazon Bedrock](#what-differs-from-the-other-guides) before you follow them.

The agent’s built-in tools, its [agent toolset](managed-agents-tools.md), run in a sandbox in your own AWS account or on your own machine. You [choose the sandbox for each session](#choose-the-sessions-sandbox).

Claude Managed Agents on Amazon Bedrock works with these AWS services:

- **Amazon Bedrock AgentCore Runtime** runs the built-in tools in your AWS account and gives each session its own container.
- **Amazon Bedrock AgentCore Gateway** gives agents their MCP tools. These tools include AWS’s Web Search Tool, which AWS describes on its [Add tools and skills](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-tools.html) page. The session’s IAM role and the gateway’s own authorization control access to the tools.
- **Amazon EventBridge Scheduler** can start sessions on a schedule.

## Before you begin

Follow [AWS’s guide to Claude Managed Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html), which has the integration details, to set up your AWS account, your IAM roles, and the sandbox.

## Set up the SDK

The SDK calls Claude Managed Agents through a different client from the one in [Claude in Amazon Bedrock (`bedrock-mantle`)](../Guides/build-with-claude-claude-in-amazon-bedrock.md#making-your-first-request).

That page’s bearer tokens and model IDs don’t work with Claude Managed Agents.

Without an SDK, use the REST API reference that [AWS’s guide to Claude Managed Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html) links to.

1.  1

    ### Install the SDK

    Install the [latest version of the SDK](../Guides/build-with-claude-claude-in-amazon-bedrock.md#install-an-sdk) with the commands on the Claude in Amazon Bedrock page. The same packages include this client. If you already have the SDK, upgrade it with your package manager.

2.  2

    ### Set your credentials and region

    Set up your environment as follows:

    - Use an IAM role’s credentials to sign requests.
    - Set `AWS_REGION` to a [region where Claude Managed Agents is available](../Guides/build-with-claude-claude-in-amazon-bedrock.md#claude-managed-agents-regions).
    - Unset `AWS_BEARER_TOKEN_BEDROCK` so that the client signs your requests with your AWS credentials.

3.  3

    ### Create the client

    This client sends Claude Managed Agents requests to `https://bedrock.{region}.amazonaws.com/anthropic`. It finds your credentials through the default AWS credential chain.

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

    ``` shiki
    from anthropic import AnthropicBedrock

    client = AnthropicBedrock()
    ```

### If the client can’t get your role’s credentials

First, upgrade to the latest version of the SDK.

If that doesn’t help, use AWS CLI version 2 to load the credentials from your AWS profile into your shell. Replace `my-profile` with your profile’s name:

```python
eval "$(aws configure export-credentials --profile my-profile --format env)"
```



In that shell, these credentials take priority over `AWS_PROFILE`. When they expire, run the command again and restart your program.

## Find agents, sessions, and memory stores

On Amazon Bedrock, the SDK supports three Claude Managed Agents resources. Use the names in this table, even where the other Claude Managed Agents guides show different ones:

| Resource      | On the client               |
|---------------|-----------------------------|
| Agents        | `client.beta.agents`        |
| Sessions      | `client.beta.sessions`      |
| Memory stores | `client.beta.memory_stores` |

These resources also have their own parameter types, such as `BedrockAgentCreateParams` for creating an agent. These types show the fields of each request.

## Set the agent’s model and role

When you create an agent, set its `model` to the [inference profile](https://docs.aws.amazon.com/bedrock/latest/userguide/cross-region-inference.html) ID of a Claude model, such as `us.anthropic.claude-sonnet-5-5` in a US region. The ID’s prefix, such as `us.`, `eu.`, or `global.`, determines where the model runs. For the IDs that each region offers, see AWS’s [Supported Regions and models for inference profiles](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-profiles-support.html).

Also set `execution_identity`, which Amazon Bedrock requires. It names the IAM role that the agent’s sessions run as, unless a session names another role. In a coordinator’s session, subagents run as the session’s role, not their own agent’s.

The session’s role needs different permissions from the role that signs your requests. Claude Managed Agents has its own `bedrock:` IAM actions. [AWS’s guide to Claude Managed Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html) lists the permissions for both roles.

For the format of `execution_identity` and sample requests, see AWS’s [Run your first agent on Amazon Bedrock AgentCore Runtime](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-first-agent.html).

## Choose the session’s sandbox

When you create a session, set its `environment_id` to the Amazon Resource Name (ARN) of the sandbox where its tools run:

- **In your AWS account:** Use the ARN of your AgentCore Runtime or one of its endpoints.
- **On your own machine:** Use your Amazon Bedrock project’s [self-hosted environment ARN](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-self-hosted.html).

## What differs from the other guides

These are the main differences, by guide:

| Guide | On Amazon Bedrock |
|----|----|
| [Define your agent](managed-agents-agent-setup.md) | A new agent needs an [inference profile ID and an IAM role](#set-the-agents-model-and-role). |
| [Start a session](managed-agents-sessions.md) | There is no environments API. The environment ID is an [ARN that selects the sandbox](#choose-the-sessions-sandbox). |
| [Tools](managed-agents-tools.md) | Web search and web fetch are not available. Naming either one in the agent toolset’s `configs`, even to turn it off, returns a 400 error. |
| [MCP connector](managed-agents-mcp-connector.md) | MCP servers are AgentCore Gateways, named by ARN instead of by URL. A gateway holds its tools’ credentials and [sets the tool names](#use-the-gateways-tool-names). |
| [Permission policies](managed-agents-permission-policies.md) | Toolsets have other [permission policy defaults](#permission-policy-defaults). A call can run without approval, and your client must [handle calls that wait](#handle-calls-that-wait). |
| [Skills](managed-agents-skills.md) | There is no Skills API, and there are no prebuilt skills. Skills are folders in the sandbox or, with AgentCore Runtime, in Amazon S3. |
| [Adding files](managed-agents-files.md) | There is no Files API. A new session names files and folders in the sandbox or, with AgentCore Runtime, in [Amazon S3 buckets](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-s3-folders-and-files.html). |
| [Using agent memory](managed-agents-memory.md) | A store isn’t mounted as a directory. Add the memory toolset, `memory_toolset_20261030`, to the agent’s tools. Its [default permission policy](#permission-policy-defaults) runs calls, including deletes, without approval. |
| [Multiagent orchestration](managed-agents-multiagent-orchestration.md) | Only the `coordinator` multiagent type is available, not `multiagent_20261001` or advisors. |

These features are not available, so do the following instead:

| Feature | Instead |
|----|----|
| [Inference geo setting](managed-agents-agent-setup.md#pin-the-inference-geo) | Choose the location with the [model ID’s prefix](#set-the-agents-model-and-role). |
| [Scheduled deployments](managed-agents-scheduled-deployments.md) | Start sessions with Amazon EventBridge Scheduler. |
| [Session budgets](managed-agents-budgets.md) | Track each session’s `usage` field in your application. |

These features are also not available:

- [Credential vaults](managed-agents-vaults.md)
- [Dreams](managed-agents-dreams.md)
- [Dynamic workflows](managed-agents-workflow-runs.md)
- [Fast mode](../Guides/build-with-claude-fast-mode.md)
- [GitHub repository resources](managed-agents-github.md)
- [Session outcomes](managed-agents-define-outcomes.md)
- [Webhook notifications](managed-agents-webhooks.md)

For sample requests with gateways, skills, memory, and the `coordinator` type, see AWS’s [Add tools and skills](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-tools.html).

For more on where the API on Amazon Bedrock differs from the Anthropic-hosted service, and what to use instead, see AWS’s [Claude Managed Agents preview availability and limitations](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock-limitations.html).

## Permission policy defaults

A toolset gets a default [permission policy](managed-agents-permission-policies.md) when you don’t set one in its [`default_config` field](managed-agents-permission-policies.md#set-a-policy-for-a-toolset):

| Toolset | Default policy | Effect |
|----|----|----|
| Agent toolset and MCP toolsets | [`auto`](managed-agents-permission-policies.md#let-the-server-evaluate-each-call-with-auto) | A call can run without your approval, wait for it, or be denied. |
| Agent toolset and MCP toolsets, where `auto` isn’t available | `always_ask` | Each call waits for your approval. |
| Memory toolset | `always_allow` | The agent writes and deletes memories without your approval. |

Under `auto`, Claude Managed Agents can send extra model requests to evaluate a tool call. For how AWS charges for them, see the Charges section of [AWS’s guide to Claude Managed Agents](https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html).

An MCP toolset’s policy covers tools that its gateway adds later, so under `auto` they can run without your approval.

To see which policy a toolset got, read its `default_config.permission_policy` in the response when you create or update the agent. The Amazon Bedrock console sets its own values, so read back the agents that you create there too.

Set a `permission_policy` on at least one custom tool. Otherwise, `agent.custom_tool_use` events have no [`evaluated_permission` field](managed-agents-permission-policies.md#see-how-each-call-was-evaluated).

### Handle calls that wait

When a call waits, the session waits with no time limit until your client [responds to the confirmation request](managed-agents-permission-policies.md#respond-to-confirmation-requests) or interrupts the session. Send each confirmation in its own request.

On AgentCore Runtime, a long wait can outlast the session’s container and the files in it.

On the Claude API, the agent toolset’s calls don’t wait by default, so a client written for it might lack this handling.

### Require approval

If a person must approve a toolset’s calls, set `{"type": "always_ask"}` in two places: the toolset’s `default_config.permission_policy` and each [`configs` entry](managed-agents-permission-policies.md#override-an-individual-tool-policy) that names another policy. For a new agent, do this in the request that creates it. If a session overrides the agent’s tools, do this in the override too, because it replaces them.



An update replaces the agent’s `tools`. In the first two steps, also send everything in it that you want to keep. If you leave out an entry that disables a tool, the tool can become enabled.

To change an existing agent, follow these steps:

1.  Read the agent, then update it with `{"type": "always_ask"}` on the toolset and on each entry that shows another policy.
2.  Read the agent back. If an entry shows another policy, update the agent with `{"type": "always_ask"}` on that entry.
3.  If a coordinator lists this agent, update the coordinator to name the new version. Until then, the change doesn’t reach the coordinator’s new sessions. In that update, do the following:
    - Send its whole list of agents, because an update [replaces the agent list](managed-agents-agent-setup.md#update-semantics).
    - Keep the `version` of each other entry, because an entry with no version moves to that agent’s latest version.
4.  Check how you start new sessions. The update doesn’t reach those that name an older agent version or override the agent’s tools.
5.  [Archive each existing session](managed-agents-session-operations.md#archiving-a-session) of this agent or of a coordinator that lists it, and start a new one. The update doesn’t reach existing sessions.

An entry’s policy overrides its toolset’s. When you send a toolset, what you send determines each entry’s policy:

- **An entry with no policy** is saved with the toolset’s policy from that request.
- **An entry that you read and send back** keeps its policy, even if you change the toolset’s.
- **An entry that you leave out** is dropped, so its tool follows the toolset’s settings, including whether it’s enabled.

An entry for an MCP tool applies only if it has the [tool’s exact name](#use-the-gateways-tool-names).

## Use the gateway’s tool names

A target is what you put behind the gateway, such as an AWS Lambda function or your own MCP server. The gateway names a target’s tools `<target>___<tool>`, with three underscores. For example, the `search_tickets` tool on a target named `tickets` is `tickets___search_tickets`.



In an MCP toolset’s `configs`, a name that matches no tool raises no error. A tool that you meant to disable can stay enabled. Under `auto` or `always_allow`, a call that you meant to hold for approval can run without it.

In each entry, use the tool’s exact name from the [gateway’s tool list](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-using-mcp-list.html). Otherwise, the tool follows the toolset’s `default_config`, even though the entry shows when you read the agent back. Check the names again whenever the gateway’s targets or tools change.

[PreviousAmazon Bedrock (runtime)](../Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md)[NextClaude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md)
