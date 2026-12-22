---
title: "Scheduled deployments - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/scheduled-deployments"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:23Z"
tags: ["api"]
---

# Scheduled deployments

Create and manage deployments with the Claude API: run an agent on a recurring cron schedule and inspect its run history.

`0 9 * * 1-5`Weekdays, 9:00

MoTuWeThFrSaSu

Feature of  
- [Managed Agents](managed-agents-overview.md)

Status  
Beta

Models  
- All models

Platforms  
- Claude API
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

A **scheduled deployment** allows an [agent](managed-agents-agent-setup.md) to start [sessions](managed-agents-sessions.md) autonomously, so the agent can complete tasks on a predictable cadence. You create and manage deployments with the Deployments API, part of the Claude API.

For the launch context and examples of what teams run on schedules, see [scheduled deployments and vaults in Claude Managed Agents](https://claude.com/blog/whats-new-in-claude-managed-agents) on the blog.

## Create a scheduled deployment

When creating a deployment, you pass the [session configurations](managed-agents-sessions.md) required for execution, in addition to a `schedule`.

- Deployments require [agent configuration](managed-agents-agent-setup.md) and [environment configuration](managed-agents-environments.md), and optionally accept [files](managed-agents-files.md), [GitHub](managed-agents-github.md), [memory stores](managed-agents-memory.md), and [vaults](managed-agents-vaults.md). A deployment that targets a [self-hosted environment](managed-agents-self-hosted-sandboxes-memory.md) can attach memory stores; `file` and `github_repository` resources require a cloud environment. The Claude Console deployment form does not currently offer memory stores for self-hosted environments; attach them through the API or the SDK instead.
- Deployments also require at least one initial event, a `user.message` or `user.define_outcome`, that starts each session’s work. In a deployment file for `ant apply`, the text below the frontmatter becomes that `user.message`.
- In the `schedule`, you define a cron `expression` and a `timezone`. Maximum granularity supported is at the minute level.



On [Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md), each run creates its session as an IAM role in your AWS account. When you create the agent, set `execution_identity` to `{"type": "aws_role", "role_arn": "arn:aws:iam::123456789012:role/example-role"}`. You can set the role only when you create the agent, and not in the Claude Console. If an agent has no role, create another agent with one. Creating a deployment for an agent without this field returns a 400 error.

- **Trust policy:** Allow the `aws-external-anthropic.amazonaws.com` service principal to call `sts:AssumeRole` and `sts:SetSourceIdentity`.
- **Role permissions:** Allow `aws-external-anthropic:CreateSession`, `sts:GetWebIdentityToken`, and `sts:TagGetWebIdentityToken`.
- **Caller permissions:** The IAM principal that sets the role on the agent needs `iam:PassRole` on that role. The role must be in the same AWS account. No [managed policy](../Endpoints/claude-platform-on-aws-iam-actions.md#managed-policies) grants `iam:PassRole`.

The following example creates a deployment:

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
ant apply deployment.md
```

deployment.md





```python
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

[`ant apply`](cli-sdks-libraries-cli-apply.md) prints the new deployment’s ID and records it in `claude-lock.json`. To see the deployment object, run `ant beta:deployments retrieve`.

The response includes a deployment object with a populated `schedule.upcoming_runs_at` with the next upcoming fire times, to confirm your schedule was set correctly.

```python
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



The upcoming run timestamps reflect the exact schedule configured. However, to distribute load, actual execution applies jitter of up to 15 percent of the interval between runs, with a minimum of 5 seconds and a maximum of 9 minutes.

A maximum of **1,000 scheduled deployments** is supported for each organization. Contact Anthropic support if you need more.

See the [Create Deployment](../Endpoints/beta-deployments-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. reference for full parameters and response schema.

### Cron and timezone semantics

- **Expression:** Standard POSIX cron (`minute hour day-of-month month day-of-week`). You can generate and validate these cron expressions in the [Claude Console](https://platform.claude.com/workspaces/default/agents/deployments).
- **Timezone:** IANA timezone identifier (for example, `"America/Los_Angeles"`).
- **DST:** Cron schedules use literal wall-clock matching, so `"0 20 * * *"` in `America/New_York` fires at 8:00 PM local time regardless of whether EST or EDT is in effect.



Wall-clock times that do not exist on a spring-forward day (such as 2 AM) are not triggered. Wall-clock times that occur twice on a fall-back day fire twice. Schedule outside the 1–3 AM local window, or use UTC, when missed or duplicate executions are unacceptable.

### Set a budget on each run

Pass the optional `budget` object when you create or update the deployment. It takes the same shape as a [session budget](managed-agents-budgets.md). The deployment copies the cap onto each session it starts, so the budget bounds every run separately rather than acting as a cumulative ceiling across runs: a deployment with a `"2000"` cap can spend up to about \$20 USD on every run.

A session started by the deployment behaves like any other budgeted session. It pauses with `budget_reached` when its own list cost [reaches the cap](managed-agents-budgets.md#when-a-session-reaches-its-budget). Changing the deployment’s budget applies to runs started afterward. A session already running keeps the cap it started with, which you can [change through the session itself](managed-agents-session-operations.md#updating-the-session-budget). You can remove a deployment’s budget with `budget=None`. Unlike with a session, you can set one again later.

The following example sets a budget on an existing deployment:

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
ant apply deployment.md
```

deployment.md





```python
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

### Run sessions with async tools

[Async tools](managed-agents-async-tools.md) can add [runtime and token costs](managed-agents-async-tools-run.md#cost-and-budgets) to each run. To run the deployment’s sessions with them, set `async_tools` to `{"type": "enabled"}` when you create or update the deployment. Each session copies the value when it starts, so a change applies from the next run. To turn them off, set `{"type": "disabled"}`. A request that sends `null` gets a 400 error.

The API [checks the agent’s models](managed-agents-async-tools-errors.md#while-you-create-a-session) when you turn async tools on and when you change the agent while they’re on. If a model doesn’t support them, the request gets a 400 error.

## Deployment runs

Deployments can fail to trigger for a variety of reasons: for example, if the `environment` resource has been archived, or if session creation is rate-limited. Each attempt generates a **deployment run** record, allowing you to track successes and failures independent of the session lifecycle.

Successful deployments generate active sessions, and a successful deployment run contains the associated `session_id`. To follow a session’s lifecycle, track the session events through the [event stream](managed-agents-events-and-streaming.md) or [webhooks](managed-agents-webhooks.md). Deployment lifecycle changes and the outcome of each scheduled run are also delivered as webhook events, listed in the **Deployment events** and **Deployment run events** tabs of [Supported event types](managed-agents-webhooks.md#supported-event-types).

List all deployment runs for a deployment as follows:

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
for run in client.beta.deployment_runs.list(
    deployment_id=deployment.id,
):
    print(run.created_at, run.session_id or run.error.type)
```

You can additionally filter on deployment runs with errors:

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
for run in client.beta.deployment_runs.list(
    deployment_id=deployment.id,
    has_error=True,
):
    print(run.created_at, run.error.type, run.error.message)
```

A failed run includes an `error` with a `type` describing why session creation was rejected (for example, `environment_archived_error`, `agent_archived_error`, or `session_rate_limited_error`). See the [List Deployment Runs](../Endpoints/beta-deployment-runs-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. reference for all filter parameters and the response schema.

```python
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



To retrieve a single run by ID, call [`GET /v1/deployment_runs/{deployment_run_id}`](../Endpoints/beta-deployment-runs-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. A [`deployment_run` webhook event](managed-agents-webhooks.md#supported-event-types) carries the run ID as its `data.id`.

## Managing deployment lifecycle

Each lifecycle change emits a [webhook event](managed-agents-webhooks.md#supported-event-types), so you can react to a paused, unpaused, or archived deployment without polling; see the **Deployment events** tab.

**Pause** suppresses scheduled triggers from that point on; sessions already running from a prior deployment run continue. Manual runs through the `run` endpoint are still allowed while paused. Pausing sets `paused_reason` to `{"type": "manual"}`; unpausing clears it.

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
client.beta.deployments.pause(deployment.id)
```

**Unpause** resumes the schedule from the next scheduled occurrence. Missed triggers are not backfilled.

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
client.beta.deployments.unpause(deployment.id)
```

**Archive**, unlike **pause**, is terminal: the schedule ends and the deployment cannot be modified.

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
client.beta.deployments.archive(deployment.id)
```

On [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#claude-managed-agents), a deployment keeps running after you revoke its creator’s Google Cloud access. To stop it, pause or archive it.

### Failure behavior

Session creation rate-limit responses are recorded immediately as a `session_rate_limited_error` run without retry; the schedule attempts again at the next scheduled occurrence. Rate limits on underlying API calls within a session are handled by the session itself.

If a deployment’s agent is archived, the same operation archives the deployment. If the agent is deleted, the next scheduled trigger detects the missing agent and archives the deployment. Neither records a deployment run. If the agent references an archived subagent, the next trigger records a failed run with `error.type: "agent_archived_error"` and pauses the deployment. Other unrecoverable session-creation errors, such as an archived environment or vault, behave the same way: the trigger records a failed run and pauses the deployment. The deployment’s `paused_reason.error.type` mirrors the failed run’s `error.type`.

If the deployment’s agent version, its advisor, or an agent that it lists uses a [retired model](../../20-Models/about-claude-model-deprecations.md), the next scheduled trigger fails. It records a run with `error.type: "unknown_error"` and pauses the deployment.

To move a deployment off an archived subagent or a retiring or retired model, follow these steps:

1.  For an archived subagent, [update the agent](../Endpoints/beta-agents-update.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. to remove or replace it. For a model, make the agent changes in [When a model is retired](managed-agents-migration.md#when-a-model-is-retired).
2.  Move the deployment to the agent’s latest version: [update the deployment](../Endpoints/beta-deployments-update.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. and pass the same agent ID again in `agent`. A deployment runs one version of its agent and keeps it even when the agent changes.
3.  If the deployment is paused, unpause it, as [Managing deployment lifecycle](#managing-deployment-lifecycle) describes.

If you use Claude Platform on AWS and the model is retired, complete steps 1 and 2. Until you do, the deployment stays active and each scheduled trigger records a `session_creation_rejected_error` run.

If the deployment [runs sessions with async tools](#run-sessions-with-async-tools) and a run’s session can’t use them, the run fails with `session_creation_rejected_error`. The deployment doesn’t pause. If its runs keep failing this way, [update the deployment](../Endpoints/beta-deployments-update.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. to turn async tools off.

## Trigger a manual run

To run a deployment outside its schedule, call the [`run` endpoint](../Endpoints/beta-deployments-run.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. This creates a session immediately and writes a deployment run with `trigger_context.type: "manual"`. This allows you to test a deployment before committing to the schedule.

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
run = client.beta.deployments.run(deployment.id)
```

## Availability

Cloud platform  
Cloud platform: Claude API

Availability requirements for Scheduled deployments are the same across all supported platforms.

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

[PreviousWorkflow runs](managed-agents-workflow-runs.md)[NextAmazon Bedrock (mantle)](../Guides/build-with-claude-claude-in-amazon-bedrock.md)
