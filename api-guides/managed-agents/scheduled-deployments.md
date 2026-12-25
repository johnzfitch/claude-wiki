---
title: "Scheduled deployments"
source_url: https://platform.claude.com/docs/en/managed-agents/scheduled-deployments
description: "Create and manage deployments with the Claude API: run an agent on a recurring cron schedule and inspect its run history."
updated: 2026-12-14
---

# Scheduled deployments

A **scheduled deployment** allows an [agent](agent-setup.md) to start [sessions](sessions.md) autonomously, so the agent can complete tasks on a predictable cadence. You create and manage deployments with the Deployments API, part of the Claude API.

For the launch context and examples of what teams run on schedules, see [scheduled deployments and vaults in Claude Managed Agents](../../blog/2026/whats-new-in-claude-managed-agents.md) on the blog.

## Create a scheduled deployment

When creating a deployment, you pass the [session configurations](sessions.md) required for execution, in addition to a `schedule` (csharp, go: `Schedule`).

* Deployments require [agent configuration](agent-setup.md) and [environment configuration](environments.md), and optionally accept [files](files.md), [GitHub](github.md), [memory stores](memory.md), and [vaults](vaults.md). A deployment that targets a [self-hosted environment](self-hosted-sandboxes-memory.md) can attach memory stores; `file` and `github_repository` resources require a cloud environment. The Claude Console deployment form does not currently offer memory stores for self-hosted environments; attach them through the API or the SDK instead.
* Deployments also require at least one initial event, a `user.message` or `user.define_outcome`, that starts each session’s work. In a deployment file for `ant apply`, the text below the frontmatter becomes that `user.message`.
* In the `schedule` (csharp, go: `Schedule`), you define a cron `expression` (csharp, go: `Expression`) and a `timezone` (csharp, go: `Timezone`). Maximum granularity supported is at the minute level.

> [!NOTE]
> On [Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md), each run creates its session as an IAM role in your AWS account. When you create the agent, set `execution_identity` to `{"type": "aws_role", "role_arn": "arn:aws:iam::123456789012:role/example-role"}`. You can set the role only when you create the agent, and not in the Claude Console. If an agent has no role, create another agent with one. Creating a deployment for an agent without this field returns a 400 error.
>
> * **Trust policy:** Allow the `aws-external-anthropic.amazonaws.com` service principal to call `sts:AssumeRole` and `sts:SetSourceIdentity`.
> * **Role permissions:** Allow `aws-external-anthropic:CreateSession`, `sts:GetWebIdentityToken`, and `sts:TagGetWebIdentityToken`.
> * **Caller permissions:** The IAM principal that sets the role on the agent needs `iam:PassRole` on that role. The role must be in the same AWS account. No [managed policy](../../api-reference/claude-platform-on-aws-iam-actions.md#managed-policies) grants `iam:PassRole`.

The following example creates a deployment:

**cURL**

```bash
curl --fail-with-body -sS "https://api.anthropic.com/v1/deployments?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "name": "Weekly compliance scan",
    "agent": "'"$AGENT_ID"'",
    "environment_id": "'"$ENVIRONMENT_ID"'",
    "initial_events": [
      {"type": "user.message", "content": [{"type": "text", "text": "Run the weekly compliance scan."}]}
    ],
    "schedule": {
      "type": "cron",
      "expression": "0 20 * * 5",
      "timezone": "America/New_York"
    }
  }'
```

**CLI**

```bash
ant apply deployment.md
```

**`deployment.md`**

```markdown
---
name: Weekly compliance scan
agent: agent_011CYm1BLqPXpQRk5khsSXrs
environment_id: env_01595EKxaaTTGwwY3kyXdtbs
schedule:
  type: cron
  expression: "0 20 * * 5"
  timezone: America/New_York
---

Run the weekly compliance scan.
```

[`ant apply`](../cli-sdks-libraries/cli/apply.md) prints the new deployment’s ID and records it in `claude-lock.json`. To see the deployment object, run `ant beta:deployments retrieve`.

**Python**

```python
deployment = client.beta.deployments.create(
    name="Weekly compliance scan",
    agent=agent.id,
    environment_id=environment.id,
    initial_events=[
        {
            "type": "user.message",
            "content": [{"type": "text", "text": "Run the weekly compliance scan."}],
        },
    ],
    schedule={
        "type": "cron",
        "expression": "0 20 * * 5",
        "timezone": "America/New_York",
    },
)
```

**TypeScript**

```typescript
const deployment = await client.beta.deployments.create({
  name: "Weekly compliance scan",
  agent: agent.id,
  environment_id: environment.id,
  initial_events: [
    {
      type: "user.message",
      content: [{ type: "text", text: "Run the weekly compliance scan." }]
    }
  ],
  schedule: {
    type: "cron",
    expression: "0 20 * * 5",
    timezone: "America/New_York"
  }
});
```

**C#**

```csharp
var deployment = await client.Beta.Deployments.Create(new()
{
    Name = "Weekly compliance scan",
    Agent = agent.ID,
    EnvironmentID = environment.ID,
    InitialEvents =
    [
        new BetaManagedAgentsUserMessageEventParams
        {
            Content = [new BetaManagedAgentsTextBlock { Text = "Run the weekly compliance scan." }],
        },
    ],
    Schedule = new BetaManagedAgentsScheduleParams
    {
        Expression = "0 20 * * 5",
        Timezone = "America/New_York",
    },
});
```

**Go**

```go
deployment, err := client.Beta.Deployments.New(ctx, anthropic.BetaDeploymentNewParams{
	Name:          "Weekly compliance scan",
	Agent:         anthropic.BetaDeploymentNewParamsAgentUnion{OfString: anthropic.String(agent.ID)},
	EnvironmentID: environment.ID,
	InitialEvents: []anthropic.BetaManagedAgentsDeploymentInitialEventParamsUnion{{
		OfUserMessage: &anthropic.BetaManagedAgentsUserMessageEventParams{
			Content: []anthropic.BetaManagedAgentsUserMessageEventParamsContentUnion{{
				OfText: &anthropic.BetaManagedAgentsTextBlockParam{
					Text: "Run the weekly compliance scan.",
				},
			}},
		},
	}},
	Schedule: anthropic.BetaManagedAgentsScheduleParams{
		Expression: "0 20 * * 5",
		Timezone:   "America/New_York",
	},
})
if err != nil {
	panic(err)
}
```

**Java**

```java
var deployment = client.beta().deployments().create(
    DeploymentCreateParams.builder()
        .name("Weekly compliance scan")
        .agent(agent.id())
        .environmentId(environment.id())
        .addInitialEvent(
            BetaManagedAgentsUserMessageEventParams.builder()
                .addTextContent("Run the weekly compliance scan.")
                .build()
        )
        .schedule(
            BetaManagedAgentsScheduleParams.builder()
                .expression("0 20 * * 5")
                .timezone("America/New_York")
                .build()
        )
        .build()
);
```

**PHP**

```php
$deployment = $client->beta->deployments->create(
    name: 'Weekly compliance scan',
    agent: $agent->id,
    environmentID: $environment->id,
    initialEvents: [
        [
            'type' => 'user.message',
            'content' => [['type' => 'text', 'text' => 'Run the weekly compliance scan.']],
        ],
    ],
    schedule: [
        'type' => 'cron',
        'expression' => '0 20 * * 5',
        'timezone' => 'America/New_York',
    ],
);
```

**Ruby**

```ruby
deployment = client.beta.deployments.create(
  name: "Weekly compliance scan",
  agent: agent.id,
  environment_id: environment.id,
  initial_events: [
    {
      type: "user.message",
      content: [{type: "text", text: "Run the weekly compliance scan."}]
    }
  ],
  schedule: {
    type: "cron",
    expression: "0 20 * * 5",
    timezone: "America/New_York"
  }
)
```

**Rust**

```rust
let task = "Run the weekly compliance scan.";
let event = BetaManagedAgentsDeploymentInitialEventParams::user_message(task);
let schedule = BetaManagedAgentsCronScheduleParams::builder()
    .expression("0 20 * * 5")
    .timezone("America/New_York")
    .build();

let params = DeploymentCreateParams::builder()
    .name("Weekly compliance scan")
    .agent(&agent.id)
    .environment_id(&environment.id)
    .add_initial_event(event)
    .schedule(schedule)
    .build();
let deployment = client.beta().deployments().create(params).await?;
```

**Terraform**

```hcl
resource "anthropic_beta_deployment" "weekly_compliance_scan" {
  name = "Weekly compliance scan"
  agent = {
    agent = { id = "agent_011CYm1BLqPXpQRk5khsSXrs" }
    # or { id = anthropic_beta_agent.<name>.id, version = anthropic_beta_agent.<name>.version }
  }
  environment_id = "env_01595EKxaaTTGwwY3kyXdtbs" # or anthropic_beta_environment.<name>.id
  schedule = {
    cron = {
      expression = "0 20 * * 5"
      timezone   = "America/New_York"
    }
  }
  initial_events = [
    {
      user_message = {
        content = [
          { text = { text = "Run the weekly compliance scan." } },
        ]
      }
    },
  ]
}
```

The response includes a deployment object with a populated `schedule.upcoming_runs_at` with the next upcoming fire times, to confirm your schedule was set correctly.

```json
{
  "id": "depl_01xyz",
  "status": "active",
  "paused_reason": null,
  "schedule": {
    "type": "cron",
    "expression": "0 20 * * 5",
    "timezone": "America/New_York",
    "last_run_at": null,
    "upcoming_runs_at": [
      "2026-05-09T00:00:00Z",
      "2026-05-16T00:00:00Z",
      "2026-05-23T00:00:00Z"
    ]
  }
}
```

The upcoming run timestamps reflect the exact schedule configured. However, to distribute load, actual execution applies jitter of up to 15 percent of the interval between runs, with a minimum of 5 seconds and a maximum of 9 minutes.

A maximum of **1,000 scheduled deployments** is supported for each organization. Contact Anthropic support if you need more.

See the [Create Deployment](../../api-reference/beta/deployments/create.md) reference for full parameters and response schema.

### Cron and timezone semantics

* **Expression:** Standard POSIX cron (`minute hour day-of-month month day-of-week`). You can generate and validate these cron expressions in the [Claude Console](https://platform.claude.com/workspaces/default/agents/deployments).
* **Timezone:** IANA timezone identifier (for example, `"America/Los_Angeles"`).
* **DST:** Cron schedules use literal wall-clock matching, so `"0 20 * * *"` in `America/New_York` fires at 8:00 PM local time regardless of whether EST or EDT is in effect.

> [!NOTE]
> Wall-clock times that do not exist on a spring-forward day (such as 2 AM) are not triggered. Wall-clock times that occur twice on a fall-back day fire twice. Schedule outside the 1–3 AM local window, or use UTC, when missed or duplicate executions are unacceptable.

### Set a budget on each run

Pass the optional `budget` (csharp, go: `Budget`) object when you create or update the deployment. It takes the same shape as a [session budget](budgets.md). The deployment copies the cap onto each session it starts, so the budget bounds every run separately rather than acting as a cumulative ceiling across runs: a deployment with a `"2000"` cap can spend up to about $20 USD on every run.

A session started by the deployment behaves like any other budgeted session. It pauses with `budget_reached` when its own list cost [reaches the cap](budgets.md#when-a-session-reaches-its-budget). Changing the deployment’s budget applies to runs started afterward. A session already running keeps the cap it started with, which you can [change through the session itself](session-operations.md#updating-the-session-budget). You can remove a deployment’s budget with `"budget": null` (python: `budget=None`; typescript: `budget: null`; ruby: `budget: nil`; go: `Budget: param.NullStruct[anthropic.BetaManagedAgentsBudgetLimitParam]()`; java: `.budget(Optional.empty())`; csharp: `Budget = null`; php: `requestOptions: ['extraBodyParams' => ['budget' => null]]`; cli: `--budget null`; rust: `.budget(Nullable::Null)`). Unlike with a session, you can set one again later.

The following example sets a budget on an existing deployment:

**cURL**

```bash
curl --fail-with-body -sS "https://api.anthropic.com/v1/deployments/$DEPLOYMENT_ID?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01" \
  -H "content-type: application/json" \
  -d '{
    "budget": {
      "type": "limit",
      "max_list_cost": {"amount": "2000", "currency": "USD"}
    }
  }'
```

**CLI**

```bash
ant apply deployment.md
```

**`deployment.md`**

```markdown
---
name: Weekly compliance scan
agent: agent_011CYm1BLqPXpQRk5khsSXrs
environment_id: env_01595EKxaaTTGwwY3kyXdtbs
schedule:
  type: cron
  expression: "0 20 * * 5"
  timezone: America/New_York
budget:
  type: limit
  max_list_cost:
    amount: "2000"
    currency: USD
---

Run the weekly compliance scan.
```

**Python**

```python
updated_deployment = client.beta.deployments.update(
    deployment.id,
    budget={
        "type": "limit",
        "max_list_cost": {"amount": "2000", "currency": "USD"},
    },
)
print(updated_deployment.budget.max_list_cost.amount)  # 2000
```

**TypeScript**

```typescript
const updatedDeployment = await client.beta.deployments.update(deployment.id, {
  budget: {
    type: "limit",
    max_list_cost: { amount: "2000", currency: "USD" }
  }
});
console.log(updatedDeployment.budget?.max_list_cost.amount); // 2000
```

**C#**

```csharp
var updatedDeployment = await client.Beta.Deployments.Update(deployment.ID, new()
{
    Budget = new()
    {
        MaxListCost = new() { Amount = "2000", Currency = BetaCurrency.Usd },
    },
});
Console.WriteLine(updatedDeployment.Budget?.MaxListCost.Amount);  // 2000
```

**Go**

```go
updatedDeployment, err := client.Beta.Deployments.Update(ctx, deployment.ID, anthropic.BetaDeploymentUpdateParams{
	Budget: anthropic.BetaManagedAgentsBudgetLimitParam{
		MaxListCost: anthropic.BetaMonetaryAmountParam{
			Amount:   "2000",
			Currency: anthropic.BetaCurrencyUsd,
		},
	},
})
if err != nil {
	panic(err)
}
fmt.Println(updatedDeployment.Budget.MaxListCost.Amount) // 2000
```

**Java**

```java
var updatedDeployment = client.beta().deployments().update(
    deployment.id(),
    DeploymentUpdateParams.builder()
        .budget(BetaManagedAgentsBudgetLimit.builder()
            .maxListCost(BetaMonetaryAmount.builder()
                .amount("2000")
                .currency(BetaCurrency.USD)
                .build())
            .build())
        .build()
);
IO.println(updatedDeployment.budget().orElseThrow().maxListCost().amount());  // 2000
```

**PHP**

```php
$updatedDeployment = $client->beta->deployments->update(
    $deployment->id,
    budget: [
        'type' => 'limit',
        'max_list_cost' => ['amount' => '2000', 'currency' => 'USD'],
    ],
);
echo "{$updatedDeployment->budget->maxListCost->amount}\n"; // 2000
```

**Ruby**

```ruby
updated_deployment = client.beta.deployments.update(
  deployment.id,
  budget: {
    type: "limit",
    max_list_cost: {amount: "2000", currency: "USD"}
  }
)
puts updated_deployment.budget.max_list_cost.amount # 2000
```

**Rust**

```rust
let max_list_cost = BetaMonetaryAmount::builder()
    .amount("2000")
    .currency(BetaCurrency::Usd)
    .build();
let params = DeploymentUpdateParams::new(&deployment.id)
    .budget(BetaManagedAgentsBudget::limit(max_list_cost));
let updated_deployment = client.beta().deployments().update(params).await?;

if let Some(BetaManagedAgentsBudget::Limit(budget)) = updated_deployment.budget {
    println!("{}", budget.max_list_cost.amount); // 2000
}
```

### Run sessions with async tools

[Async tools](async-tools.md) can add [runtime and token costs](async-tools-run.md#cost-and-budgets) to each run. To run the deployment’s sessions with them, set `async_tools` (java, php: `asyncTools`; csharp, go: `AsyncTools`) to `{"type": "enabled"}` when you create or update the deployment. Each session copies the value when it starts, so a change applies from the next run. To turn them off, set `{"type": "disabled"}`. A request that sends `null` gets a 400 error.

The API [checks the agent’s models](async-tools-errors.md#while-you-create-a-session) when you turn async tools on and when you change the agent while they’re on. If a model doesn’t support them, the request gets a 400 error.

## Deployment runs

Deployments can fail to trigger for a variety of reasons: for example, if the `environment` resource has been archived, or if session creation is rate-limited. Each attempt generates a **deployment run** record, allowing you to track successes and failures independent of the session lifecycle.

Successful deployments generate active sessions, and a successful deployment run contains the associated `session_id` (java: `sessionId`; php: `sessionID`; csharp, go: `SessionID`). To follow a session’s lifecycle, track the session events through the [event stream](events-and-streaming.md) or [webhooks](webhooks.md). Deployment lifecycle changes and the outcome of each scheduled run are also delivered as webhook events, listed in the **Deployment events** and **Deployment run events** tabs of [Supported event types](webhooks.md#supported-event-types).

List all deployment runs for a deployment as follows:

**cURL**

```bash
curl --fail-with-body -sS "https://api.anthropic.com/v1/deployment_runs?beta=true&deployment_id=$DEPLOYMENT_ID" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
ant beta:deployment-runs list --deployment-id "$DEPLOYMENT_ID"
```

**Python**

```python
for run in client.beta.deployment_runs.list(
    deployment_id=deployment.id,
):
    print(run.created_at, run.session_id or run.error.type)
```

**TypeScript**

```typescript
for await (const run of client.beta.deploymentRuns.list({
  deployment_id: deployment.id
})) {
  console.log(run.created_at, run.session_id ?? run.error?.type);
}
```

**C#**

```csharp
var runs = await client.Beta.DeploymentRuns.List(
    new() { DeploymentID = deployment.ID }
);
await foreach (var run in runs.Paginate())
{
    var outcome = run.SessionID ?? run.Error!.Type.Raw();
    Console.WriteLine($"{run.CreatedAt} {outcome}");
}
```

**Go**

```go
runs := client.Beta.DeploymentRuns.ListAutoPaging(ctx, anthropic.BetaDeploymentRunListParams{
	DeploymentID: anthropic.String(deployment.ID),
})
for runs.Next() {
	run := runs.Current()
	if run.SessionID != "" {
		fmt.Println(run.CreatedAt.Format(time.RFC3339), run.SessionID)
	} else {
		fmt.Println(run.CreatedAt.Format(time.RFC3339), run.Error.Type)
	}
}
if err := runs.Err(); err != nil {
	panic(err)
}
```

**Java**

```java
for (var run : client.beta().deploymentRuns().list(
        DeploymentRunListParams.builder()
            .deploymentId(deployment.id())
            .build()).autoPager()) {
    IO.println(run.createdAt() + " "
        + run.sessionId().orElseGet(() -> run.error().orElseThrow().type().asString()));
}
```

**PHP**

```php
foreach ($client->beta->deploymentRuns->list(
    deploymentID: $deployment->id,
)->pagingEachItem() as $run) {
    $outcome = $run->sessionID ?? $run->error->type;
    echo "{$run->createdAt->format(DATE_ATOM)} {$outcome}\n";
}
```

**Ruby**

```ruby
client.beta.deployment_runs.list(
  deployment_id: deployment.id
).auto_paging_each do
  puts "#{it.created_at} #{it.session_id || it.error.type}"
end
```

**Rust**

```rust
let params = DeploymentRunListParams::new().deployment_id(&deployment.id);
let mut runs = client.beta().deployment_runs().list(params).auto_pager();
while let Some(run) = runs.try_next().await? {
    if let Some(session_id) = run.session_id {
        println!("{} {session_id}", run.created_at);
    } else if let Some(error) = run.error {
        println!("{} {}", run.created_at, error.kind());
    }
}
```

You can additionally filter on deployment runs with errors:

**cURL**

```bash
curl --fail-with-body -sS "https://api.anthropic.com/v1/deployment_runs?beta=true&deployment_id=$DEPLOYMENT_ID&has_error=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
ant beta:deployment-runs list --deployment-id "$DEPLOYMENT_ID" --has-error
```

**Python**

```python
for run in client.beta.deployment_runs.list(
    deployment_id=deployment.id,
    has_error=True,
):
    print(run.created_at, run.error.type, run.error.message)
```

**TypeScript**

```typescript
for await (const run of client.beta.deploymentRuns.list({
  deployment_id: deployment.id,
  has_error: true
})) {
  console.log(run.created_at, run.error?.type, run.error?.message);
}
```

**C#**

```csharp
var failedRuns = await client.Beta.DeploymentRuns.List(
    new() { DeploymentID = deployment.ID, HasError = true }
);
await foreach (var failedRun in failedRuns.Paginate())
{
    var error = failedRun.Error!;
    var errorType = error.Type.Raw();
    Console.WriteLine($"{failedRun.CreatedAt} {errorType} {error.Message}");
}
```

**Go**

```go
failedRuns := client.Beta.DeploymentRuns.ListAutoPaging(ctx, anthropic.BetaDeploymentRunListParams{
	DeploymentID: anthropic.String(deployment.ID),
	HasError:     anthropic.Bool(true),
})
for failedRuns.Next() {
	failedRun := failedRuns.Current()
	fmt.Println(failedRun.CreatedAt.Format(time.RFC3339), failedRun.Error.Type, failedRun.Error.Message)
}
if err := failedRuns.Err(); err != nil {
	panic(err)
}
```

**Java**

```java
for (var run : client.beta().deploymentRuns().list(
        DeploymentRunListParams.builder()
            .deploymentId(deployment.id())
            .hasError(true)
            .build()).autoPager()) {
    var error = run.error().orElseThrow();
    IO.println(run.createdAt() + " " + error.type().asString() + " " + error.message());
}
```

**PHP**

```php
foreach ($client->beta->deploymentRuns->list(
    deploymentID: $deployment->id,
    hasError: true,
)->pagingEachItem() as $run) {
    echo "{$run->createdAt->format(DATE_ATOM)} {$run->error->type} {$run->error->message}\n";
}
```

**Ruby**

```ruby
client.beta.deployment_runs.list(
  deployment_id: deployment.id,
  has_error: true
).auto_paging_each do
  puts "#{it.created_at} #{it.error.type} #{it.error.message}"
end
```

**Rust**

```rust
let params = DeploymentRunListParams::new()
    .deployment_id(&deployment.id)
    .has_error(true);
let mut runs = client.beta().deployment_runs().list(params).auto_pager();
while let Some(run) = runs.try_next().await? {
    if let Some(error) = run.error {
        let message = error.message().unwrap_or_default();
        println!("{} {} {message}", run.created_at, error.kind());
    }
}
```

A failed run includes an `error` with a `type` describing why session creation was rejected (for example, `environment_archived_error`, `agent_archived_error`, or `session_rate_limited_error`). See the [List Deployment Runs](../../api-reference/beta/deployment-runs/list.md) reference for all filter parameters and the response schema.

```json
{
  "type": "deployment_run",
  "id": "drun_01abc124",
  "deployment_id": "depl_01xyz",
  "trigger_context": { "type": "schedule", "scheduled_at": "2026-05-09T00:00:00Z" },
  "session_id": null,
  "error": {
    "type": "environment_archived_error",
    "message": "environment `env_01abc` is archived"
  },
  "agent": { "type": "agent", "id": "agent_01ghi789", "version": 3 },
  "created_at": "2026-05-09T00:00:01Z"
}
```

To retrieve a single run by ID, call [`GET /v1/deployment_runs/{deployment_run_id}`](../../api-reference/beta/deployment-runs/retrieve.md). A [`deployment_run` webhook event](webhooks.md#supported-event-types) carries the run ID as its `data.id`.

## Managing deployment lifecycle

Each lifecycle change emits a [webhook event](webhooks.md#supported-event-types), so you can react to a paused, unpaused, or archived deployment without polling; see the **Deployment events** tab.

**Pause** suppresses scheduled triggers from that point on; sessions already running from a prior deployment run continue. Manual runs through the `run` endpoint are still allowed while paused. Pausing sets `paused_reason` to `{"type": "manual"}`; unpausing clears it.

**cURL**

```bash
curl --fail-with-body -sS -X POST "https://api.anthropic.com/v1/deployments/$DEPLOYMENT_ID/pause?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
ant beta:deployments pause --deployment-id "$DEPLOYMENT_ID"
```

**Python**

```python
client.beta.deployments.pause(deployment.id)
```

**TypeScript**

```typescript
await client.beta.deployments.pause(deployment.id);
```

**C#**

```csharp
await client.Beta.Deployments.Pause(deployment.ID);
```

**Go**

```go
if _, err := client.Beta.Deployments.Pause(ctx, deployment.ID, anthropic.BetaDeploymentPauseParams{}); err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().deployments().pause(deployment.id());
```

**PHP**

```php
$client->beta->deployments->pause($deployment->id);
```

**Ruby**

```ruby
client.beta.deployments.pause(deployment.id)
```

**Rust**

```rust
client.beta().deployments().pause(&deployment.id).await?;
```

**Unpause** resumes the schedule from the next scheduled occurrence. Missed triggers are not backfilled.

**cURL**

```bash
curl --fail-with-body -sS -X POST "https://api.anthropic.com/v1/deployments/$DEPLOYMENT_ID/unpause?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
ant beta:deployments unpause --deployment-id "$DEPLOYMENT_ID"
```

**Python**

```python
client.beta.deployments.unpause(deployment.id)
```

**TypeScript**

```typescript
await client.beta.deployments.unpause(deployment.id);
```

**C#**

```csharp
await client.Beta.Deployments.Unpause(deployment.ID);
```

**Go**

```go
if _, err := client.Beta.Deployments.Unpause(ctx, deployment.ID, anthropic.BetaDeploymentUnpauseParams{}); err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().deployments().unpause(deployment.id());
```

**PHP**

```php
$client->beta->deployments->unpause($deployment->id);
```

**Ruby**

```ruby
client.beta.deployments.unpause(deployment.id)
```

**Rust**

```rust
client.beta().deployments().unpause(&deployment.id).await?;
```

**Archive**, unlike **pause**, is terminal: the schedule ends and the deployment cannot be modified.

**cURL**

```bash
curl --fail-with-body -sS -X POST "https://api.anthropic.com/v1/deployments/$DEPLOYMENT_ID/archive?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
ant beta:deployments archive --deployment-id "$DEPLOYMENT_ID"
```

**Python**

```python
client.beta.deployments.archive(deployment.id)
```

**TypeScript**

```typescript
await client.beta.deployments.archive(deployment.id);
```

**C#**

```csharp
await client.Beta.Deployments.Archive(deployment.ID);
```

**Go**

```go
if _, err := client.Beta.Deployments.Archive(ctx, deployment.ID, anthropic.BetaDeploymentArchiveParams{}); err != nil {
	panic(err)
}
```

**Java**

```java
client.beta().deployments().archive(deployment.id());
```

**PHP**

```php
$client->beta->deployments->archive($deployment->id);
```

**Ruby**

```ruby
client.beta.deployments.archive(deployment.id)
```

**Rust**

```rust
client.beta().deployments().archive(&deployment.id).await?;
```

On [Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md#claude-managed-agents), a deployment keeps running after you revoke its creator’s Google Cloud access. To stop it, pause or archive it.

### Failure behavior

Session creation rate-limit responses are recorded immediately as a `session_rate_limited_error` run without retry; the schedule attempts again at the next scheduled occurrence. Rate limits on underlying API calls within a session are handled by the session itself.

If a deployment’s agent is archived, the same operation archives the deployment. If the agent is deleted, the next scheduled trigger detects the missing agent and archives the deployment. Neither records a deployment run. If the agent references an archived subagent, the next trigger records a failed run with `error.type: "agent_archived_error"` and pauses the deployment. Other unrecoverable session-creation errors, such as an archived environment or vault, behave the same way: the trigger records a failed run and pauses the deployment. The deployment’s `paused_reason.error.type` mirrors the failed run’s `error.type`.

If the deployment’s agent version, its advisor, or an agent that it lists uses a [retired model](../about-claude/model-deprecations.md), the next scheduled trigger fails. It records a run with `error.type: "unknown_error"` and pauses the deployment.

To move a deployment off an archived subagent or a retiring or retired model, follow these steps:

1. For an archived subagent, [update the agent](../../api-reference/beta/agents/update.md) to remove or replace it. For a model, make the agent changes in [When a model is retired](migration.md#when-a-model-is-retired).
2. Move the deployment to the agent’s latest version: [update the deployment](../../api-reference/beta/deployments/update.md) and pass the same agent ID again in `agent` (csharp, go: `Agent`). A deployment runs one version of its agent and keeps it even when the agent changes.
3. If the deployment is paused, unpause it, as [Managing deployment lifecycle](#managing-deployment-lifecycle) describes.

If you use Claude Platform on AWS and the model is retired, complete steps 1 and 2. Until you do, the deployment stays active and each scheduled trigger records a `session_creation_rejected_error` run.

If the deployment [runs sessions with async tools](#run-sessions-with-async-tools) and a run’s session can’t use them, the run fails with `session_creation_rejected_error`. The deployment doesn’t pause. If its runs keep failing this way, [update the deployment](../../api-reference/beta/deployments/update.md) to turn async tools off.

## Trigger a manual run

To run a deployment outside its schedule, call the [`run` endpoint](../../api-reference/beta/deployments/run.md). This creates a session immediately and writes a deployment run with `trigger_context.type: "manual"`. This allows you to test a deployment before committing to the schedule.

**cURL**

```bash
curl --fail-with-body -sS -X POST "https://api.anthropic.com/v1/deployments/$DEPLOYMENT_ID/run?beta=true" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: managed-agents-2026-04-01"
```

**CLI**

```bash
ant beta:deployments run --deployment-id "$DEPLOYMENT_ID"
```

**Python**

```python
run = client.beta.deployments.run(deployment.id)
```

**TypeScript**

```typescript
const run = await client.beta.deployments.run(deployment.id);
```

**C#**

```csharp
var manualRun = await client.Beta.Deployments.Run(deployment.ID);
```

**Go**

```go
manualRun, err := client.Beta.Deployments.Run(ctx, deployment.ID, anthropic.BetaDeploymentRunParams{})
if err != nil {
	panic(err)
}
```

**Java**

```java
var run = client.beta().deployments().run(deployment.id());
```

**PHP**

```php
$run = $client->beta->deployments->run($deployment->id);
```

**Ruby**

```ruby
run = client.beta.deployments.run(deployment.id)
```

**Rust**

```rust
let run = client.beta().deployments().run(&deployment.id).await?;
```

## Availability

Scheduled deployments are in beta on every model.

### API support

#### Claude API, [Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta | [All models](../models/overview.md) |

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
