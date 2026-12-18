---
title: "Make tool calls async - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/make-tool-calls-async"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:26:51Z"
tags: ["api"]
---

2.  [Tool use](agents-and-tools-tool-use-overview.md)
3.  [Async tools](agents-and-tools-tool-use-async-tools.md)

# Make tool calls async

Declare the wait tool, answer a slow tool call with a running result, and send the tool’s result when it’s ready.

One of your tools takes 5 minutes, and your agent goes silent each time Claude calls it. With [async tools](agents-and-tools-tool-use-async-tools.md), your application answers a slow tool call right away and sends the tool’s result when it’s ready. Use them for custom tools that take minutes. This page gives the changes that every tool loop needs. To send progress updates or end a call early, see [Manage async tool calls](agents-and-tools-tool-use-manage-async-tool-calls.md).

[How async tools work](agents-and-tools-tool-use-async-tools.md#how-async-tools-work) shows how a call runs and what your application does meanwhile. It also defines [the terms that this page uses](agents-and-tools-tool-use-async-tools.md#terms). Some features have limits with async tools or aren’t available: see [Async tools with other features](agents-and-tools-tool-use-async-tools-with-other-features.md).

## Before you begin

You need a model that [supports async tools](agents-and-tools-tool-use-async-tools.md#availability-feature-support) and a tool loop of your own. To send requests with the SDK or the CLI, use the [latest version](../Other/cli-sdks-libraries-overview.md#latest-versions).

## Declare the wait tool

The wait tool gives Claude a way to wait for a result. Without it, Claude could only check on the work again and again or end its turn with nothing to say.

Add the wait tool to `tools` on the first request of the conversation and keep it on every later request that sends `tools`:

```python
{ "type": "wait_20261101", "name": "wait", "max_wait_seconds": 600 }
```



The API tells Claude the value of `max_wait_seconds` and doesn’t enforce it, so your application applies the limit. [The wait tool’s fields](#the-wait-tools-fields) describes each field.

A request whose `messages` contain a running result or a late result must have an entry for the wait tool. This applies even after every call has ended. Adding the entry later changes `tools`, which affects [prompt caching](agents-and-tools-tool-use-async-tools-with-other-features.md#prompt-caching) and [preserved thinking](agents-and-tools-tool-use-async-tools-with-other-features.md#preserved-thinking).

With the wait tool in `tools`, Claude can call `wait` in any response even when no call is running. Your application has to [answer wait calls](#answer-a-wait-call). The wait tool counts as one of the request’s tools. So where [forced tool use](agents-and-tools-tool-use-implement-tool-use.md#forcing-tool-use) is allowed, a `tool_choice` of `any` can pick it, and one of `tool` can name it.

A custom tool named `wait` doesn’t count as the wait tool, and `tools` can’t have both. Give such a tool another name.

## Answer a call with a running result

While a call runs, Claude can call a risky tool, such as a deploy or a payment, before an approval or a check has passed. [Enforce any such approval or check in your own code](agents-and-tools-tool-use-handle-async-tool-output-safely.md#enforce-risky-steps-in-your-own-code).

To make a call async, send a running result as its first result:

```python
{
  "type": "tool_result",
  "tool_use_id": "toolu_01",
  "content": "Started job 12. The tests are still running.",
  "status": "running"
}
```



As usual, answer the response’s other calls in the same message. Only a call to a custom tool can be async: see [Which calls can be async](#which-calls-can-be-async). For what else `status` can be, see [The values of `status`](#the-values-of-status).

In a running result’s `content`, say that the work is still running. Include what identifies the work, such as a job ID. Claude needs that ID if another of your tools accepts one. For example, a tool might use it to cancel the work. With several calls running at once, repeat the ID in each late result. That can help Claude tell which call the output belongs to.

Keep a call’s first running result short because content that reads like a final outcome can lead Claude to treat the call as finished. Send the work’s output in [late results](#send-a-late-result). Leave [text from sources outside your control](agents-and-tools-tool-use-handle-async-tool-output-safely.md#treat-tool-output-as-untrusted) out of that first result.

Nothing in a tool’s definition marks it as async, so you choose for each call whether to answer it this way. For example:

- Answer every call of a slow tool with a running result.
- Answer with a running result only if the tool hasn’t finished after a few seconds.
- Let Claude choose through a tool input of your own, such as `run_in_background`.

## Answer a wait call

Claude calls the wait tool like any tool that your application runs. The response has a `stop_reason` of `tool_use` and a `tool_use` block:

```python
{ "type": "tool_use", "id": "toolu_02", "name": "wait", "input": { "timeout_seconds": 120 } }
```



`timeout_seconds` is optional. Claude sets it to limit this one wait, and the API doesn’t act on it.

You can hold a wait call, which means leaving it unanswered for a while. First, decide whether to hold it:

- If no call is running, don’t hold it: no result can arrive.
- If the response also calls another tool, don’t hold it. One message answers every call of a response, so holding would delay that tool’s first result. That includes a server tool call or an MCP connector call with no result: see [With server tools in the request](agents-and-tools-tool-use-async-tools-with-other-features.md#with-server-tools-in-the-request).
- Otherwise, hold it until a running call has a result to send, the user sends a message, or the time limit passes, whichever comes first.

The time limit is the smaller of `timeout_seconds` and `max_wait_seconds`. With neither set, there’s no limit, so consider one of your own. The limit covers one wait, and Claude can call `wait` again. To give up on a call that never finishes, [end the call](agents-and-tools-tool-use-manage-async-tool-calls.md#end-a-call-early). A wait that outlasts the cache’s lifetime loses the cache: see [what affects the cache](agents-and-tools-tool-use-async-tools-with-other-features.md#prompt-caching).

Then, answer the wait call with an ordinary `tool_result` block in the next `user` message and put the late results in the same message. The answer can’t be a running result.

Anthropic recommends this wording for the answer, which tells Claude how the wait ended. The API doesn’t check it.

| The message with the answer | `content` |
|----|----|
| Has a late result, running or final | `A result arrived.` |
| Has none, and leaves a call running | `No news. The wait ended after {seconds} seconds.` |
| Has none, and leaves no call running | `No call is running.` |

`{seconds}` is the number of whole seconds that you held the wait call. If you didn’t hold it, that’s `0`.

If the user sends a message while you hold a wait call, stop holding it. Answer it and put the user’s own text last in the same message, after any late results. If a call stays running, Anthropic recommends that you add a space and then this text to the end of the answer’s `content`:

```
If a message from the user follows that you have not answered and it needs a tool call, make that call now. Otherwise write your reply in a response with no call, even if you can only say that the work is still running. Do not call wait in that response.
```



The user’s message can also arrive while Claude is calling other tools. With no wait call to answer, this text has no place to go, and Claude’s reply often doesn’t reach you. If the message can wait, keep it until Claude calls only `wait` or ends its turn.

Claude’s text before a `wait` call doesn’t always reach you as a `text` block: see [Show Claude’s text to the user](agents-and-tools-tool-use-manage-async-tool-calls.md#show-claudes-text-to-the-user).

## Send a late result

To send a late result, add a `tool_result` block with the `tool_use_id` of the earlier call to your next `user` message. The following message answers the wait call and then sends the late result. A final result doesn’t need a `status`, so this one has none:

```python
{
  "role": "user",
  "content": [
    { "type": "tool_result", "tool_use_id": "toolu_02", "content": "A result arrived." },
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01",
      "content": "227 passed, 1 failed: test_login"
    }
  ]
}
```



Follow these rules when you send a late result:

- **Wait for a response from Claude.** Two results for one call need a response from Claude between them. If a result is ready while a request is in flight, send it in the message after the response to that request. The API merges consecutive `user` messages, so a second `user` message doesn’t separate two results.
- **Send one result for each call in a message.** If a call has several late outputs to send, join them into one block with the `status` of the newest. To join text, put a line break between the outputs. Don’t join a late output to the call’s first running result: see [After a response that you leave out](agents-and-tools-tool-use-manage-async-tool-calls.md#after-a-response-that-you-leave-out).
- **Use the same `content` as any tool result.** A running result or a late result follows the [rules for any `tool_result` block](agents-and-tools-tool-use-handle-tool-calls.md#handling-results-from-client-tools). One rule differs: a running result or a late result can’t contain [`tool_reference` blocks](agents-and-tools-tool-use-tool-search-tool.md#custom-tool-search-implementation). Send those blocks in one final result as the call’s first result, once the tool has finished.
- **Put results before any text.** As in every `user` message, `tool_result` blocks come first. Among themselves, they can be in any order.
- **Send nothing after the final result.** Drop any output that arrives later.
- **Keep the call in `messages`.** Keep the call and all its results while the call is running. After the call has ended, keep the call and its first result for as long as `messages` contain a later result of that call.
- **Keep the tool defined.** Keep the tool’s definition in every later request of the conversation even after the call has ended. Otherwise, the request returns a 400 error. To stop Claude from calling the tool, see [Mid-conversation tool changes](agents-and-tools-tool-use-async-tools-with-other-features.md#mid-conversation-tool-changes).

What else goes in the message with the late result depends on Claude’s last response:

- After a response with tool calls, the late result goes in the message that answers them.
- After a response that ended the turn, the late result can be the whole message unless [the response was empty](#if-the-response-is-empty).
- After a response with a server tool call or an MCP connector call that has no result yet, see [With server tools in the request](agents-and-tools-tool-use-async-tools-with-other-features.md#with-server-tools-in-the-request).

A late result is tool output even when it repeats the job ID, so [handle late results as untrusted](agents-and-tools-tool-use-handle-async-tool-output-safely.md#treat-tool-output-as-untrusted).

## Continue after Claude ends its turn

Claude can end its turn while a call is running. For example, it can do so to report on one call while another runs or to answer the user. Ending its turn is a normal part of the conversation, not the end of the work. The response has a `stop_reason` of `end_turn` and no tool call. A loop that stops there never sends the call’s result, so keep going until no call is running:

1.  Wait until one of the running calls has a result to send. There’s no wait call to answer here.
2.  Send a `user` message with the late results. Claude’s response can call tools or end the turn again. [Don’t count that message as the user’s approval](agents-and-tools-tool-use-handle-async-tool-output-safely.md#check-what-arrives-in-user-messages) of a risky call.

Set your own limit on how long to wait. Make it longer than your slowest tool takes. When it passes, [end the calls](agents-and-tools-tool-use-manage-async-tool-calls.md#end-a-call-early).

In rare cases, Claude calls the same tool again and doesn’t use the late result. If a second run would cost money or change something, make a repeat call safe. For example, return the job that’s already running or its stored result, and don’t start the work again.

If the user sends a message while you wait, what you send depends on the results:

- If no result is ready, send the user’s message as usual. The call stays running.
- If a result is ready, put it before the user’s text in the same message.

On Claude Haiku 5.5, send a ready result in a request of its own, and send the user’s text after Claude’s response. This model disregards a late result more often when the user’s text is in the same message.

[Build an async tool loop](agents-and-tools-tool-use-async-tool-loop.md) has a complete program and a table of what the loop does after each kind of response. [Async tool errors](agents-and-tools-tool-use-async-tool-errors.md) lists the errors.

### If the response is empty

The response that ended the turn can be empty: its `content` has no blocks. A loop that stores every response needs a check for this. Leave an empty response out of `messages`. When a result is ready, follow [After a response that you leave out](agents-and-tools-tool-use-manage-async-tool-calls.md#after-a-response-that-you-leave-out).

The API accepts an empty response in `messages` with the late result after it, but Claude might then call `wait` and not report the result.

## Text that the API adds

The API adds short text of its own to running results and late results. This text counts toward input tokens. In a late result, the API adds one or two tokens for each line of your output. With the wait tool in `tools`, it might also add a short paragraph to the system prompt. That paragraph doesn’t count toward input tokens, but it uses some of the context window. You don’t write or parse any of this text.

The text that the API adds to results gives each async call a short reference. Only Claude uses the reference: it isn’t the call’s `id`, and you don’t send or parse it. It can still appear in Claude’s responses or thinking. Anyone who can read them, such as your users, can see it. It doesn’t prove that a result is real.

## Technical details and rules

### The wait tool’s fields

The wait tool’s entry has these fields:

| Field | Description |
|----|----|
| `type` | Always `wait_20261101`. |
| `name` | Always `wait`. |
| `max_wait_seconds` | Optional. The longest that one wait can last, as an integer number of seconds from `1` to `86400`. |
| `cache_control` | Optional, as on any tool. |

### The values of `status`

`status` can have one of three values:

| Value | Meaning |
|----|----|
| `running` | The call is still running and accepts more results. |
| `completed` | The call has ended. A block with neither `status` nor `is_error` means the same. |
| `failed` | The call has ended with an error. It means the same as `is_error: true`. |

Whatever their values, a block can’t have both `status` and `is_error`. As with `is_error: true`, the `content` of a `failed` result must be text and can’t be empty.

Whatever its `content` says, a first result with no `status` is a final result, so the call accepts no late results. The first result of any tool that your application runs can carry `completed` or `failed`, and such a call doesn’t need the wait tool.

### Which calls can be async

A call can be async only if its tool is a custom tool that the request defines. These calls can’t be async:

- A call to a [server tool](agents-and-tools-tool-use-server-tools.md) or to a tool of the [MCP connector](agents-and-tools-mcp-connector.md)
- A call to an [Anthropic-schema client tool](agents-and-tools-tool-use-how-tool-use-works.md#anthropic-schema-tools-client-executed), such as the bash, text editor, memory, or computer use tool
- A call to the wait tool
- A call that Claude’s code made ([programmatic tool calling](agents-and-tools-tool-use-programmatic-tool-calling.md))
- A call whose tool the request no longer defines (see “Keep the tool defined” in [Send a late result](#send-a-late-result))
- A call whose result has [`tool_reference` blocks](agents-and-tools-tool-use-tool-search-tool.md#custom-tool-search-implementation)

If your agent runs slow commands through an Anthropic-schema client tool, such as the bash tool, give it a custom tool for them.

### The whole conversation in one request

In this example, a coding agent has a `run_tests` tool that takes 4 minutes. The conversation needs three requests:

| Request | What your application adds to `messages` | How Claude responds |
|----|----|----|
| 1 | The user’s task | Calls `run_tests` |
| 2 | Right away, a result for `run_tests` with `status: "running"` | Says that the tests are running and then calls `wait` |
| 3 | When the tests finish 4 minutes later, a result for `wait` and a second result for `run_tests` that has the outcome | Reports which test failed |

Between requests 2 and 3, your application leaves the `wait` call unanswered until the tests finish.

The following request is request 3 and contains the whole conversation. Your loop builds this history one request at a time as in [Build an async tool loop](agents-and-tools-tool-use-async-tool-loop.md).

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
client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    tools=[
        {
            "name": "run_tests",
            "description": "Run the test suite of one package. A run takes minutes.",
            "input_schema": {
                "type": "object",
                "properties": {"package": {"type": "string"}},
                "required": ["package"],
            },
        },
        {"type": "wait_20261101", "name": "wait"},
    ],
    messages=[
        {
            "role": "user",
            "content": "Run the tests of the api package and tell me what failed.",
        },
        {
            "role": "assistant",
            "content": [
                {
                    "type": "tool_use",
                    "id": "toolu_01",
                    "name": "run_tests",
                    "input": {"package": "api"},
                }
            ],
        },
        # The first result, sent at once: the call is running
        {
            "role": "user",
            "content": [
                {
                    "type": "tool_result",
                    "tool_use_id": "toolu_01",
                    "content": "Started job 12. The tests are still running.",
                    "status": "running",
                }
            ],
        },
        {
            "role": "assistant",
            "content": [
                {"type": "text", "text": "The tests are running."},
                {"type": "tool_use", "id": "toolu_02", "name": "wait", "input": {}},
            ],
        },
        # Sent when the tests finished: the answer to wait and the late result
        {
            "role": "user",
            "content": [
                {
                    "type": "tool_result",
                    "tool_use_id": "toolu_02",
                    "content": "A result arrived.",
                },
                {
                    "type": "tool_result",
                    "tool_use_id": "toolu_01",
                    "content": "227 passed, 1 failed: test_login",
                },
            ],
        },
    ],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

Claude’s response reports which test failed.

## Next steps



[Troubleshooting tool use](agents-and-tools-tool-use-troubleshooting-tool-use.md)

Fix tool-use errors that aren’t specific to async tools.



[Parallel tool use](agents-and-tools-tool-use-parallel-tool-use.md)

Handle responses in which Claude calls several tools, some of which can be async.



[Manage tool context](agents-and-tools-tool-use-manage-tool-context.md)

Choose how to keep tools from filling the context window in a long conversation.

[PreviousAsync tools](agents-and-tools-tool-use-async-tools.md)[NextBuild an async tool loop](agents-and-tools-tool-use-async-tool-loop.md)
