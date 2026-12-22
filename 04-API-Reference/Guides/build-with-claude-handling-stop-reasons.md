---
title: "Stop reasons and fallback - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:28:00Z"
tags: ["api"]
---

2.  [Messages API](../../01-Getting-Started/get-started.md)

# Stop reasons and fallback

Learn what each stop_reason value means and how to handle truncation, tool use, paused turns, and refusals in your application.

Every Messages API response includes a [`stop_reason`](../Endpoints/messages-create.md#message.stop_reason)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. field that tells you why Claude stopped generating. Check this field to decide whether to use the response as-is, continue the conversation, retry, or fall back to another model.

For the full response schema, see the [Messages API reference](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return..

## Quick reference

| Value | When it occurs | What to do |
|----|----|----|
| [`end_turn`](#end-turn) | Claude completed its response naturally. | Use the response. With async tools, a tool call can still be running: [send the call’s result when it’s ready](../Agents-Tools/agents-and-tools-tool-use-make-tool-calls-async.md#continue-after-claude-ends-its-turn). |
| [`max_tokens`](#max-tokens) | The response reached your `max_tokens` limit. | Raise `max_tokens` or [continue the response](#ensuring-complete-responses). |
| [`stop_sequence`](#stop-sequence) | Claude emitted one of your `stop_sequences`. | Read `stop_sequence` to see which one fired. |
| [`tool_use`](#tool-use) | Claude is calling a tool. | Run the tool and return the result. A server tool call still missing its result block completes in a later response. |
| [`pause_turn`](#pause-turn) | A server-tool loop reached its iteration limit. | Send the assistant content back to continue. |
| [`refusal`](#refusal) | Claude declined to respond. | Read `stop_details` and [retry on a fallback model](build-with-claude-refusals-and-fallback.md). |
| [`model_context_window_exceeded`](#model-context-window-exceeded) | The response filled the model’s context window. | Treat the response as truncated. |
| [`schema_enforcement_failed`](#schema-enforcement-failed) | On [models later than Claude 5.5](build-with-claude-structured-outputs-later-models.md), the output never matched your schema. | Discard the response, and don’t run its tool calls. |

## The stop_reason field

The `stop_reason` field is part of every successful Messages API response. Unlike errors, which indicate failures in processing your request, `stop_reason` tells you why Claude completed its response generation.

Example response



```python
{
  "id": "msg_01234",
  "type": "message",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Here's the answer to your question..."
    }
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "stop_details": null,
  "usage": {
    "input_tokens": 100,
    "output_tokens": 50
  }
}
```

## Stop reason values

### end_turn

The most common stop reason. Indicates Claude completed its response naturally.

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
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
)
if response.stop_reason == "end_turn":
    # Process the complete response
    for block in response.content:
        if block.type == "text":
            print(block.text)
```

If you use [async tools](../Agents-Tools/agents-and-tools-tool-use-async-tools.md), Claude can end its turn while a tool call that you answered with `status: "running"` hasn’t finished. The samples on this page don’t wait for such a call, so follow [Continue after Claude ends its turn](../Agents-Tools/agents-and-tools-tool-use-make-tool-calls-async.md#continue-after-claude-ends-its-turn) in Make tool calls async instead.

### Empty responses with end_turn

Sometimes Claude returns an empty response (exactly 2–3 tokens with no content) with `stop_reason: "end_turn"`. This typically occurs when Claude determines that the assistant turn is complete, particularly after tool results.

**Common causes:**

- Adding text blocks immediately after tool results (the history then shows user text after every tool result, so Claude ends its turn to follow that pattern)
- Sending Claude’s completed response back without adding anything (Claude already determined it’s done, so it will remain done)

**How to prevent empty responses:**

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
# INCORRECT: Adding text immediately after tool_result
messages = [
    {"role": "user", "content": "Calculate the sum of 1234 and 5678"},
    {
        "role": "assistant",
        "content": [
            {
                "type": "tool_use",
                "id": "toolu_123",
                "name": "calculator",
                "input": {"operation": "add", "a": 1234, "b": 5678},
            }
        ],
    },
    {
        "role": "user",
        "content": [
            {"type": "tool_result", "tool_use_id": "toolu_123", "content": "6912"},
            {
                "type": "text",
                "text": "Here's the result",  # Don't add text after tool_result
            },
        ],
    },
]

# CORRECT: Send tool results directly without additional text
messages = [
    {"role": "user", "content": "Calculate the sum of 1234 and 5678"},
    {
        "role": "assistant",
        "content": [
            {
                "type": "tool_use",
                "id": "toolu_123",
                "name": "calculator",
                "input": {"operation": "add", "a": 1234, "b": 5678},
            }
        ],
    },
    {
        "role": "user",
        "content": [
            {"type": "tool_result", "tool_use_id": "toolu_123", "content": "6912"}
        ],
    },  # Only the tool_result, no additional text
]
```

If you use async tools and a tool call is still running, don’t use the continuation prompt that follows. Instead, see [If the response is empty](../Agents-Tools/agents-and-tools-tool-use-make-tool-calls-async.md#if-the-response-is-empty) in Make tool calls async.

If you still get empty responses after fixing the message structure, add a continuation prompt in a new user message rather than retrying with the empty response:

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
def handle_empty_response(client, messages):
    response = client.messages.create(
        model="claude-opus-5-6", max_tokens=1024, messages=messages
    )

    # Check if response is empty
    if response.stop_reason == "end_turn" and not response.content:
        # INCORRECT: Don't just retry with the empty response
        # This won't work because Claude already determined it's done

        # CORRECT: Add a continuation prompt in a NEW user message
        messages.append({"role": "user", "content": "Please continue"})

        response = client.messages.create(
            model="claude-opus-5-6", max_tokens=1024, messages=messages
        )

    return response
```

**Best practices:**

1.  **Never add text blocks immediately after tool results:** This sets a pattern of user input after every tool use, and Claude follows that pattern by ending its turn.
2.  **Don’t retry empty responses without modification:** Sending the empty response back won’t help.
3.  **Use continuation prompts as a last resort:** Only if these fixes don’t resolve the issue.

### max_tokens

Claude stopped because it reached the [`max_tokens`](../Endpoints/messages-create.md#create.max_tokens)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. limit specified in your request.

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
# Request with limited tokens
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=10,
    messages=[{"role": "user", "content": "Explain quantum physics"}],
)

if response.stop_reason == "max_tokens":
    # Response was truncated
    print("Response was cut off at token limit")
    # Consider making another request to continue
```

### Incomplete tool use blocks

If Claude’s response is cut off because it hit the `max_tokens` limit, and the truncated response contains an incomplete tool use block, you’ll need to retry the request with a higher `max_tokens` value to get the full tool use.

Without streaming, on models later than Claude 5.5, the response leaves out a [strict tool call](../Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md) that is cut off and doesn’t match its schema. `content` can then be empty or hold only thinking. For these requests, retry with a higher limit after any `max_tokens` stop. The following example is for tools that aren’t strict.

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

Python



```python
# Check if response was truncated during tool use
if response.stop_reason == "max_tokens":
    # Check if the last content block is an incomplete tool_use
    last_block = response.content[-1]
    if last_block.type == "tool_use":
        # Send the request with higher max_tokens
        response = client.messages.create(
            model="claude-opus-5-6",
            max_tokens=4096,  # Increased limit
            messages=messages,
            tools=tools,
        )
```

### stop_sequence

Claude encountered one of your custom [stop sequences](../Endpoints/messages-create.md#create.stop_sequences)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return..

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
    model="claude-opus-5-6",
    max_tokens=1024,
    stop_sequences=["END", "STOP"],
    messages=[{"role": "user", "content": "Generate text until you say END"}],
)

if response.stop_reason == "stop_sequence":
    print(f"Stopped at sequence: {response.stop_sequence}")
```

### tool_use

Claude is calling a tool that you need to run.



For most tool use implementations, use the [tool runner](../Agents-Tools/agents-and-tools-tool-use-tool-runner.md), which automatically handles tool execution, result formatting, and conversation management.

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
weather_tool = {
    "name": "get_weather",
    "description": "Get the current weather in a given location",
    "input_schema": {
        "type": "object",
        "properties": {
            "location": {"type": "string", "description": "City and state"},
        },
        "required": ["location"],
    },
}


def execute_tool(name, tool_input):
    """Run a tool and return the result."""
    return f"Weather in {tool_input.get('location', 'unknown')}: 72°F"


response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    tools=[weather_tool],
    messages=[{"role": "user", "content": "What is the weather in San Francisco?"}],
)

if response.stop_reason == "tool_use":
    # Extract and run the tool
    for block in response.content:
        if block.type == "tool_use":
            result = execute_tool(block.name, block.input)
            # Return result to Claude for final response
```

#### When a server tool is still waiting

Claude can call a [server tool](../Agents-Tools/agents-and-tools-tool-use-server-tools.md) and a client tool (a tool that your code runs) in the same group of [parallel tool calls](../Agents-Tools/agents-and-tools-tool-use-parallel-tool-use.md). The API then returns a `tool_use` response without running the server tool so that you can run the client tools first.

The waiting call is a `server_tool_use` or `mcp_tool_use` block with no result block. Nothing else in the response marks it. After a server tool runs, its result block, such as `web_search_tool_result`, holds the call’s `id` in its `tool_use_id` field.



With [programmatic tool calling](../Agents-Tools/agents-and-tools-tool-use-programmatic-tool-calling.md), the same response shape means something different. The client `tool_use` block comes from code that is running in the `code_execution` tool rather than from Claude directly, and its `caller` field names the `code_execution` block that called it. That code has already started: it is paused waiting for your `tool_result` blocks, and sending them resumes the execution instead of starting a deferred tool. The `code_execution` block’s own result block arrives once the code completes, which can take more than one round of tool results. The follow-up user message itself is the same in both cases; with programmatic tool calling, also pass back the `id` from the response’s `container` field, as that page shows.

This mixed response has a waiting server tool and a client tool call:

A mixed tool_use response



```python
{
  "stop_reason": "tool_use",
  "content": [
    {
      "type": "server_tool_use",
      "id": "srvtoolu_01HxbWnMRmbWyMfUtJKC45rA",
      "name": "web_search",
      "input": { "query": "example article" }
    },
    {
      "type": "tool_use",
      "id": "toolu_01PjgRJLbXrXEMZwDNYLnBqk",
      "name": "run_command",
      "input": { "command": "uname -a" }
    }
  ]
}
```

To continue from a mixed response like this one, build a follow-up request:

1.  Keep the earlier messages and add the response’s `content` unchanged as an `assistant` message.
2.  Add a user message that holds only `tool_result` blocks, one for each client `tool_use` block. A waiting call gets none.
3.  Send the request with the same `tools` array as before so that the waiting server tool is still defined.

For the fields of a `tool_result` block, see [Handle tool calls](../Agents-Tools/agents-and-tools-tool-use-handle-tool-calls.md). The user message in the follow-up request looks like this:

The follow-up user message



```python
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01PjgRJLbXrXEMZwDNYLnBqk",
      "content": "Linux demo-host 6.8.0-52-generic x86_64 GNU/Linux"
    }
  ]
}
```

The API adds your results to Claude’s unfinished turn, runs the waiting server tool, and continues. For a server tool that Claude called directly, the next response’s `content` starts with that tool’s result block.

A loop that follows the preceding steps for every `tool_use` response doesn’t need to detect a waiting server tool. On later requests, keep three separate messages in `messages`, in this order: the first response, your `tool_result` message, and the next response.

Two cases need one more field in the follow-up request:

- **The response includes a `container`:** Send its ID back (see the code execution tool’s [Container reuse](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#container-reuse) section).
- **The waiting block is an [`mcp_tool_use` block](../Agents-Tools/agents-and-tools-mcp-connector.md#mcp-tool-use-block):** Send the same `mcp_servers` as before.

Each of these mistakes in the follow-up request fails with a 400 `invalid_request_error`. The messages shown are for web search. For other server tools, the names in them differ.

| Mistake | The error message includes |
|----|----|
| `tools` no longer defines the waiting server tool | `` but no `web_search` tool was provided `` |
| Text or other content comes after the `tool_result` blocks | `` was found without a corresponding `web_search_tool_result` block `` |
| With programmatic tool calling, text or other content comes after the `tool_result` blocks | `only tool_result blocks are allowed` |
| Text or other content comes before the `tool_result` blocks | `` `tool_use` ids were found without `tool_result` blocks immediately after `` |
| A `tool_result` block is missing | `` `tool_use` ids were found without `tool_result` blocks immediately after `` |

Content after the `tool_result` blocks fails because it ends Claude’s turn while the server tool is still waiting. To give Claude more input, continue until a response’s `stop_reason` is neither `tool_use` nor `pause_turn`. Then, send the input as a new user message in the same `messages` list.

### pause_turn

Returned when the server-side sampling loop reaches its iteration limit while running [server tools](../Agents-Tools/agents-and-tools-tool-use-server-tools.md) such as web search. The default limit is 10 iterations for each request.

When Claude stops to call a tool that you run, the stop reason is [`tool_use`](#tool-use), never `pause_turn`.

To let Claude complete a paused turn, build a new request:

1.  Keep the earlier messages and add the response’s `content` unchanged as an `assistant` message, including any `server_tool_use` block that has no result block.
2.  Send the request with the same `tools` as before and no user message after the `assistant` message.

If the response includes a `container`, also send its ID back so that the turn keeps its files. For details, see the code execution tool’s [Container reuse](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#container-reuse) section. The following examples use web search and send no container ID:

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
response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=4096,
    tools=[{"type": "web_search_20250305", "name": "web_search"}],
    messages=[{"role": "user", "content": "Search for latest AI news"}],
)

if response.stop_reason == "pause_turn":
    # Continue the conversation by sending the response back
    messages = [
        {"role": "user", "content": "Search for latest AI news"},
        {"role": "assistant", "content": response.content},
    ]
    continuation = client.messages.create(
        model="claude-opus-5-6",
        max_tokens=4096,
        messages=messages,
        tools=[{"type": "web_search_20250305", "name": "web_search"}],
    )
```

Your application should handle `pause_turn` in any agent loop that uses server tools. For a loop that handles repeated pauses and sends the container ID back, see [Implement retry logic for pause_turn](#implement-retry-logic-for-pause-turn).

### refusal

Claude declined to generate a response. Safety classifiers return this stop reason as a normal HTTP 200 response, not an error.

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
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "[Unsafe request]"}],
)

if response.stop_reason == "refusal":
    # Claude declined to respond
    print("Claude was unable to process this request")
    # Consider rephrasing or modifying the request
```

On a refusal, the [`stop_details`](../Endpoints/messages-create.md#message.stop_details)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. object identifies the policy category that triggered it. [Refusal categories](build-with-claude-refusals-and-fallback-reference-categories.md) lists the categories, and [Refusals and fallback](build-with-claude-refusals-and-fallback.md#refusal-response) shows the full refusal response shape. `stop_details` is `null` for all stop reasons other than `refusal`.

You can usually get a response by retrying the refused request on another Claude model. For a `reasoning_extraction` refusal, change the prompt to [keep reasoning in thinking blocks](build-with-claude-refusals-and-fallback-reference-categories.md#reasoning-extraction) instead.

To set up the retry, [pick a fallback approach](build-with-claude-refusals-and-fallback.md#picking-a-fallback-approach) that your platform and model support. If you build the retry yourself, [fallback credit](build-with-claude-fallback-credit.md) can save you from paying the prompt-cache cost twice. See [where fallback credit works](build-with-claude-fallback-credit.md#feature-availability).

### model_context_window_exceeded

Claude stopped because it reached the model’s context window limit. This lets you request the maximum possible tokens without knowing the exact input size.

On Claude 4.5 and later models, the API can return this value. On earlier models, add the `model-context-window-exceeded-2025-08-26` [beta header](../Endpoints/beta-headers.md) to enable it.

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

# Request with maximum tokens to get as much as possible
response = client.beta.messages.create(
    model="claude-opus-5-6",
    max_tokens=20000,  # Python SDK requires streaming for max_tokens above ~21k
    messages=[
        {"role": "user", "content": "Large input that uses most of context window..."}
    ],
)

if response.stop_reason == "model_context_window_exceeded":
    # Response hit context window limit before max_tokens
    print("Response reached model's context window limit")
    # The response is still valid but was limited by context window
```

### schema_enforcement_failed

Claude’s output never matched your schema. On models later than Claude 5.5, a request with [structured outputs](build-with-claude-structured-outputs.md) or [strict tool use](../Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md) can return this stop reason as an HTTP 200 response.

`content` can be empty or cut short. Discard the response, and don’t run its tool calls. You’re billed for the response. For the next steps, an example, and the requests that return an error instead, see [Handling output that never matches a schema](build-with-claude-structured-outputs-output-that-never-matches.md).

## Best practices for handling stop reasons

### Always check stop_reason

Make it a habit to check the `stop_reason` in your response handling logic:

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
def handle_response(response):
    match response.stop_reason:
        case "tool_use":
            return handle_tool_use(response)
        case "max_tokens":
            return handle_truncation(response)
        case "model_context_window_exceeded":
            return handle_context_limit(response)
        case "pause_turn":
            return handle_pause(response)
        case "refusal":
            return handle_refusal(response)
        case _:
            # Handle end_turn and other cases
            return next(
                (block.text for block in response.content if block.type == "text"),
                "",
            )
```

These examples treat any other value as a complete response. On models later than Claude 5.5, add a case for [`schema_enforcement_failed`](#schema-enforcement-failed) if you use structured outputs or strict tools.

### Handle truncated responses gracefully

When a response is truncated because of token limits or the context window, append a notice so the reader knows the output is incomplete. To continue generating from where the response left off instead, see [Ensuring complete responses](#ensuring-complete-responses).

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
def handle_truncated_response(response):
    text = next((block.text for block in response.content if block.type == "text"), "")
    if response.stop_reason in ["max_tokens", "model_context_window_exceeded"]:
        if response.stop_reason == "max_tokens":
            note = "[Response truncated due to max_tokens limit]"
        else:
            note = "[Response truncated due to context window limit]"
        return f"{text}\n\n{note}"
    return text
```

### Implement retry logic for pause_turn

When you use [server tools](../Agents-Tools/agents-and-tools-tool-use-server-tools.md), the API might return `pause_turn` if the server-side sampling loop reaches its iteration limit (default 10). Handle this by adding the paused response to your messages unchanged and sending the request again. If the response includes a `container`, [send its ID back](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#container-reuse) as well. Without it, the next request starts a new container, and files from earlier in the turn are lost.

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


def handle_server_tool_conversation(client, user_query, tools, max_requests=5):
    messages = [{"role": "user", "content": user_query}]
    container_id = None

    for _ in range(max_requests):
        response = client.messages.create(
            model="claude-opus-5-6",
            max_tokens=4096,
            messages=messages,
            tools=tools,
            container=container_id,
        )

        if response.stop_reason != "pause_turn":
            # Not paused: return the response
            return response

        # pause_turn: add the paused response as an assistant message, then continue
        messages.append({"role": "assistant", "content": response.content})

        # If the tools ran in a container, send its ID back so its files are kept
        if response.container:
            container_id = response.container.id

    # Still paused after max_requests requests: return the last response
    return response


response = handle_server_tool_conversation(
    client,
    "Use the code execution tool to find the 1,000th prime number.",
    [{"type": "code_execution_20250825", "name": "code_execution"}],
)
print(response.stop_reason)
```

The function returns the last response, which holds only the final part of the turn. To show the whole turn or to continue the conversation, keep the paused responses as well.

## Stop reasons versus errors

It’s important to distinguish between `stop_reason` values and actual errors:

### Stop reasons (successful responses)

- Part of the response body
- Indicate why generation stopped normally
- Response contains valid content, unless the stop reason is [`schema_enforcement_failed`](#schema-enforcement-failed)

### Errors (failed requests)

- HTTP status codes 4xx or 5xx
- Indicate request processing failures
- Response contains error details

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

try:
    response = client.messages.create(
        model="claude-opus-5-6",
        max_tokens=1024,
        messages=[{"role": "user", "content": "Hello!"}],
    )

    # Handle successful response with stop_reason
    if response.stop_reason == "max_tokens":
        print("Response was truncated")

except anthropic.APIStatusError as e:
    # Handle actual errors
    match e.status_code:
        case 429:
            print("Rate limit exceeded")
        case 500:
            print("Server error")
```

## Streaming considerations

When using streaming, `stop_reason` is:

- `null` in the initial `message_start` event
- Provided in the `message_delta` event
- Not provided in any other events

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

with client.messages.stream(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
) as stream:
    for event in stream:
        if event.type == "message_delta":
            stop_reason = event.delta.stop_reason
            if stop_reason:
                print(f"Stream ended with: {stop_reason}")
```

## Common patterns

### Handling tool use workflows



**Simpler with tool runner:** The following example shows manual tool handling. For most use cases, the [tool runner](../Agents-Tools/agents-and-tools-tool-use-tool-runner.md) automatically handles tool execution with much less code.

Neither the following loop nor the tool runner supports async tools. The loop ends at the first response whose `stop_reason` isn’t `tool_use`, and a tool call can still be running then. For a loop that supports them, see [Build an async tool loop](../Agents-Tools/agents-and-tools-tool-use-async-tool-loop.md).

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
def complete_tool_workflow(client, user_query, tools):
    messages = [{"role": "user", "content": user_query}]

    while True:
        response = client.messages.create(
            model="claude-opus-5-6",
            max_tokens=1024,
            messages=messages,
            tools=tools,
        )

        if response.stop_reason == "tool_use":
            # Run tools and continue
            tool_results = execute_tools(response.content)
            messages.append({"role": "assistant", "content": response.content})
            messages.append({"role": "user", "content": tool_results})
        else:
            # Final response
            return response
```

### Ensuring complete responses

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
def get_complete_response(client, prompt, max_attempts=3):
    messages = [{"role": "user", "content": prompt}]
    full_response = ""

    for _ in range(max_attempts):
        response = client.messages.create(
            model="claude-opus-5-6", messages=messages, max_tokens=4096
        )

        full_response += next(
            (block.text for block in response.content if block.type == "text"), ""
        )

        if response.stop_reason != "max_tokens":
            break

        # Continue from where it left off
        messages = [
            {"role": "user", "content": prompt},
            {"role": "assistant", "content": full_response},
            {"role": "user", "content": "Please continue from where you left off."},
        ]

    return full_response
```

### Getting maximum tokens without knowing input size

With the `model_context_window_exceeded` stop reason, you can request the maximum possible tokens without calculating input size:

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
def get_max_possible_tokens(client, prompt):
    """
    Get as many tokens as possible within the model's context window
    without needing to calculate input token count
    """
    response = client.beta.messages.create(
        model="claude-opus-5-6",
        messages=[{"role": "user", "content": prompt}],
        max_tokens=20000,  # Python SDK requires streaming for max_tokens above ~21k
    )

    match response.stop_reason:
        case "model_context_window_exceeded":
            # Got the maximum possible tokens given input size
            print(
                f"Generated {response.usage.output_tokens} tokens (context limit reached)"
            )
        case "max_tokens":
            # Got exactly the requested tokens
            print(
                f"Generated {response.usage.output_tokens} tokens (max_tokens reached)"
            )
        case _:
            # Natural completion
            print(
                f"Generated {response.usage.output_tokens} tokens (natural completion)"
            )

    return next((block.text for block in response.content if block.type == "text"), "")
```

## Next steps



[Refusals and fallback](build-with-claude-refusals-and-fallback.md)

Retry refused requests on a fallback model, server-side or in your client.



[Tool runner (SDK)](../Agents-Tools/agents-and-tools-tool-use-tool-runner.md)

Let the SDK manage the `tool_use` loop, result formatting, and retries for you.



[Streaming messages](build-with-claude-streaming.md)

Read `stop_reason` from the `message_delta` event when streaming.



[Errors](../Endpoints/errors.md)

Handle 4xx and 5xx HTTP errors, which are distinct from stop reasons.

[PreviousStreaming messages](build-with-claude-streaming.md)[NextManaged Agents](../Other/managed-agents-overview.md)
