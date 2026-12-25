---
title: "Choosing an agent environment"
source_url: https://platform.claude.com/docs/en/managed-agents/choosing-an-environment
description: "Decide whether Claude Managed Agents tools and code run in an Anthropic-managed cloud environment or a self-hosted sandbox, and see what changes if you switch."
updated: 2026-12-18
---

# Choosing an agent environment

An environment sets where your agent’s tools and code run. They run in a sandbox. A sandbox is an isolated workspace, such as a container, where the agent runs commands and works on files. You have two options:

* **Cloud environment:** Anthropic runs the sandbox for you. Each session gets its own fresh Linux container on Anthropic-managed infrastructure, with common languages, databases, and utilities already installed. You choose its network rules and any extra packages to install.
* **Self-hosted sandbox:** You run the sandbox on your own infrastructure. Claude still runs on Anthropic’s side and determines which tool to call next. A program that you run, called a worker, carries out the agent’s bash and file tool calls on your machines and sends each result back. It can also serve custom tools.

The agent definition is the same whichever you choose. You set the model, prompt, and tools on the agent, not on the environment, as [Define your agent](agent-setup.md) describes.

## Start with a cloud environment

If you’re not sure which to choose or you’re new to Claude Managed Agents, start with a [cloud environment](environments.md). The quickstart, [Get started with Claude Managed Agents](quickstart.md), uses a cloud environment. Anthropic runs an isolated container for each session, with common languages and tools already installed, so there is nothing for you to host. Choose a self-hosted sandbox only if tools must run on infrastructure you control.

## Compare the options

The table compares the two options.

|  | [Cloud environment](environments.md) (default) | [Self-hosted sandbox](self-hosted-sandboxes.md) |
| --- | --- | --- |
| Where tools and code run | An Anthropic-managed sandbox | Your worker, on your infrastructure |
| What reaches Anthropic | The [conversation history](events-and-streaming.md#list-past-events), [tool results](tools.md#available-tools), the sandbox’s files and state, skills, and memory stores | The conversation history, tool results, skills, and memory stores. The sandbox’s files and processes stay on your worker. |
| What you operate | Nothing | The worker hosts, their hardening, their network limits, and the environment key your worker authenticates with |
| Network reach | Network rules you set on the environment | Your own network policy |
| File and GitHub repository mounting | Managed by Anthropic | Managed by you |
| Memory stores | Mounted by Anthropic at `/mnt/memory/` | Downloaded to `/mnt/memory/` and synced by the worker |
| Sandbox lifecycle | Managed by Anthropic | Managed by you |
| Choose it when | The default. You don’t need tools to run on your own infrastructure. | Tools must run on infrastructure you control. |

## When to choose a self-hosted sandbox

A self-hosted sandbox fits when the agent needs to do one of the following:

* **Work on data that can’t leave your network:** The agent’s files and processes stay on your worker. What a tool returns to the model still reaches the Managed Agents service.
* **Reach internal services that aren’t publicly routable:** The agent’s bash and file tools, and any custom tools your worker serves, run inside your network. Anthropic, not your worker, connects to the agent’s MCP servers. A private one might be in front of your internal ticket system or company wiki. To reach it, you can use an [MCP tunnel](../agents-and-tools/mcp-tunnels/overview.md) with either option. MCP tunnels are in research preview and need an access request. See [Self-hosted sandboxes and MCP tunnels](self-hosted-sandboxes.md#self-hosted-sandboxes-and-mcp-tunnels).
* **Run under your organization’s own compliance and audit controls:** Tools run on hosts that you configure, log, and audit.

## What a self-hosted sandbox doesn’t change

With either option, the conversation history and tool results go to the Managed Agents service, which Anthropic operates. That is how the model receives the result of each tool call. The web search and web fetch tools also run on Anthropic’s side, not in the sandbox. See [Restrict web search and web fetch domains](tools-web-restrictions.md). Neither option changes the compliance coverage of Managed Agents or how long it keeps conversation history. See [API and data retention](../manage-claude/api-and-data-retention.md#feature-eligibility).

> [!NOTE]
> With [self-hosted Claude Managed Agents](self-hosted.md), you run the whole Managed Agents service, not only the sandboxes. You store agents, sessions, and session history on your own infrastructure. By default, each model request still sends the conversation history and tool results to Anthropic. To request access, contact your Anthropic account team.

## What you take on and give up with a self-hosted sandbox

A self-hosted sandbox makes you the operator of the worker hosts. You harden the sandbox image, control network egress, store and rotate the environment key, and isolate sessions from each other. The [Security model](self-hosted-sandboxes-security.md) page has the detail.

You also give up these cloud environment features:

* [`file` and `github_repository` session resources](self-hosted-sandboxes.md#session-resources). You [stage input files yourself](self-hosted-sandboxes-per-session.md#stage-files-for-a-session), and you are responsible for mounting your own GitHub repository too.
* [Repository skill discovery](skills.md#load-skills-from-a-github-repository).
* [Environment variable credentials](vaults.md#add-a-credential) in vaults.
* The [preinstalled runtimes and packages](cloud-sandboxes-reference.md) of a cloud sandbox. A self-hosted sandbox has whatever your worker provides.

## Differences on Amazon Bedrock

If you use Claude Managed Agents through Amazon Bedrock, AWS operates the service. The agent’s built-in tools run in your own AWS account or on your own machine. To set that up, follow AWS’s documentation. See [Claude Managed Agents for Amazon Bedrock](amazon-bedrock.md).

## Differences on cloud platforms

Anthropic operates the service when you use Claude Managed Agents through the following cloud platforms. Each platform’s guide describes what differs there:

* [Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md#feature-support)
* [Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md#feature-support)

On both platforms, these differences affect your choice:

* In a self-hosted sandbox, the worker uses the platform’s credentials instead of an environment key. See [Worker authentication on cloud platforms](self-hosted-sandboxes.md#worker-authentication-on-cloud-platforms).
* Only sessions in a cloud environment can use memory stores.
* MCP tunnels are available only on the Claude API, whichever option you choose.

On Claude Models on Google Cloud (Anthropic managed), you also write your own worker instead of running a [prebuilt worker](self-hosted-sandboxes-workers.md).

## Switch from a cloud environment to a self-hosted sandbox

To switch to a self-hosted sandbox, you keep the agent, create a `self_hosted` environment, and reference its ID in new sessions and deployments.

* **What carries over:** The agent definition, the credentials your application uses (an API key, AWS credentials, or Google Cloud credentials), your skills, your MCP servers, and your [memory stores](self-hosted-sandboxes-memory.md).
* **What is new:** A `self_hosted` environment, an environment key that you generate in the Claude Console, and a worker that you run. The [self-hosted sandboxes quickstart](self-hosted-sandboxes.md#quickstart) covers all three.
* **What stops working:** The features listed in [What you take on and give up with a self-hosted sandbox](#what-you-take-on-and-give-up-with-a-self-hosted-sandbox).

On Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS, memory stores don’t carry over. The worker there doesn’t use an environment key. For other differences, see [Differences on cloud platforms](#differences-on-cloud-platforms).

## Availability

- **Status:** beta (beta header `managed-agents-2026-04-01`)
- **Zero data retention:** not eligible. Not eligible for ZDR, except for self-hosted Managed Agents under Legacy ZDR. Sessions are stateful resources; transcripts persist until you delete them.
- **Platforms:** Claude API (beta), Amazon Bedrock (beta), Claude Platform on AWS (beta), Claude Models on Google Cloud (Anthropic managed) (beta)
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-mythos-preview`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`, `claude-haiku-4-5-20251001`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-opus-4-5-20251101`
