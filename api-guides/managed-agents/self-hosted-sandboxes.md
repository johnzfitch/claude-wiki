---
title: "Self-hosted sandboxes"
source_url: https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes
description: "Run Claude Managed Agents sessions in self-hosted sandboxes, keeping tool execution, files, and network egress in your own infrastructure."
---

# Self-hosted sandboxes

Self-hosted sandboxes move the agent’s tool execution from Anthropic-managed cloud sandboxes into infrastructure you control, while Anthropic keeps running the agent. To learn what that means and decide whether it fits your agent, see [Choosing an agent environment](choosing-an-environment.md).

To run the whole Managed Agents service on your own infrastructure, not only the sandboxes, see [self-hosted Claude Managed Agents](self-hosted.md).

## How it works

A `self_hosted` environment acts as a work queue. You run an **environment worker**, a process on your own infrastructure that serves that queue:

1. You create a [session](sessions.md) that targets the environment. Anthropic enqueues the session as a work item.
2. Your worker claims the work item and downloads the agent’s [skills](skills.md) and the session’s [memory stores](memory.md).
3. Claude runs on Anthropic’s side and requests tool calls. Your worker runs each call locally and posts the result back.

Tool inputs and outputs still flow to Managed Agents on Anthropic’s side, so the model can receive results and determine what to do next. Anthropic stores skills and memory stores. Your sandbox holds a copy for the session. To learn where each part of a session runs, see [What the sandbox can and cannot do](secure-deployment-risks.md#what-the-sandbox-can-and-cannot-do).

Self-hosted sandboxes support every Claude model available in Managed Agents. You configure the model on the agent, not the environment.

The `ant` CLI and the Python, TypeScript, and Go SDKs ship prebuilt workers. Sandbox providers such as Cloudflare, Daytona, and Modal also publish their own [platform guides](#platform-guides).

## Quickstart

This quickstart runs one always-on worker with the `ant` CLI, sends it a session, and confirms that the agent’s tool calls ran on your host.

### Prerequisites

These steps use the Claude API and the `ant` worker. For what changes on a cloud platform, see [Worker authentication on cloud platforms](#worker-authentication-on-cloud-platforms).

* **An agent:** If you don’t have one, complete [Get started with Claude Managed Agents](quickstart.md) first and note the agent ID.
* **A Linux or macOS host:** The host needs `/bin/bash` at that exact path. The worker needs only outbound HTTPS.
* **A Claude API key:** You use it from your own machine to create sessions and read queue stats. Keep it off the worker host, where agent tool calls could read it.
* **The `ant` CLI or the SDK on your own machine:** The stats and session steps in this quickstart run there, not on the worker host. Install the CLI the same way that you install it on the worker host in [Run your first session](#run-your-first-session), or install the SDK as [SDKs, CLI, and libraries](../cli-sdks-libraries/overview.md) describes.

> [!NOTE]
> On macOS, the worker’s bash tool runs the system Bash 3.2 at `/bin/bash`, even if you install a newer Bash with Homebrew. To use memory stores on macOS, first [prepare the macOS host](self-hosted-sandboxes-memory.md#prepare-a-macos-host).

### Run your first session

**1. Create a self-hosted environment**

In the Claude Console, go to the [Environments](https://platform.claude.com/environments) page (`platform.claude.com/environments`), click **Create environment**, and under **Hosting** select **Self-hosted**.

Or through the API:

**cURL**

```bash
curl -sS --fail-with-body https://api.anthropic.com/v1/environments \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "name": "self-hosted",
    "config": {"type": "self_hosted"}
  }'
```

**CLI**

```bash
ant apply environment.yaml
```

**`environment.yaml`**

```yaml
# yaml-language-server: $schema=https://platform.claude.com/schemas/ant/beta/environment.json
name: self-hosted
config:
  type: self_hosted
```

**Python**

```python
client = anthropic.Anthropic()

environment = client.beta.environments.create(
    name="self-hosted", config={"type": "self_hosted"}
)
print(environment.id)
```

**TypeScript**

```typescript
const client = new Anthropic();

const environment = await client.beta.environments.create({
  name: "self-hosted",
  config: { type: "self_hosted" }
});
console.log(environment.id);
```

**C#**

```csharp
using Anthropic.Models.Beta.Environments;

var client = new AnthropicClient();

var environment = await client.Beta.Environments.Create(
    new EnvironmentCreateParams
    {
        Name = "self-hosted",
        Config = new BetaSelfHostedConfigParams(),
    }
);
Console.WriteLine(environment.ID);
```

**Go**

```go
client := anthropic.NewClient()

environment, err := client.Beta.Environments.New(context.Background(), anthropic.BetaEnvironmentNewParams{
	Name: "self-hosted",
	Config: anthropic.BetaEnvironmentNewParamsConfigUnion{
		OfSelfHosted: &anthropic.BetaSelfHostedConfigParams{},
	},
})
if err != nil {
	panic(err)
}
fmt.Println(environment.ID)
```

**Java**

```java
import com.anthropic.models.beta.environments.BetaSelfHostedConfigParams;
import com.anthropic.models.beta.environments.EnvironmentCreateParams;

void main() {
    var client = AnthropicOkHttpClient.fromEnv();

    var environment = client.beta().environments().create(
        EnvironmentCreateParams.builder()
            .name("self-hosted")
            .config(BetaSelfHostedConfigParams.builder().build())
            .build()
    );
    IO.println(environment.id());
}
```

**PHP**

```php
$client = new Client();

$environment = $client->beta->environments->create(
    name: 'self-hosted',
    config: ['type' => 'self_hosted'],
);
echo $environment->id, PHP_EOL;
```

**Ruby**

```ruby
client = Anthropic::Client.new

environment = client.beta.environments.create(
  name: "self-hosted",
  config: {type: :self_hosted}
)
puts environment.id
```

**Rust**

```rust
use anthropic::{
    Client,
    types::beta::environments::{BetaSelfHostedConfigParams, EnvironmentCreateParams},
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let config = BetaSelfHostedConfigParams::new();
    let params = EnvironmentCreateParams::new("self-hosted").config(config);
    let environment = client.beta().environments().create(params).await?;
    println!("{}", environment.id);
    Ok(())
}
```

**Terraform**

```hcl
resource "anthropic_beta_environment" "self_hosted" {
  name = "self-hosted"
  config = {
    self_hosted = {}
  }
}
```

**2. Generate an environment key**

In the Console, open the environment and click **Generate environment key**. The environment key authenticates the worker to its queue. You can generate one only in the Console, even for an environment you created through the API.

Export the environment ID and key on the worker host:

```bash
export ANTHROPIC_ENVIRONMENT_KEY="sk-ant-oat01-..."
export ANTHROPIC_ENVIRONMENT_ID="env_..."
```

**3. Install the ant CLI**

Run this on the worker host.

**curl (macOS, Linux, WSL)**

```bash
curl -fsSL https://platform.claude.com/install/ant.sh | sh
```

**Homebrew (macOS)**

```bash
brew install anthropics/tap/ant
```

**go install**

You can also install the CLI from source with `go install`, which requires Go 1.26.11 or later.

```bash
go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest
```

`go install` places the binary in `$(go env GOPATH)/bin`. Add that directory to your `PATH` if it isn’t already there:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

On Windows, you can install the CLI inside [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install) with the curl command. If you sign in with the CLI inside WSL, also run your code there so that it finds your sign-in.

Check the installation:

```bash
ant --version
```

**4. Start the worker**

Create the working directory, then start the worker with `--workdir` set to it. Without the flag, the worker uses the current directory.

**Linux**

Use `/workspace`, where Anthropic’s cloud sandboxes keep skills and repositories.

```bash
sudo mkdir -p /workspace && sudo chown "$USER" /workspace
ant beta:worker poll --workdir /workspace
```

**macOS**

The root volume is read-only, so `mkdir` can’t create `/workspace`. Use a directory in your home directory instead. If the agent uses skills, add this directory’s full path (`echo ~/workspace` prints it) to its system prompt, as [Sandbox filesystem](self-hosted-sandboxes-reference.md#sandbox-filesystem) describes.

```bash
mkdir -p ~/workspace
ant beta:worker poll --workdir ~/workspace
```

The worker reads the two variables you exported and polls until you stop it.

**5. Verify the worker is connected**

On your own machine, set `ANTHROPIC_API_KEY` to your Claude API key (not the environment key) and `ANTHROPIC_ENVIRONMENT_ID` (python, ruby, rust: `environment_id`; typescript, java, csharp: `environmentId`; go: `environmentID`; php: `$environmentId`) to the environment ID. Confirm that `workers_polling` (java, php: `workersPolling`; csharp, go: `WorkersPolling`) is at least 1:

**cURL**

```bash
curl -sS --fail-with-body "https://api.anthropic.com/v1/environments/$ANTHROPIC_ENVIRONMENT_ID/work/stats" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
ant beta:environments:work stats --environment-id "$ANTHROPIC_ENVIRONMENT_ID"
```

**Python**

```python
client = anthropic.Anthropic()

stats = client.beta.environments.work.stats(environment_id)
print(f"workers_polling={stats.workers_polling}")
```

**TypeScript**

```typescript
const client = new Anthropic();

const stats = await client.beta.environments.work.stats(environmentId);

console.log(`workers_polling=${stats.workers_polling}`);
```

**C#**

```csharp
var client = new AnthropicClient();

var stats = await client.Beta.Environments.Work.Stats(environmentId);

Console.WriteLine($"workers_polling={stats.WorkersPolling}");
```

**Go**

```go
client := anthropic.NewClient()

stats, err := client.Beta.Environments.Work.Stats(
	context.Background(),
	environmentID,
	anthropic.BetaEnvironmentWorkStatsParams{},
)
if err != nil {
	panic(err)
}

fmt.Printf("workers_polling=%d\n", stats.WorkersPolling)
```

**Java**

```java
var client = AnthropicOkHttpClient.fromEnv();

var stats = client.beta().environments().work().stats(environmentId);

IO.println("workers_polling=" + stats.workersPolling().orElse(null));
```

**PHP**

```php
$client = new Client();

$stats = $client->beta->environments->work->stats($environmentId);

printf("workers_polling=%d\n", $stats->workersPolling);
```

**Ruby**

```ruby
client = Anthropic::Client.new

stats = client.beta.environments.work.stats(environment_id)

puts "workers_polling=#{stats.workers_polling}"
```

**Rust**

```rust
let client = anthropic::Client::from_env()?;

let work = client.beta().environments().work();
let stats = work.stats(environment_id).await?;

println!("workers_polling={}", stats.workers_polling.unwrap_or(0));
```

If `workers_polling` (java, php: `workersPolling`; csharp, go: `WorkersPolling`) stays at 0, see [Troubleshooting](self-hosted-sandboxes-operations.md#troubleshooting).

**6. Start a session**

Set `AGENT_ID` (python, ruby, rust: `agent_id`; typescript, java, csharp: `agentId`; go: `agentID`; php: `$agentId`) to your agent’s ID. Create a session that targets the environment, then send it a task:

**cURL**

```bash
# Create a session
curl -sS --fail-with-body https://api.anthropic.com/v1/sessions \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "agent": "'"$AGENT_ID"'",
    "environment_id": "'"$ANTHROPIC_ENVIRONMENT_ID"'"
  }'

# Send it a task: SESSION_ID is the ID from the create response
curl -sS --fail-with-body "https://api.anthropic.com/v1/sessions/$SESSION_ID/events" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "events": [
      {
        "type": "user.message",
        "content": [
          {
            "type": "text",
            "text": "Write the output of \"uname -a\" to hello.txt in your working directory."
          }
        ]
      }
    ]
  }'
```

**CLI**

```bash
# Create a session
ant beta:sessions create \
  --agent "$AGENT_ID" \
  --environment-id "$ANTHROPIC_ENVIRONMENT_ID"

# Send it a task: SESSION_ID is the ID from the create response
ant beta:sessions:events send --session-id "$SESSION_ID" <<'YAML'
events:
  - type: user.message
    content:
      - type: text
        text: Write the output of "uname -a" to hello.txt in your working directory.
YAML
```

**Python**

```python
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

**TypeScript**

```typescript
const session = await client.beta.sessions.create({
  agent: agentId,
  environment_id: environmentId
});

await client.beta.sessions.events.send(session.id, {
  events: [
    {
      type: "user.message",
      content: [
        {
          type: "text",
          text: 'Write the output of "uname -a" to hello.txt in your working directory.'
        }
      ]
    }
  ]
});
```

**C#**

```csharp
var session = await client.Beta.Sessions.Create(new()
{
    Agent = agentId,
    EnvironmentID = environmentId,
});

await client.Beta.Sessions.Events.Send(session.ID, new()
{
    Events =
    [
        new BetaManagedAgentsUserMessageEventParams
        {
            Content =
            [
                new BetaManagedAgentsTextBlock
                {
                    Text = "Write the output of \"uname -a\" to hello.txt in your working directory.",
                },
            ],
        },
    ],
});
```

**Go**

```go
session, err := client.Beta.Sessions.New(context.Background(), anthropic.BetaSessionNewParams{
	Agent:         anthropic.BetaSessionNewParamsAgentUnion{OfString: anthropic.String(agentID)},
	EnvironmentID: environmentID,
})
if err != nil {
	panic(err)
}

_, err = client.Beta.Sessions.Events.Send(context.Background(), session.ID, anthropic.BetaSessionEventSendParams{
	Events: []anthropic.BetaManagedAgentsEventParamsUnion{{
		OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
			Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
				OfText: &anthropic.BetaManagedAgentsTextBlockParam{
					Text: "Write the output of \"uname -a\" to hello.txt in your working directory.",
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
var session = client.beta().sessions().create(SessionCreateParams.builder()
    .agent(agentId)
    .environmentId(environmentId)
    .build());

client.beta().sessions().events().send(
    session.id(),
    EventSendParams.builder()
        .addEvent(BetaManagedAgentsUserMessageEventParams.builder()
            .addTextContent("Write the output of \"uname -a\" to hello.txt in your working directory.")
            .build())
        .build());
```

**PHP**

```php
$session = $client->beta->sessions->create(
    agent: $agentId,
    environmentID: $environmentId,
);

$client->beta->sessions->events->send(
    $session->id,
    events: [
        [
            'type' => 'user.message',
            'content' => [['type' => 'text', 'text' => 'Write the output of "uname -a" to hello.txt in your working directory.']],
        ],
    ],
);
```

**Ruby**

```ruby
session = client.beta.sessions.create(
  agent: agent_id,
  environment_id: environment_id
)

client.beta.sessions.events.send_(
  session.id,
  events: [
    {
      type: :"user.message",
      content: [{type: :text, text: 'Write the output of "uname -a" to hello.txt in your working directory.'}]
    }
  ]
)
```

**Rust**

```rust
let params = SessionCreateParams::builder()
    .agent(agent_id)
    .environment_id(environment_id)
    .build();
let session = client.beta().sessions().create(params).await?;

let task = r#"Write the output of "uname -a" to hello.txt in your working directory."#;
let params = EventSendParams::builder()
    .session_id(&session.id)
    .add_event(BetaManagedAgentsEventParams::user_message(task))
    .build();
client.beta().sessions().events().send(params).await?;
```

The session waits in the environment’s queue until a worker claims it. If no worker is connected, the session stays queued rather than failing.

**7. Confirm the tools ran on your host**

On the worker host, read the file the agent wrote:

**Linux**

```bash
cat /workspace/hello.txt
```

**macOS**

```bash
cat ~/workspace/hello.txt
```

The file describes your own host’s kernel, so the agent’s tool calls ran there. To follow the agent’s work in real time, see [Session event stream](events-and-streaming.md).

## Worker authentication on cloud platforms

If you use Managed Agents through one of the following cloud platforms, your worker authenticates with that platform’s credentials. Environment keys generated in the Claude Console don’t work there. The calls you make from your own machine also use the platform’s credentials instead of a Claude API key. For how those calls change, see [Making requests on Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md#making-requests) or [Making requests on Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md#making-requests).

### Claude Platform on AWS

On [Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md), the worker authenticates with AWS IAM (SigV4) or an [API key generated in the AWS Console](../build-with-claude/claude-platform-on-aws.md#api-key-authentication).

Attach the [`AnthropicSelfHostedEnvironmentAccess`](../../api-reference/claude-platform-on-aws-iam-actions.md#managed-policies) managed policy to the IAM principal your worker runs as. That principal also needs two AWS Security Token Service (AWS STS) actions: `sts:GetWebIdentityToken` and `sts:TagGetWebIdentityToken`. Grant both in a policy of your own, as shown in [IAM policies](../build-with-claude/claude-platform-on-aws.md#iam-policies).

### Claude Models on Google Cloud (Anthropic managed)

On [Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md), you write your own worker instead of running a prebuilt one. Your worker calls the [Environments Work endpoints](../../api-reference/beta/environments/work.md) directly and authenticates with [Google Cloud credentials](../build-with-claude/google-cloud/anthropic-managed.md#authentication).

Grant the worker’s Google Cloud identity `roles/claude.user` on the project. That role includes every permission that a worker needs. For the permission that each call needs, see [IAM permissions for environments](../../api-reference/google-cloud-managed-iam-permissions.md#environments). Keep the worker’s credentials out of reach of tool calls, as [Worker credentials on cloud platforms](self-hosted-sandboxes-security.md#worker-credentials-on-cloud-platforms) describes.

To follow [Run your first session](#run-your-first-session) with your own worker, make these changes:

* Skip “Generate an environment key,” “Install the ant CLI,” and “Start the worker.” Start your own worker instead, and give it the environment ID.
* Give your worker an ID that no other worker uses. Have it send that same ID in the `Anthropic-Worker-ID` header each time it [polls for work](../../api-reference/beta/environments/work/poll.md). The step “Verify the worker is connected” counts only workers that send this header.
* In the last step, look for the file in your worker’s working directory.

You still need the `ant` CLI or the SDK on your own machine, as [Prerequisites](#prerequisites) describes.

## Session resources

Self-hosted sandboxes support `memory_store` resources only. If a session on a self-hosted environment includes a `file` or `github_repository` resource, the API rejects it with a 400 error. The message refers to `resources` in general and doesn’t name the type:

```text
Environment env_... is a self-hosted environment. `resources` are not supported with self-hosted environments.
```

[Scheduled deployments](scheduled-deployments.md) that target a self-hosted environment follow the same rule. To give a session its own input files, see [Stage files for a session](self-hosted-sandboxes-per-session.md#stage-files-for-a-session).

## Self-hosted sandboxes and MCP tunnels

Self-hosting controls *where the agent’s code runs*. [MCP tunnels](../agents-and-tools/mcp-tunnels/overview.md) control *how Anthropic reaches MCP servers in your network*. The two are independent:

* A session in Anthropic’s cloud sandboxes can reach private MCP servers through a tunnel. For example, a private MCP server might sit in front of a database or an internal API behind your firewall.
* A self-hosted session can use either tunneled or public MCP servers.

Use both when you want execution and tool access to stay inside your boundary. To skip the tunnel, [wrap the MCP server as custom tools](self-hosted-sandboxes-custom-tools.md#wrap-an-mcp-server-as-custom-tools) that your worker serves.

## Platform guides

The self-hosted sandboxes pages describe how to build a worker on any sandboxing platform. For Kubernetes, use the Helm chart in [Run sandboxes on Kubernetes](self-hosted-sandboxes-per-session.md#run-sandboxes-on-kubernetes). These providers also publish guides for their own platforms:

* [AWS Lambda MicroVMs](https://docs.aws.amazon.com/lambda/latest/dg/microvms-integrations-claude-managed-agents.html)
* [Blaxel](https://docs.blaxel.ai/Tutorials/Claude-Managed-Agents)
* [Cloudflare](https://developers.cloudflare.com/sandbox/claude-managed-agents/)
* [Daytona](https://www.daytona.io/docs/en/guides/claude/claude-managed-agents)
* [E2B](https://e2b.dev/docs/agents/claude-managed-agents)
* [Fly.io](https://docs.sprites.dev/integrations/claude-managed-agents/)
* [GKE Agent Sandbox](https://github.com/GoogleCloudPlatform/kubernetes-engine-samples/tree/main/ai-ml/anthropic-agent-sandbox)
* [Modal](https://github.com/modal-labs/claude-managed-agents-modal-sandbox)
* [Namespace](https://namespace.so/docs/integrations/claude)
* [Superserve](https://docs.superserve.ai/integrations/managed-agents/claude-managed-agents)
* [Vercel](https://vercel.com/kb/guide/run-claude-managed-agent-tools-with-vercel-sandbox)

## Next steps

- [Deploy self-hosted workers](self-hosted-sandboxes-workers.md): Choose a deployment pattern, run an always-on worker, or trigger workers from webhooks.
- [Run one sandbox per session](self-hosted-sandboxes-per-session.md): Launch sandboxes with the Helm chart on Kubernetes, a spawn script, or the SDK poller.
- [Memory stores in self-hosted sandboxes](self-hosted-sandboxes-memory.md): Prepare the host, configure sync, and handle read-only stores and conflicts.
- [Custom tools in self-hosted sandboxes](self-hosted-sandboxes-custom-tools.md): Serve your own tools from the worker, including tools from an MCP server inside your network.
- [Monitor and troubleshoot self-hosted workers](self-hosted-sandboxes-operations.md): Read queue depth, stop sessions and workers cleanly, and fix common failures.
- [Self-hosted worker reference](self-hosted-sandboxes-reference.md): CLI flags, environment variables, filesystem paths, and SDK helper options.
- [Security model](self-hosted-sandboxes-security.md): Shared responsibility model for self-hosted sandbox environments.

## Availability

Self-hosted sandboxes are in beta on every model.

### API support

#### Claude API, [Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta | [All models](../models/overview.md) |

#### [Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta<sup>1</sup> | All models |

1. You write your own worker, which calls the Environments Work endpoints.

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
