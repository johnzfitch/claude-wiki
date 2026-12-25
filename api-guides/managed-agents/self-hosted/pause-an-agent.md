---
title: "Pause an agent on your server"
source_url: https://platform.claude.com/docs/en/managed-agents/self-hosted/pause-an-agent
description: "Learn how to pause and unpause an agent on a self-hosted Claude Managed Agents server, and what a pause doesn't stop."
updated: 2026-12-18
---

# Pause an agent on your server

> [!NOTE]
> To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](../../home.md) and switch to that organization. Then reload this page.

An agent that should only update dependencies starts to delete files and push to other branches, and several of its sessions are still running. You need it to stop now, before you know why.

On your self-hosted Claude Managed Agents server, you can pause the agent. A pause interrupts the agent’s running sessions and refuses new work until you unpause the agent. It can’t stop a compromised sandbox, so you might also need to [stop the sandbox](stop-a-sandbox.md) yourself.

The SDK and the `ant` CLI have no method for pausing an agent, so the pause and unpause examples are HTTP requests.

## Before you begin

To send the requests on this page, you need these:

* The single sign-on token of [an administrator or the agent’s creator](configure.md#what-each-role-can-do). The [terminal login](configure.md#let-developers-log-in-from-a-terminal) command prints a token if you add `-print-env`. Give it the server’s `https://` address or a port forward to `127.0.0.1`.
* The server API key in place of a token, if your server has no [single sign-on](configure.md) or you can’t get a token. Your [single sign-on settings](configuration-reference.md#single-sign-on) can refuse the key.
* A terminal that [points at your server](call-the-api.md#point-your-client-at-your-server). If you use a token, unset `ANTHROPIC_API_KEY` there, and set `ANTHROPIC_AUTH_TOKEN` to the token.

## Pause the agent

> [!WARNING]
> A pause ends the sandboxes of the agent’s sessions, idle ones included, and of coordinators’ sessions where the agent is running a command. Unpausing doesn’t bring back their processes, logs, or files outside a `/workspace` volume.

If the console on your server shows [risk detection](risk-detection.md), you can use the console instead for an agent that isn’t archived or paused. Under **Agents**, open the agent and check its ID in the URL. Then, click **Pause agent** and confirm.

Send the request with your agent’s ID. The `x-api-key` header in the examples holds the server API key, because a server has no single sign-on by default. With a token, send `Authorization: Bearer $ANTHROPIC_AUTH_TOKEN` instead of that header, here and in later requests:

```bash
curl "$ANTHROPIC_BASE_URL/v1/agents/agent_local_011CYm1BLqPXpQRk5khsSXrs/pause" \
  -sS \
  --fail-with-body \
  -X POST \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

The response is the agent with a `status` object, shortened here:

```json
{
  "id": "agent_local_011CYm1BLqPXpQRk5khsSXrs",
  "type": "agent",
  "status": {
    "type": "pausing",
    "paused_reason": {
      "type": "manual",
      "paused_by": { "type": "api_actor", "api_key_id": "server" },
      "paused_at": "2026-11-30T19:47:31.371070Z"
    }
  }
}
```

During the pause, your clients see changes such as these:

* **Requests:** New sessions, messages, and tool confirmations get a `400` error whose `error.details.error_code` is `agent_paused`. So do new sessions of a coordinator that [lists the agent as a subagent](../multiagent-orchestration.md#predefined-and-inline-agents). The server still accepts tool results unless the request also has an interrupt.
* **Session status:** For each session that hasn’t ended, the `status` (csharp, go: `Status`) field in the response is an object like the agent’s, not a string. The C#, Java, PHP, Ruby, and Rust SDKs can throw an error when your code reads it. The next example reads it safely.

The server API key counts as an administrator. With the built-in roles, only an administrator can lift a pause that an administrator set. If an administrator pauses an agent that a non-administrator already paused, the pause becomes the administrator’s.

### Check the result

Run this example until the agent’s `status.type` is `paused`, usually within 30 seconds. It also lists the agent’s sessions, but only an administrator sees all of them:

**cURL**

```bash
curl "$ANTHROPIC_BASE_URL/v1/agents/agent_local_011CYm1BLqPXpQRk5khsSXrs" \
  -sS \
  --fail-with-body \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"

# Pass next_page back as the page query parameter to fetch the next page.
curl "$ANTHROPIC_BASE_URL/v1/sessions?agent_id=agent_local_011CYm1BLqPXpQRk5khsSXrs&include_archived=true" \
  -sS \
  --fail-with-body \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
ant beta:agents retrieve --agent-id agent_local_011CYm1BLqPXpQRk5khsSXrs

ant beta:sessions list --agent-id agent_local_011CYm1BLqPXpQRk5khsSXrs --include-archived
```

**Python**

```python
client = Anthropic()

agent = client.beta.agents.retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs")
print(agent.to_dict().get("status"))

for session in client.beta.sessions.list(agent_id=agent.id, include_archived=True):
    print(session.id, session.environment_id, session.status)
```

**TypeScript**

```typescript
const client = new Anthropic();

const agent = await client.beta.agents.retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs");
console.log(agent);

for await (const session of client.beta.sessions.list({
  agent_id: agent.id,
  include_archived: true
})) {
  console.log(session.id, session.environment_id, session.status);
}
```

**C#**

```csharp
AnthropicClient client = new();

var agent = await client.Beta.Agents.Retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs");
Console.WriteLine(agent.RawData.GetValueOrDefault("status"));

var sessions = await client.Beta.Sessions.List(
    new() { AgentID = agent.ID, IncludeArchived = true }
);
await foreach (var session in sessions.Paginate())
{
    Console.WriteLine($"{session.ID} {session.EnvironmentID} {session.RawData["status"]}");
}
```

**Go**

```go
client := anthropic.NewClient()
ctx := context.Background()

agent, err := client.Beta.Agents.Get(
	ctx,
	"agent_local_011CYm1BLqPXpQRk5khsSXrs",
	anthropic.BetaAgentGetParams{},
)
if err != nil {
	panic(err)
}
fmt.Println(agent.RawJSON())

sessions := client.Beta.Sessions.ListAutoPaging(ctx, anthropic.BetaSessionListParams{
	AgentID:         anthropic.String(agent.ID),
	IncludeArchived: anthropic.Bool(true),
})
for sessions.Next() {
	session := sessions.Current()
	fmt.Println(session.ID, session.EnvironmentID, session.JSON.Status.Raw())
}
if err := sessions.Err(); err != nil {
	panic(err)
}
```

**Java**

```java
import com.anthropic.models.beta.sessions.SessionListParams;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    var agent = client.beta().agents().retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs");
    IO.println(agent);

    var params = SessionListParams.builder()
        .agentId(agent.id())
        .includeArchived(true)
        .build();
    for (var session : client.beta().sessions().list(params).autoPager()) {
        IO.println(session.id() + " " + session.environmentId() + " " + session._status());
    }
}
```

**PHP**

```php
$client = new Client();

$agent = $client->beta->agents->retrieve('agent_local_011CYm1BLqPXpQRk5khsSXrs');
echo json_encode($agent) . "\n";

$sessions = $client->beta->sessions->list(agentID: $agent->id, includeArchived: true);
foreach ($sessions->pagingEachItem() as $session) {
    $status = json_encode($session->toProperties()['status']);
    echo "{$session->id} {$session->environmentID} {$status}\n";
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

agent = client.beta.agents.retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs")
puts agent[:status].inspect

sessions = client.beta.sessions.list(agent_id: agent.id, include_archived: true)
sessions.auto_paging_each do |session|
  puts "#{session.id} #{session.environment_id} #{session[:status]}"
end
```

**Rust**

```rust
let client = Client::from_env()?;

let agents = client.beta().agents();
let agent = agents
    .retrieve("agent_local_011CYm1BLqPXpQRk5khsSXrs")
    .await?;
println!("{}", serde_json::to_value(&agent)?["status"]);

let params = SessionListParams::new()
    .agent_id(&agent.id)
    .include_archived(true);
let call = client.beta().sessions().list(params);
// unvalidated() accepts a session whose status isn't a string.
let mut sessions = call.unvalidated().auto_pager();
while let Some(session) = sessions.try_next().await? {
    let status = serde_json::to_value(&session)?["status"].take();
    println!("{} {} {status}", session.id()?, session.environment_id()?);
}
```

The console on your server can show the agent’s sessions as **Idle**, even when it labels the agent **Pausing…** or **Paused**.

`paused` covers only what the server has recorded about the agent’s own sessions. [Some work can continue](#what-a-pause-doesnt-stop), so check which containers or pods still run. A sandbox can outlast `paused` in these cases:

* Its session is terminated, archived, or deleted.
* Its worker lost contact with the server.
* Someone [force-stopped its work item](stop-a-sandbox.md#stop-a-sandbox), which code in the sandbox can do.

For when and how to stop one yourself, see [Stop a sandbox on your server](stop-a-sandbox.md).

## Unpause the agent

When you follow a linked page, send its requests to `$ANTHROPIC_BASE_URL`, not to `https://api.anthropic.com`. Otherwise, you send your token or your server’s key to Anthropic.

Check these points first:

* **Status:** Wait for `paused`. Otherwise, a worker can run an open tool call with no message from your client, or the agent can answer an earlier message. Custom tool calls and calls that wait for approval can stay open at `paused`.
* **Sandboxes:** [Stop each sandbox](stop-a-sandbox.md) that you suspect. A sandbox that still runs can regain Git and gateway access.
* **Repeated calls:** After the next message, an interrupted call can run again in a sandbox with the same `/workspace`.
* **Tools:** Existing sessions keep the tools that they started with. If you changed the agent’s tools, [update each session’s tools](../session-operations.md#updating-the-agent-configuration) while the agent is `paused`, or [archive the session](../session-operations.md#archiving-a-session).
* **Archiving:** Archiving a session prevents a repeated call, but you can’t undo it, and the session can lose `/workspace` at the stack’s next check, which can come at once. To do it, follow [all the stop steps](stop-a-sandbox.md), copy the files, and [archive the session](../session-operations.md#archiving-a-session). With the built-in roles, only an administrator can archive it during an administrator’s pause.
* **Unfinished turns:** If a session’s last model call failed or came back empty, the next message can make the server repeat it. The agent can then call tools before it reads that message. A late or repeated tool result can also restart a failed model call. Archiving the session prevents both. Otherwise, hold back your applications and your own workers until you [end those turns](#end-unfinished-turns).
* **Scheduled deployments:** The agent’s [scheduled deployments](scheduled-deployments.md) start sessions again after you unpause. Pause or archive any that you don’t want to run.
* **Workflow runs:** If a run ends after you unpause, such as at its time limit, the agent can start a turn with no message. To prevent that, [end each session’s runs](dynamic-workflows.md#end-a-run) and wait until they leave the list of open runs.
* **Files:** A session that is past its idle limit can lose `/workspace` soon after you unpause. [Reset its idle time](#files-in-workspace) first.
* **Risk detection:** Only an administrator can lift an [automatic pause](risk-detection.md#pause-agents-automatically), and the next check can pause the agent again. The console calls unpausing **Resume**.

Then, send the request:

```bash
curl "$ANTHROPIC_BASE_URL/v1/agents/agent_local_011CYm1BLqPXpQRk5khsSXrs/unpause" \
  -sS \
  --fail-with-body \
  -X POST \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

The response is the agent with a `status.type` of `active`. Each of its own sessions waits for a message or for the answer to an open call unless one of the session’s workflow runs ends. A coordinator’s session can run the agent’s work at once.

Workflow runs that paused with the agent stay paused, and that time counts toward their time limits. To continue a run, send its session a message that asks the agent to resume it.

### End unfinished turns

After you unpause, follow these steps as an administrator for [each of the agent’s sessions](#check-the-result) that hasn’t ended. Include the sessions of coordinators that use the agent and aren’t paused.

**1. Interrupt the session**

Send a [`user.interrupt` event](../events-and-streaming.md#interrupt-the-agent) by itself. It closes open tool calls, but the agent can then answer an earlier message and call tools.

**2. Read the status and events**

Wait a few seconds, and then read the session’s status. [List its events](../events-and-streaming.md#list-past-events) with `order` (csharp, go: `Order`) set to `desc`, which puts the newest first.

**3. Repeat as needed**

Repeat these steps until the session is `idle` and no `session.thread_status_running` event is newer than the last interrupt. Also, stop if the session is `idle` and the `stop_reason.type` of its newest `session.status_idle` event is `budget_reached`.

A session at its budget [can continue its turn](../budgets.md#resume-a-session-at-its-budget) when someone raises or removes the budget. Archiving prevents that and needs no new pause, but you can’t undo it, and the session can lose `/workspace`. If that turn must not continue, [copy the session’s files](#files-in-workspace), and then [archive the session](../session-operations.md#archiving-a-session). After the last session, start your applications and workers again.

## What a pause doesn’t stop

In these cases, work can continue after a pause:

| Case | What can continue | What to do |
| --- | --- | --- |
| Running commands | The release’s sandbox images usually end them at once, or within about 30 seconds if the worker still responds. Other workers can finish them. | [Stop the sandbox](stop-a-sandbox.md), and check whether the last tool calls took effect. |
| Queued commands and file writes | While the agent is `pausing`, any worker can start a queued command or file write, even one that the session history shows as interrupted. | Stop the sandbox, and check whether the last tool calls took effect. |
| Background processes | They run until the session’s container or pod ends. If a worker runs outside a container or pod, the processes can keep running after the worker ends. | Stop the sandbox. |
| MCP and custom tool calls | Calls already sent can finish, even if the session history shows them as interrupted. Your application can start a custom tool call, even at `paused`. | Stop your application, and check the tool’s own records. |
| Tool listings and web tools | MCP tool listings can retry. Web searches and fetches can run without appearing in the history. | Check the tool’s own records. |
| Git transfers | Transfers through the server end within about 10 seconds. | Stop the sandbox to end them sooner. |
| [Egress gateway](agent-identity.md#environment-variable-credentials) traffic | The gateway can send credentials for 1 minute and keep connections for 2 minutes. | Stop the sandbox to end its traffic sooner. |
| Memory store writes | The worker’s token can write for up to an hour, even at `paused`. | Do [all the steps to stop the sandbox](stop-a-sandbox.md), and [audit memory changes](../memory.md#audit-memory-changes). |
| Work as a subagent | The coordinator’s session isn’t paused. Its sandbox can keep its access, and the subagent’s calls can start or finish, even at `paused`. | Pause each coordinator whose sessions have the agent in `agent.multiagent` (csharp, go: `Agent.Multiagent`). |
| A database restore | A pause request or forced stop that’s newer than the backup is lost, so agents can work again. | See [Keep a pause through a database restore](keep-a-pause-through-a-database-restore.md). |

The [list of the agent’s sessions](#check-the-result) leaves out the sessions of coordinators that use the agent as a subagent.

## Files in `/workspace`

If a session has no `/workspace` volume, its files go with its sandbox. A pause doesn’t protect the volumes of terminated, archived, and deleted sessions, which can lose them at any time. It doesn’t protect a coordinator that you didn’t pause, either.

Copy files from the running container or pod, or mount the volume read-only. On Docker Compose, the volume’s name is `<project>-ws-<session-id>`, and on Kubernetes, it’s `workspace-<sandbox-name>`. Use a tool that doesn’t follow symbolic links, such as `tar`. Check that the copy printed no error and that `tar -tf` lists the files that you expect. Unpack it in an empty folder.

Idle time can keep counting during a pause:

* **Docker Compose:** The next check after you unpause, hourly or at a restart, can delete a volume that is past the idle limit. `CMA_SANDBOX_WORKSPACE_KEEP` in `.env` sets it, and the default is 7 days.
* **Kubernetes:** The days of [`dispatcher.retentionDays`](kubernetes.md#free-a-sessions-volume) restart from zero only if the dispatcher recorded the pause. It checks every 5 minutes, and it records a pause only while the setting is above `0`. If you don’t run the latest release, check [whether this setting can delete files during a pause](upgrade.md#from-0170).

To reset the idle time, as an administrator, send an [update session request](../../../api-reference/beta/sessions/update.md) with no changes to each session that is idle or `paused`. For a paused agent, wait for `paused`, and send the requests just before you unpause:

Send this request once for each session:

**cURL**

```bash
curl "$ANTHROPIC_BASE_URL/v1/sessions/sesn_local_011CZkZAtmR3yMPDzynEDxu7" \
  -sS \
  --fail-with-body \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{}'
```

Send this request once for each session:

**CLI**

```bash
ant beta:sessions update --session-id sesn_local_011CZkZAtmR3yMPDzynEDxu7
```

**Python**

```python
client = Anthropic()

for session in client.beta.sessions.list(
    agent_id="agent_local_011CYm1BLqPXpQRk5khsSXrs", statuses=["idle"]
):
    print(session.id, client.beta.sessions.update(session.id).updated_at)
```

**TypeScript**

```typescript
const client = new Anthropic();

for await (const session of client.beta.sessions.list({
  agent_id: "agent_local_011CYm1BLqPXpQRk5khsSXrs",
  statuses: ["idle"]
})) {
  const updated = await client.beta.sessions.update(session.id, {});
  console.log(updated.id, updated.updated_at);
}
```

**C#**

```csharp
using Anthropic.Models.Beta.Sessions;

AnthropicClient client = new();

var sessions = await client.Beta.Sessions.List(
    new() { AgentID = "agent_local_011CYm1BLqPXpQRk5khsSXrs", Statuses = [Status.Idle] }
);
await foreach (var session in sessions.Paginate())
{
    var updated = await client.Beta.Sessions.Update(session.ID);
    Console.WriteLine($"{updated.ID} {updated.UpdatedAt:O}");
}
```

**Go**

```go
client := anthropic.NewClient()
ctx := context.Background()

sessions := client.Beta.Sessions.ListAutoPaging(ctx, anthropic.BetaSessionListParams{
	AgentID:  anthropic.String("agent_local_011CYm1BLqPXpQRk5khsSXrs"),
	Statuses: []string{"idle"},
})
for sessions.Next() {
	updated, err := client.Beta.Sessions.Update(
		ctx,
		sessions.Current().ID,
		anthropic.BetaSessionUpdateParams{},
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(updated.ID, updated.UpdatedAt)
}
if err := sessions.Err(); err != nil {
	panic(err)
}
```

**Java**

```java
import com.anthropic.models.beta.sessions.SessionListParams;

void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    var params = SessionListParams.builder()
        .agentId("agent_local_011CYm1BLqPXpQRk5khsSXrs")
        .addStatus(SessionListParams.Status.IDLE)
        .build();
    for (var session : client.beta().sessions().list(params).autoPager()) {
        var updated = client.beta().sessions().update(session.id());
        IO.println(updated.id() + " " + updated.updatedAt());
    }
}
```

**PHP**

```php
$client = new Client();

$sessions = $client->beta->sessions->list(
    agentID: 'agent_local_011CYm1BLqPXpQRk5khsSXrs',
    statuses: ['idle'],
);
foreach ($sessions->pagingEachItem() as $session) {
    $updated = $client->beta->sessions->update($session->id);
    echo "{$updated->id} {$updated->updatedAt->format('c')}\n";
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

sessions = client.beta.sessions.list(
  agent_id: "agent_local_011CYm1BLqPXpQRk5khsSXrs",
  statuses: [:idle]
)
sessions.auto_paging_each do |session|
  updated = client.beta.sessions.update(session.id)
  puts "#{updated.id} #{updated.updated_at}"
end
```

**Rust**

```rust
use anthropic::{
    Client,
    types::beta::sessions::{BetaManagedAgentsSessionStatus, SessionListParams},
};

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let sessions = client.beta().sessions();
    let params = SessionListParams::new()
        .agent_id("agent_local_011CYm1BLqPXpQRk5khsSXrs")
        .add_status(BetaManagedAgentsSessionStatus::Idle);
    // unvalidated() accepts a session whose status isn't a string.
    let mut idle = sessions.list(params).unvalidated().auto_pager();
    while let Some(session) = idle.try_next().await? {
        let updated = sessions.update(session.id()?).unvalidated().await?;
        println!("{} {}", updated.id()?, updated.updated_at()?);
    }
    Ok(())
}
```
