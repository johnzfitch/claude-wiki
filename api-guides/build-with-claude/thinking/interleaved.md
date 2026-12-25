---
title: "Interleaved thinking"
source_url: https://platform.claude.com/docs/en/build-with-claude/thinking/interleaved
description: "Claude thinks between tool calls, so that each step builds on what the last result showed."
updated: 2026-12-21
---

# Interleaved thinking

**API support**: Usage differs by product.

* **Messages API**: On by default. Part of adaptive thinking.
* **Managed Agents**: Always on. Part of adaptive thinking, which Managed Agents sets.

Interleaved thinking is thinking that happens between tool calls. After a tool returns, Claude can reason about the result before it makes the next call or answers. Agents then adjust their plan to what they find, instead of following the plan that they started with.

## When interleaved thinking affects you

Interleaved thinking matters when you:

* Build an agent whose next step depends on what a tool returns
* See reasoning appear partway through a loop of tool calls
* Set output limits or estimate cost for a task with many tool calls

Use [progress updates](progress-updates.md) when you want a status line for users between calls and no reasoning on screen.

## What interleaved thinking does

Without interleaved thinking, Claude thinks once, at the start of its turn. With it, Claude can think again after each result. Interleaved thinking is part of [adaptive thinking](adaptive.md), so Claude determines when a result needs more thought. It changes where thinking appears, and Claude can chain tool calls with or without it.

*[Image: Two lanes: one thinks only before the first tool call, and the other also thinks after each result]*

Two lanes side by side, Thinking once and Interleaved thinking, in four steps. Step 1: the user asks whether product MUG-7 will sell out before a reorder lands. Step 2: in both lanes, Claude thinks, then calls get_record for MUG-7, and the result shows a stock of 140 and weekly sales of 20, 35, and 61. Step 3: the first lane calls get_record for supplier SUP-2 at once. The second lane first thinks that sales are climbing, so an average would be too low, and then makes the same call. The lead time is 2 weeks. Step 4: the first lane answers that stock should last the 2 weeks. The second lane thinks that 2 weeks of this growth need more than 140 units, and answers that the product is likely to sell out in the second week. The case is made up.

## Read thinking between tool calls

Set `display` to `"summarized"` and read the thinking blocks in each response of the loop. This request returns a tool result, and the response can start with thinking about it.

**cURL**

```bash
# The token comes from ant auth login. A workload or key holder sends its own credential.
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "thinking": {"type": "adaptive", "display": "summarized"},
    "tools": [{
      "name": "get_record",
      "description": "Get a product or supplier record by ID.",
      "input_schema": {
        "type": "object",
        "properties": {"id": {"type": "string"}},
        "required": ["id"]
      }
    }],
    "messages": [
      {"role": "user", "content": "Will product MUG-7 sell out before a reorder lands?"},
      {"role": "assistant", "content": [{
        "type": "tool_use",
        "id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
        "name": "get_record",
        "input": {"id": "MUG-7"}
      }]},
      {"role": "user", "content": [{
        "type": "tool_result",
        "tool_use_id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
        "content": "stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5"
      }]}
    ]
  }'
```

**CLI**

```bash
ant messages create <<'YAML'
model: claude-opus-5-6
max_tokens: 16000
thinking:
  type: adaptive
  display: summarized
tools:
  - name: get_record
    description: Get a product or supplier record by ID.
    input_schema:
      type: object
      properties:
        id: {type: string}
      required: [id]
messages:
  - role: user
    content: Will product MUG-7 sell out before a reorder lands?
  - role: assistant
    content:
      - type: tool_use
        id: toolu_01D7FLrfh4GYq7yT1ULFeyMV
        name: get_record
        input: {id: MUG-7}
  - role: user
    content:
      - type: tool_result
        tool_use_id: toolu_01D7FLrfh4GYq7yT1ULFeyMV
        content: "stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5"
YAML
```

**Python**

```python
client = anthropic.Anthropic()

tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "summarized"},
    tools=[
        {
            "name": "get_record",
            "description": "Get a product or supplier record by ID.",
            "input_schema": {
                "type": "object",
                "properties": {"id": {"type": "string"}},
                "required": ["id"],
            },
        }
    ],
    messages=[
        {
            "role": "user",
            "content": "Will product MUG-7 sell out before a reorder lands?",
        },
        # Claude's first response. Send it back whole, with any thinking
        # blocks.
        {
            "role": "assistant",
            "content": [
                {
                    "type": "tool_use",
                    "id": tool_use_id,
                    "name": "get_record",
                    "input": {"id": "MUG-7"},
                }
            ],
        },
        {
            "role": "user",
            "content": [
                {
                    "type": "tool_result",
                    "tool_use_id": tool_use_id,
                    "content": "stock: 140, sales by week: 20, 35, 61, "
                    "suppliers: SUP-2, SUP-5",
                }
            ],
        },
    ],
)

for block in response.content:
    match block.type:
        case "thinking" if block.thinking:
            print(f"Thinking: {block.thinking}")
        case "tool_use":
            print(f"Tool call: {block.name}")
        case "text":
            print(block.text)
```

**TypeScript**

```typescript
const client = new Anthropic();

const toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  thinking: { type: "adaptive", display: "summarized" },
  tools: [
    {
      name: "get_record",
      description: "Get a product or supplier record by ID.",
      input_schema: {
        type: "object",
        properties: { id: { type: "string" } },
        required: ["id"]
      }
    }
  ],
  messages: [
    {
      role: "user",
      content: "Will product MUG-7 sell out before a reorder lands?"
    },
    // Claude's first response. Send it back whole, with any thinking blocks.
    {
      role: "assistant",
      content: [
        {
          type: "tool_use",
          id: toolUseId,
          name: "get_record",
          input: { id: "MUG-7" }
        }
      ]
    },
    {
      role: "user",
      content: [
        {
          type: "tool_result",
          tool_use_id: toolUseId,
          content: "stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5"
        }
      ]
    }
  ]
});

for (const block of response.content) {
  switch (block.type) {
    case "thinking":
      if (block.thinking) {
        console.log(`Thinking: ${block.thinking}`);
      }
      break;
    case "tool_use":
      console.log(`Tool call: ${block.name}`);
      break;
    case "text":
      console.log(block.text);
      break;
  }
}
```

**C#**

```csharp
AnthropicClient client = new();

var toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

var response = await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    MaxTokens = 16000,
    Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized },
    Tools =
    [
        new Tool
        {
            Name = "get_record",
            Description = "Get a product or supplier record by ID.",
            InputSchema = new InputSchema
            {
                Properties = new Dictionary<string, JsonElement>
                {
                    ["id"] = JsonSerializer.SerializeToElement(
                        new { type = "string" }
                    ),
                },
                Required = ["id"],
            },
        },
    ],
    Messages =
    [
        new UserMessageParam
        {
            Content = "Will product MUG-7 sell out before a reorder lands?",
        },
        // Claude's first response. Send it back whole, with any thinking
        // blocks.
        new AssistantMessageParam
        {
            Content = new List<ContentBlockParam>
            {
                new ToolUseBlockParam
                {
                    ID = toolUseId,
                    Name = "get_record",
                    Input = new Dictionary<string, JsonElement>
                    {
                        ["id"] = JsonSerializer.SerializeToElement("MUG-7"),
                    },
                },
            },
        },
        new UserMessageParam
        {
            Content = new List<ContentBlockParam>
            {
                new ToolResultBlockParam(toolUseId)
                {
                    Content = "stock: 140, sales by week: 20, 35, 61, "
                        + "suppliers: SUP-2, SUP-5",
                },
            },
        },
    ],
});

foreach (var block in response.Content)
{
    if (block.TryPickThinking(out var thinking) && thinking.Thinking != "")
    {
        Console.WriteLine($"Thinking: {thinking.Thinking}");
    }
    else if (block.TryPickToolUse(out var toolUse))
    {
        Console.WriteLine($"Tool call: {toolUse.Name}");
    }
    else if (block.TryPickText(out var text))
    {
        Console.WriteLine(text.Text);
    }
}
```

**Go**

```go
client := anthropic.NewClient()

question := "Will product MUG-7 sell out before a reorder lands?"
toolUseID := "toolu_01D7FLrfh4GYq7yT1ULFeyMV"
toolInput := map[string]any{"id": "MUG-7"}
toolResult := "stock: 140, sales by week: 20, 35, 61, " +
	"suppliers: SUP-2, SUP-5"

ctx := context.Background()
response, err := client.Messages.New(ctx, anthropic.MessageNewParams{
	Model:     anthropic.ModelClaudeOpus5_6,
	MaxTokens: 16000,
	Thinking: anthropic.ThinkingConfigParamUnion{
		OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{
			Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized,
		},
	},
	Tools: []anthropic.ToolUnionParam{{
		OfTool: &anthropic.ToolParam{
			Name: "get_record",
			Description: anthropic.String(
				"Get a product or supplier record by ID.",
			),
			InputSchema: anthropic.ToolInputSchemaParam{
				Properties: map[string]any{
					"id": map[string]any{"type": "string"},
				},
				Required: []string{"id"},
			},
		},
	}},
	Messages: []anthropic.MessageParam{
		anthropic.NewUserMessage(anthropic.NewTextBlock(question)),
		// Claude's first response. Send it back whole, with any thinking
		// blocks.
		anthropic.NewAssistantMessage(
			anthropic.NewToolUseBlock(toolUseID, toolInput, "get_record"),
		),
		anthropic.NewUserMessage(
			anthropic.NewToolResultBlock(toolUseID, toolResult, false),
		),
	},
})
if err != nil {
	log.Fatal(err)
}

for _, block := range response.Content {
	switch block := block.AsAny().(type) {
	case anthropic.ThinkingBlock:
		if block.Thinking != "" {
			fmt.Println("Thinking:", block.Thinking)
		}
	case anthropic.ToolUseBlock:
		fmt.Println("Tool call:", block.Name)
	case anthropic.TextBlock:
		fmt.Println(block.Text)
	}
}
```

**Java**

```java
AnthropicClient client = AnthropicOkHttpClient.fromEnv();

String toolUseId = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

MessageCreateParams params = MessageCreateParams.builder()
    .model(Model.CLAUDE_OPUS_5_6)
    .maxTokens(16000L)
    .thinking(ThinkingConfigAdaptive.builder()
        .display(ThinkingConfigAdaptive.Display.SUMMARIZED)
        .build())
    .addTool(Tool.builder()
        .name("get_record")
        .description("Get a product or supplier record by ID.")
        .inputSchema(Tool.InputSchema.builder()
            .properties(
                JsonValue.from(Map.of("id", Map.of("type", "string"))))
            .required(List.of("id"))
            .build())
        .build())
    .addUserMessage("Will product MUG-7 sell out before a reorder lands?")
    // Claude's first response. Send it back whole, with any thinking
    // blocks.
    .addAssistantMessageOfContentBlockParams(List.of(
        ContentBlockParam.ofToolUse(ToolUseBlockParam.builder()
            .id(toolUseId)
            .name("get_record")
            .input(ToolUseBlockParam.Input.builder()
                .putAdditionalProperty("id", JsonValue.from("MUG-7"))
                .build())
            .build())))
    .addUserMessageOfContentBlockParams(List.of(
        ContentBlockParam.ofToolResult(ToolResultBlockParam.builder()
            .toolUseId(toolUseId)
            .content("stock: 140, sales by week: 20, 35, 61, "
                + "suppliers: SUP-2, SUP-5")
            .build())))
    .build();

Message response = client.messages().create(params);

for (var block : response.content()) {
    block.thinking()
        .filter(thinking -> !thinking.thinking().isEmpty())
        .ifPresent(thinking ->
            IO.println("Thinking: " + thinking.thinking()));
    block.toolUse().ifPresent(toolUse ->
        IO.println("Tool call: " + toolUse.name()));
    block.text().ifPresent(text -> IO.println(text.text()));
}
```

**PHP**

```php
$client = new Client();

$toolUseId = 'toolu_01D7FLrfh4GYq7yT1ULFeyMV';

$response = $client->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    maxTokens: 16000,
    thinking: ['type' => 'adaptive', 'display' => 'summarized'],
    tools: [[
        'name' => 'get_record',
        'description' => 'Get a product or supplier record by ID.',
        'inputSchema' => [
            'type' => 'object',
            'properties' => ['id' => ['type' => 'string']],
            'required' => ['id'],
        ],
    ]],
    messages: [
        [
            'role' => 'user',
            'content' => 'Will product MUG-7 sell out before a reorder lands?',
        ],
        // Claude's first response. Send it back whole, with any thinking
        // blocks.
        ['role' => 'assistant', 'content' => [[
            'type' => 'tool_use',
            'id' => $toolUseId,
            'name' => 'get_record',
            'input' => ['id' => 'MUG-7'],
        ]]],
        ['role' => 'user', 'content' => [[
            'type' => 'tool_result',
            'toolUseID' => $toolUseId,
            'content' => 'stock: 140, sales by week: 20, 35, 61, '
                . 'suppliers: SUP-2, SUP-5',
        ]]],
    ],
);

foreach ($response->content as $block) {
    switch (true) {
        case $block instanceof \Anthropic\Messages\ThinkingBlock:
            if ($block->thinking !== '') {
                echo "Thinking: {$block->thinking}\n";
            }
            break;
        case $block instanceof \Anthropic\Messages\ToolUseBlock:
            echo "Tool call: {$block->name}\n";
            break;
        case $block instanceof \Anthropic\Messages\TextBlock:
            echo $block->text, PHP_EOL;
            break;
    }
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

response = client.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  max_tokens: 16_000,
  thinking: {type: :adaptive, display: :summarized},
  tools: [
    {
      name: "get_record",
      description: "Get a product or supplier record by ID.",
      input_schema: {
        type: "object",
        properties: {id: {type: "string"}},
        required: ["id"]
      }
    }
  ],
  messages: [
    {
      role: "user",
      content: "Will product MUG-7 sell out before a reorder lands?"
    },
    # Claude's first response. Send it back whole, with any thinking blocks.
    {
      role: "assistant",
      content: [
        {
          type: "tool_use",
          id: tool_use_id,
          name: "get_record",
          input: {id: "MUG-7"}
        }
      ]
    },
    {
      role: "user",
      content: [
        {
          type: "tool_result",
          tool_use_id: tool_use_id,
          content: "stock: 140, sales by week: 20, 35, 61, " \
                   "suppliers: SUP-2, SUP-5"
        }
      ]
    }
  ]
)

response.content.each do |block|
  case block
  when Anthropic::Models::ThinkingBlock
    puts "Thinking: #{block.thinking}" unless block.thinking.empty?
  when Anthropic::Models::ToolUseBlock
    puts "Tool call: #{block.name}"
  when Anthropic::Models::TextBlock
    puts block.text
  end
end
```

**Rust**

```rust
// cargo add anthropic schemars serde_json --features anthropic/schemars
// ...
#[derive(JsonSchema)]
struct GetRecord {
    id: String,
}

#[tokio::main]
async fn main() -> anthropic::Result<()> {
    let client = Client::from_env()?;

    let tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV";

    let tool = Tool::for_type::<GetRecord>("get_record")
        .description("Get a product or supplier record by ID.");

    let tool_use = ToolUseBlockParam::builder()
        .id(tool_use_id)
        .name("get_record")
        .input(json!({"id": "MUG-7"}))
        .build();
    let tool_result = ToolResultBlockParam::new(tool_use_id)
        .content("stock: 140, sales by week: 20, 35, 61, suppliers: SUP-2, SUP-5");

    let thinking = ThinkingConfigAdaptive::new().display(ThinkingDisplayMode::Summarized);
    let params = MessageCreateParams::builder()
        .model(Model::ClaudeOpus5_6)
        .max_tokens(16_000)
        .thinking(thinking)
        .add_tool(tool)
        .messages([
            MessageParam::user("Will product MUG-7 sell out before a reorder lands?"),
            // Claude's first response. Send it back whole, with any thinking
            // blocks.
            MessageParam::assistant(vec![tool_use]),
            MessageParam::user(vec![tool_result]),
        ])
        .build();
    let response = client.messages().create(params).await?;

    for block in &response.content {
        match block {
            ContentBlock::Thinking(block) if !block.thinking.is_empty() => {
                println!("Thinking: {}", block.thinking)
            }
            ContentBlock::ToolUse(block) => {
                println!("Tool call: {}", block.name)
            }
            ContentBlock::Text(block) => println!("{}", block.text),
            _ => {}
        }
    }
    Ok(())
}
```

Send each response back whole, with its thinking blocks, when you return the next result. [Thinking with tool use](reference/tool-use.md) has the rules.

## Ask for more reflection on results

When Claude moves on too fast, raise [effort](../effort.md) or add a line to the system prompt. Claude often skips thinking when the next call is obvious.

**System**

```text
After each tool result, reflect on what it shows and plan your next step before you act.
```

## Considerations

* **Cost:** Each round of thinking is billed as output and then as input for the rest of the turn. [Thinking pricing](pricing.md) shows how to measure it.
* **Output limit:** `max_tokens` applies to each request, so it doesn’t bound the whole loop. A [task budget](../task-budgets.md) gives Claude a target for the turn.
* **Caching:** More thinking blocks sit between tool results, so dropping or clearing one invalidates more of the cache. [Thinking context and caching](reference/context-and-caching.md) lists what each change invalidates.
* **Extended thinking:** With [extended thinking](../extended-thinking.md), which is deprecated, interleaved thinking needs a beta. [Interleaving by model](../extended-thinking/reference.md#interleaving-by-model), in Extended thinking reference, lists where it works.

## Examples

- [Build an agent that thinks across tool calls](examples/think-with-tools-across-turns.md): Build a small inventory agent that reasons between tool calls and keeps its reasoning from one turn to the next.

## Availability

Interleaved thinking is available or in beta on select models and eligible for zero data retention and HIPAA readiness.

### API support

* **[Messages API](../working-with-messages.md)**: On by default. Part of adaptive thinking.
* **[Managed Agents](../../managed-agents/overview.md)**: Always on. Part of adaptive thinking, which Managed Agents sets.

#### Claude API

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | [Claude Fable 5.2](../../models/fable-5-2/overview.md), [Claude Mythos 5.2](../../models/mythos-5-2/overview.md), [Claude Fable 5.1](../../models/fable-5-1/overview.md), [Claude Mythos 5.1](../../models/mythos-5-1/overview.md), [Claude Fable 5](../../models/fable-5/overview.md), [Claude Mythos 5](../../models/mythos-5/overview.md), Claude Mythos Preview, [Claude Opus 5.6](../../models/opus-5-6/overview.md), [Claude Opus 5.5](../../models/opus-5-5/overview.md), [Claude Opus 5](../../models/opus-5/overview.md), [Claude Opus 4.8](../../models/opus-4-8/overview.md), [Claude Opus 4.7](../../models/opus-4-7/overview.md), [Claude Opus 4.6](../../models/opus-4-6/overview.md), [Claude Sonnet 5.6](../../models/sonnet-5-6/overview.md), [Claude Sonnet 5.5](../../models/sonnet-5-5/overview.md), [Claude Sonnet 5](../../models/sonnet-5/overview.md), [Claude Sonnet 4.6](../../models/sonnet-4-6/overview.md), [Claude Haiku 5.5](../../models/haiku-5-5/overview.md) |
| [Messages API](../working-with-messages.md) | Beta<sup>1</sup> | [Claude Opus 4.5](../../models/opus-4-5/overview.md), [Claude Haiku 4.5](../../models/haiku-4-5/overview.md) |
| [Managed Agents](../../managed-agents/overview.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Mythos Preview, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

1. Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](../extended-thinking/reference.md#interleaving-by-model).

#### [Amazon Bedrock](../claude-in-amazon-bedrock.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |
| [Messages API](../working-with-messages.md) | Beta<sup>1</sup> | Claude Haiku 4.5 |

1. Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](../extended-thinking/reference.md#interleaving-by-model).

#### [Amazon Bedrock (bedrock-runtime)](../claude-on-amazon-bedrock-legacy.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Messages API](../working-with-messages.md) | Beta<sup>1</sup> | Claude Opus 4.5, Claude Haiku 4.5 |

1. Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](../extended-thinking/reference.md#interleaving-by-model).

#### [Claude Platform on AWS](../claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Messages API](../working-with-messages.md) | Beta<sup>1</sup> | Claude Opus 4.5, Claude Haiku 4.5 |
| [Managed Agents](../../managed-agents/overview.md) | Available | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

1. Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](../extended-thinking/reference.md#interleaving-by-model).

#### [Claude Models on Google Cloud (Anthropic managed)](../google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Messages API](../working-with-messages.md) | Beta<sup>1</sup> | Claude Opus 4.5, Claude Haiku 4.5 |
| [Managed Agents](../../managed-agents/overview.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

1. Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](../extended-thinking/reference.md#interleaving-by-model).

#### [Claude Models on Google Cloud (Google managed)](../google-cloud/google-managed.md), [Microsoft Foundry (hosted on Anthropic)](../claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |
| [Messages API](../working-with-messages.md) | Beta<sup>1</sup> | Claude Opus 4.5, Claude Haiku 4.5 |

1. Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](../extended-thinking/reference.md#interleaving-by-model).

#### [Microsoft Foundry (hosted on Azure)](../claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../working-with-messages.md) | Available | Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |
| [Messages API](../working-with-messages.md) | Beta<sup>1</sup> | Claude Haiku 4.5 |

1. Claude Opus 4.5 and Claude Haiku 4.5 interleave only with the deprecated extended thinking and the beta. See [Interleaving by model](../extended-thinking/reference.md#interleaving-by-model).

### Required beta headers

[Beta headers overview](../../../api-reference/beta-headers.md)

Beta headers allow you to access experimental features and new model capabilities before they become part of the standard API.

| Header | APIs | Models |
| --- | --- | --- |
| `interleaved-thinking-2025-05-14` | [Messages API](../working-with-messages.md) | Claude Haiku 4.5, Claude Opus 4.5 |

### Data handling

[Data handling overview](../../manage-claude/api-and-data-retention.md#feature-eligibility)

| Item | Zero data retention | HIPAA |
| --- | --- | --- |
| Status | Eligible (restrictions apply to [Covered Models](../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements)) | Eligible |

Applicable endpoints:

* `/v1/messages`
