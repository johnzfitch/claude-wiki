---
title: "Async tools"
source_url: https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools
description: "Answer a slow tool call on the Messages API right away, let Claude keep working, and send the tool's result when it's ready."
updated: 2026-12-18
---

# Async tools

Your coding agent starts a long test run, and a moment later the user asks a quick question. Claude can’t answer or do other work until the tests finish, so the user stares at a spinner for minutes.

With async tools on the Messages API, your application answers the slow call right away, and Claude keeps working. You send the tool’s result when it’s ready. While the tool runs, Claude can call your other tools, tell the user what’s happening, and answer the user’s next message. See [Show Claude’s text to the user](manage-async-tool-calls.md#show-claudes-text-to-the-user).

Async tools are for [custom tools](define-tools.md) that take minutes, such as a test run, a build, or a job on another system. Without async tools, Claude gets no results until the slow tool returns, not even from quicker tools that it called at the same time. For a tool that returns in seconds, an ordinary result is simpler because sending the result later usually costs another request and a response.

To have Anthropic run the tool loop for you, see [Async tools in Claude Managed Agents](../../managed-agents/async-tools.md).

Read [Handle async tool output safely](handle-async-tool-output-safely.md) before you build. That matters most if a tool takes a risky step, such as a deploy or a payment.

## How async tools work

An ordinary tool call gets one result, and the conversation stops until that result arrives. An async call gets more than one result, so the conversation goes on while the tool runs.

*[Image: Claude calls a slow tool, your app reports that it's running, and the conversation goes on until the outcome arrives.]*

A sequence between a slow tool, your app, and Claude, in this order. Claude calls the slow tool with a tool_use block. Your app starts the work, which runs for minutes, and sends Claude a tool_result block that says the call is still running. The conversation goes on: Claude can make other calls and reply to the user, and then it waits or ends its turn. When the tool returns its output, your app sends the outcome in another tool_result block, and Claude answers.

When Claude has nothing else to do or say until a result arrives, it calls the [wait tool](make-tool-calls-async.md#declare-the-wait-tool), which your application declares and answers. Claude can also end its turn, for example, to answer the user. Either way, the slow tool’s call keeps running until its outcome arrives in a later message.

The API keeps no connection open during a wait, measures no timeout, and doesn’t report which calls are running. It reads a call’s state only from the conversation. Your application runs the work, keeps track of the running calls, does the waiting, and sends each result when it’s ready.

### Terms

Results differ in two ways: when you send them and whether they end the call. The pages about async tools use these terms:

* The **first result** of a call is the one in the `user` message right after the call. A **late result** is any later result for the same call.
* A **running result** is a `tool_result` block with `status: "running"`, and it leaves the call open. A **final result** is any other `tool_result` block, and it ends the call.
* An **async call** is a call whose first result is a running result. It’s **running** until its final result is in `messages`.
* A **progress update** is a late result that is a running result.

## Choose your path

* [Make tool calls async](make-tool-calls-async.md): You have a tool loop and want a slow tool’s calls to run async.
* [Build an async tool loop](async-tool-loop.md): You want to learn by building one complete program.
* [Handle async tool output safely](handle-async-tool-output-safely.md): Your tools return text from outside your control, or take a risky step.
* [Manage async tool calls](manage-async-tool-calls.md): Your loop works, and you want to send progress updates, show Claude’s text to the user, or end a call early.
* [Async tools with other features](async-tools-with-other-features.md): You use another feature, such as prompt caching, compaction, or message threads, and want to check how it works with async tools.
* [Async tool errors](async-tool-errors.md): A request that uses async tools returned a 400 error.

## Availability

Async tools are available on select models and eligible for zero data retention.

### API support

* **[Messages API](../../build-with-claude/working-with-messages.md)**: Answer a tool call with a `tool_result` block whose `status` is `"running"` and declare the wait tool in `tools`.

#### Claude API, [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md), [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md), [Microsoft Foundry (hosted on Anthropic)](../../build-with-claude/claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../../build-with-claude/working-with-messages.md) | Available | [Claude Fable 5.2](../../models/fable-5-2/overview.md), [Claude Mythos 5.2](../../models/mythos-5-2/overview.md), [Claude Fable 5.1](../../models/fable-5-1/overview.md), [Claude Mythos 5.1](../../models/mythos-5-1/overview.md), [Claude Fable 5](../../models/fable-5/overview.md), [Claude Mythos 5](../../models/mythos-5/overview.md), [Claude Opus 5.6](../../models/opus-5-6/overview.md), [Claude Opus 5.5](../../models/opus-5-5/overview.md), [Claude Opus 5](../../models/opus-5/overview.md), [Claude Opus 4.8](../../models/opus-4-8/overview.md), [Claude Sonnet 5.6](../../models/sonnet-5-6/overview.md), [Claude Sonnet 5.5](../../models/sonnet-5-5/overview.md), [Claude Sonnet 5](../../models/sonnet-5/overview.md), [Claude Haiku 5.5](../../models/haiku-5-5/overview.md) |

#### [Amazon Bedrock](../../build-with-claude/claude-in-amazon-bedrock.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../../build-with-claude/working-with-messages.md) | Available | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../../build-with-claude/working-with-messages.md) | Available<sup>1</sup> | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

1. Through InvokeModel only (not Converse). Not available in AWS GovCloud.

#### [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../../build-with-claude/working-with-messages.md) | Available | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](../../build-with-claude/claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../../build-with-claude/working-with-messages.md) | Available | Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

On the Claude API, to check a model in code before you send a request, read its `capabilities.async_tools.supported` value from the Models API. [Using the Models API](../../models/overview.md#using-the-models-api) describes the field.

### Data handling

[Data handling overview](../../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Eligible (restrictions apply to [Covered Models](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements)) | Not eligible |
| Details | Without a message thread, async tools add no storage of their own. On a message thread, which isn’t ZDR eligible, the thread’s own retention applies to the whole conversation, running calls included. | — |

Applicable endpoints:

* `/v1/messages` with the wait tool or `status: "running"` tool results
