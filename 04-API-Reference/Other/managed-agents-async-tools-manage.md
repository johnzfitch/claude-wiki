---
title: "Manage a session with async tools - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/async-tools-manage"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:02Z"
tags: ["agents", "api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Async tools](managed-agents-async-tools.md)

# Manage a session with async tools

Send a message, get a report, end work early, or reconnect while a session’s tool calls run.

Suppose a deploy has been running for 10 minutes, and your user asks how far it got and then cancels it.

This page covers the tasks that come up in a session with [async tools](managed-agents-async-tools.md) while the agent’s [scripts and tool calls are open](managed-agents-async-tools.md#terms).

## Before you begin

You need a session and a client that answers its tool calls, as [Run a session with async tools](managed-agents-async-tools-run.md) describes.

## Send a message while calls are open

Send a `user.message` event without waiting for the session to go idle. The agent can read it and respond before its scripts end, or it can read the message later. Its reply might not come until a script gives output. If the agent starts a script or a wait in the same response, the reply might never reach you as an `agent.message` event. See [Get a report from the agent](#get-a-report-from-the-agent).

A message doesn’t allow or deny a call. It doesn’t close a call or end a script, except after some stops. See [what each stop does to scripts](managed-agents-async-tools-rules.md#if-a-turn-stops-while-scripts-are-open).

The API accepts a `user.message` at `requires_action`. It still [rejects a message in a few cases](managed-agents-async-tools-errors.md#while-you-send-a-message).

A [`system.message`](managed-agents-events-and-streaming.md#send-system-messages) that you send with a call’s result can take effect before the agent reads the script’s output.

## Get a report from the agent

Text that the agent writes in the same response as a script or a wait might have no `agent.message` event. To make a report more likely while scripts are open, send a message that asks for one.

A custom tool can’t send progress while it runs because a call has only one result. To give the agent an update, send a message. The primary thread reads it, even if a subagent made the call.

## End a custom tool call early

Set your own [time limit for each call](managed-agents-async-tools-rules.md#how-scripts-run) that your code answers. The agent might call the tool again after you end a call, so make a repeated call safe. To end a call at that limit or at a user’s request, follow these steps:

1.  Stop the work in your own code.
2.  Send a [`user.custom_tool_result` event](managed-agents-events-and-streaming.md#return-a-custom-tool-result) with `is_error` set to `true`. In its text, say that you stopped the call and whether you know the outcome.

The script that made the call gets the error, and the agent’s other scripts continue. If the call still waits for your confirmation, deny it instead of sending a result.

## Interrupt the agent

A [`user.interrupt` event](managed-agents-events-and-streaming.md#interrupt-the-agent) ends every open script of the threads that it reaches and closes their open calls. To find which threads an interrupt reaches, see [Interrupt a session thread](managed-agents-session-threads.md#interrupt-a-session-thread).

## Ask the agent to end one script

To end only part of the primary thread’s work, send a `user.message` that asks the agent to end it. The agent can list the thread’s open scripts and end one of them. The server then [closes that script’s open calls](managed-agents-async-tools-rules.md#if-the-server-closes-a-call). The agent might not do this, so if a script must end, [interrupt the agent](#interrupt-the-agent).

## Reconnect to a session

Follow [Reconnect without missing events](managed-agents-events-and-streaming.md#reconnect-without-missing-events), but don’t skip the calls in the history. A call can wait on you while the thread is `running`, so the latest idle event might not list it.

To find and answer the calls that still wait on you, follow these steps:

1.  [List the threads](managed-agents-session-threads.md#list-threads), and then [list the events of each thread](managed-agents-session-threads.md#session-thread-events) from the start. An event can become readable later than an event that follows it, so don’t resume from the last event that you read.
2.  Collect the custom tool calls and the calls whose `evaluated_permission` is `ask`. Keep one entry for each call because the primary thread also lists its subagents’ calls.
3.  Drop each call that has a result on the thread that made it. Also, drop each built-in or MCP call that has a confirmation there.
4.  Drop each call that a `terminated` thread made, because that thread accepts no further input.
5.  Drop each call that an idle thread made if that thread’s latest `session.thread_status_idle` event has `retries_exhausted`. Match the event to the thread by `session_thread_id`. The server [closes those calls when the thread next runs](managed-agents-async-tools-rules.md#if-an-error-comes-as-a-thread-starts-to-run-again).
6.  Check the rest against your own [record of the calls that you started](managed-agents-async-tools-run.md#handle-failures), and don’t start a recorded call again. Send its result when you have it. If the work was lost, send an error result that says the outcome is unknown.
7.  Answer the calls that are left. A custom tool call that you already allowed still shows `ask`, so run it and [return a custom tool result](managed-agents-events-and-streaming.md#return-a-custom-tool-result) without another confirmation.

[PreviousUse async tools safely](managed-agents-async-tools-safety.md)[NextUse with other features](managed-agents-async-tools-features.md)
