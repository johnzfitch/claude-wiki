---
title: "Self-hosted sandboxes - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes"
category: "04-API-Reference/Other"
fetched_at: "2026-12-14T06:31:45Z"
tags: ["api", "authentication", "mcp"]
---

# Self-hosted sandboxes

Copy page



Run Claude Managed Agents sessions in self-hosted sandboxes, keeping tool execution, files, and network egress in your own infrastructure.

Copy page



Self-hosted sandboxes

- Feature of [Managed Agents](managed-agents-overview.md)
- [Status](#feature-availability) Beta
- [Models](#feature-availability) 
  - All models
- [Cloud platforms](#feature-availability) 
  - Claude API
  - Claude Platform on AWS
  - Claude Models on Google CloudAnthropic managed
- [Beta header](#feature-availability) 
  - 
    Copy`managed-agents-2026-04-01`
- [Data handling](#feature-data-handling) ZDRNot ZDR eligibleHIPAANot HIPAA eligible

Self-hosted sandboxes move the agent’s tool execution from Anthropic-managed cloud sandboxes into infrastructure you control, while Anthropic keeps running the agent. To learn what that means and decide whether it fits your agent, see [Choosing an agent environment](managed-agents-choosing-an-environment.md).

To run the whole Managed Agents service on your own infrastructure, not only the sandboxes, see [self-hosted Claude Managed Agents](managed-agents-self-hosted.md).

## How it works

A `self_hosted` environment acts as a work queue. You run an **environment worker**, a process on your own infrastructure that serves that queue:

1.  You create a [session](managed-agents-sessions.md) that targets the environment. Anthropic enqueues the session as a work item.
2.  Your worker claims the work item and downloads the agent’s [skills](managed-agents-skills.md) and the session’s [memory stores](managed-agents-memory.md).
3.  Claude runs on Anthropic’s side and requests tool calls. Your worker runs each call locally and posts the result back.

Tool inputs and outputs still flow to Managed Agents on Anthropic’s side, so the model can receive results and determine what to do next. Anthropic stores skills and memory stores. Your sandbox holds a copy for the session. To learn where each part of a session runs, see [What the sandbox can and cannot do](managed-agents-secure-deployment-risks.md#what-the-sandbox-can-and-cannot-do).

Self-hosted sandboxes support every Claude model available in Managed Agents. You configure the model on the agent, not the environment.

The `ant` CLI and the Python, TypeScript, and Go SDKs ship prebuilt workers. Sandbox providers such as Cloudflare, Daytona, and Modal also publish their own [platform guides](#platform-guides).

## Quickstart

This quickstart runs one always-on worker with the `ant` CLI, sends it a session, and confirms that the agent’s tool calls ran on your host.

### Prerequisites

These steps use the Claude API and the `ant` worker. For what changes on a cloud platform, see [Worker authentication on cloud platforms](#worker-authentication-on-cloud-platforms).

- **An agent:** If you don’t have one, complete [Get started with Claude Managed Agents](managed-agents-quickstart.md) first and note the agent ID.
- **A Linux or macOS host:** The host needs `/bin/bash` at that exact path. The worker needs only outbound HTTPS.
- **A Claude API key:** You use it from your own machine to create sessions and read queue stats. Keep it off the worker host, where agent tool calls could read it.
- **The `ant` CLI or the SDK on your own machine:** The stats and session steps in this quickstart run there, not on the worker host. Install the CLI the same way that you install it on the worker host in [Run your first session](#run-your-first-session), or install the SDK as [SDKs, CLI, and libraries](cli-sdks-libraries-overview.md) describes.



On macOS, the worker’s bash tool runs the system Bash 3.2 at `/bin/bash`, even if you install a newer Bash with Homebrew. To use memory stores on macOS, first [prepare the macOS host](managed-agents-self-hosted-sandboxes-memory.md#prepare-a-macos-host).

### Run your first session

1.  1

    ### Create a self-hosted environment

    In the Claude Console, go to the [Environments](spending-rate-limits.md) page (`platform.claude.com/environments`), click **Create environment**, and under **Hosting** select **Self-hosted**.

    Or through the API:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby
    Terraform

    CLI

    

    ``` shiki
    ant apply environment.yaml
    ```

    environment.yaml
    
    

    ``` shiki
    # yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/environment.json
    name: self-hosted
    config:
      type: self_hosted
    ```

2.  2

    ### Generate an environment key

    In the Console, open the environment and click **Generate environment key**. The environment key authenticates the worker to its queue. You can generate one only in the Console, even for an environment you created through the API.

    Export the environment ID and key on the worker host:

    ``` shiki
    export ANTHROPIC_ENVIRONMENT_KEY="sk-ant-oat01-..."
    export ANTHROPIC_ENVIRONMENT_ID="env_..."
    ```

    

3.  3

    ### Install the ant CLI

    Run this on the worker host.

    Homebrew (macOS)
    curl (Linux/WSL)
    go install

    Homebrew (macOS)

    ``` shiki
    brew install anthropics/tap/ant
    ```

    

    curl (Linux/WSL)

    For Linux environments, download the release binary directly.

    ``` shiki
    VERSION=2.19.0
    OS=$(uname -s | tr '[:upper:]' '[:lower:]')
    case $(uname -m) in
      x86_64) ARCH=amd64 ;;
      aarch64) ARCH=arm64 ;;
    esac
    curl -fsSL "https://github.com/anthropics/anthropic-cli/releases/download/v${VERSION}/ant_${VERSION}_${OS}_${ARCH}.tar.gz" \
      | sudo tar -xz -C /usr/local/bin ant
    ```

    

    You can find all releases on the [GitHub releases page](https://github.com/anthropics/anthropic-cli/releases).

    go install

    You can also install the CLI from source with `go install`, which requires Go 1.26.11 or later.

    ``` shiki
    go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest
    ```

    

    `go install` places the binary in `$(go env GOPATH)/bin`. Add that directory to your `PATH` if it isn’t already there:

    ``` shiki
    export PATH="$PATH:$(go env GOPATH)/bin"
    ```

    

    On Windows, you can install the CLI inside [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install) with the Linux steps. If you sign in with the CLI inside WSL, also run your code there so that it finds your sign-in.

    Check the installation:

    ``` shiki
    ant --version
    ```

    

4.  4

    ### Start the worker

    Create the working directory, then start the worker with `--workdir` set to it. Without the flag, the worker uses the current directory.

    Linux
    macOS

    Linux

    Use `/workspace`, where Anthropic’s cloud sandboxes keep skills and repositories.

    ``` shiki
    sudo mkdir -p /workspace && sudo chown "$USER" /workspace
    ant beta:worker poll --workdir /workspace
    ```

    

    macOS

    The root volume is read-only, so `mkdir` can’t create `/workspace`. Use a directory in your home directory instead. If the agent uses skills, add this directory’s full path (`echo ~/workspace` prints it) to its system prompt, as [Sandbox filesystem](managed-agents-self-hosted-sandboxes-reference.md#sandbox-filesystem) describes.

    ``` shiki
    mkdir -p ~/workspace
    ant beta:worker poll --workdir ~/workspace
    ```

    

    The worker reads the two variables you exported and polls until you stop it.

5.  5

    ### Verify the worker is connected

    On your own machine, set `ANTHROPIC_API_KEY` to your Claude API key (not the environment key) and `environment_id` to the environment ID. Confirm that `workers_polling` is at least 1:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby

    Python

    

    ``` shiki
    client = anthropic.Anthropic()

    stats = client.beta.environments.work.stats(environment_id)
    print(f"workers_polling={stats.workers_polling}")
    ```

    If `workers_polling` stays at 0, see [Troubleshooting](managed-agents-self-hosted-sandboxes-operations.md#troubleshooting).

6.  6

    ### Start a session

    Set `agent_id` to your agent’s ID. Create a session that targets the environment, then send it a task:

    cURL
    CLI
    Python
    TypeScript
    C#
    Go
    Java
    PHP
    Ruby

    Python

    

    ``` shiki
    session = client.beta.sessions.create(
        agent=agent_id,
        environment_id=environment_id,
    )

    client.beta.sessions.events.send(
        session.id,
        events=[
            {
                "type": "user.message",
                "content": [
                    {
                        "type": "text",
                        "text": 'Write the output of "uname -a" to hello.txt in your working directory.',
                    },
                ],
            },
        ],
    )
    ```

    The session waits in the environment’s queue until a worker claims it. If no worker is connected, the session stays queued rather than failing.

7.  7

    ### Confirm the tools ran on your host

    On the worker host, read the file the agent wrote:

    Linux
    macOS

    Linux

    ``` shiki
    cat /workspace/hello.txt
    ```

    

    macOS

    ``` shiki
    cat ~/workspace/hello.txt
    ```

    

    The file describes your own host’s kernel, so the agent’s tool calls ran there. To follow the agent’s work in real time, see [Session event stream](managed-agents-events-and-streaming.md).

## Worker authentication on cloud platforms

If you use Managed Agents through one of the following cloud platforms, your worker authenticates with that platform’s credentials. Environment keys generated in the Claude Console don’t work there. The calls you make from your own machine also use the platform’s credentials instead of a Claude API key. For how those calls change, see [Making requests on Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#making-requests) or [Making requests on Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md#making-requests).

### Claude Platform on AWS

On [Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md), the worker authenticates with AWS IAM (SigV4) or an [API key generated in the AWS Console](../Guides/build-with-claude-claude-platform-on-aws.md#api-key-authentication).

Attach the [`AnthropicSelfHostedEnvironmentAccess`](../Endpoints/claude-platform-on-aws-iam-actions.md#managed-policies) managed policy to the IAM principal your worker runs as. That principal also needs two AWS Security Token Service (AWS STS) actions: `sts:GetWebIdentityToken` and `sts:TagGetWebIdentityToken`. Grant both in a policy of your own, as shown in [IAM policies](../Guides/build-with-claude-claude-platform-on-aws.md#iam-policies).

### Claude Models on Google Cloud (Anthropic managed)

On [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md), you write your own worker instead of running a prebuilt one. Your worker calls the [Environments Work endpoints](../Endpoints/beta-environments-work.md) directly and authenticates with [Google Cloud credentials](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#authentication).

Grant the worker’s Google Cloud identity `roles/claude.user` on the project. That role includes every permission that a worker needs. For the permission that each call needs, see [IAM permissions for environments](../Endpoints/claude-models-on-google-cloud-anthropic-managed-iam-permissions.md#environments). Keep the worker’s credentials out of reach of tool calls, as [Worker credentials on cloud platforms](managed-agents-self-hosted-sandboxes-security.md#worker-credentials-on-cloud-platforms) describes.

To follow [Run your first session](#run-your-first-session) with your own worker, make these changes:

- Skip “Generate an environment key,” “Install the ant CLI,” and “Start the worker.” Start your own worker instead, and give it the environment ID.
- Give your worker an ID that no other worker uses. Have it send that same ID in the `Anthropic-Worker-ID` header each time it [polls for work](../Endpoints/beta-environments-work-poll.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. The step “Verify the worker is connected” counts only workers that send this header.
- In the last step, look for the file in your worker’s working directory.

You still need the `ant` CLI or the SDK on your own machine, as [Prerequisites](#prerequisites) describes.

## Session resources

Self-hosted sandboxes support `memory_store` resources only. If a session on a self-hosted environment includes a `file` or `github_repository` resource, the API rejects it with a 400 error. The message refers to `resources` in general and doesn’t name the type:

```python
Environment env_... is a self-hosted environment. `resources` are not supported with self-hosted environments.
```



[Scheduled deployments](managed-agents-scheduled-deployments.md) that target a self-hosted environment follow the same rule. To give a session its own input files, see [Stage files for a session](managed-agents-self-hosted-sandboxes-per-session.md#stage-files-for-a-session).

## Self-hosted sandboxes and MCP tunnels

Self-hosting controls *where the agent’s code runs*. [MCP tunnels](../Agents-Tools/agents-and-tools-mcp-tunnels-overview.md) control *how Anthropic reaches MCP servers in your network*. The two are independent:

- A session in Anthropic’s cloud sandboxes can reach private MCP servers through a tunnel. For example, a private MCP server might sit in front of a database or an internal API behind your firewall.
- A self-hosted session can use either tunneled or public MCP servers.

Use both when you want execution and tool access to stay inside your boundary. To skip the tunnel, [wrap the MCP server as custom tools](managed-agents-self-hosted-sandboxes-custom-tools.md#wrap-an-mcp-server-as-custom-tools) that your worker serves.

## Platform guides

The self-hosted sandboxes pages describe how to build a worker on any sandboxing platform. For Kubernetes, use the Helm chart in [Run sandboxes on Kubernetes](managed-agents-self-hosted-sandboxes-per-session.md#run-sandboxes-on-kubernetes). These providers also publish guides for their own platforms:

- [AWS Lambda MicroVMs](https://docs.aws.amazon.com/lambda/latest/dg/microvms-integrations-claude-managed-agents.html)
- [Blaxel](https://docs.blaxel.ai/Tutorials/Claude-Managed-Agents)
- [Cloudflare](https://developers.cloudflare.com/sandbox/claude-managed-agents/)
- [Daytona](https://www.daytona.io/docs/en/guides/claude/claude-managed-agents)
- [E2B](https://e2b.dev/docs/agents/claude-managed-agents)
- [Fly.io](https://docs.sprites.dev/integrations/claude-managed-agents/)
- [GKE Agent Sandbox](https://github.com/GoogleCloudPlatform/kubernetes-engine-samples/tree/main/ai-ml/anthropic-agent-sandbox)
- [Modal](https://github.com/modal-labs/claude-managed-agents-modal-sandbox)
- [Namespace](https://namespace.so/docs/integrations/claude)
- [Superserve](https://docs.superserve.ai/integrations/managed-agents/claude-managed-agents)
- [Vercel](https://vercel.com/kb/guide/run-claude-managed-agent-tools-with-vercel-sandbox)

## Next steps



[Deploy self-hosted workers](managed-agents-self-hosted-sandboxes-workers.md)

Choose a deployment pattern, run an always-on worker, or trigger workers from webhooks.



[Run one sandbox per session](managed-agents-self-hosted-sandboxes-per-session.md)

Launch sandboxes with the Helm chart on Kubernetes, a spawn script, or the SDK poller.



[Memory stores in self-hosted sandboxes](managed-agents-self-hosted-sandboxes-memory.md)

Prepare the host, configure sync, and handle read-only stores and conflicts.



[Custom tools in self-hosted sandboxes](managed-agents-self-hosted-sandboxes-custom-tools.md)

Serve your own tools from the worker, including tools from an MCP server inside your network.



[Monitor and troubleshoot self-hosted workers](managed-agents-self-hosted-sandboxes-operations.md)

Read queue depth, stop sessions and workers cleanly, and fix common failures.



[Self-hosted worker reference](managed-agents-self-hosted-sandboxes-reference.md)

CLI flags, environment variables, filesystem paths, and SDK helper options.



[Security model](managed-agents-self-hosted-sandboxes-security.md)

Shared responsibility model for self-hosted sandbox environments.

## Availability

Self-hosted sandboxes

Cloud platform

Cloud platform: Claude API

Claude API

Status  
Beta

API  
- Managed Agents

Beta header  
Requires

managed-agents-2026-04-01

Models  
- All models

Claude Platform on AWS

Status  
Beta

API  
- Managed Agents

Beta header  
Requires

managed-agents-2026-04-01

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

API  
- Managed Agents

Beta header  
Requires

managed-agents-2026-04-01

Models  
- All models

Note  
You write your own worker, which calls the Environments Work endpoints.

### Data handling

[Data handling overview](manage-claude-api-and-data-retention.md#feature-eligibility)

Applicable endpoints

- `/v1/agents`
- `/v1/sessions`
- `/v1/environments`

Zero data retentionNot eligible

Not eligible for ZDR, except for self-hosted Managed Agents under Legacy ZDR. Sessions are stateful resources; transcripts persist until you delete them. [Learn more](managed-agents-self-hosted-data-and-access.md#how-long-data-is-kept)

HIPAANot eligible

Not eligible for HIPAA. Applies to all Managed Agents sub-features.
