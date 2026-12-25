---
title: "Define tools"
source_url: https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools
description: "Specify tool schemas, write effective descriptions, and control when Claude calls your tools."
updated: 2026-12-06
---

# Define tools

**API support**: Usage differs by product.

* **Messages API**: Define them in the request’s `tools`, and send the results as `tool_result` blocks.
* **Managed Agents**: Declare them on the agent with `type` `"custom"`; calls arrive as `agent.custom_tool_use` events.

## Prerequisites

* Familiarity with the [tool use overview](overview.md)
* A Claude API key and a working SDK or cURL setup

> [!TIP]
> If using Claude with tool use and thinking, see [Thinking](../../build-with-claude/thinking.md) for more information.

## Specifying client tools

Client tools are specified in the `tools` top-level parameter of the API request. Anthropic-schema client tools, such as the bash and text editor tools, are declared by a date-versioned `type`; see each tool’s page, linked from the [Tool reference](tool-reference.md), for the fields it accepts. The computer use and browser use tools are [client toolsets](tool-reference.md#client-toolsets): a single entry with no `name` that declares a fixed set of member tools. A user-defined tool definition includes:

| Parameter | Description |
| --- | --- |
| `name` | The name of the tool. Must match the regex `^[a-zA-Z0-9_-]{1,128}$`. |
| `description` | A detailed plain text description of what the tool does, when it should be used, and how it behaves. |
| `input_schema` | A [JSON Schema](https://json-schema.org/) object defining the expected parameters for the tool. |
| `input_examples` | (Optional) An array of example input objects that show Claude how to use the tool. See [Providing tool use examples](#providing-tool-use-examples). |

For the full set of optional properties available on any single tool definition, including `cache_control`, `strict`, `defer_loading`, and `allowed_callers`, see [Tool definition properties](tool-reference.md#tool-definition-properties). A client toolset entry accepts `cache_control` and `allowed_callers` on the entry and sets `defer_loading` for each member; see [Client toolsets](tool-reference.md#client-toolsets).

**Example simple tool definition**

**JSON**

```json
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

### Tool use system prompt

When you call the Claude API with the `tools` parameter, the API constructs a special system prompt from the tool definitions, tool configuration, and any user-specified system prompt. The constructed prompt is designed to instruct the model to use the specified tool(s) and provide the necessary context for the tool to operate properly:

```text
In this environment you have access to a set of tools you can use to answer the user's question.
{{ FORMATTING INSTRUCTIONS }}
String and scalar parameters should be specified as is, while lists and objects should use JSON format. Note that spaces for string values are not stripped. The output is not expected to be valid XML and is parsed with regular expressions.
Here are the functions available in JSONSchema format:
{{ TOOL DEFINITIONS IN JSON SCHEMA }}
{{ USER SYSTEM PROMPT }}
{{ TOOL CONFIGURATION }}
```

### Best practices for tool definitions

To get the best performance out of Claude when using tools, follow these guidelines:

* **Provide extremely detailed descriptions.** This is by far the most important factor in tool performance. Your descriptions should explain every detail about the tool, including:

  * What the tool does
  * When it should be used (and when it shouldn’t)
  * What each parameter means and how it affects the tool’s behavior
  * Any important caveats or limitations, such as what information the tool does not return if the tool name is unclear. The more context you can give Claude about your tools, the better it will be at determining when and how to use them. Aim for at least 3–4 sentences for each tool description, more if the tool is complex.

* **Prioritize descriptions, but consider using `input_examples` for complex tools.** Clear descriptions are most important, but for tools with complex inputs, nested objects, or format-sensitive parameters, you can use the `input_examples` field to provide schema-validated examples. See [Providing tool use examples](#providing-tool-use-examples) for details.

* **Consolidate related operations into fewer tools.** Rather than creating a separate tool for every action (`create_pr`, `review_pr`, `merge_pr`), group them into a single tool with an `action` parameter. Fewer, more capable tools reduce selection ambiguity and make your tool surface easier for Claude to navigate.

* **Use meaningful namespacing in tool names.** When your tools span multiple services or resources, prefix names with the service (for example, `github_list_prs`, `slack_send_message`). This makes tool selection unambiguous as your library grows, and is especially important when using [tool search](tool-search-tool.md).

* **Design tool responses to return only high-signal information.** Return semantic, stable identifiers (for example, slugs or UUIDs) rather than opaque internal references, and include only the fields Claude needs to reason about its next step. Bloated responses waste context and make it harder for Claude to extract what matters.

* **Ask for an explanation, not reasoning.** If a parameter asks Claude why it is making the call, ask for a short explanation or the supporting evidence. A parameter that asks for the model’s thinking or step-by-step reasoning might lead to a `reasoning_extraction` refusal. See [Reasoning extraction](../../build-with-claude/refusals-and-fallback/reference/categories.md#reasoning-extraction).

**Example of a good tool description**

**JSON**

```json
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

**Example poor tool description**

**JSON**

```json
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

> [!TIP]
> For deeper guidance on tool design (consolidation, naming, and response shaping), see [Writing tools for agents](../../../engineering/writing-tools-for-agents.md).

## Providing tool use examples

You can provide concrete examples of valid tool inputs to show Claude how to use your tools more effectively. This is particularly useful for complex tools with nested objects, optional parameters, or format-sensitive inputs.

### Basic usage

Add an optional `input_examples` field to your tool definition with an array of example input objects. Each example must be valid according to the tool’s `input_schema`:

**cURL**

```bash
curl -sS https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 1024,
    "tools": [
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
              "description": "The unit of temperature"
            }
          },
          "required": ["location"]
        },
        "input_examples": [
          {"location": "San Francisco, CA", "unit": "fahrenheit"},
          {"location": "Tokyo, Japan", "unit": "celsius"},
          {"location": "New York, NY"}
        ]
      }
    ],
    "messages": [
      {"role": "user", "content": "What is the weather like in San Francisco?"}
    ]
  }'
```

**CLI**

```bash
ant messages create <<'YAML'
model: claude-opus-5-6
max_tokens: 1024
tools:
  - name: get_weather
    description: Get the current weather in a given location
    input_schema:
      type: object
      properties:
        location:
          type: string
          description: The city and state, e.g. San Francisco, CA
        unit:
          type: string
          enum: [celsius, fahrenheit]
          description: The unit of temperature
      required: [location]
    input_examples:
      - location: San Francisco, CA
        unit: fahrenheit
      - location: Tokyo, Japan
        unit: celsius
      - location: New York, NY  # 'unit' is optional
messages:
  - role: user
    content: What's the weather like in San Francisco?
YAML
```

**Python**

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

**TypeScript**

```typescript
const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1024,
  tools: [
    {
      name: "get_weather",
      description: "Get the current weather in a given location",
      input_schema: {
        type: "object",
        properties: {
          location: {
            type: "string",
            description: "The city and state, e.g. San Francisco, CA"
          },
          unit: {
            type: "string",
            enum: ["celsius", "fahrenheit"],
            description: "The unit of temperature"
          }
        },
        required: ["location"]
      },
      input_examples: [
        {
          location: "San Francisco, CA",
          unit: "fahrenheit"
        },
        {
          location: "Tokyo, Japan",
          unit: "celsius"
        },
        {
          location: "New York, NY"
          // Demonstrates that 'unit' is optional
        }
      ]
    }
  ],
  messages: [{ role: "user", content: "What's the weather like in San Francisco?" }]
});

console.log(response);
```

**C#**

```csharp
AnthropicClient client = new();

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 1024,
    Tools = [
        new ToolUnion(new Tool()
        {
            Name = "get_weather",
            Description = "Get the current weather in a given location",
            InputSchema = new InputSchema()
            {
                Properties = new Dictionary<string, JsonElement>
                {
                    ["location"] = JsonSerializer.SerializeToElement(new { type = "string", description = "The city and state, e.g. San Francisco, CA" }),
                    ["unit"] = JsonSerializer.SerializeToElement(new { type = "string", @enum = new[] { "celsius", "fahrenheit" }, description = "The unit of temperature" }),
                },
                Required = ["location"],
            },
            InputExamples =
            [
                new Dictionary<string, JsonElement>()
                {
                    { "location", JsonSerializer.SerializeToElement("San Francisco, CA") },
                    { "unit", JsonSerializer.SerializeToElement("fahrenheit") },
                },
                new Dictionary<string, JsonElement>()
                {
                    { "location", JsonSerializer.SerializeToElement("Tokyo, Japan") },
                    { "unit", JsonSerializer.SerializeToElement("celsius") },
                },
                new Dictionary<string, JsonElement>()
                {
                    { "location", JsonSerializer.SerializeToElement("New York, NY") },
                },
            ],
        }),
    ],
    Messages = [new UserMessageParam { Content = "What's the weather like in San Francisco?" }]
};

var message = await client.Messages.Create(parameters);
Console.WriteLine(message);
```

**Go**

```go
client := anthropic.NewClient()

response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 1024,
	Tools: []anthropic.ToolUnionParam{
		{OfTool: &anthropic.ToolParam{
			Name:        "get_weather",
			Description: anthropic.String("Get the current weather in a given location"),
			InputSchema: anthropic.ToolInputSchemaParam{
				Properties: map[string]any{
					"location": map[string]any{
						"type":        "string",
						"description": "The city and state, e.g. San Francisco, CA",
					},
					"unit": map[string]any{
						"type":        "string",
						"enum":        []string{"celsius", "fahrenheit"},
						"description": "The unit of temperature",
					},
				},
				Required: []string{"location"},
			},
			InputExamples: []map[string]any{
				{
					"location": "San Francisco, CA",
					"unit":     "fahrenheit",
				},
				{
					"location": "Tokyo, Japan",
					"unit":     "celsius",
				},
				{
					"location": "New York, NY",
					// Demonstrates that 'unit' is optional
				},
			},
		}},
	},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("What's the weather like in San Francisco?")),
	},
})
if err != nil {
	log.Fatal(err)
}
fmt.Println(response.RawJSON())
```

**Java**

```java
import com.anthropic.models.messages.Tool;
import com.anthropic.models.messages.Tool.InputSchema;
// ...
void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    MessageCreateParams params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        .maxTokens(1024L)
        .addTool(Tool.builder()
            .name("get_weather")
            .description("Get the current weather in a given location")
            .inputSchema(InputSchema.builder()
                .properties(JsonValue.from(Map.of(
                    "location", Map.of(
                        "type", "string",
                        "description", "The city and state, e.g. San Francisco, CA"
                    ),
                    "unit", Map.of(
                        "type", "string",
                        "enum", List.of("celsius", "fahrenheit"),
                        "description", "The unit of temperature"
                    )
                )))
                .required(List.of("location"))
                .build())
            .putAdditionalProperty("input_examples", JsonValue.from(List.of(
                Map.of(
                    "location", "San Francisco, CA",
                    "unit", "fahrenheit"
                ),
                Map.of(
                    "location", "Tokyo, Japan",
                    "unit", "celsius"
                ),
                Map.of(
                    "location", "New York, NY"
                )
            )))
            .build())
        .addUserMessage("What's the weather like in San Francisco?")
        .build();

    Message response = client.messages().create(params);
    IO.println(response);
}
```

**PHP**

```php
$client = new Client();

$message = $client->messages->create(
    maxTokens: 1024,
    messages: [
        ['role' => 'user', 'content' => "What's the weather like in San Francisco?"]
    ],
    model: Model::CLAUDE_OPUS_5_6,
    tools: [
        [
            'name' => 'get_weather',
            'description' => 'Get the current weather in a given location',
            'input_schema' => [
                'type' => 'object',
                'properties' => [
                    'location' => [
                        'type' => 'string',
                        'description' => 'The city and state, e.g. San Francisco, CA'
                    ],
                    'unit' => [
                        'type' => 'string',
                        'enum' => ['celsius', 'fahrenheit'],
                        'description' => 'The unit of temperature'
                    ]
                ],
                'required' => ['location']
            ],
            'input_examples' => [
                [
                    'location' => 'San Francisco, CA',
                    'unit' => 'fahrenheit'
                ],
                [
                    'location' => 'Tokyo, Japan',
                    'unit' => 'celsius'
                ],
                [
                    'location' => 'New York, NY'
                ]
            ]
        ]
    ],
);
```

**Ruby**

```ruby
client = Anthropic::Client.new

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 1024,
  tools: [
    {
      name: "get_weather",
      description: "Get the current weather in a given location",
      input_schema: {
        type: "object",
        properties: {
          location: {
            type: "string",
            description: "The city and state, e.g. San Francisco, CA"
          },
          unit: {
            type: "string",
            enum: ["celsius", "fahrenheit"],
            description: "The unit of temperature"
          }
        },
        required: ["location"]
      },
      input_examples: [
        {
          location: "San Francisco, CA",
          unit: "fahrenheit"
        },
        {
          location: "Tokyo, Japan",
          unit: "celsius"
        },
        {
          location: "New York, NY"
        }
      ]
    }
  ],
  messages: [
    { role: "user", content: "What's the weather like in San Francisco?" }
  ]
)
puts message
```

**Rust**

```rust
// cargo add anthropic schemars --features anthropic/schemars
#[derive(JsonSchema)]
struct GetWeather {
    /// The city and state, e.g. San Francisco, CA
    location: String,
    /// The unit of temperature
    unit: Option<Unit>,
}

#[derive(JsonSchema)]
#[serde(rename_all = "lowercase")]
enum Unit {
    Celsius,
    Fahrenheit,
}

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let tool = Tool::for_type::<GetWeather>("get_weather")
        .description("Get the current weather in a given location")
        .input_examples([
            json!({ "location": "San Francisco, CA", "unit": "fahrenheit" }),
            json!({ "location": "Tokyo, Japan", "unit": "celsius" }),
            json!({ "location": "New York, NY" }), // 'unit' is optional
        ]);

    let question = MessageParam::user("What's the weather like in San Francisco?");
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(1024)
        .messages([question])
        .add_tool(tool)
        .build();
    let response = client.messages().create(params).await?;
    println!("{response:#?}");
    Ok(())
}
```

Examples are included in the prompt alongside your tool schema, showing Claude concrete patterns for well-formed tool calls. These patterns indicate when to include optional parameters, what formats to use, and how to structure complex inputs.

### Requirements and limitations

* **Valid examples:** Validate each example against the tool’s `input_schema` yourself. The API usually returns a 400 error for an invalid example. In some cases, such as a schema with a `pattern`, it skips the check and Claude sees the invalid example.
* **Supported tools:** Input examples work on user-defined tools and some Anthropic-schema client tools. To check which kinds of tools accept them, see the `input_examples` row of the tool reference’s [Tool definition properties](tool-reference.md#tool-definition-properties) table.
* **Token cost:** Each example adds input tokens: about 100 for an example with a few flat values and about 200 for one with nested objects.

## Controlling Claude’s output

### Forcing tool use

Forced tool use makes Claude call a tool even when it could answer directly. To force a call, set the `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) type to `tool` (a tool that you name) or `any` (a tool that Claude picks).

Use an [alternative to forced tool use](#alternatives-to-forced-tool-use) on the following models, which [return a 400 error](../../../api-reference/errors.md#forced-tool-use-not-supported) for both types regardless of thinking settings:

* Claude Fable 5.2 and Claude Fable 5.1
* [Claude Mythos 5.2](../../models/mythos-5-2/overview.md) and [Claude Mythos 5.1](../../models/mythos-5-1/overview.md)
* Claude Opus 5.6 and Claude Opus 5.5
* Claude Sonnet 5.6 and Claude Sonnet 5.5

Other models accept forced tool use. It works with [adaptive thinking](../../build-with-claude/thinking.md) but returns an error with manual [extended thinking](../../build-with-claude/extended-thinking.md) (`thinking: {type: "enabled"}`).

The following request forces a call to `get_weather` on Claude Opus 5:

**cURL**

```bash
curl -sS https://api.anthropic.com/v1/messages \
  -H "content-type: application/json" \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -d '{
    "model": "claude-opus-5",
    "max_tokens": 1024,
    "tools": [
      {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "input_schema": {
          "type": "object",
          "properties": {
            "location": {
              "type": "string",
              "description": "The city and state, e.g. San Francisco, CA"
            }
          },
          "required": ["location"]
        }
      }
    ],
    "tool_choice": {"type": "tool", "name": "get_weather"},
    "messages": [
      {"role": "user", "content": "What is the weather like in San Francisco?"}
    ]
  }'
```

**CLI**

```bash
ant messages create <<'YAML'
model: claude-opus-5
max_tokens: 1024
tools:
  - name: get_weather
    description: Get the current weather in a given location
    input_schema:
      type: object
      properties:
        location:
          type: string
          description: The city and state, e.g. San Francisco, CA
      required: [location]
tool_choice:
  type: tool
  name: get_weather
messages:
  - role: user
    content: What's the weather like in San Francisco?
YAML
```

**Python**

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

**TypeScript**

```typescript
const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-5",
  max_tokens: 1024,
  tools: [
    {
      name: "get_weather",
      description: "Get the current weather in a given location",
      input_schema: {
        type: "object",
        properties: {
          location: {
            type: "string",
            description: "The city and state, e.g. San Francisco, CA"
          }
        },
        required: ["location"]
      }
    }
  ],
  tool_choice: { type: "tool", name: "get_weather" },
  messages: [{ role: "user", content: "What's the weather like in San Francisco?" }]
});

console.log(response);
```

**C#**

```csharp
AnthropicClient client = new();

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus5,
    MaxTokens = 1024,
    Tools = [
        new ToolUnion(new Tool()
        {
            Name = "get_weather",
            Description = "Get the current weather in a given location",
            InputSchema = new InputSchema()
            {
                Properties = new Dictionary<string, JsonElement>
                {
                    ["location"] = JsonSerializer.SerializeToElement(new { type = "string", description = "The city and state, e.g. San Francisco, CA" }),
                },
                Required = ["location"],
            },
        }),
    ],
    ToolChoice = new ToolChoiceTool { Name = "get_weather" },
    Messages = [new UserMessageParam { Content = "What's the weather like in San Francisco?" }]
};

var message = await client.Messages.Create(parameters);
Console.WriteLine(message);
```

**Go**

```go
client := anthropic.NewClient()

response, err := client.Messages.New(context.TODO(), anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5,
	MaxTokens: 1024,
	Tools: []anthropic.ToolUnionParam{
		{OfTool: &anthropic.ToolParam{
			Name:        "get_weather",
			Description: anthropic.String("Get the current weather in a given location"),
			InputSchema: anthropic.ToolInputSchemaParam{
				Properties: map[string]any{
					"location": map[string]any{
						"type":        "string",
						"description": "The city and state, e.g. San Francisco, CA",
					},
				},
				Required: []string{"location"},
			},
		}},
	},
	ToolChoice: anthropic.ToolChoiceUnionParam{OfTool: &anthropic.ToolChoiceToolParam{Name: "get_weather"}},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock("What's the weather like in San Francisco?")),
	},
})
if err != nil {
	log.Fatal(err)
}
fmt.Println(response.RawJSON())
```

**Java**

```java
import com.anthropic.models.messages.Tool;
import com.anthropic.models.messages.Tool.InputSchema;
import com.anthropic.models.messages.ToolChoice;
import com.anthropic.models.messages.ToolChoiceTool;
// ...
void main() {
    AnthropicClient client = AnthropicOkHttpClient.fromEnv();

    MessageCreateParams params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5)
        .maxTokens(1024L)
        .addTool(Tool.builder()
            .name("get_weather")
            .description("Get the current weather in a given location")
            .inputSchema(InputSchema.builder()
                .properties(JsonValue.from(Map.of(
                    "location", Map.of(
                        "type", "string",
                        "description", "The city and state, e.g. San Francisco, CA"
                    )
                )))
                .required(List.of("location"))
                .build())
            .build())
        .toolChoice(ToolChoice.ofTool(ToolChoiceTool.builder()
            .name("get_weather")
            .build()))
        .addUserMessage("What's the weather like in San Francisco?")
        .build();

    Message response = client.messages().create(params);
    IO.println(response);
}
```

**PHP**

```php
$client = new Client();

$message = $client->messages->create(
    maxTokens: 1024,
    messages: [
        ['role' => 'user', 'content' => "What's the weather like in San Francisco?"]
    ],
    model: Model::CLAUDE_OPUS_5,
    toolChoice: ['type' => 'tool', 'name' => 'get_weather'],
    tools: [
        [
            'name' => 'get_weather',
            'description' => 'Get the current weather in a given location',
            'input_schema' => [
                'type' => 'object',
                'properties' => [
                    'location' => [
                        'type' => 'string',
                        'description' => 'The city and state, e.g. San Francisco, CA'
                    ]
                ],
                'required' => ['location']
            ]
        ]
    ],
);
```

**Ruby**

```ruby
client = Anthropic::Client.new

message = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5,
  max_tokens: 1024,
  tools: [
    {
      name: "get_weather",
      description: "Get the current weather in a given location",
      input_schema: {
        type: "object",
        properties: {
          location: {
            type: "string",
            description: "The city and state, e.g. San Francisco, CA"
          }
        },
        required: ["location"]
      }
    }
  ],
  tool_choice: { type: "tool", name: "get_weather" },
  messages: [
    { role: "user", content: "What's the weather like in San Francisco?" }
  ]
)
puts message
```

**Rust**

```rust
// cargo add anthropic schemars --features anthropic/schemars
#[derive(JsonSchema)]
struct GetWeather {
    /// The city and state, e.g. San Francisco, CA
    location: String,
}

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let tool = Tool::for_type::<GetWeather>("get_weather")
        .description("Get the current weather in a given location");

    let question = MessageParam::user("What's the weather like in San Francisco?");
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5)
        .max_tokens(1024)
        .messages([question])
        .add_tool(tool)
        .tool_choice(ToolChoice::tool("get_weather"))
        .build();
    let response = client.messages().create(params).await?;
    println!("{response:#?}");
    Ok(())
}
```

A forced response starts with the `tool_use` block. Claude writes no explanation first, even if you ask for one. Anthropic’s testing suggests that this doesn’t reduce performance. Claude also skips thinking, so the response has no `thinking` block.

To guarantee both a tool call and inputs that match your schema, combine `any` with [strict tool use](strict-tool-use.md) (`strict: true` on your tool definitions).

#### Tool choice options

The `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) parameter has four options:

* **`auto`:** Claude determines whether to call a tool. This is the default when you provide tools.
* **`any`:** Claude must call one of the tools, and it picks which.
* **`tool`:** Claude must call the tool that you name.
* **`none`:** Claude can’t call tools. This is the default when you provide no tools.

This diagram shows how the `auto`, `any`, and `tool` options work:

*[Image: Diagram of three tool_choice options: auto (a tool or a plain response), any (one of the tools), and tool (the named tool)]*

* Tool choice
* tool_choice options
  * \{"type": "auto"}
    * Claude picks one of these
      * get_order_info
      * send_email
      * create_invoice
      * respond without calling a tool
  * \{"type": "any"}
    * Claude must call one of these tools
      * get_order_info
      * send_email
      * create_invoice
    * Not allowed
      * respond without calling a tool
  * \{"type": "tool", "name": "send_email"}
    * Claude must call this tool
      * send_email
    * Not allowed
      * get_order_info
      * create_invoice
      * respond without calling a tool

With [prompt caching](../../build-with-claude/prompt-caching.md#what-invalidates-the-cache), changing `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) between requests invalidates the cached messages. Tool definitions and the system prompt stay cached.

### Alternatives to forced tool use

Leave `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) set to `auto`, which works on every model and lets Claude think or explain before it calls a tool. Then, use the approach that fits your goal:

* **A call to a specific tool:** Ask for the tool in a `user` message, such as `What's the weather like in London? Use the get_weather tool in your response.` Claude might still answer without calling it, so check the response for a `tool_use` block.
* **Tool inputs that match your schema:** Use [strict tool use](strict-tool-use.md).
* **A response in a fixed JSON shape:** Use [structured outputs](../../build-with-claude/structured-outputs.md).

### Model responses with tools

When using tools, Claude often comments on what it’s doing or responds naturally to the user before calling tools.

For example, given the prompt “What’s the weather like in San Francisco right now, and what time is it there?”, Claude might respond with:

**JSON**

```json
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

## Next steps

- [Handle tool calls](handle-tool-calls.md): Parse `tool_use` blocks and format `tool_result` responses.
- [Tool runner (SDK)](tool-runner.md): Let the SDK handle the agentic loop automatically.
- [Tool reference](tool-reference.md): Directory of Anthropic-provided tools and optional properties.

## Availability

Custom tools are available on every model.

### API support

* **[Messages API](../../build-with-claude/working-with-messages.md)**: Define them in the request’s `tools`. Claude’s response contains `tool_use` blocks, and you send the results as `tool_result` blocks in the next request.
* **[Managed Agents](../../managed-agents/overview.md)**: Declare them on the agent with `type` `"custom"`. Calls arrive as `agent.custom_tool_use` events, and you reply to an allowed call with a `user.custom_tool_result` event.

#### Claude API, [Amazon Bedrock](../../build-with-claude/claude-in-amazon-bedrock.md), [Claude Platform on AWS](../../build-with-claude/claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../../build-with-claude/google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../../build-with-claude/working-with-messages.md) | Available | [All models](../../models/overview.md) |
| [Managed Agents](../../managed-agents/overview.md) | Available | All models |

#### [Amazon Bedrock (bedrock-runtime)](../../build-with-claude/claude-on-amazon-bedrock-legacy.md), [Claude Models on Google Cloud (Google managed)](../../build-with-claude/google-cloud/google-managed.md), [Microsoft Foundry](../../build-with-claude/claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../../build-with-claude/working-with-messages.md) | Available | All models |
