---
title: "Async tools in Claude Managed Agents"
source_url: https://platform.claude.com/docs/en/managed-agents/async-tools
description: "Let the agent keep working and respond to your messages while its tool calls run."
updated: 2026-12-18
---

# Async tools in Claude Managed Agents

Suppose your agent starts a deploy that takes several minutes, and you want it to draft the release note in the meantime. By default, the agent can’t answer you or do anything else until the deploy ends.

With async tools, the agent can keep working and respond to your messages while its tool calls run. You turn async tools on for one session when you create it. If your agent’s tool calls are all short, a session without async tools is simpler. If you run your own tool loop, see [async tools on the Messages API](../agents-and-tools/tool-use/async-tools.md) instead.

Your client has to answer each tool call that waits on you when its event arrives. You might need to [update an existing client](async-tools-run.md#update-an-existing-client). Read [Use async tools safely](async-tools-safety.md) before you build. That matters most if a tool takes a risky step, such as a deploy or a payment.

## How async tools work

An ordinary tool call holds up the agent until the result arrives. With async tools, a script waits for the result instead, so the conversation goes on while the tool runs.

*[Image: The agent starts a script that calls a slow tool, and keeps answering your app until the script gives its output.]*

A sequence diagram. Your app gives the agent a task. The agent starts a script, and the script calls a slow tool that runs for minutes. Meanwhile, the conversation goes on: your app sends another message, and the agent replies. Then the tool returns its result to the script, the script gives its output to the agent, and the agent answers your app.

In a session with async tools, the agent can’t call its built-in, MCP, and custom tools directly. It writes short **scripts** that call them, and Anthropic’s servers run the scripts. A tool’s result goes to the script that made the call, and the agent reads the script’s output. Calls to all three kinds of tool can run while the agent continues.

The agent waits until a script gives output, a script ends, or a message arrives. It can then respond, start more scripts, or wait again. Each call keeps its [time limit](async-tools-rules.md#how-scripts-run), except for calls that run as [MCP Tasks](async-tools-features.md#mcp-tasks).

A call that runs emits the same types of events as in any other session, and no event shows a script or its output. The order changes, because events from the agent’s other work can come between a call and its result.

### Terms

The async tools pages use these terms for the state of the work:

* A call **waits on you** while it needs a confirmation or a result from your application or, in a [self-hosted sandbox](self-hosted-sandboxes.md), from your worker.
* A call is **open** until it has a result.
* A script is **open** until the server ends it or until its code has completed and none of its calls is open.
* A **stop** halts the agent and usually leaves its scripts open. The budget, a refusal, and many errors cause a stop.

## Choose your path

* [Run a session with async tools](async-tools-run.md): You want to turn async tools on and answer tool calls, in a new client or an existing one.
* [Build a client for async tools](async-tools-tutorial.md): You want to learn by building one complete program.
* [Use async tools safely](async-tools-safety.md): Your agent takes a risky step, or you rely on approvals.
* [Manage a session with async tools](async-tools-manage.md): Your client works, and you want to send a message while calls run, end work early, or reconnect.
* [Async tools with other session features](async-tools-features.md): You use another feature, such as subagents, outcomes, or scheduled deployments.
* [Script and thread rules for async tools](async-tools-rules.md): You need an exact rule, such as a call’s time limit, when a thread goes idle, or what happens to scripts when the agent stops.
* [Errors in sessions with async tools](async-tools-errors.md): A request failed, or the session reported an error.

## Availability

Async tools in Claude Managed Agents are in beta on select models.

### API support

* **[Managed Agents](overview.md)**: Set `async_tools` to `{"type": "enabled"}` when you create the session.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta | [Claude Fable 5.2](../models/fable-5-2/overview.md), [Claude Mythos 5.2](../models/mythos-5-2/overview.md), [Claude Fable 5.1](../models/fable-5-1/overview.md), [Claude Mythos 5.1](../models/mythos-5-1/overview.md), [Claude Fable 5](../models/fable-5/overview.md), [Claude Mythos 5](../models/mythos-5/overview.md), [Claude Opus 5.6](../models/opus-5-6/overview.md), [Claude Opus 5.5](../models/opus-5-5/overview.md), [Claude Opus 5](../models/opus-5/overview.md), [Claude Opus 4.8](../models/opus-4-8/overview.md), [Claude Sonnet 5.6](../models/sonnet-5-6/overview.md), [Claude Sonnet 5.5](../models/sonnet-5-5/overview.md), [Claude Sonnet 5](../models/sonnet-5/overview.md), [Claude Haiku 5.5](../models/haiku-5-5/overview.md) |

#### [Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Managed Agents](overview.md) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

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
