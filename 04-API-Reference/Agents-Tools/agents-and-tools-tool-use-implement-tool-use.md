---
title: "Define tools - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-22T06:27:48Z"
tags: ["api", "cli"]
---

2.  [Tool use](agents-and-tools-tool-use-overview.md)

# Define tools

Specify tool schemas, write effective descriptions, and control when Claude calls your tools.

`search_tickets`**

`set_priority`**

`assign_owner`

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

Define them in the request’s `tools`, and send the results as `tool_result` blocks.

Managed Agents

Declare them on the agent with `type` `"custom"`; calls arrive as `agent.custom_tool_use` events.

## Prerequisites

- Familiarity with the [tool use overview](agents-and-tools-tool-use-overview.md)
- A Claude API key and a working SDK or cURL setup



If using Claude with tool use and thinking, see [Thinking](../Guides/build-with-claude-thinking.md) for more information.

## Specifying client tools

Client tools are specified in the `tools` top-level parameter of the API request. Anthropic-schema client tools, such as the bash and text editor tools, are declared by a date-versioned `type`; see each tool’s page, linked from the [Tool reference](agents-and-tools-tool-use-tool-reference.md), for the fields it accepts. The computer use and browser use tools are [client toolsets](agents-and-tools-tool-use-tool-reference.md#client-toolsets): a single entry with no `name` that declares a fixed set of member tools. A user-defined tool definition includes:

| Parameter | Description |
|:---|:---|
| `name` | The name of the tool. Must match the regex `^[a-zA-Z0-9_-]{1,128}$`. |
| `description` | A detailed plain text description of what the tool does, when it should be used, and how it behaves. |
| `input_schema` | A [JSON Schema](https://json-schema.org/) object defining the expected parameters for the tool. |
| `input_examples` | (Optional) An array of example input objects that show Claude how to use the tool. See [Providing tool use examples](#providing-tool-use-examples). |

For the full set of optional properties available on any single tool definition, including `cache_control`, `strict`, `defer_loading`, and `allowed_callers`, see [Tool definition properties](agents-and-tools-tool-use-tool-reference.md#tool-definition-properties). A client toolset entry accepts `cache_control` and `allowed_callers` on the entry and sets `defer_loading` for each member; see [Client toolsets](agents-and-tools-tool-use-tool-reference.md#client-toolsets).

### Example simple tool definition

JSON



```python
{
  "name": "get_weather",
  "description": "Get the current weather in a given location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "The city and state, e.g. San Francisco, CA"
      },
      "unit": {
        "type": "string",
        "enum": ["celsius", "fahrenheit"],
        "description": "The unit of temperature, either 'celsius' or 'fahrenheit'"
      }
    },
    "required": ["location"]
  }
}
```

This tool, named `get_weather`, expects an input object with a required `location` string and an optional `unit` string that must be either `celsius` or `fahrenheit`.

### Tool use system prompt

When you call the Claude API with the `tools` parameter, the API constructs a special system prompt from the tool definitions, tool configuration, and any user-specified system prompt. The constructed prompt is designed to instruct the model to use the specified tool(s) and provide the necessary context for the tool to operate properly:

```
In this environment you have access to a set of tools you can use to answer the user's question.
{{ FORMATTING INSTRUCTIONS }}
String and scalar parameters should be specified as is, while lists and objects should use JSON format. Note that spaces for string values are not stripped. The output is not expected to be valid XML and is parsed with regular expressions.
Here are the functions available in JSONSchema format:
{{ TOOL DEFINITIONS IN JSON SCHEMA }}
{{ USER SYSTEM PROMPT }}
{{ TOOL CONFIGURATION }}
```



### Best practices for tool definitions

To get the best performance out of Claude when using tools, follow these guidelines:

- **Provide extremely detailed descriptions.** This is by far the most important factor in tool performance. Your descriptions should explain every detail about the tool, including:
  - What the tool does
  - When it should be used (and when it shouldn’t)
  - What each parameter means and how it affects the tool’s behavior
  - Any important caveats or limitations, such as what information the tool does not return if the tool name is unclear. The more context you can give Claude about your tools, the better it will be at determining when and how to use them. Aim for at least 3–4 sentences for each tool description, more if the tool is complex.
- **Prioritize descriptions, but consider using `input_examples` for complex tools.** Clear descriptions are most important, but for tools with complex inputs, nested objects, or format-sensitive parameters, you can use the `input_examples` field to provide schema-validated examples. See [Providing tool use examples](#providing-tool-use-examples) for details.
- **Consolidate related operations into fewer tools.** Rather than creating a separate tool for every action (`create_pr`, `review_pr`, `merge_pr`), group them into a single tool with an `action` parameter. Fewer, more capable tools reduce selection ambiguity and make your tool surface easier for Claude to navigate.
- **Use meaningful namespacing in tool names.** When your tools span multiple services or resources, prefix names with the service (for example, `github_list_prs`, `slack_send_message`). This makes tool selection unambiguous as your library grows, and is especially important when using [tool search](agents-and-tools-tool-use-tool-search-tool.md).
- **Design tool responses to return only high-signal information.** Return semantic, stable identifiers (for example, slugs or UUIDs) rather than opaque internal references, and include only the fields Claude needs to reason about its next step. Bloated responses waste context and make it harder for Claude to extract what matters.
- **Ask for an explanation, not reasoning.** If a parameter asks Claude why it is making the call, ask for a short explanation or the supporting evidence. A parameter that asks for the model’s thinking or step-by-step reasoning might lead to a `reasoning_extraction` refusal. See [Reasoning extraction](../Guides/build-with-claude-refusals-and-fallback-reference-categories.md#reasoning-extraction).

### Example of a good tool description

JSON



```python
{
  "name": "get_stock_price",
  "description": "Retrieves the current stock price for a given ticker symbol. The ticker symbol must be a valid symbol for a publicly traded company on a major US stock exchange like NYSE or NASDAQ. The tool will return the latest trade price in USD. It should be used when the user asks about the current or most recent price of a specific stock. It will not provide any other information about the stock or company.",
  "input_schema": {
    "type": "object",
    "properties": {
      "ticker": {
        "type": "string",
        "description": "The stock ticker symbol, e.g. AAPL for Apple Inc."
      }
    },
    "required": ["ticker"]
  }
}
```

### Example poor tool description

JSON



```python
{
  "name": "get_stock_price",
  "description": "Gets the stock price for a ticker.",
  "input_schema": {
    "type": "object",
    "properties": {
      "ticker": {
        "type": "string"
      }
    },
    "required": ["ticker"]
  }
}
```

The good description clearly explains what the tool does, when to use it, what data it returns, and what the `ticker` parameter means. The poor description is too brief and leaves Claude with many open questions about the tool’s behavior and usage.



For deeper guidance on tool design (consolidation, naming, and response shaping), see [Writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents).

## Providing tool use examples

You can provide concrete examples of valid tool inputs to show Claude how to use your tools more effectively. This is particularly useful for complex tools with nested objects, optional parameters, or format-sensitive inputs.

### Basic usage

Add an optional `input_examples` field to your tool definition with an array of example input objects. Each example must be valid according to the tool’s `input_schema`:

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
    tools=[
        {
            "name": "get_weather",
            "description": "Get the current weather in a given location",
            "input_schema": {
                "type": "object",
                "properties": {
                    "location": {
                        "type": "string",
                        "description": "The city and state, e.g. San Francisco, CA",
                    },
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "description": "The unit of temperature",
                    },
                },
                "required": ["location"],
            },
            "input_examples": [
                {"location": "San Francisco, CA", "unit": "fahrenheit"},
                {"location": "Tokyo, Japan", "unit": "celsius"},
                {
                    "location": "New York, NY"  # 'unit' is optional
                },
            ],
        }
    ],
    messages=[{"role": "user", "content": "What's the weather like in San Francisco?"}],
)

print(response)
```

Examples are included in the prompt alongside your tool schema, showing Claude concrete patterns for well-formed tool calls. These patterns indicate when to include optional parameters, what formats to use, and how to structure complex inputs.

### Requirements and limitations

- **Valid examples:** Validate each example against the tool’s `input_schema` yourself. The API usually returns a 400 error for an invalid example. In some cases, such as a schema with a `pattern`, it skips the check and Claude sees the invalid example.
- **Supported tools:** Input examples work on user-defined tools and some Anthropic-schema client tools. To check which kinds of tools accept them, see the `input_examples` row of the tool reference’s [Tool definition properties](agents-and-tools-tool-use-tool-reference.md#tool-definition-properties) table.
- **Token cost:** Each example adds input tokens: about 100 for an example with a few flat values and about 200 for one with nested objects.

## Controlling Claude’s output

### Forcing tool use

Forced tool use makes Claude call a tool even when it could answer directly. To force a call, set the `tool_choice` type to `tool` (a tool that you name) or `any` (a tool that Claude picks).

Use an [alternative to forced tool use](#alternatives-to-forced-tool-use) on the following models, which [return a 400 error](../Endpoints/errors.md#forced-tool-use-not-supported) for both types regardless of thinking settings:

- Claude Fable 5.2 and Claude Fable 5.1
- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) and [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md)
- Claude Opus 5.6 and Claude Opus 5.5
- Claude Sonnet 5.6 and Claude Sonnet 5.5

Other models accept forced tool use. It works with [adaptive thinking](../Guides/build-with-claude-thinking.md) but returns an error with manual [extended thinking](../Guides/build-with-claude-extended-thinking.md) (`thinking: {type: "enabled"}`).

The following request forces a call to `get_weather` on Claude Opus 5:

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

tools = [
    {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {
                    "type": "string",
                    "description": "The city and state, e.g. San Francisco, CA",
                }
            },
            "required": ["location"],
        },
    }
]

response = client.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    tools=tools,
    tool_choice={"type": "tool", "name": "get_weather"},
    messages=[{"role": "user", "content": "What's the weather like in San Francisco?"}],
)

print(response)
```

A forced response starts with the `tool_use` block. Claude writes no explanation first, even if you ask for one. Anthropic’s testing suggests that this doesn’t reduce performance. Claude also skips thinking, so the response has no `thinking` block.

To guarantee both a tool call and inputs that match your schema, combine `any` with [strict tool use](agents-and-tools-tool-use-strict-tool-use.md) (`strict: true` on your tool definitions).

#### Tool choice options

The `tool_choice` parameter has four options:

- **`auto`:** Claude determines whether to call a tool. This is the default when you provide tools.
- **`any`:** Claude must call one of the tools, and it picks which.
- **`tool`:** Claude must call the tool that you name.
- **`none`:** Claude can’t call tools. This is the default when you provide no tools.

This diagram shows how the `auto`, `any`, and `tool` options work:

With [prompt caching](../Guides/build-with-claude-prompt-caching.md#what-invalidates-the-cache), changing `tool_choice` between requests invalidates the cached messages. Tool definitions and the system prompt stay cached.

### Alternatives to forced tool use

Leave `tool_choice` set to `auto`, which works on every model and lets Claude think or explain before it calls a tool. Then, use the approach that fits your goal:

- **A call to a specific tool:** Ask for the tool in a `user` message, such as `What's the weather like in London? Use the get_weather tool in your response.` Claude might still answer without calling it, so check the response for a `tool_use` block.
- **Tool inputs that match your schema:** Use [strict tool use](agents-and-tools-tool-use-strict-tool-use.md).
- **A response in a fixed JSON shape:** Use [structured outputs](../Guides/build-with-claude-structured-outputs.md).

### Model responses with tools

When using tools, Claude often comments on what it’s doing or responds naturally to the user before calling tools.

For example, given the prompt “What’s the weather like in San Francisco right now, and what time is it there?”, Claude might respond with:

JSON



```python
{
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "I'll help you check the current weather and time in San Francisco."
    },
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "get_weather",
      "input": { "location": "San Francisco, CA" }
    }
  ]
}
```

This natural response style helps users understand what Claude is doing and creates a more conversational interaction. You can guide the style and content of these responses through your system prompts and by providing `<examples>` in your prompts.

It’s important to note that Claude might use various phrasings and approaches when explaining its actions. Your code should treat these responses like any other assistant-generated text, and not rely on specific formatting conventions.

## Next steps

[Handle tool calls](agents-and-tools-tool-use-handle-tool-calls.md)

Parse `tool_use` blocks and format `tool_result` responses.

[Tool runner (SDK)](agents-and-tools-tool-use-tool-runner.md)

Let the SDK handle the agentic loop automatically.

[Tool reference](agents-and-tools-tool-use-tool-reference.md)

Directory of Anthropic-provided tools and optional properties.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

APIs  
- Messages API
- Managed Agents

Models  
- All models

Amazon Bedrock

APIs  
- Messages API
- Managed Agents

Models  
- All models

Amazon Bedrock (bedrock-runtime)

API  
- Messages API

Models  
- All models

Claude Platform on AWS

APIs  
- Messages API
- Managed Agents

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

APIs  
- Messages API
- Managed Agents

Models  
- All models

Claude Models on Google Cloud (Google managed)

API  
- Messages API

Models  
- All models

Microsoft Foundry

API  
- Messages API

Models  
- All models

[PreviousTroubleshooting tool use](agents-and-tools-tool-use-troubleshooting-tool-use.md)[NextHandle tool calls](agents-and-tools-tool-use-handle-tool-calls.md)
