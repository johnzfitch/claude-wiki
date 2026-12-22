---
title: "Session event stream - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/events-and-streaming"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:21Z"
tags: ["agents", "api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Sessions](managed-agents-sessions.md)

# Session event stream

Send events, stream responses, and interrupt or redirect your session while it runs.

Feature  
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

[Availability details](managed-agents-overview.md#feature-availability)[Details](managed-agents-overview.md#feature-availability)

Communication with Claude Managed Agents is event-based. You open a stream to follow a session, send events to direct it, and answer it when it pauses for input.

## Event types

Events flow in two directions: you send events to the agent, and the session sends events back to you.

- **Events you send:** `user.*` events start a session and steer it as it progresses. [`system.message`](#send-system-messages) events append system-level context.
- **Events you receive:** Session events, span events, and agent events report the session’s state and the agent’s progress.

These event type strings follow a `{domain}.{action}` naming convention. See [Event types](managed-agents-reference.md#event-types) in the reference for the full catalog.

[Webhook event types](managed-agents-webhooks.md#supported-event-types) are separate, and some of their names differ from the stream’s. For example, webhooks use `session.status_idled` rather than `session.status_idle`.

## Stream events

Stream events from the session to receive real-time updates as the agent works. A stream delivers only the events emitted after it opens, so open the stream before you send events to avoid a race condition.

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
# Open the stream first, then send the user message
with client.beta.sessions.events.stream(session.id) as stream:
    client.beta.sessions.events.send(
        session.id,
        events=[
            {
                "type": "user.message",
                "content": [{"type": "text", "text": "Summarize the repo README"}],
            },
        ],
    )

    for event in stream:
        match event.type:
            case "agent.message":
                for block in event.content:
                    if block.type == "text":
                        print(block.text, end="")
            case "session.status_idle":
                break
            case "session.error":
                error_message = event.error.message if event.error else "unknown"
                print(f"\n[Error: {error_message}]")
                break
```

The session reports errors through the `session.error` event. See [Event types](managed-agents-reference.md#event-types) for its fields.

The agent’s response text arrives as buffered `agent.message` events, each emitted only after the model request that produced it completes. To render the text while the model is still generating it, see [Preview responses with event deltas](managed-agents-event-deltas.md).

### Reconnect without missing events

To reconnect to an existing session without missing events, combine a new stream with the event history:

1.  Open a new stream.
2.  [List the full event history](#list-past-events) to seed a set of seen event IDs.
3.  Tail the live stream, skipping any events already returned by the history list.

In a session with [async tools](managed-agents-async-tools.md), also answer the calls in the history that still wait for your answer. See [how to reconnect with async tools](managed-agents-async-tools-manage.md#reconnect-to-a-session).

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
with client.beta.sessions.events.stream(session.id) as stream:
    # Stream is open and buffering. List history before tailing live.
    history = client.beta.sessions.events.list(session.id)
    seen_event_ids = {past_event.id for past_event in history}

    # Tail live events, skipping anything already seen
    for event in stream:
        if event.type == "event_start" or event.type == "event_delta":
            # Delta previews aren't enabled on this connection.
            continue
        if event.id in seen_event_ids:
            continue
        seen_event_ids.add(event.id)
        match event.type:
            case "agent.message":
                for block in event.content:
                    if block.type == "text":
                        print(block.text, end="")
            case "session.status_idle":
                break
```

## Send events

Send a `user.message` event to start or continue the agent’s work:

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
client.beta.sessions.events.send(
    session.id,
    events=[
        {
            "type": "user.message",
            "content": [
                {
                    "type": "text",
                    "text": "Analyze the performance of the sort function in utils.py",
                },
            ],
        },
    ],
)
```

Every event in the session’s history includes a `processed_at` timestamp, set when the event finishes processing. On events you send, `processed_at` is `None` while the event is still queued behind earlier events. The exceptions are `user.define_outcome`, `user.custom_tool_result`, and `user.tool_result`, which are processed on receipt and echoed back with `processed_at` already populated.

## Respond when the session goes idle

A `session.status_idle` event means the agent has stopped and is waiting for input. Its `stop_reason.type` says why:

| `stop_reason.type` | Why the session stopped | What to do |
|----|----|----|
| `end_turn` | The agent finished its turn, or [you interrupted it](#interrupt-the-agent). | [Send a `user.message`](#resume-an-idle-session) when you have more work for the agent. |
| `requires_action` | One or more tool calls need an answer from you, such as a custom tool call or a confirmation request. | [Answer each blocking tool call](#answer-tool-calls-that-pause-the-session). |
| `budget_reached` | The session’s tracked list cost reached its [budget](managed-agents-budgets.md). | [Change or remove the budget](managed-agents-budgets.md#resume-a-session-at-its-budget). |

No event you send resumes a session paused at its budget. The work that the budget paused resumes automatically when you change the budget to a value above the consumed list cost, or remove it. When the work resumes, the session emits a `workflow_run.status_running` event for each [workflow run that the budget paused](managed-agents-workflow-runs.md#budgets-and-limits). A run that an interrupt paused stays paused; see [Resume a session at its budget](managed-agents-budgets.md#resume-a-session-at-its-budget). See [When a session reaches its budget](managed-agents-budgets.md#when-a-session-reaches-its-budget) for the events that mark the pause and the events the session still accepts.

## Answer tool calls that pause the session

A session can pause when the agent calls a [custom tool](managed-agents-tools.md#custom-tools) or when a tool call needs your confirmation under a [permission policy](managed-agents-permission-policies.md). Both pauses follow the same sequence:

1.  The session emits the tool call as an `agent.custom_tool_use`, `agent.tool_use`, or `agent.mcp_tool_use` event.
2.  Check the call’s [`evaluated_permission` value](managed-agents-permission-policies.md#see-how-each-call-was-evaluated). If it’s `ask`, send a [`user.tool_confirmation` event](#confirm-a-tool-call). Once a custom tool call is allowed, run the tool and send a [`user.custom_tool_result` event](#return-a-custom-tool-result).
3.  Once you resolve every blocking call, the session continues.

If a call is still waiting when the session has nothing else to do, the session emits a `session.status_idle` event whose `stop_reason.type` is `requires_action`. Its `stop_reason.event_ids` lists the calls still waiting on you.

In a session with [async tools](managed-agents-async-tools.md), the agent can continue while a call waits for your answer. The idle event can come much later or never. Answer each call when its event arrives, as step 2 says. Several idle events can list the same call, so run each call only once.

In a multiagent session, the server cross-posts a subagent’s blocking events to the primary thread. See [Tool permissions and custom tools](managed-agents-session-threads.md#tool-permissions-and-custom-tools).

### Return a custom tool result

The `agent.custom_tool_use` event contains the tool’s name, input, and [`evaluated_permission` outcome](managed-agents-permission-policies.md#act-on-the-outcome-of-each-call). If the call is allowed, run the tool in your system. Then, send a `user.custom_tool_result` event, passing the event ID in the `custom_tool_use_id` parameter along with the result content.

Without waiting for `session.status_idle`, you can send the result for an allowed call as soon as the `agent.custom_tool_use` event arrives. Without async tools, the session still emits `session.status_idle` with a `requires_action` stop reason for the call, and your client can ignore it. The server accepts a second result for the same call, but that result has no effect.

When you [reconnect to a paused session](#reconnect-without-missing-events), `stop_reason.event_ids` on the latest `session.status_idle` event lists the calls to answer. A call that you already approved still shows `ask`, so check the session’s events for your confirmation before you send another. Skip a call if its [session thread](managed-agents-session-threads.md#session-thread-events) has terminated or already shows an `agent.tool_result` or `user.custom_tool_result` for it that you didn’t send.

In a session with async tools, the idle event’s list can be incomplete. See [how to reconnect with async tools](managed-agents-async-tools-manage.md#reconnect-to-a-session).

The following example handles each custom tool call by its `evaluated_permission`:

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
with client.beta.sessions.events.stream(session.id) as stream:
    for event in stream:
        match event.type:
            case "agent.custom_tool_use":
                match event.evaluated_permission:
                    case "allow":
                        client.beta.sessions.events.send(
                            session.id,
                            events=[
                                {
                                    "type": "user.custom_tool_result",
                                    "custom_tool_use_id": event.id,
                                    "content": [
                                        {
                                            "type": "text",
                                            "text": call_tool(event.name, event.input),
                                        }
                                    ],
                                },
                            ],
                        )
                    case "ask":
                        approved = approved_by_user(event.name, event.input)
                        client.beta.sessions.events.send(
                            session.id,
                            events=[
                                {
                                    "type": "user.tool_confirmation",
                                    "tool_use_id": event.id,
                                    "result": "allow" if approved else "deny",
                                },
                            ],
                        )
                        if approved:
                            client.beta.sessions.events.send(
                                session.id,
                                events=[
                                    {
                                        "type": "user.custom_tool_result",
                                        "custom_tool_use_id": event.id,
                                        "content": [
                                            {
                                                "type": "text",
                                                "text": call_tool(
                                                    event.name, event.input
                                                ),
                                            }
                                        ],
                                    },
                                ],
                            )
                # On deny, do nothing: the server answers the call itself.
            case "session.status_idle" if event.stop_reason.type != "requires_action":
                break
```

This example doesn’t handle dropped streams or restarts. If a call closes while someone is approving it, such as after an interrupt or another client’s denial, the example still runs the tool. It also doesn’t answer confirmations for built-in or MCP tools. For production in Python, TypeScript, or Go, consider the SDK’s [tool runners](managed-agents-self-hosted-sandboxes-reference.md#session-tool-runner), which reconnect for you. To reconnect in your own code, see [Reconnect without missing events](#reconnect-without-missing-events).

### Confirm a tool call

Send a `user.tool_confirmation` event, passing the event ID in the `tool_use_id` parameter. Set `result` to `"allow"` or `"deny"`. See [Respond to confirmation requests](managed-agents-permission-policies.md#respond-to-confirmation-requests) for which calls wait for a confirmation and how to explain a denial.

A custom tool call whose `evaluated_permission` is `ask` takes the same `user.tool_confirmation`. Once you allow it, run the tool and [return a custom tool result](#return-a-custom-tool-result).

The following example approves every pending call. Use it only in a session that has no custom tools and doesn’t run in a self-hosted sandbox.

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
with client.beta.sessions.events.stream(session.id) as stream:
    for event in stream:
        if event.type == "session.status_idle" and (stop_reason := event.stop_reason):
            match stop_reason.type:
                case "requires_action":
                    for event_id in stop_reason.event_ids:
                        client.beta.sessions.events.send(
                            session.id,
                            events=[
                                {
                                    "type": "user.tool_confirmation",
                                    "tool_use_id": event_id,
                                    "result": "allow",
                                },
                            ],
                        )
                case "end_turn":
                    break
```

The previous example approves each call after the session goes idle. If the agent has [workflow runs](managed-agents-workflow-runs.md) open or the session has async tools, a tool call can wait for your confirmation while the session stays `running`. Don’t wait for the idle event: when an `agent.tool_use`, `agent.mcp_tool_use`, or `agent.custom_tool_use` event arrives whose [`evaluated_permission` value](managed-agents-permission-policies.md#see-how-each-call-was-evaluated) is `ask`, answer it. For custom tool calls, see [Act on the outcome of each call](managed-agents-permission-policies.md#act-on-the-outcome-of-each-call).

## Resume an idle session

Sessions persist between interactions. To resume a session, send a `user.message` event to it as usual:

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
# Resume a previously created session by sending it a new user.message event.
# In production, pass the stored ID of the session you want to resume.
client.beta.sessions.events.send(
    session.id,
    events=[
        {
            "type": "user.message",
            "content": [
                {
                    "type": "text",
                    "text": "Now run the tests against the changes you made earlier.",
                },
            ],
        },
    ],
)
```

A session keeps its conversation history until you delete the session. When a session goes idle, Claude Managed Agents checkpoints its sandbox. The checkpoint preserves the full sandbox state, including the filesystem, installed packages, and any files the agent created.



Sandbox state is preserved for only 30 days after the sandbox is created, and activity does not extend this window. After 30 days the sandbox state (files, installed tools, and so on) is unrecoverable, and a resumed session starts from a fresh sandbox. If your workflow depends on sandbox contents, have the agent write important artifacts to [outputs](managed-agents-define-outcomes.md#retrieving-deliverables) before the window ends.

## Interrupt the agent

Send a `user.interrupt` event to stop the agent while it runs, then follow up with a `user.message` event to redirect it:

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
# Agent is currently analyzing a file...
# Interrupt with a new direction:
client.beta.sessions.events.send(
    session.id,
    events=[
        {"type": "user.interrupt"},
        {
            "type": "user.message",
            "content": [
                {
                    "type": "text",
                    "text": "Instead, focus on fixing the bug in line 42.",
                },
            ],
        },
    ],
)
```

The call returns as soon as the events are queued. The interrupt then takes effect in this order:

1.  The agent applies the interrupt. Until then, the interrupt’s `processed_at` stays `None` and the session stays `running`. A model response in progress stops immediately, but the interrupt can take longer to apply while tool calls are running.
2.  The `user.interrupt` event appears on the stream, and the interrupted turn ends with a `session.status_idle` event.
3.  The agent starts its next turn with the `user.message` you sent after the interrupt.

The idle event’s `stop_reason.type` is `end_turn`, the same value as a turn that completes on its own. If workflow runs are open, the interrupt ends none of them. A run that’s running can keep the session `running`, so the `session.status_idle` event in step 2 might not arrive. See [Interrupt a session with runs open](managed-agents-workflow-runs.md#interrupt-a-session-with-runs-open).

In a session with async tools, the agent calls its tools from scripts that it writes. The interrupt also ends the unfinished scripts on the threads that it reaches and closes their calls. See [how an interrupt works with async tools](managed-agents-async-tools-manage.md#interrupt-the-agent).

## List past events

Retrieve the full event history for a session:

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
events = client.beta.sessions.events.list(session.id)
for event in events.data:
    print(f"[{event.type}] {event.processed_at}")
```

Pass a `types` filter to return only specific event types:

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
events = client.beta.sessions.events.list(
    session.id,
    types=["agent.tool_use", "agent.tool_result"],
)
for event in events.data:
    print(f"[{event.type}] {event.processed_at}")
```

## Send system messages

On a [supported model](#supported-models), send a `system.message` event to give the agent privileged system-level context. The context applies to the accompanying turn and all subsequent turns. Use it when the agent needs updated system-level guidance mid-session, for example a different persona, revised constraints, or context fetched at runtime.

The event’s `content` accepts 1–1,000 text items. The server appends the content to the session’s system context as a `role: "system"` turn. It doesn’t replace the top-level system prompt, which the `system` field on the agent definition sets.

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
client.beta.sessions.events.send(
    session.id,
    events=[
        {
            "type": "system.message",
            "content": [
                {
                    "type": "text",
                    "text": "The user's current timezone is America/New_York.",
                },
            ],
        },
    ],
)
```

### Supported models

To check whether your model supports `system.message`, see the Managed Agents row in [Availability of mid-conversation system messages](../Guides/build-with-claude-mid-conversation-system-messages.md#feature-availability).

If the agent’s primary model does not support mid-conversation system injection, the API rejects the event with a `model_does_not_support_mid_conversation_system` validation error. The API does not check subagent models, because `system.message` lands on the primary thread only.

### System messages while a tool call is pending

While the session is idle with a `requires_action` stop reason, a `system.message` must trail a tool result event in the same request. If you send it on its own or with a `user.message`, the API rejects it until you resolve the pending tool events. In this state, a session with async tools can accept a `user.message` with a `system.message` after it. See [Send a message while calls are open](managed-agents-async-tools-manage.md#send-a-message-while-calls-are-open).

## Next steps



[Preview responses with event deltas](managed-agents-event-deltas.md)

Render the agent’s response text while the model is still generating it.



[Inspect sessions and track usage](managed-agents-session-observability.md)

Inspect a session in the Claude Console and read its token usage and list cost.



[Subscribe to webhooks](managed-agents-webhooks.md)

Get notified when major events occur without polling.



[Event types](managed-agents-reference.md#event-types)

Look up every event type a session can send or receive.

[PreviousSession operations](managed-agents-session-operations.md)[NextStreaming deltas](managed-agents-event-deltas.md)
