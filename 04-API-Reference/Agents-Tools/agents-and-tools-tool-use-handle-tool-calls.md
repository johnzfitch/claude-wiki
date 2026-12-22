---
title: "Handle tool calls - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-22T06:28:17Z"
tags: ["api", "cli"]
---

2.  [Tool use](agents-and-tools-tool-use-overview.md)

# Handle tool calls

Parse tool_use blocks, format tool_result responses, and handle errors with is_error.

`tool_use`get_weather

Your app runs it

`tool_result`**

When Claude’s response contains `tool_use` blocks, your code runs each tool and sends back `tool_result` blocks, including any errors. Write this code yourself when you need custom control over tool execution. Otherwise, use the SDK’s [tool runner](agents-and-tools-tool-use-tool-runner.md), which runs the tools and sends the results for you.

Claude’s response differs based on whether it uses a [client or server tool](agents-and-tools-tool-use-overview.md#how-tool-use-works).

## Handling results from client tools

The response has a `stop_reason` of `tool_use` and one or more `tool_use` content blocks that include:

- `id`: A unique identifier for this particular tool use block. This is used to match up the tool results later.
- `name`: The name of the tool being used.
- `input`: An object containing the input being passed to the tool, conforming to the tool’s `input_schema`.

A `tool_use` block for a member of the [computer use](agents-and-tools-tool-use-computer-use-tool.md) or [browser use](agents-and-tools-tool-use-browser-use-tool.md) toolset also carries a `toolset_name` field (`"computer"` or `"browser"`). Its `name` is the member tool Claude is calling, such as `screenshot` or `navigate`, so dispatch those blocks on both fields.

### Example API response with a \`tool_use\` content block

JSON



```python
{
  "id": "msg_01Aq9w938a90dw8q",
  "model": "claude-opus-5-6",
  "stop_reason": "tool_use",
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "I'll check the current weather in San Francisco for you."
    },
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "get_weather",
      "input": { "location": "San Francisco, CA", "unit": "celsius" }
    }
  ]
}
```

When you receive a tool use response for a client tool and its stop reason is `tool_use`, follow these steps:

1.  For each `tool_use` block, run the tool that the block names, passing in its `input`.
2.  In a new request, keep the earlier messages and add the response’s `content` unchanged as an `assistant` message.
3.  Add a `user` message with one `tool_result` block for each `tool_use` block in that content, even if the tool failed.
4.  Send the request with the same `tools` as the first request. Claude uses the tool results to continue its response.
5.  If the next response’s `stop_reason` is also `tool_use`, repeat these steps. For other values, see the [stop reason quick reference](../Guides/build-with-claude-handling-stop-reasons.md#quick-reference).

For these steps as complete programs, see [Tutorial: Build a tool-using agent](agents-and-tools-tool-use-build-a-tool-using-agent.md).

Each `tool_result` block has `type` set to `tool_result`, plus these fields:

- `tool_use_id`: The `id` of the `tool_use` block that this result answers.
- `content` (optional): The result of the tool as a string or a list of content blocks. These content blocks can use the `text`, `image`, `document`, or [`search_result`](../Guides/build-with-claude-search-results.md) types.
- `is_error` (optional): Set to `true` if the tool failed or the call was invalid.

For example, a successful tool result looks like this:

JSON



```python
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": "15 degrees"
    }
  ]
}
```

A `tool_result` block can also have an optional `status` field. With it, you answer a slow custom tool’s call before the tool finishes and send its result in a later `tool_result` block. See [Make tool calls async](agents-and-tools-tool-use-make-tool-calls-async.md) for the field’s values and for what else the request and your loop need.

A `tool_result` that answers a computer use or browser use member block must also echo the same `toolset_name` value as the `tool_use` block; a member result that omits it is rejected. Its `content` is also narrower: a member result may contain only `text` and `image` blocks, and a browser use result may add one [`browser_state`](agents-and-tools-tool-use-browser-use-tool.md#track-tabs-and-page-state) block (the [tab-management members](agents-and-tools-tool-use-browser-use-tool.md#tab-management-results) return only that block).



**Important formatting requirements:**

- Tool result blocks must immediately follow their corresponding tool use blocks in the message history. You cannot include any messages between the assistant’s tool use message and the user’s tool result message. With async tools, this rule applies to a call’s first `tool_result` block. Later blocks for that call go in later messages: see [Send a late result](agents-and-tools-tool-use-make-tool-calls-async.md#send-a-late-result) in Make tool calls async.
- In the user message containing tool results, the `tool_result` blocks must come FIRST in the content array. Any text must come AFTER all tool results.
- If the assistant turn also called a [server tool](agents-and-tools-tool-use-server-tools.md) that has no result block yet, the user message must contain only `tool_result` blocks. Text after the results ends the turn early; for a server tool Claude called directly, the request then fails with a 400 error that names the unresolved server tool. See [Stop reasons and fallback](../Guides/build-with-claude-handling-stop-reasons.md#tool-use).

If you receive an error such as “tool_use ids were found without tool_result blocks immediately after”, check that your tool results are formatted correctly.



Tool results often carry content from sources outside your control: webpages, inbound email, user uploads, third-party APIs. Treat that content as untrusted: an attacker who can influence it might embed instructions that try to redirect Claude (indirect prompt injection). Keep untrusted content inside `tool_result` blocks rather than `system` prompts or plain user `text` blocks, and see [Mitigate jailbreaks and prompt injections](../Test-Evaluate/test-and-evaluate-strengthen-guardrails-mitigate-jailbreaks.md#indirect-prompt-injection) for further hardening.

### Example of tool result with images

JSON



```python
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": [
        { "type": "text", "text": "15 degrees" },
        {
          "type": "image",
          "source": {
            "type": "base64",
            "media_type": "image/jpeg",
            "data": "/9j/4AAQSkZJRg..."
          }
        }
      ]
    }
  ]
}
```

### Example of empty tool result

JSON



```python
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9"
    }
  ]
}
```

### Example of tool result with documents

JSON



```python
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": [
        { "type": "text", "text": "The weather is" },
        {
          "type": "document",
          "source": {
            "type": "text",
            "media_type": "text/plain",
            "data": "15 degrees"
          }
        }
      ]
    }
  ]
}
```

### Example of text before and after a tool result

For example, this causes a 400 error:

```python
{
  "role": "user",
  "content": [
    { "type": "text", "text": "Here are the results:" }, // ❌ Text before tool_result
    { "type": "tool_result", "tool_use_id": "toolu_01" /* ... */ }
  ]
}
```



This is correct when the assistant turn calls only client tools:

```python
{
  "role": "user",
  "content": [
    { "type": "tool_result", "tool_use_id": "toolu_01" /* ... */ },
    { "type": "text", "text": "What should I do next?" } // ✅ Text after tool_result
  ]
}
```



## Handling results from server tools

Claude runs the tool internally and incorporates the results directly into its response without requiring additional user interaction.



A response can contain both a client `tool_use` block and a `server_tool_use` block that has no result block. That server tool call is not complete yet, and its result block arrives in a later response. Reply with a user message that contains only the `tool_result` blocks for the client tools and keep the same `tools` array; for a server tool Claude called directly, the API runs it on that request and the next response starts with its result block. See [Stop reasons and fallback](../Guides/build-with-claude-handling-stop-reasons.md#tool-use).



**Differences from other APIs**

Unlike APIs that separate tool use or use special roles like `tool` or `function`, the Claude API integrates tools directly into the `user` and `assistant` message structure.

Messages contain arrays of `text`, `image`, `tool_use`, and `tool_result` blocks. `user` messages include client content and `tool_result`, whereas `assistant` messages contain AI-generated content and `tool_use`.

## Handling errors with is_error

When a client tool fails or a call is invalid, send a `tool_result` block with `is_error` set to `true`. Claude might then call the tool again with a new `tool_use` block, so limit how many retries your loop allows.

### Tool execution error

If the tool itself throws an error during execution (for example, a network error when fetching weather data), you can return the error message in the `content` along with `"is_error": true`:

JSON



```python
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": "ConnectionError: the weather service API is not available (HTTP 500)",
      "is_error": true
    }
  ]
}
```

Claude can then call the tool again or tell the user what happened. For example, Claude might say “I’m sorry, I was unable to retrieve the current weather because the weather service API is not available. Please try again later.”



Write instructive error messages. Instead of generic errors such as `"failed"`, include what went wrong and what Claude should try next (for example, `"Rate limit exceeded. Retry after 60 seconds."`). This gives Claude the context it needs to recover or adapt without guessing.

### Invalid tool call

If Claude’s attempted use of a tool is invalid (for example, missing required parameters), it usually means that there wasn’t enough information for Claude to use the tool correctly. The best approach during development is to try the request again with more-detailed `description` values in your tool definitions.

However, you can also continue the conversation with a `tool_result` that indicates the error:

JSON



```python
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
      "content": "Error: Missing required 'location' parameter",
      "is_error": true
    }
  ]
}
```

Claude can then call the tool again with the missing information filled in.



To have tool inputs follow your schema, use [strict tool use](agents-and-tools-tool-use-strict-tool-use.md) with `strict: true` on your tool definitions.

### Server tool errors

Unlike with client tools, you don’t send `is_error` results for server tools. When a server tool hits an error, such as a network issue during web search, the API returns the error inside the tool’s result block. In most cases, Claude then continues with another approach or an explanation for the user.

For web search error codes, see [Web search tool errors](agents-and-tools-tool-use-web-search-tool.md#errors).

## Next steps



[Parallel tool use](agents-and-tools-tool-use-parallel-tool-use.md)

Handle responses where Claude calls several tools in a single turn.



[Tool runner (SDK)](agents-and-tools-tool-use-tool-runner.md)

Let the SDK manage the `tool_use` loop, result formatting, and retries for you.



[Define tools](agents-and-tools-tool-use-implement-tool-use.md)

Write schemas and descriptions that steer Claude toward the right tool.

[PreviousDefine tools](agents-and-tools-tool-use-implement-tool-use.md)[NextParallel tool use](agents-and-tools-tool-use-parallel-tool-use.md)
