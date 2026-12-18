---
title: "Async tools - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:27:34Z"
tags: ["api"]
---

2.  [Tool use](agents-and-tools-tool-use-overview.md)

# Async tools

Answer a slow tool call on the Messages API right away, let Claude keep working, and send the tool’s result when it’s ready.

Feature of  
- [Custom tools](agents-and-tools-tool-use-implement-tool-use.md)

Models  
- All latest models
- [Some other models](#feature-availability)

APIs  
- Messages API

Platforms  
- All platforms

ZDR  
- Eligible

HIPAA  
- Not eligible

[Availability details](#feature-availability)[Details](#feature-availability)

Your coding agent starts a long test run, and a moment later the user asks a quick question. Claude can’t answer or do other work until the tests finish, so the user stares at a spinner for minutes.

With async tools on the Messages API, your application answers the slow call right away, and Claude keeps working. You send the tool’s result when it’s ready. While the tool runs, Claude can call your other tools, tell the user what’s happening, and answer the user’s next message. See [Show Claude’s text to the user](agents-and-tools-tool-use-manage-async-tool-calls.md#show-claudes-text-to-the-user).

Async tools are for [custom tools](agents-and-tools-tool-use-implement-tool-use.md) that take minutes, such as a test run, a build, or a job on another system. Without async tools, Claude gets no results until the slow tool returns, not even from quicker tools that it called at the same time. For a tool that returns in seconds, an ordinary result is simpler because sending the result later usually costs another request and a response.

To have Anthropic run the tool loop for you, see [Async tools in Claude Managed Agents](../Other/managed-agents-async-tools.md).

Read [Handle async tool output safely](agents-and-tools-tool-use-handle-async-tool-output-safely.md) before you build. That matters most if a tool takes a risky step, such as a deploy or a payment.

## How async tools work

An ordinary tool call gets one result, and the conversation stops until that result arrives. An async call gets more than one result, so the conversation goes on while the tool runs.

When Claude has nothing else to do or say until a result arrives, it calls the [wait tool](agents-and-tools-tool-use-make-tool-calls-async.md#declare-the-wait-tool), which your application declares and answers. Claude can also end its turn, for example, to answer the user. Either way, the slow tool’s call keeps running until its outcome arrives in a later message.

The API keeps no connection open during a wait, measures no timeout, and doesn’t report which calls are running. It reads a call’s state only from the conversation. Your application runs the work, keeps track of the running calls, does the waiting, and sends each result when it’s ready.

### Terms

Results differ in two ways: when you send them and whether they end the call. The pages about async tools use these terms:

- The **first result** of a call is the one in the `user` message right after the call. A **late result** is any later result for the same call.
- A **running result** is a `tool_result` block with `status: "running"`, and it leaves the call open. A **final result** is any other `tool_result` block, and it ends the call.
- An **async call** is a call whose first result is a running result. It’s **running** until its final result is in `messages`.
- A **progress update** is a late result that is a running result.

## Choose your path

- [Make tool calls async](agents-and-tools-tool-use-make-tool-calls-async.md): You have a tool loop and want a slow tool’s calls to run async.
- [Build an async tool loop](agents-and-tools-tool-use-async-tool-loop.md): You want to learn by building one complete program.
- [Handle async tool output safely](agents-and-tools-tool-use-handle-async-tool-output-safely.md): Your tools return text from outside your control, or take a risky step.
- [Manage async tool calls](agents-and-tools-tool-use-manage-async-tool-calls.md): Your loop works, and you want to send progress updates, show Claude’s text to the user, or end a call early.
- [Async tools with other features](agents-and-tools-tool-use-async-tools-with-other-features.md): You use another feature, such as prompt caching, compaction, or message threads, and want to check how it works with async tools.
- [Async tool errors](agents-and-tools-tool-use-async-tool-errors.md): A request that uses async tools returned a 400 error.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8
- Claude Sonnet 5

Amazon Bedrock

API  
- Messages API

Latest models  
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8
- Claude Sonnet 5

Amazon Bedrock (bedrock-runtime)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5, Opus 4.8
- Claude Sonnet 5

Note  
Through InvokeModel only (not Converse). Not available in AWS GovCloud.

Claude Platform on AWS

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Opus 5, Opus 4.8
- Claude Sonnet 5

Claude Models on Google Cloud (Anthropic managed)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8
- Claude Sonnet 5

Claude Models on Google Cloud (Google managed)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8
- Claude Sonnet 5

Microsoft Foundry (hosted on Azure)

API  
- Messages API

Latest models  
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Opus 5, Opus 4.8
- Claude Sonnet 5

Microsoft Foundry (hosted on Anthropic)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8
- Claude Sonnet 5

On the Claude API, to check a model in code before you send a request, read its `capabilities.async_tools.supported` value from the Models API. [Using the Models API](../../20-Models/about-claude-models-overview.md#using-the-models-api) describes the field.

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages` with the wait tool or `status: "running"` tool results

Zero data retention  
EligibleExcludes [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)Without a message thread, async tools add no storage of their own. On a message thread, which isn’t ZDR eligible, the thread’s own retention applies to the whole conversation, running calls included.

HIPAA  
Not eligible

[PreviousParallel tool use](agents-and-tools-tool-use-parallel-tool-use.md)[NextMake tool calls async](agents-and-tools-tool-use-make-tool-calls-async.md)
