---
title: "Tool runner (SDK) - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-22T06:27:31Z"
tags: ["api", "sdk"]
---

2.  [Tool use](agents-and-tools-tool-use-overview.md)

# Tool runner (SDK)

Use the SDK’s tool runner to handle the agentic loop, error wrapping, and type safety automatically.

Claude

Runner

Your tools

The SDK runs the loop

Status  
Beta

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

[Availability details](#feature-availability)[Details](#feature-availability)

The tool runner handles the agentic loop, error wrapping, and type safety so you don’t have to. When you need human-in-the-loop approval, custom logging, or conditional execution, use the [manual loop](agents-and-tools-tool-use-handle-tool-calls.md) instead.

Instead of manually handling tool calls, tool results, and conversation management, the tool runner automatically:

- Runs tools when Claude calls them
- Handles the request/response cycle
- Manages conversation state
- Provides type safety and validation

The tool runner is available in the [Python SDK](https://github.com/anthropics/anthropic-sdk-python/blob/main/tools.md), [TypeScript SDK](https://github.com/anthropics/anthropic-sdk-typescript/blob/main/helpers.md#tool-helpers), [C# SDK](https://github.com/anthropics/anthropic-sdk-csharp/blob/main/examples/ToolRunnerExample/Program.cs), [Go SDK](https://github.com/anthropics/anthropic-sdk-go/blob/main/tools.md), [Java SDK](https://github.com/anthropics/anthropic-sdk-java/blob/main/anthropic-java-example/src/main/java/com/anthropic/example/BetaToolRunnerRunnableToolExample.java), [PHP SDK](https://github.com/anthropics/anthropic-sdk-php/blob/main/examples/beta/beta_tool_runner.php), and [Ruby SDK](https://github.com/anthropics/anthropic-sdk-ruby/blob/main/helpers.md#3-auto-looping-tool-runner-beta).

## Basic usage

Define tools using the SDK helpers, then use the tool runner to run them.

Depending on the SDK’s tool signature, a tool returns its result as a string or as content blocks (text, image, or document blocks), so a tool can return multimodal results. A returned string becomes a single text content block. To return structured data, such as a JSON object or a number, encode it as a string first.

PythonPython

TypeScriptTypeScript

C#C#

GoGo

JavaJava

PHPPHP

RubyRuby

RustRust

Python

Use the `@beta_tool` decorator to define tools with type hints and docstrings.



If you’re using the async client, replace `@beta_tool` with `@beta_async_tool` and define the function with `async def`.

```python
import json
from anthropic import Anthropic, beta_tool

client = Anthropic()


@beta_tool
def get_weather(location: str, unit: str = "fahrenheit") -> str:
    """Get the current weather in a given location.

    Args:
        location: The city and state, e.g. San Francisco, CA
        unit: Temperature unit, either 'celsius' or 'fahrenheit'
    """
    return json.dumps({"temperature": "20°C", "condition": "Sunny"})


@beta_tool
def calculate_sum(a: int, b: int) -> str:
    """Add two numbers together.

    Args:
        a: First number
        b: Second number
    """
    return str(a + b)


runner = client.beta.messages.tool_runner(
    model="claude-opus-5-6",
    max_tokens=1024,
    tools=[get_weather, calculate_sum],
    messages=[
        {
            "role": "user",
            "content": "What's the weather like in Paris? Also, what's 15 + 27?",
        }
    ],
)
for message in runner:
    print(message)
```



The `@beta_tool` decorator inspects the function arguments and docstring to derive the JSON schema for you.

The tool runner doesn’t support [async tools](agents-and-tools-tool-use-async-tools.md), a Messages API feature that lets Claude keep working while a slow tool runs. The feature is unrelated to async functions in your code, such as a tool function that you define as async. With the tool runner, Claude waits for each tool’s result. The runner answers a call to the feature’s [wait tool](agents-and-tools-tool-use-make-tool-calls-async.md#declare-the-wait-tool) with its error for an unknown tool, such as `Error: Tool 'wait' not found`. A tool function also can’t return a result that says that the tool is still running. To use async tools, write the loop yourself as in [Build an async tool loop](agents-and-tools-tool-use-async-tool-loop.md).

## Iterating over the tool runner

The tool runner is an iterable that yields messages from Claude. On each iteration, the runner checks whether Claude requested a tool use. If so, it runs the tool and sends the result back to Claude automatically, then yields the next message from Claude to continue your loop.

You can end the loop at any iteration with a `break` statement. The runner loops until Claude returns a message without a tool use, or until it reaches `max_iterations` if you set it.

If you don’t need intermediate messages, you can get the final message directly:

PythonPython

TypeScriptTypeScript

C#C#

GoGo

JavaJava

PHPPHP

RubyRuby

RustRust

Python

Use `runner.until_done()` to get the final message.

```python
client = anthropic.Anthropic()
# ...
runner = client.beta.messages.tool_runner(
    model="claude-opus-5-6",
    max_tokens=1024,
    tools=[get_weather, calculate_sum],
    messages=[
        {
            "role": "user",
            "content": "What's the weather like in Paris? Also, what's 15 + 27?",
        }
    ],
)
final_message = runner.until_done()
for block in final_message.content:
    if block.type == "text":
        print(block.text)
```



## Advanced usage

Within the loop, you can read each response message and modify the runner’s state before the next API call. Each iteration follows this lifecycle:

1.  The runner sends a request to the Messages API with its current state.
2.  The runner yields the response message to your loop body.
3.  Your loop body runs. You can read the message and optionally modify the runner’s state.
4.  When your loop body returns, the runner checks whether you modified its message history.
    - **If you did not modify message history:** If the message contains tool calls, the runner appends the assistant message and the tool results, then continues. If there are no tool calls, the loop exits.
    - **If you modified message history:** The runner skips its automatic append and uses your state unchanged. See [Taking over message history](#taking-over-message-history).

### When output never matches its schema

On [models later than Claude 5.5](../Guides/build-with-claude-structured-outputs-later-models.md), a request with a strict tool or a JSON output format can stop with [`schema_enforcement_failed`](../Guides/build-with-claude-structured-outputs-output-that-never-matches.md). Unless your code changes the messages in that turn, the runner exits the loop, so check the stop reason of the final message. With a JSON output format, the runner can raise a parse error instead. To retry, start a new runner without that turn.

The runner doesn’t run the tool calls of the failed turn, except in these cases:

- SDK versions released before August 26, 2026, can run them, even an unfinished call. Use the [latest version of your SDK](../Other/cli-sdks-libraries-overview.md#latest-versions).
- In Python and TypeScript, `generate_tool_call_response()` runs them. Call it only when the stop reason is `tool_use`.
- In TypeScript and PHP, the runner runs them if you add the turn as the last message with `pushMessages()` or `setMessagesParams()`. Leave that turn out.
- In Python and TypeScript, a complete call can run before the turn stops if you turn on `run_tools_eagerly`. Leave it off for tools with side effects.

If you run a call in your own code, first check that the stop reason is `tool_use`.

Where [message threads](../Guides/build-with-claude-message-threads.md) are available, the runner uses one by default. Some streams there end with an API error instead of this stop reason. See [After output that never matches](../Guides/build-with-claude-message-threads.md#after-output-that-never-matches) in Message threads. To run without a thread, see [Other helper methods](../Guides/build-with-claude-message-threads.md#sdk-helper-more) on the same page.

### Taking over message history

By default, the runner manages conversation state for you: after each tool-call turn, it appends the assistant message and any tool results to its own message history. You take over message history when you want to retry a turn (discard the response and resend), inject a follow-up message, or build the tool result yourself.

You take over by modifying the runner’s messages from inside the loop body. The exact method depends on the SDK. See the per-language tabs that follow.

When you take over for an iteration, the runner does not append the assistant message or tool results from that turn. You become responsible for keeping the conversation valid. Append the assistant message and a tool result yourself if you want the turn to count. Modify state only conditionally, so that the loop can still exit when there are no tool calls. To bound the loop, pass `max_iterations`.

PythonPython

TypeScriptTypeScript

C#C#

GoGo

JavaJava

PHPPHP

RubyRuby

RustRust

Python

Use `generate_tool_call_response()` to inspect or compute the tool result. Calling `append_messages()` inside the loop tells the runner you’re managing history yourself, so include the assistant message and tool result in what you append.

```python
runner = client.beta.messages.tool_runner(
    model="claude-opus-5-6",
    max_tokens=1024,
    max_iterations=10,
    tools=[get_weather],
    messages=[{"role": "user", "content": "What's the weather in San Francisco?"}],
)

for message in runner:
    if message.stop_reason != "tool_use":
        continue

    tool_response = runner.generate_tool_call_response()
    if tool_response is not None:
        # append_messages() flags state as modified, so the runner skips its
        # automatic append for this iteration. Append the assistant message and
        # tool result yourself, plus any follow-up.
        runner.append_messages(
            message,
            tool_response,
            {"role": "user", "content": "Please be concise."},
        )
    # When there's no tool call, leave state untouched so the loop exits.
```



To change request parameters such as `max_tokens` without taking over message history, use `set_messages_params()`. The runner still appends the assistant message and tool result automatically.

```python
for message in runner:
    runner.set_messages_params(lambda params: {**params, "max_tokens": 2048})
```



### Changing the request mid-loop

During the loop, you can change the output token limit. Depending on your SDK, you can also [append messages or retry a turn](#taking-over-message-history) and [edit a tool result](#modifying-tool-results) before it’s first sent. To shorten the history, [compact the conversation](#automatic-context-management).

On models that support [mid-conversation system messages and tool changes](../Guides/build-with-claude-mid-conversation-system-messages.md), you can also do the following:

- **Change instructions:** [Take over the message history](#taking-over-message-history) and [append a system message](../Guides/build-with-claude-preserved-thinking-change-tools-or-instructions.md#new-instructions) after the turn’s tool results.
- **Add or remove tools:** Call the runner’s `add_tools()` or `remove_tools()` helper. Both need a runner created with the `inline-tools-2026-09-15` beta, on a [platform that accepts it](../Guides/build-with-claude-mid-conversation-system-messages.md#mid-conversation-tool-changes).

Avoid editing what the runner already sent. An edit can fail for two reasons:

- **Message threads:** The runner uses a [message thread](../Guides/build-with-claude-message-threads.md) by default where threads are available. On a thread, you can’t edit the system prompt, the tools, or the [fixed parameters](../Guides/build-with-claude-message-threads.md#what-to-send). To lift this limit, [create the runner without a thread](../Guides/build-with-claude-message-threads.md#sdk-helper-more).
- **Preserved thinking:** On [models with preserved thinking](../Guides/build-with-claude-preserved-thinking-prefix-checks.md#outcomes), editing the system prompt, the tools, or an earlier message invalidates the thinking blocks after it. The next request can get a 400 error, even if you didn’t ask for thinking.

### Compacting long conversations

The tool runner supports two kinds of compaction. [Choose how to compact](../Guides/build-with-claude-compaction.md#choose-how-to-compact) compares them.

- [Compaction at a token threshold](../Guides/build-with-claude-compaction-threshold.md): when the conversation reaches a token threshold that you can set, the API summarizes it. The runner automatically sends the summary back on its later requests, so the task can continue beyond the context window. Add an entry of type [`compact_20260112`](../Endpoints/http-beta-messages.md#beta_compact_20260112_edit)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. to the `edits` array of the runner’s [`context_management`](../Endpoints/beta-messages-create.md#create.context_management)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. request parameter. Create the runner with the `compact-2026-01-12` beta, because the runner doesn’t add it.
- [Compaction on demand](../Guides/build-with-claude-compaction-on-demand.md): you choose when to compact. Call the runner’s `compact_before_next_turn()` helper, and the runner compacts before its next turn. [Compact in a loop](../Guides/build-with-claude-compaction-on-demand.md#compact-in-a-loop) shows the call and names the beta header that it needs.

A runner can’t compact on demand while its `context_management` holds a `compact_20260112` entry, so use one kind on a runner.

### Debugging tool execution

When a tool throws an exception, the tool runner catches it and returns the error to Claude as a tool result with `is_error: true`. The tool result carries the exception’s message (in Python, its type and message), not the full stack trace.

What the SDK logs is language-specific. The Python SDK logs the full exception, including its stack trace, through the standard `logging` module whenever a tool raises an unhandled exception. The Python, TypeScript, and Java SDKs read the `ANTHROPIC_LOG` environment variable to turn on the SDK’s logging, which includes request and response detail:

```python
# Log at info level
export ANTHROPIC_LOG=info

# Log at debug level for more verbose output
export ANTHROPIC_LOG=debug
```



The Go, Ruby, C#, and PHP SDKs don’t read `ANTHROPIC_LOG`. Outside Python, no SDK logs a failed tool: to see why a tool failed, catch and log the exception inside the tool function before returning or rethrowing it.

### Intercepting tool errors

By default, the tool runner passes tool errors back to Claude, which can then respond appropriately. However, you might want to detect errors and handle them differently, for example, to stop execution early or implement custom error handling.

PythonPython

TypeScriptTypeScript

C#C#

GoGo

JavaJava

PHPPHP

RubyRuby

RustRust

Python

```python
client = anthropic.Anthropic()
# ...
runner = client.beta.messages.tool_runner(
    model="claude-opus-5-6",
    max_tokens=1024,
    tools=[my_tool],
    messages=[{"role": "user", "content": "Run my_tool with the query 'hello'."}],
)

for message in runner:
    tool_response = None
    if message.stop_reason == "tool_use":
        tool_response = runner.generate_tool_call_response()

    if tool_response is not None:
        # tool_response is a dict: {"role": "user", "content": [...]}
        # Check if any tool result has an error
        for block in tool_response["content"]:
            if block.get("is_error"):
                # Option 1: Raise an exception to stop the loop
                raise RuntimeError(f"Tool failed: {json.dumps(block['content'])}")

                # Option 2: Log and continue (let Claude handle it)
                # logger.error(f"Tool error: {json.dumps(block['content'])}")

    # Process the message normally
    print(message.content)
```





Call `runner.generate_tool_call_response()` in the loop to get the tool results and check them for errors before the runner sends them to Claude.

### Modifying tool results

You can modify tool results before they’re sent back to Claude. This is useful for adding metadata such as `cache_control` to enable [prompt caching](../Guides/build-with-claude-prompt-caching.md) on tool results, or for transforming the tool output.

PythonPython

TypeScriptTypeScript

C#C#

GoGo

JavaJava

PHPPHP

RubyRuby

RustRust

Python

```python
client = anthropic.Anthropic()
# ...
runner = client.beta.messages.tool_runner(
    model="claude-opus-5-6",
    max_tokens=1024,
    tools=[search_documents],
    messages=[
        {
            "role": "user",
            "content": "Search for information about the climate of San Francisco",
        }
    ],
)

for message in runner:
    tool_response = None
    if message.stop_reason == "tool_use":
        tool_response = runner.generate_tool_call_response()

    if tool_response is not None:
        # tool_response is a dict: {"role": "user", "content": [...]}
        # Modify the tool result to add cache control
        for block in tool_response["content"]:
            if block["type"] == "tool_result":
                # Add cache_control to cache this tool result
                block["cache_control"] = {"type": "ephemeral"}

        # Append the modified response (this prevents auto-append of the original)
        runner.append_messages(message, tool_response)

    print(message.content)
```





Call `runner.generate_tool_call_response()` to get the tool result, modify it, and pass it to `runner.append_messages()` so the runner does not append the original.



Adding `cache_control` to tool results is particularly useful when tools return large amounts of data (such as document search results) that you want to cache for subsequent API calls. See [Prompt caching](../Guides/build-with-claude-prompt-caching.md) for more details on caching strategies.

## Streaming

Enable streaming to process each turn’s response incrementally. Each iteration yields a stream object that you can iterate for events.

PythonPython

TypeScriptTypeScript

C#C#

GoGo

JavaJava

PHPPHP

RubyRuby

RustRust

Python

Set `stream=True` and use `get_final_message()` to get the accumulated message.

```python
client = anthropic.Anthropic()
# ...
runner = client.beta.messages.tool_runner(
    model="claude-opus-5-6",
    max_tokens=1024,
    tools=[calculate_sum],
    messages=[{"role": "user", "content": "What is 15 + 27?"}],
    stream=True,
)

# When streaming, the runner returns BetaMessageStream
for message_stream in runner:
    for event in message_stream:
        print("event:", event)
    print("message:", message_stream.get_final_message())

print(runner.until_done())
```



## Next steps



[Strict tool use](agents-and-tools-tool-use-strict-tool-use.md)

Enforce JSON Schema compliance on Claude’s tool inputs.

[Handle tool calls](agents-and-tools-tool-use-handle-tool-calls.md)

Parse `tool_use` blocks, format `tool_result` responses, and handle errors with `is_error`.



[Parallel tool use](agents-and-tools-tool-use-parallel-tool-use.md)

Enable, format, and disable parallel tool calls, with message-history guidance and troubleshooting.



[Define tools](agents-and-tools-tool-use-implement-tool-use.md)

Specify tool schemas, write effective descriptions, and control when Claude calls your tools.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

APIs  
- Messages API
- Managed Agents

Models  
- All models

Amazon Bedrock

Status  
Beta

API  
- Messages API

Models  
- All models

Amazon Bedrock (bedrock-runtime)

Status  
Beta

API  
- Messages API

Models  
- All models

Claude Platform on AWS

Status  
Beta

APIs  
- Messages API
- Managed Agents

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

API  
- Messages API

Models  
- All models

Claude Models on Google Cloud (Google managed)

Status  
Beta

API  
- Messages API

Models  
- All models

Microsoft Foundry

Status  
Beta

API  
- Messages API

Models  
- All models

[PreviousStrict tool use](agents-and-tools-tool-use-strict-tool-use.md)[NextServer tools](agents-and-tools-tool-use-server-tools.md)
