---
title: "Script and thread rules for async tools - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/async-tools-rules"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:26:59Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Async tools](managed-agents-async-tools.md)

# Script and thread rules for async tools

Look up how scripts, shell commands, thread status, closed calls, and stops work in a session with async tools.

This page lists the rules for scripts, their calls, and threads in a session with [async tools](managed-agents-async-tools.md). For what “open,” “stop,” and “waits on you” mean, see the [async tools terms](managed-agents-async-tools.md#terms).

## How scripts run

The following rules apply to scripts and their calls:

- A script reaches files, the network, and credentials only through calls.
- If the agent calls one of its tools outside a script, the call doesn’t run and has no event, and the agent gets an error. The same holds when the agent or a script calls a tool that the session doesn’t have, such as a tool that you removed. A call to a tool of an [MCP server that the API couldn’t use](managed-agents-mcp-connector.md#handle-connection-and-authentication-failures) fails too, but it can have events.
- The agent waits after each response that only starts scripts or that uses no tool. The wait ends when a script gives output, a script ends, or a message arrives. It can also end when a call becomes an [MCP Task](managed-agents-async-tools-features.md#mcp-tasks).
- A message can come from you or from inside the session. A message from inside is a subagent’s reply, a follow-up from the primary thread, or the notice that a workflow run ended.
- The agent continues immediately if a response that starts scripts is cut off or a script fails to start.
- Async tools don’t change the value of any limit, except the time limit for a call that becomes an [MCP Task](managed-agents-async-tools-features.md#mcp-tasks). The limits on a script’s output and on its calls’ results count over the script’s whole life.
- Calls keep their time limits: about 5 minutes for `bash` and about 4 minutes for an MCP tool (about 5 if the MCP server keeps streaming its response). In the latest version of the SDK, the limit is 325 seconds for other tools that [`EnvironmentWorker`](managed-agents-self-hosted-sandboxes-reference.md#environment-worker) or the session tool runner runs. A custom tool call that your code answers without either helper has no time limit of its own.
- The server can delay a call while other calls run or wait on you. It can also delay one while the agent responds, lists the thread’s scripts, or ends one of them.
- The server can pause scripts while the agent has a lot of unread output.
- The server limits the memory that a thread’s open scripts use together. Each script, its data, and its open calls count toward the limit. The limit can be lower while other threads or sessions use a lot of memory. Past the limit, the server ends one or more of the scripts and [closes their open calls](#if-the-server-closes-a-call), and the agent gets an error. A script that ends might not be the one that passed the limit.
- At a rate limit on your organization’s sessions, the server retries a script’s call later. The thread does nothing else until then.

## Shell commands

Calls can run at the same time, even when they change the same files. The API doesn’t guarantee that any two calls overlap.

In a [cloud environment](managed-agents-cloud-sandboxes-reference.md), all the scripts of a thread share the thread’s shell:

- **Order:** The server can delay a `bash` call until the thread’s running `bash` call ends, even when a different script made that call. A call that waits for your confirmation doesn’t hold the shell, so later calls can run first.
- **Shared state:** The working directory and environment variables can carry over from one call to the next, even across scripts. The shell can restart at any time, so don’t rely on them.
- **Background processes:** A process that a call leaves in the background doesn’t keep the thread `running`, and it can outlive the call’s timeout or an interrupt. It can stop when the sandbox gets no calls for a few minutes, even while a script is open.
- **Scripts that the agent ends:** The server also ends the script’s running command and the background processes that the command started. The command can’t clean up, so it can leave locks or partly written files. The same occurs when the server ends a script at the [memory limit](#how-scripts-run).

In a [self-hosted sandbox](managed-agents-self-hosted-sandboxes.md), several `bash` calls can be open at the same time, and the worker determines which shell runs each one.

## When the session goes idle

Async tools add no status, stop reason, or event type. They change the points at which a thread’s status changes. The session goes idle only when no thread is `running`.

| Thread status | When |
|----|----|
| Stays `running` | The agent responds, a script computes, or the server runs a call. This holds even when another call waits on you. |
| Goes idle with `requires_action` | A call waits on you, and nothing else can continue without an answer. The `stop_reason.event_ids` array names every call that waits on you at that moment. |
| Goes from `requires_action` to `running` | You answer the last call that waits on you. Other input can do this sooner. |
| Goes idle with `end_turn` | The agent waits with no script open and nothing left to read, or you interrupt it. |
| Goes idle after a stop, such as the budget | See [How a thread goes idle after a stop](#how-a-thread-goes-idle-after-a-stop). |

An answer can move a thread from `requires_action` to `running` even while other calls wait on you. So can an accepted message, a message from inside the session, or an update that [removes a waiting call’s tool](#if-the-server-closes-a-call). The thread can go idle again with no response from the agent.

A turn can span several messages. Unless a stop ends it, a turn lasts until no script is open. Until the turn ends, a message that the agent reads continues it, so the limits on a turn keep counting across messages.

## If the server closes a call

The server closes a call by writing a result with `is_error` set to `true`. The type of the result event depends on the call:

| Call                                    | Result event              |
|-----------------------------------------|---------------------------|
| Call to one of the agent’s custom tools | `user.custom_tool_result` |
| MCP tool call                           | `agent.mcp_tool_result`   |
| Built-in tool call                      | `agent.tool_result`       |

The server closes a script’s open calls when it ends the script, even calls that wait on you. It ends a script in cases such as these:

- You interrupt the agent.
- The agent ends the script.
- The server can’t resume the script.
- The thread’s open scripts pass their [memory limit](#how-scripts-run).
- The session is at its budget, and one of the [rules at the cap](managed-agents-async-tools-features.md#session-budgets) ends the script.
- An [error ends the scripts](#if-an-error-ends-the-scripts), or a stop other than the budget [fails the thread of a workflow run](managed-agents-async-tools-features.md#subagents-workflow-runs-and-advisors).

On the primary thread, you can [update the agent’s tools](managed-agents-session-operations.md#updating-the-agent-configuration) and remove the tool of a call that waits on you. The server then closes the call, and its script gets the error and continues, so the session can go `running` with no event from you. The close can wait until the thread next runs, such as after your next `user.message`. A confirmation doesn’t allow the call in the meantime.

An answer for a closed call has no effect on the call. The thread can still go `running` and then idle again.

In a self-hosted sandbox, a worker can still run a call that the server closed, such as when it next claims the session. Don’t rely on a closed call to prevent an action there.

## If a turn stops while scripts are open

After most stops, the agent’s scripts stay open. They continue with no time limit, and the thread stays `running` while they work, so runtime accrues. To end them, [interrupt the agent](managed-agents-async-tools-manage.md#interrupt-the-agent). At the budget, the server [ends some scripts itself](managed-agents-async-tools-features.md#session-budgets).

The following table shows what each stop does on the primary thread. An `exhausted` error is a `session.error` event whose `retry_status` has the type `exhausted`. [Some of these errors end the scripts](#if-an-error-ends-the-scripts) and aren’t stops.

| Stop | New calls | Your next message |
|----|----|----|
| The budget | Fail | Gets a 400 error |
| A refusal | Fail | Leaves scripts open |
| `billing_error` | Can run | Leaves scripts open |
| The tool use limit or the compaction limit | Can run | Leaves scripts open |
| Another `exhausted` error from a model request | Can run | Leaves scripts open |
| Another `exhausted` error from outside a model request | Can run | Ends scripts |

The following rules also apply after a stop:

- **The tool use limit and the compaction limit:** Their errors are `tool_use_limit_reached_error` and `compaction_limit_reached_error`.
- **New calls that fail:** They have no event. After a refusal, they fail until the agent gives a response that isn’t a refusal.
- **New calls after a `billing_error`:** The `auto` [permission policy](managed-agents-permission-policies.md) can deny a call because of the error.
- **A message that leaves scripts open:** The agent can read it before the scripts end.
- **A message at the budget:** One that the API accepted just before the cap waits at least until you raise or remove the budget.
- **A message while the workspace doesn’t allow the session’s inference geography:** The API [rejects the message](managed-agents-async-tools-errors.md#while-you-send-a-message).
- **A message that ends scripts:** It does so only if it comes before the thread goes idle. A script that waits only on you stays open. This rule doesn’t apply to an error that comes [as a thread starts to run again](#if-an-error-comes-as-a-thread-starts-to-run-again).
- **A subagent’s thread:** After any stop but the budget, the next message to that thread ends scripts. The conditions for a message that ends scripts apply here too.
- **A workflow run’s thread:** See the [rules for a run’s thread](managed-agents-async-tools-features.md#subagents-workflow-runs-and-advisors).

### How a thread goes idle after a stop

If no message comes, the thread goes idle once each script has ended or needs an answer. An exception is an error that comes [as a thread starts to run again](#if-an-error-comes-as-a-thread-starts-to-run-again).

If no script is open, the idle event has the stop’s own reason, such as `budget_reached` or `retries_exhausted`. After a refusal, it can have `end_turn`, and `stop_details` then reports the refusal only if the refusal gave a category or an explanation. If a call waits on you, the event has `requires_action` instead:

- **At the budget:** After your answer, the script continues or the [server ends it](managed-agents-async-tools-features.md#session-budgets). `budget_reached` follows once no script is open.
- **At any other stop:** No later idle event has the stop’s own reason, and a subagent’s thread doesn’t terminate. The agent can continue after your answer or message.

After a stop other than the budget, the server can still pause scripts because the agent has a lot of unread output. Unless a call waits on you, the primary thread then stays `running` until you send a message or an interrupt. If you send neither for a few hours, the server sends a `session.error` event and the thread goes idle with `retries_exhausted`. On a subagent’s thread, the server ends the paused scripts instead. It does the same on the primary thread after the stop at which a [message ends scripts](#if-a-turn-stops-while-scripts-are-open). For paused scripts at the budget, see [Session budgets with async tools](managed-agents-async-tools-features.md#session-budgets).

Only an idle event reports a refusal, so nothing reports it while a script works. If the agent reads a message first, no event reports the refusal.

After a refusal, the `requires_action` idle event reports the refusal in `stop_details`, even when the refusal gave no category or explanation. Later idle events can repeat it until the next model request, so don’t count each one as a new refusal.

### If an error comes as a thread starts to run again

On the primary thread, a [message ends scripts](#if-a-turn-stops-while-scripts-are-open) at one kind of stop, the last in the table of stops. That kind of stop can also come while the server starts to run any thread again. That can be right after your answer or message. The thread then goes idle in one of these ways:

- **At `requires_action` with a call that still waits on you:** The idle event has `requires_action` again, and the scripts stay open. The message or answer that you sent stays unread until the thread gets its next input.
- **After you answer the last call that waits on you or after the server resumes its work on a `running` thread:** The idle event has `retries_exhausted`, even though scripts are open. The server ends all of them when the thread next runs, even those that wait on you.

## If an error ends the scripts

Some errors aren’t stops. At errors such as these, the server ends the thread’s scripts and closes their calls:

- A `session.error` event that ends the turn because of a safety check by Anthropic
- An `exhausted` error that occurs because the thread isn’t allowed to run or to use its model
- On a subagent’s thread, an `exhausted` error that occurs because the Messages API can’t accept an image, a document, a URL, or a file

On the primary thread, an error about an image, a document, a URL, or a file is a stop. So are the [two causes of `model_request_failed_error`](managed-agents-async-tools-errors.md#while-the-session-runs) that the errors page lists, because each is an `exhausted` error from a model request.

[PreviousUse with other features](managed-agents-async-tools-features.md)[NextErrors in sessions with async tools](managed-agents-async-tools-errors.md)
