---
title: "Monitor and troubleshoot self-hosted workers - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes-operations"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:01Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Environments](managed-agents-environments.md)
4.  [Self-hosted sandboxes](managed-agents-self-hosted-sandboxes.md)

# Monitor and troubleshoot self-hosted workers

Read queue depth, stop sessions and workers without losing work, and fix common self-hosted sandbox failures.

Feature  
- [Self-hosted sandboxes](managed-agents-self-hosted-sandboxes.md)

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

[Availability details](managed-agents-self-hosted-sandboxes.md#feature-availability)[Details](managed-agents-self-hosted-sandboxes.md#feature-availability)

The queue statistics and stop calls on this page run from your monitoring or operations tooling, authenticated with your organization API key. The worker helpers handle the claim and keep-alive loop, so you don’t call those endpoints directly.

For the credentials that replace the organization API key and the environment key on a cloud platform, see [Worker authentication on cloud platforms](managed-agents-self-hosted-sandboxes.md#worker-authentication-on-cloud-platforms).



The queue statistics and stop endpoints accept either your organization API key or the environment key. Call them from outside the worker host with your organization API key. Setting `ANTHROPIC_API_KEY` on the worker host exposes an organization-scoped credential to agent tool calls.

## Read queue depth

`client.beta.environments.work.stats()` returns the queue state for an environment:

| Field | Meaning | Use it to |
|----|----|----|
| `depth` | Items waiting to be claimed. | Scale your worker fleet or alert on backlog. |
| `pending` | Items claimed by a worker but not yet acknowledged. The worker helpers acknowledge each item before processing it, so this stays near zero in normal operation. | Detect a worker that stalled between claiming and acknowledging: alert on a sustained non-zero value. |
| `oldest_queued_at` | Timestamp of the oldest item still in the queue, either waiting to be claimed or claimed but not yet acknowledged. `None` when there is no such item. | See how long the oldest item has waited. |
| `workers_polling` | Workers that have polled in the last 30 seconds. | Alert on liveness. |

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
import os

import anthropic

client = anthropic.Anthropic()

stats = client.beta.environments.work.stats(os.environ["ANTHROPIC_ENVIRONMENT_ID"])
print(f"depth={stats.depth} pending={stats.pending}")
```

```python
{
  "type": "work_queue_stats",
  "depth": 0,
  "pending": 0,
  "oldest_queued_at": null,
  "workers_polling": 0
}
```



## Stop a session gracefully

Use `client.beta.environments.work.stop()` to ask the worker handling a specific session to shut it down.

By default, the work item moves to `stopping`. The worker detects this on its next lease heartbeat, cancels the session’s in-flight tool calls, and confirms the shutdown. The work item then becomes `stopped`. A Python SDK worker can’t cancel a synchronous custom tool (one defined with `@beta_tool`). It first waits up to 150 seconds in total for such calls to finish. Then, it leaves any unfinished tool running and posts an error result for its call.

Pass `force=True` to mark the work item `stopped` immediately instead of waiting for the worker’s confirmation. A forced stop doesn’t end an in-flight tool call any sooner, because the worker still detects the stop on its next heartbeat.

Because these calls run from your operations tooling rather than the worker host, `ANTHROPIC_WORK_ID` isn’t set automatically. Set it to the target work item’s ID before running the following examples. To find a work item’s ID, call [List Work Items](../Endpoints/beta-environments-work-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. with the environment key, sent as `Authorization: Bearer $ANTHROPIC_ENVIRONMENT_KEY`. That endpoint rejects your organization API key.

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
import os

import anthropic

client = anthropic.Anthropic()

work = client.beta.environments.work.stop(
    os.environ["ANTHROPIC_WORK_ID"],
    environment_id=os.environ["ANTHROPIC_ENVIRONMENT_ID"],
)
print(work.state)
```

## Stop workers gracefully

A worker that is canceled while a session runs shuts that session down before it exits, as it does when you [stop a session](#stop-a-session-gracefully). If the session has [memory stores](managed-agents-self-hosted-sandboxes-memory.md) attached, the worker still uploads new and changed files and removes the store directories. It sends no deletions, so a memory that the agent deleted stays in the store unless an earlier sync already deleted it from the store.

A killed process runs no teardown. To stop a worker cleanly:

1.  **Make sure SIGTERM and SIGINT cancel the worker.** How depends on the worker:

    | Worker | What to do |
    |----|----|
    | `ant` CLI | Nothing. The CLI handles both signals itself: it cancels any in-flight tool call, posts its error result, and marks the work item `stopped`. |
    | SDK worker that is its own process | `EnvironmentWorker` installs no signal handlers. Cancel the worker from a signal handler, as the standalone worker examples do. |
    | SDK worker inside a webhook server | Cancel the worker from the server’s own shutdown hook, as the webhook examples do. The worker must not take over the server’s signals. |

2.  **Stop the worker with SIGTERM, and give it time to finish before any hard kill.** The worker needs time to end an in-flight tool call and to upload changed files to a memory store. Docker sends SIGKILL 10 seconds after the stop signal by default. Raise that limit with `--stop-timeout 210` on `docker run`, or set your orchestrator’s termination grace period to the same number of seconds.

If a worker is killed before its teardown runs, any memory edits that had not synced are lost. On a long-lived host, also remove the leftover store directory under `/mnt/memory/` before the next session that attaches that store. A sandbox that serves one session and is then discarded needs no cleanup.

## Troubleshooting

### The worker doesn’t connect

If `workers_polling` stays at 0, check each case that applies to your worker:

- **A worker with an environment key:** Confirm that `ANTHROPIC_ENVIRONMENT_KEY` and `ANTHROPIC_ENVIRONMENT_ID` are set on the worker host.
- **A worker that you wrote:** Confirm that it sends the `Anthropic-Worker-ID` header when it [polls for work](../Endpoints/beta-environments-work-poll.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. The count includes only workers that send this header.

### A session stays queued

No worker is claiming work. A queued session waits rather than failing. Check `workers_polling` and `depth` in [Read queue depth](#read-queue-depth).

### Memory stores fail to mount or sync

Where a memory store failure shows up depends on its kind:

- **A mount failure:** If the worker cannot mount a memory store when it claims a session, it writes the failure to its log and fails the work item. The session emits no error event and stays idle.
- **A sync failure:** The worker writes the failure to its log and doesn’t report it to the session.
- **A refused write to a read-only store:** The agent gets a tool error. See [Read-only stores and conflicts](managed-agents-self-hosted-sandboxes-memory.md#read-only-stores-and-conflicts).

| Symptom | Cause | Fix |
|----|----|----|
| The worker log contains `the work item carried no sessions token` (in Go, the `ErrSessionMemoryNoToken` error) and the work item fails. | The work item’s per-session `secret` did not reach the worker. Either your code did not forward it, or memory stores on self-hosted sandboxes are not enabled for your organization. | [Forward the work item’s secret](managed-agents-self-hosted-sandboxes-per-session.md#forward-the-work-items-secret). If the worker polls and runs sessions in one process and still logs this, contact support. |
| The worker log contains `something already exists at the memory store's path`. | Another session on the same filesystem is using that path. Or a previous session’s worker was killed before its teardown ran, so the directory stayed behind. | Check whether a worker still runs a session that uses that path. If one does, do not remove the directory: the worker removes it when it finishes with the session. If none does, remove the directory that the log line names. Edits in it that had not synced are lost. To run two such sessions at once, see [Isolate sessions that share a store](managed-agents-self-hosted-sandboxes-memory.md#isolate-sessions-that-share-a-store). |
| The worker log contains `cannot create the memory store's folder` and `the worker host must make this mount path writable`. | The user the worker runs as cannot create directories under `/mnt/memory`. | Create `/mnt/memory` and `chown` it to that user. See [Prepare the host](managed-agents-self-hosted-sandboxes-memory.md#prepare-the-host). On macOS, follow [Prepare a macOS host](managed-agents-self-hosted-sandboxes-memory.md#prepare-a-macos-host) instead. |
| The session sits `idle` with a `requires_action` stop reason and no error event shortly after a worker claimed it. | The worker failed the work item because it could not mount a memory store, for one of the preceding reasons. | Fix the cause on the host, then send a [`user.interrupt`](managed-agents-events-and-streaming.md#interrupt-the-agent) event. The session’s work is queued again, and the next worker that claims it retries the mount. |

### A custom tool call never returns

If the session sits `idle` with a `requires_action` stop reason, the call needs your [tool confirmation](managed-agents-permission-policies.md#respond-to-confirmation-requests), or no worker or client serves that tool. See [Serve a custom tool](managed-agents-self-hosted-sandboxes-custom-tools.md#serve-a-custom-tool).

### A wrapped MCP tool call hangs

Without a timeout on the MCP client, a hung call to a [wrapped MCP server](managed-agents-self-hosted-sandboxes-custom-tools.md#wrap-an-mcp-server-as-custom-tools) becomes an error tool result only when a backstop fires:

| SDK        | Backstop                              | Fires after    |
|------------|---------------------------------------|----------------|
| Python     | The worker’s tool call limit          | 325 seconds    |
| TypeScript | The MCP SDK’s default request timeout | About a minute |
| Go         | The worker’s tool call limit          | 325 seconds    |

[PreviousCustom tools and MCP servers](managed-agents-self-hosted-sandboxes-custom-tools.md)[NextWorker reference](managed-agents-self-hosted-sandboxes-reference.md)
