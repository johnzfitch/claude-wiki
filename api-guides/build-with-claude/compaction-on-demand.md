---
title: "Compaction on demand"
source_url: https://platform.claude.com/docs/en/build-with-claude/compaction-on-demand
description: "Ask Claude to summarize a conversation when your application chooses, then continue from the summary."
updated: 2026-12-18
---

# Compaction on demand

With on-demand compaction, your application determines when a conversation is summarized: you send one request with the `compaction` parameter, and Claude returns a summary in place of a reply.

## How on-demand compaction works

A compaction request is separate from your conversation turns. You send the conversation as it stands with the `compaction` parameter, and the response contains a single `compaction` block. The block holds the summary as text you can read, and a signature. Send it in future requests exactly as it came.

From then on the block takes the place of the messages it summarizes. It goes first in `messages`, the summarized messages are removed, and your next turn follows it. Claude receives the summary where those messages were.

*[Image: A compaction request with four messages returns one compaction block, no reply; the next request opens with it in their place]*

* Two requests and the response between them
  * Compaction request
    * four messages
    * Messages of the compaction request
      * user 1
      * asst 1
      * user 2
      * asst 2
  * Response
    * one block, no reply
    * Contents of the response
      * compaction block
  * Next request
    * block first
    * Contents of the next request
      * compaction block
      * user 3

## Request a summary

Send the conversation as it stands, with `"compaction": {"type": "summarize"}` and the `compact-2026-09-04` beta header. Every later request that carries the signed block needs the header too.

Use the same system prompt and tools as in the rest of the conversation. The conversation in this example has neither:

**cURL**

```bash
# max_tokens caps the whole call, including any thinking, so leave room for a long summary.
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "anthropic-beta: compact-2026-09-04" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 16000,
    "messages": [
      {"role": "user", "content": "I am building a recipe app. Help me name the main entities in the data model."},
      {"role": "assistant", "content": "Start with Recipe, Ingredient, and Step. Add a RecipeIngredient entry that holds the quantity and unit for each ingredient in a recipe."},
      {"role": "user", "content": "Good. Now suggest field names for Recipe."}
    ],
    "compaction": {"type": "summarize"}
  }'
```

**CLI**

```bash
ant beta:messages create --beta compact-2026-09-04 <<'YAML'
model: claude-opus-5-6
# max_tokens caps the whole call, including any thinking, so leave room for a long summary.
max_tokens: 16000
messages:
  - role: user
    content: I am building a recipe app. Help me name the main entities in the data model.
  - role: assistant
    content: Start with Recipe, Ingredient, and Step. Add a RecipeIngredient entry that holds the quantity and unit for each ingredient in a recipe.
  - role: user
    content: Good. Now suggest field names for Recipe.
compaction:
  type: summarize
YAML
```

**Python**

```python
from anthropic.types.beta import BetaMessageParam

client = anthropic.Anthropic()

history: list[BetaMessageParam] = [
    {
        "role": "user",
        "content": "I am building a recipe app. Help me name the main entities in the data model.",
    },
    {
        "role": "assistant",
        "content": "Start with Recipe, Ingredient, and Step. Add a RecipeIngredient entry that holds the quantity and unit for each ingredient in a recipe.",
    },
    {"role": "user", "content": "Good. Now suggest field names for Recipe."},
]

response = client.beta.messages.create(
    model="claude-opus-5-6",
    # max_tokens caps the whole call, including any thinking, so leave room for a long summary.
    max_tokens=16000,
    betas=["compact-2026-09-04"],
    messages=history,
    compaction={"type": "summarize"},
)
print(f"Stop reason: {response.stop_reason}")
```

**TypeScript**

```typescript
const client = new Anthropic();

const history: Anthropic.Beta.Messages.BetaMessageParam[] = [
  {
    role: "user",
    content: "I am building a recipe app. Help me name the main entities in the data model."
  },
  {
    role: "assistant",
    content:
      "Start with Recipe, Ingredient, and Step. Add a RecipeIngredient entry that holds the quantity and unit for each ingredient in a recipe."
  },
  { role: "user", content: "Good. Now suggest field names for Recipe." }
];

const response = await client.beta.messages.create({
  model: "claude-opus-5-6",
  // max_tokens caps the whole call, including any thinking, so leave room for a long summary.
  max_tokens: 16000,
  betas: ["compact-2026-09-04"],
  messages: history,
  compaction: { type: "summarize" }
});
console.log(`Stop reason: ${response.stop_reason}`);
```

**C#**

```csharp
using Anthropic.Models.Beta;
using Anthropic.Models.Beta.Messages;
using Model = Anthropic.Models.Messages.Model;

AnthropicClient client = new();

List<BetaMessageParam> history =
[
    new BetaUserMessageParam
    {
        Content = "I am building a recipe app. Help me name the main entities in the data model.",
    },
    new BetaAssistantMessageParam
    {
        Content = "Start with Recipe, Ingredient, and Step. Add a RecipeIngredient entry that holds the quantity and unit for each ingredient in a recipe.",
    },
    new BetaUserMessageParam { Content = "Good. Now suggest field names for Recipe." },
];

var response = await client.Beta.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus5_6,
    // MaxTokens caps the whole call, including any thinking, so leave room for a long summary.
    MaxTokens = 16000,
    Betas = [AnthropicBeta.Compact2026_09_04],
    Messages = history,
    Compaction = new BetaCompactionConfig(), // type defaults to "summarize"
});

Console.WriteLine($"Stop reason: {response.StopReason?.Raw()}");
```

**Go**

```go
client := anthropic.NewClient()

history := []anthropic.BetaMessageParam{
	anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("I am building a recipe app. Help me name the main entities in the data model.")),
	{OfAssistant: &anthropic.BetaAssistantMessageParam{
		Content: []anthropic.BetaContentBlockParamUnion{anthropic.NewBetaTextBlock("Start with Recipe, Ingredient, and Step. Add a RecipeIngredient entry that holds the quantity and unit for each ingredient in a recipe.")},
	}},
	anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock("Good. Now suggest field names for Recipe.")),
}

response, err := client.Beta.Messages.New(context.TODO(), anthropic.BetaMessageNewParams{
	Model: anthropic.ModelClaudeOpus5_6,
	// MaxTokens caps the whole call, including any thinking, so leave room for a long summary.
	MaxTokens: 16000,
	Betas:     []anthropic.AnthropicBeta{anthropic.AnthropicBetaCompact2026_09_04},
	Messages:  history,
	Compaction: anthropic.BetaCompactionConfigUnionParam{
		OfSummarize: &anthropic.BetaSummarizeCompactionParam{},
	},
})
if err != nil {
	log.Fatal(err)
}
fmt.Println("Stop reason:", response.StopReason)
```

**Java**

```java
import com.anthropic.models.beta.AnthropicBeta;
import com.anthropic.models.beta.messages.BetaCompactionConfig;
import com.anthropic.models.beta.messages.MessageCreateParams;

void main() {
    var client = AnthropicOkHttpClient.fromEnv();

    var params = MessageCreateParams.builder()
        .model(Model.CLAUDE_OPUS_5_6)
        // maxTokens caps the whole call, including any thinking, so leave room for a long summary.
        .maxTokens(16000)
        .addBeta(AnthropicBeta.COMPACT_2026_09_04)
        .addUserMessage("I am building a recipe app. Help me name the main entities in the data model.")
        .addAssistantMessage("Start with Recipe, Ingredient, and Step. Add a RecipeIngredient entry that holds the quantity and unit for each ingredient in a recipe.")
        .addUserMessage("Good. Now suggest field names for Recipe.")
        .compaction(BetaCompactionConfig.builder().build()) // type defaults to "summarize"
        .build();

    var response = client.beta().messages().create(params);
    response.stopReason().ifPresent(reason -> IO.println("Stop reason: " + reason));
}
```

**PHP**

```php
use Anthropic\Beta\AnthropicBeta;
use Anthropic\Beta\Messages\BetaCompactionConfig;
use Anthropic\Beta\Messages\BetaMessageParam;
use Anthropic\Beta\Messages\BetaMessageParam\Role;

$client = new Client();

$history = [
    BetaMessageParam::with(
        role: Role::USER,
        content: 'I am building a recipe app. Help me name the main entities in the data model.',
    ),
    BetaMessageParam::with(
        role: Role::ASSISTANT,
        content: 'Start with Recipe, Ingredient, and Step. Add a RecipeIngredient entry that holds the quantity and unit for each ingredient in a recipe.',
    ),
    BetaMessageParam::with(role: Role::USER, content: 'Good. Now suggest field names for Recipe.'),
];

$response = $client->beta->messages->create(
    model: Model::CLAUDE_OPUS_5_6,
    // maxTokens caps the whole call, including any thinking, so leave room for a long summary.
    maxTokens: 16000,
    betas: [AnthropicBeta::COMPACT_2026_09_04],
    messages: $history,
    compaction: BetaCompactionConfig::with(), // type defaults to 'summarize'
);

echo "Stop reason: {$response->stopReason}", PHP_EOL;
```

**Ruby**

```ruby
client = Anthropic::Client.new

history = [
  {
    role: "user",
    content: "I am building a recipe app. Help me name the main entities in the data model."
  },
  {
    role: "assistant",
    content: "Start with Recipe, Ingredient, and Step. Add a RecipeIngredient entry that holds the quantity and unit for each ingredient in a recipe."
  },
  { role: "user", content: "Good. Now suggest field names for Recipe." }
]

response = client.beta.messages.create(
  model: Anthropic::Model::CLAUDE_OPUS_5_6,
  # max_tokens caps the whole call, including any thinking, so leave room for a long summary.
  max_tokens: 16000,
  betas: [Anthropic::AnthropicBeta::COMPACT_2026_09_04],
  messages: history,
  compaction: { type: "summarize" }
)
puts "Stop reason: #{response.stop_reason}"
```

**Rust**

```rust
use anthropic::types::{
    beta::{
        AnthropicBeta,
        messages::{BetaCompactionConfig, BetaMessageParam, MessageCreateParams},
    },
    messages::Model,
};

let client = anthropic::Client::from_env()?;

let history = [
    BetaMessageParam::user(
        "I am building a recipe app. Help me name the main entities in the data model.",
    ),
    BetaMessageParam::assistant(
        "Start with Recipe, Ingredient, and Step. Add a RecipeIngredient entry that holds \
         the quantity and unit for each ingredient in a recipe.",
    ),
    BetaMessageParam::user("Good. Now suggest field names for Recipe."),
];

// max_tokens caps the whole call, including any thinking, so leave room for a long summary.
let params = MessageCreateParams::new(Model::ClaudeOpus5_6, history, 16_000)
    .add_beta(AnthropicBeta::Compact2026_09_04)
    .compaction(BetaCompactionConfig::summarize());
let response = client.beta().messages().create(params).await?;
if let Some(stop_reason) = response.stop_reason {
    println!("Stop reason: {stop_reason}");
}
```

The API summarizes every message in the request once. It returns the block alone, with no reply or thinking, and the stop reason is `"compaction"`:

**Response**

```json
{
  "id": "msg_013Zva2CMHLNnXjNJJKqJ2EF",
  "type": "message",
  "role": "assistant",
  "model": "claude-opus-5-6",
  "content": [
    {
      "type": "compaction",
      "content": "Summary of the conversation: the user is designing the data model for a recipe app. The entities agreed so far are Recipe, Ingredient, Step, and RecipeIngredient, which holds the quantity and unit. The user then asked for field names for Recipe.",
      "signature": "EuYBCkQY..."
    }
  ],
  "stop_reason": "compaction",
  "usage": {
    "input_tokens": 0,
    "output_tokens": 0,
    "iterations": [{ "type": "compaction", "input_tokens": 144, "output_tokens": 276 }]
  }
}
```

The summarization call uses the request’s model, system prompt, tools, and thinking settings. It reads the tool definitions but never runs a tool. [Count compaction usage](#count-compaction-usage) shows how the call is billed.

When you stream the response, the block arrives whole. You get one `content_block_start` event carrying the complete block, then `content_block_stop`, with no `content_block_delta` events. `ping` events can arrive before or between them.

### Leave room for the summary

The request’s `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) caps the whole call, including any thinking before the summary. A call that reaches the limit [returns no summary](#handle-a-missing-summary-or-an-error). The example allows 16,000 tokens.

Claude Opus 5.6 writes long summaries, so set the limit to at least 16,000 on that model. At the `xhigh` or `max` [effort level](effort.md), set it to at least 64,000 and [stream the response](streaming.md).

### Check the request before you send it

A compaction request has these requirements:

* **Model:** The model must support on-demand compaction. To check, call the [Models API](../../api-reference/beta/models/list.md) with the beta header and read the model’s `capabilities.compaction` (csharp, go: `Capabilities.Compaction`).
* **Conversation size:** The conversation must still fit the model’s context window, so compact before you outgrow it.
* **System prompt and tools:** Match the rest of the conversation. On a model with [preserved thinking](preserved-thinking.md), a mismatch invalidates the thinking in any turns that you keep.
* **Tool calls:** If the last `assistant` turn ends in a tool call, send that turn’s tool results first. Otherwise, the API rejects the request.
* **Context management:** Leave out `context_management` (java, php: `contextManagement`; csharp, go: `ContextManagement`). You can’t combine it with on-demand compaction on one request.
* **Output controls:** Leave out `stop_sequences` (java, php: `stopSequences`; csharp, go: `StopSequences`), `output_config.format` (ruby: `output_config.format_`; java, php: `outputConfig.format`; csharp, go: `OutputConfig.Format`), and a `tool_choice` (java, php: `toolChoice`; csharp, go: `ToolChoice`) of type `any` or `tool`. They would do nothing on a summarization call, and the API rejects them.

## Continue from the summary

In your history, replace the messages you sent with the returned assistant message. Keep the `compaction` block exactly as the API returned it, including its `signature`. Any turns taken after you sent the compaction request follow the block unchanged, which is what [Compaction in the background](compaction-background.md) builds on. Send the block first on every later request, with the beta header:

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 2048,
  "messages": [
    {
      "role": "assistant",
      "content": [
        {
          "type": "compaction",
          "content": "Summary of the conversation: the user is designing the data model for a recipe app. The entities agreed so far are Recipe, Ingredient, Step, and RecipeIngredient, which holds the quantity and unit. The user then asked for field names for Recipe.",
          "signature": "EuYBCkQY..."
        }
      ]
    },
    {
      "role": "assistant",
      "content": "For Recipe, use title, description, servings, prep_minutes, and cook_minutes. Add created_at and updated_at timestamps."
    },
    { "role": "user", "content": "Now do the same for Ingredient." }
  ]
}
```

This example continues the request sample, which ended on a `user` turn. The diagram shows the simpler case, where nobody takes a turn while the API writes the summary. Here the second `assistant` message is the reply to the last summarized `user` turn. It arrived while the API was writing the summary, so the summary doesn’t cover it. Two `assistant` messages in a row are fine here, because the block still comes first.

The API puts the summary where the block stands and passes every later message to Claude unchanged. Follow these rules:

* Put the block first in `messages`, either as an `assistant` message of its own or as the first content block of the first message, whether that is a `user` or `assistant` message.
* Remove exactly the summarized messages. If any remain in front of the block, the request returns a 400 error (`compaction_block_misplaced`).
* Send exactly one `compaction` block on every later request.

> [!WARNING]
> Two mistakes in the swap can pass without an error:
>
> * **The block is left out of a later request:** Claude gets no summary.
> * **Summarized messages stay after the block:** the API sends them to Claude again.

On [models with preserved thinking](preserved-thinking/prefix-checks.md#what-each-model-does-when-the-prefix-check-fails), each also [invalidates thinking](preserved-thinking/prefix-checks.md#set-prefix_mismatch_behavior):

* **Block left out:** thinking since the swap, and earlier thinking unless you resend the full history.
* **Summarized messages left in:** thinking already in them and after them.

Threshold compaction works the other way around: its block follows the messages it summarizes, and the API drops them for you. See [Passing compaction blocks back](compaction-threshold.md#passing-compaction-blocks-back).

For kept turns, see [Conditions for kept thinking to stay valid](compaction-thinking-blocks.md#conditions-for-kept-thinking-to-stay-valid).

### Compact again

To compact a conversation that already starts with a block, send `compaction` again. The new block summarizes the old summary and everything after it. From then on, send only the newest block.

## Compact in a loop

After each turn, the loop adds the last response’s input and output tokens, because the next request sends the reply too. When that total passes a limit and another turn is still to come, it sends a compaction request with the same model and system prompt. It then checks the stop reason, replaces its history with the returned message, and prints the turn it compacted before. The sample’s limit of 2,000 tokens is deliberately low, so that a short conversation compacts. Set yours near your real input budget.

**cURL**

This workflow needs more logic than a single shell command. Use the Anthropic SDK to run it.

**CLI**

This workflow needs more logic than a single shell command. Use the Anthropic SDK to run it.

**Python**

```python
from anthropic.types.beta import BetaMessageParam

client = anthropic.Anthropic()

# Set this near your real input budget. It is low here so a short conversation compacts.
COMPACT_AT_TOKENS = 2000
SYSTEM = "You help design a recipe app's data model. Keep answers short."

QUESTIONS = [
    "What are the main entities in the data model?",
    "Which fields should Recipe have?",
    "Which fields should Ingredient have?",
    "Which fields should RecipeIngredient have?",
    "Which fields should Step have?",
    "Which indexes should these tables have?",
    "Which fields should be required?",
    "Which fields should have default values?",
]

history: list[BetaMessageParam] = []
for turn, question in enumerate(QUESTIONS, start=1):
    history.append({"role": "user", "content": question})
    response = client.beta.messages.create(
        model="claude-opus-5-6",
        max_tokens=8192,
        system=SYSTEM,
        betas=["compact-2026-09-04"],
        messages=history,
    )
    history.append({"role": "assistant", "content": response.content})

    # The next request sends this reply too, so count it.
    conversation_tokens = response.usage.input_tokens + response.usage.output_tokens
    if conversation_tokens > COMPACT_AT_TOKENS and turn < len(QUESTIONS):
        summary = client.beta.messages.create(
            model="claude-opus-5-6",
            max_tokens=16000,
            system=SYSTEM,
            betas=["compact-2026-09-04"],
            messages=history,
            compaction={"type": "summarize"},
        )
        if summary.stop_reason == "compaction":
            # Use client.beta.messages. If you call client.messages and serialize blocks yourself,
            # use to_dict() or model_dump(exclude_none=True): a plain model_dump() adds
            # citations: null and text: null to the block, and the API rejects it.
            history = [{"role": "assistant", "content": summary.content}]
            print(f"Compacted before turn {turn + 1}")
```

**TypeScript**

```typescript
const client = new Anthropic();

// Set this near your real input budget. It is low here so a short conversation compacts.
const compactAtTokens = 2000;
const systemPrompt = "You help design a recipe app's data model. Keep answers short.";

const questions = [
  "What are the main entities in the data model?",
  "Which fields should Recipe have?",
  "Which fields should Ingredient have?",
  "Which fields should RecipeIngredient have?",
  "Which fields should Step have?",
  "Which indexes should these tables have?",
  "Which fields should be required?",
  "Which fields should have default values?"
];

let history: Anthropic.Beta.Messages.BetaMessageParam[] = [];
for (const [index, question] of questions.entries()) {
  const turn = index + 1;
  history.push({ role: "user", content: question });
  const response = await client.beta.messages.create({
    model: "claude-opus-5-6",
    max_tokens: 8192,
    system: systemPrompt,
    betas: ["compact-2026-09-04"],
    messages: history
  });
  history.push({ role: "assistant", content: response.content });

  // The next request sends this reply too, so count it.
  const conversationTokens = response.usage.input_tokens + response.usage.output_tokens;
  if (conversationTokens > compactAtTokens && turn < questions.length) {
    const summary = await client.beta.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 16000,
      system: systemPrompt,
      betas: ["compact-2026-09-04"],
      messages: history,
      compaction: { type: "summarize" }
    });
    if (summary.stop_reason === "compaction") {
      history = [{ role: "assistant", content: summary.content }];
      console.log(`Compacted before turn ${turn + 1}`);
    }
  }
}
```

**C#**

```csharp
using Anthropic.Models.Beta;
using Anthropic.Models.Beta.Messages;
using Model = Anthropic.Models.Messages.Model;

AnthropicClient client = new();

// Set this near your real input budget. It is low here so a short conversation compacts.
const int CompactAtTokens = 2000;
const string SystemPrompt = "You help design a recipe app's data model. Keep answers short.";

string[] questions =
[
    "What are the main entities in the data model?",
    "Which fields should Recipe have?",
    "Which fields should Ingredient have?",
    "Which fields should RecipeIngredient have?",
    "Which fields should Step have?",
    "Which indexes should these tables have?",
    "Which fields should be required?",
    "Which fields should have default values?",
];

List<BetaMessageParam> history = [];
foreach (var (index, question) in questions.Index())
{
    var turn = index + 1;
    history.Add(new BetaUserMessageParam { Content = question });
    var response = await client.Beta.Messages.Create(new MessageCreateParams
    {
        Model = Model.ClaudeOpus5_6,
        MaxTokens = 8192,
        System = SystemPrompt,
        Betas = [AnthropicBeta.Compact2026_09_04],
        Messages = history,
    });
    history.Add(new BetaAssistantMessageParam
    {
        Content = response.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList(),
    });

    // The next request sends this reply too, so count it.
    var conversationTokens = response.Usage.InputTokens + response.Usage.OutputTokens;
    if (conversationTokens > CompactAtTokens && turn < questions.Length)
    {
        var summary = await client.Beta.Messages.Create(new MessageCreateParams
        {
            Model = Model.ClaudeOpus5_6,
            MaxTokens = 16000,
            System = SystemPrompt,
            Betas = [AnthropicBeta.Compact2026_09_04],
            Messages = history,
            Compaction = new BetaCompactionConfig(), // type defaults to "summarize"
        });
        if (summary.StopReason == BetaStopReason.Compaction)
        {
            history =
            [
                new BetaAssistantMessageParam
                {
                    Content = summary.Content.Select(block => new BetaContentBlockParam(block.Json)).ToList(),
                },
            ];
            Console.WriteLine($"Compacted before turn {turn + 1}");
        }
    }
}
```

**Go**

```go
ctx := context.Background()
client := anthropic.NewClient()

// Set this near your real input budget. It is low here so a short conversation compacts.
const compactAtTokens = 2000
system := []anthropic.BetaTextBlockParam{{Text: "You help design a recipe app's data model. Keep answers short."}}

questions := []string{
	"What are the main entities in the data model?",
	"Which fields should Recipe have?",
	"Which fields should Ingredient have?",
	"Which fields should RecipeIngredient have?",
	"Which fields should Step have?",
	"Which indexes should these tables have?",
	"Which fields should be required?",
	"Which fields should have default values?",
}

var history []anthropic.BetaMessageParam
for index, question := range questions {
	turn := index + 1
	history = append(history, anthropic.NewBetaUserMessage(anthropic.NewBetaTextBlock(question)))
	response, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
		Model:     anthropic.ModelClaudeOpus5_6,
		MaxTokens: 8192,
		System:    system,
		Betas:     []anthropic.AnthropicBeta{anthropic.AnthropicBetaCompact2026_09_04},
		Messages:  history,
	})
	if err != nil {
		log.Fatal(err)
	}
	history = append(history, response.ToParam())

	// The next request sends this reply too, so count it.
	conversationTokens := response.Usage.InputTokens + response.Usage.OutputTokens
	if conversationTokens > compactAtTokens && turn < len(questions) {
		summary, err := client.Beta.Messages.New(ctx, anthropic.BetaMessageNewParams{
			Model:     anthropic.ModelClaudeOpus5_6,
			MaxTokens: 16000,
			System:    system,
			Betas:     []anthropic.AnthropicBeta{anthropic.AnthropicBetaCompact2026_09_04},
			Messages:  history,
			Compaction: anthropic.BetaCompactionConfigUnionParam{
				OfSummarize: &anthropic.BetaSummarizeCompactionParam{},
			},
		})
		if err != nil {
			log.Fatal(err)
		}
		if summary.StopReason == anthropic.BetaStopReasonCompaction {
			history = []anthropic.BetaMessageParam{summary.ToParam()}
			fmt.Printf("Compacted before turn %d\n", turn+1)
		}
	}
}
```

**Java**

```java
import com.anthropic.models.beta.AnthropicBeta;
import com.anthropic.models.beta.messages.BetaCompactionConfig;
import com.anthropic.models.beta.messages.BetaMessageParam;
import com.anthropic.models.beta.messages.BetaStopReason;
import com.anthropic.models.beta.messages.MessageCreateParams;

// Set this near your real input budget. It is low here so a short conversation compacts.
static final long COMPACT_AT_TOKENS = 2000;
static final String SYSTEM = "You help design a recipe app's data model. Keep answers short.";

void main() {
    var client = AnthropicOkHttpClient.fromEnv();

    var questions = List.of(
        "What are the main entities in the data model?",
        "Which fields should Recipe have?",
        "Which fields should Ingredient have?",
        "Which fields should RecipeIngredient have?",
        "Which fields should Step have?",
        "Which indexes should these tables have?",
        "Which fields should be required?",
        "Which fields should have default values?"
    );

    var history = new ArrayList<BetaMessageParam>();
    for (int turn = 1; turn <= questions.size(); turn++) {
        history.add(BetaMessageParam.ofUser(questions.get(turn - 1)));
        var params = MessageCreateParams.builder()
            .model(Model.CLAUDE_OPUS_5_6)
            .maxTokens(8192)
            .system(SYSTEM)
            .addBeta(AnthropicBeta.COMPACT_2026_09_04)
            .messages(history)
            .build();
        var response = client.beta().messages().create(params);
        history.add(response.toParam());

        // The next request sends this reply too, so count it.
        long conversationTokens = response.usage().inputTokens() + response.usage().outputTokens();
        if (conversationTokens > COMPACT_AT_TOKENS && turn < questions.size()) {
            var summaryParams = MessageCreateParams.builder()
                .model(Model.CLAUDE_OPUS_5_6)
                .maxTokens(16000)
                .system(SYSTEM)
                .addBeta(AnthropicBeta.COMPACT_2026_09_04)
                .messages(history)
                .compaction(BetaCompactionConfig.builder().build()) // type defaults to "summarize"
                .build();
            var summary = client.beta().messages().create(summaryParams);
            if (summary.stopReason().map(BetaStopReason.COMPACTION::equals).orElse(false)) {
                history.clear();
                history.add(summary.toParam());
                IO.println("Compacted before turn " + (turn + 1));
            }
        }
    }
}
```

**PHP**

```php
use Anthropic\Beta\AnthropicBeta;
use Anthropic\Beta\Messages\BetaCompactionConfig;
use Anthropic\Beta\Messages\BetaMessageParam;
use Anthropic\Beta\Messages\BetaMessageParam\Role;
use Anthropic\Beta\Messages\BetaStopReason;

$client = new Client();

// Set this near your real input budget. It is low here so a short conversation compacts.
const COMPACT_AT_TOKENS = 2000;
const SYSTEM = "You help design a recipe app's data model. Keep answers short.";

$questions = [
    'What are the main entities in the data model?',
    'Which fields should Recipe have?',
    'Which fields should Ingredient have?',
    'Which fields should RecipeIngredient have?',
    'Which fields should Step have?',
    'Which indexes should these tables have?',
    'Which fields should be required?',
    'Which fields should have default values?',
];

$history = [];
foreach ($questions as $index => $question) {
    $turn = $index + 1;
    $history[] = BetaMessageParam::with(role: Role::USER, content: $question);
    $response = $client->beta->messages->create(
        model: Model::CLAUDE_OPUS_5_6,
        maxTokens: 8192,
        system: SYSTEM,
        betas: [AnthropicBeta::COMPACT_2026_09_04],
        messages: $history,
    );
    $history[] = BetaMessageParam::with(role: Role::ASSISTANT, content: $response->content);

    // The next request sends this reply too, so count it.
    $conversationTokens = $response->usage->inputTokens + $response->usage->outputTokens;
    if ($conversationTokens > COMPACT_AT_TOKENS && $turn < count($questions)) {
        $summary = $client->beta->messages->create(
            model: Model::CLAUDE_OPUS_5_6,
            maxTokens: 16000,
            system: SYSTEM,
            betas: [AnthropicBeta::COMPACT_2026_09_04],
            messages: $history,
            compaction: new BetaCompactionConfig(), // type defaults to 'summarize'
        );
        if ($summary->stopReason === BetaStopReason::COMPACTION->value) {
            $history = [BetaMessageParam::with(role: Role::ASSISTANT, content: $summary->content)];
            printf("Compacted before turn %d\n", $turn + 1);
        }
    }
}
```

**Ruby**

```ruby
client = Anthropic::Client.new

# Set this near your real input budget. It is low here so a short conversation compacts.
COMPACT_AT_TOKENS = 2000
SYSTEM = "You help design a recipe app's data model. Keep answers short."

questions = [
  "What are the main entities in the data model?",
  "Which fields should Recipe have?",
  "Which fields should Ingredient have?",
  "Which fields should RecipeIngredient have?",
  "Which fields should Step have?",
  "Which indexes should these tables have?",
  "Which fields should be required?",
  "Which fields should have default values?"
]

history = []
questions.each.with_index(1) do |question, turn|
  history << { role: "user", content: question }
  response = client.beta.messages.create(
    model: Anthropic::Model::CLAUDE_OPUS_5_6,
    max_tokens: 8192,
    system_: SYSTEM,
    betas: [Anthropic::AnthropicBeta::COMPACT_2026_09_04],
    messages: history
  )
  history << { role: "assistant", content: response.content }

  # The next request sends this reply too, so count it.
  conversation_tokens = response.usage.input_tokens + response.usage.output_tokens
  if conversation_tokens > COMPACT_AT_TOKENS && turn < questions.length
    summary = client.beta.messages.create(
      model: Anthropic::Model::CLAUDE_OPUS_5_6,
      max_tokens: 16000,
      system_: SYSTEM,
      betas: [Anthropic::AnthropicBeta::COMPACT_2026_09_04],
      messages: history,
      compaction: { type: "summarize" }
    )
    if summary.stop_reason == :compaction
      history = [{ role: "assistant", content: summary.content }]
      puts "Compacted before turn #{turn + 1}"
    end
  end
end
```

**Rust**

```rust
use anthropic::types::{
    beta::{
        AnthropicBeta,
        messages::{
            BetaCompactionConfig, BetaMessageParam, BetaStopReason, MessageCreateParams,
        },
    },
    messages::Model,
};

let client = anthropic::Client::from_env()?;

// Set this near your real input budget. It is low here so a short conversation compacts.
const COMPACT_AT_TOKENS: i64 = 2000;
const SYSTEM: &str = "You help design a recipe app's data model. Keep answers short.";

let questions = [
    "What are the main entities in the data model?",
    "Which fields should Recipe have?",
    "Which fields should Ingredient have?",
    "Which fields should RecipeIngredient have?",
    "Which fields should Step have?",
    "Which indexes should these tables have?",
    "Which fields should be required?",
    "Which fields should have default values?",
];

let mut params = MessageCreateParams::new(Model::ClaudeOpus5_6, [], 8192)
    .system(SYSTEM)
    .add_beta(AnthropicBeta::Compact2026_09_04);
for (turn, question) in (1..).zip(questions) {
    params = params.add_message(BetaMessageParam::user(question));
    let response = client.beta().messages().create(&params).await?;
    // The next request sends this reply too, so count it.
    let conversation_tokens = response.usage.input_tokens + response.usage.output_tokens;
    params = params.add_message(response);

    if conversation_tokens > COMPACT_AT_TOKENS && turn < questions.len() {
        let summary_params = params
            .clone()
            .max_tokens(16_000)
            .compaction(BetaCompactionConfig::summarize());
        let summary = client.beta().messages().create(summary_params).await?;
        if summary.stop_reason == Some(BetaStopReason::Compaction) {
            params.messages = vec![summary.into()];
            println!("Compacted before turn {}", turn + 1);
        }
    }
}
```

The check on `stop_reason` comes before the code looks for the block; [Handle a missing summary or an error](#handle-a-missing-summary-or-an-error) says why. The history is replaced, not appended to: the returned message replaces every message the request carried, under the rules in [Continue from the summary](#continue-from-the-summary). When no summary comes back, the loop keeps its history and asks again after the next turn.

### Compact with the tool runner

The SDK [tool runner](../agents-and-tools/tool-use/tool-runner.md) can send the compaction request for you. When you decide to compact, call `compact_before_next_turn()` (ruby: `compact_before_next_turn`; typescript, java, php: `compactBeforeNextTurn()`; csharp, go: `CompactBeforeNextTurn()`) on the runner. Once the current turn and its tool calls complete, the runner sends the compaction request and replaces its history with the returned message. Create the runner with the `compact-2026-09-04` beta, because the runner doesn’t add it.

The runner builds the compaction request from its own parameters:

* **Context management:** It leaves out `context_management` (java, php: `contextManagement`; csharp, go: `ContextManagement`). It can’t compact while that field has a compaction edit, so use one kind of compaction on a runner.
* **Output controls:** It leaves out the [output controls that the API rejects](#check-the-request-before-you-send-it), then sends them again on later requests. If one of them causes a 400 error on the compaction request, upgrade to the [latest version of your SDK](../cli-sdks-libraries/overview.md#latest-versions).
* **Task budget:** It sends a [task budget](task-budgets.md) unchanged. Leave `output_config.task_budget.remaining` (java, php: `outputConfig.taskBudget.remaining`; csharp, go: `OutputConfig.TaskBudget.Remaining`) unset, or the compaction request [returns a 400 error](#limits-and-interactions-with-other-features).

### When to compact

You can send a compaction request after any completed turn, so your code determines when.

To estimate how large the next request will be, add `input_tokens` and `output_tokens` from the last response’s `usage`, as the loop does. With [prompt caching](prompt-caching.md#tracking-cache-performance), `input_tokens` counts only the tokens after the last cache breakpoint, so add `cache_read_input_tokens` and `cache_creation_input_tokens` as well. You can also send the same messages to the [token counting](token-counting.md) endpoint.

Compare that number with a limit you choose, below the model’s [context window](context-windows.md).

## Write your own summarization prompt

Without `instructions`, the API uses its own summarization prompt. A non-blank `instructions` string (up to 16,384 characters) replaces that prompt entirely. For example:

```json
{
  "compaction": {
    "type": "summarize",
    "instructions": "Summarize this recipe app design conversation. Preserve every entity and field name agreed so far, and the user's latest open request. Do not call tools; respond with the summary text only."
  }
}
```

The summarizer reads the whole conversation, earlier thinking included, with or without `instructions`. In your `instructions`, say what the summary must retain and tell the model not to call tools. The summarization call runs under the same safeguards as any other request.

On Claude Opus 5.6 and Claude Sonnet 5.6, the default prompt tells Claude to leave out values that your system prompt or system messages say not to reveal. It also says to keep the rule that protects each value, and it lets the summary include what the user shared. Give the same instructions in your own prompt. A summary can still include confidential values, so don’t show it to end users.

## Handle a missing summary or an error

A summary is produced only when the summarization call ends normally with text and no tool call. Otherwise, the response is still a 200 with empty `content`, so check `stop_reason` before you look for the block. The call is still billed and reported in `usage.iterations`, with zero usage when no call could be made. The `stop_reason` is the one the summarization call ended with. In every case you can continue without a summary and compact later.

| `stop_reason` | Cause | What to do |
| --- | --- | --- |
| `"max_tokens"` | The summary was cut off. | Resend with a larger `max_tokens`. |
| `"model_context_window_exceeded"` | There was no room for the summarization prompt. | Resend with shorter `instructions` or fewer messages. |
| `"tool_use"` | The model called a tool instead of writing the summary. | Resend with `instructions` that tell the model not to call tools. |
| `"refusal"` | The request was declined. | Continue without a summary. |
| `"end_turn"` | The call returned no text. | Continue without a summary. |

The summarization call is subject to the same safeguards as your other requests. After a `"refusal"`, [`stop_details`](handling-stop-reasons.md#refusal) identifies the policy category behind it.

### Errors

A compaction request, or a request that carries a block, can also fail outright. Most 400 errors have a message that says what to remove or resend. Some also carry an `error.details.error_code` that starts with `compaction_`. Parameter errors, such as a field that can’t be combined with `compaction`, carry the message only.

| Error | Cause | What to do |
| --- | --- | --- |
| 529 `overloaded_error`, `error.details.error_code` `compaction_unavailable` | A transient server problem while producing a block, or while reading one you sent back. | Retry the request. |
| 400 `compaction_block_misplaced` | Summarized messages remain in front of the block. | Remove them, so the block comes first in `messages`. |
| 400 `compaction_signature_invalid` or `compaction_content_mismatch` | The block’s `signature` or `content` was changed after the API returned it. | Send the block exactly as returned, including its `signature`. |
| 400 | The request carries more than one `compaction` block. | Send exactly one, the newest. |
| 400 | The last `assistant` turn ends in a tool call with no result yet. | Send that turn’s tool results, then compact. |
| 400 `compaction_nothing_to_summarize` | `messages` has no `user` or `assistant` content, for example an empty list. | Send at least one `user` or `assistant` message. |
| 400 with a message that a thinking block is `bound to a different conversation` | On a [model with preserved thinking](preserved-thinking/prefix-checks.md#what-each-model-does-when-the-prefix-check-fails), a thinking block in the compaction request failed the [prefix check](preserved-thinking/prefix-checks.md#what-must-stay-the-same-and-why). | [Handle the error in code](preserved-thinking/fix-bound-to-a-different-conversation.md#handle-the-error-in-code), then compact. |
| 400 on the compaction request, with a message that says the `compaction` parameter `requires anthropic-beta: compact-2026-09-04` | The compaction request left out the beta header. | Add the beta header; see [Request a summary](#request-a-summary). |
| 400 on a later request that carries the block: a validation error that says `compaction` is not one of the expected content block types. The message doesn’t mention the header. | That request left out the beta header. | Add the beta header to every request that carries the block; see [Request a summary](#request-a-summary). |
| 400 validation error, such as `messages.0.content.0.compaction.citations: Extra inputs are not permitted` | A block was sent back with fields the API didn’t return, such as `citations: null`. | Send the block exactly as returned; see [Continue from the summary](#continue-from-the-summary). |

## Count compaction usage

The summarization call is billed and rate-limited like any other request, and `usage.iterations` reports it as the `compaction` entry. The top-level `input_tokens` and `output_tokens` are zero because no reply was generated. To count what a conversation consumed, sum across `usage.iterations`, not the top-level fields. Sending a block back on later requests adds no compaction cost.

You have a working loop that compacts a conversation and handles a missing summary. Two pages change how it runs, and you can combine them: [Compaction that keeps recent turns](compaction-keep-recent-turns.md) keeps the last turns word for word, and [Compaction in the background](compaction-background.md) lets the conversation continue while the summary is written. [Compaction and preserved thinking](compaction-thinking-blocks.md) applies if you send thinking blocks back and do either.

## Limits and interactions with other features

* **Threshold compaction and context editing.** You can’t send `compaction` and `context_management` on the same request. Threshold compaction (`compact_20260112`) can’t run on a request that carries a signed block.
* **Message threads.** Compaction on demand is not available with message threads (see [Features that threads don’t support](message-threads.md#features-that-threads-dont-support)). On the Claude API, Claude Platform on AWS, and Claude in Microsoft Foundry, a thread accepts one form of threshold compaction (see [Message threads](compaction-threshold.md#message-threads) on Compaction at a token threshold).
* **Prompt caching.** `cache_control` on the block places a breakpoint after the summary.
* **Mid-conversation system messages and tool changes.** `role: "system"` messages inside the summarized range are summarized too, so their text instructions stop applying once the block replaces them. A [per-message effort](effort-per-message.md) level they set isn’t carried over either: until a later message sets a level, turns run at the request’s top-level `output_config.effort`, or the model’s default if you don’t set one. If an instruction or effort level still matters, state it again in a `role: "system"` message. Send that message right after your next new `user` turn, and leave it in your history from then on. For [tool changes](mid-conversation-system-messages.md#mid-conversation-tool-changes), and for where that message goes when you keep turns after the block, see [Change the system prompt or tools](compaction-thinking-blocks.md#change-the-system-prompt-or-tools).
* **Task budgets.** Don’t send the `remaining` value of a [task budget](task-budgets.md) (`output_config.task_budget.remaining`) with `compaction` or on requests that carry the block. Doing so returns a 400 error.
* **Token counting.** The [token counting](token-counting.md) endpoint ignores the `compaction` parameter.
* **Async tools.** With [async tools](../agents-and-tools/tool-use/async-tools.md), a `tool_result` block can have `status: "running"`. A request that sets `compaction` returns a 400 error if its `messages` contain such a block. Even after the tool has finished, this applies for as long as the block stays in `messages`. A token counting request that sets `compaction` gets the same error, though that endpoint otherwise ignores the parameter.
* **Content the summary can’t carry.** Images, documents, `container_upload` blocks, and fetched URLs inside the summarized messages are gone once the block replaces them. Restate or re-upload anything a later turn still needs.

## Availability

On-demand compaction is in beta on select models.

### API support

#### Claude API

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta | [Claude Fable 5.2](../models/fable-5-2/overview.md), [Claude Mythos 5.2](../models/mythos-5-2/overview.md), [Claude Fable 5.1](../models/fable-5-1/overview.md), [Claude Mythos 5.1](../models/mythos-5-1/overview.md), [Claude Fable 5](../models/fable-5/overview.md), [Claude Mythos 5](../models/mythos-5/overview.md), Claude Mythos Preview, [Claude Opus 5.6](../models/opus-5-6/overview.md), [Claude Opus 5.5](../models/opus-5-5/overview.md), [Claude Opus 5](../models/opus-5/overview.md), [Claude Opus 4.8](../models/opus-4-8/overview.md), [Claude Opus 4.7](../models/opus-4-7/overview.md), [Claude Opus 4.6](../models/opus-4-6/overview.md), [Claude Sonnet 5.6](../models/sonnet-5-6/overview.md), [Claude Sonnet 5.5](../models/sonnet-5-5/overview.md), [Claude Sonnet 5](../models/sonnet-5/overview.md), [Claude Sonnet 4.6](../models/sonnet-4-6/overview.md), [Claude Haiku 5.5](../models/haiku-5-5/overview.md) |

#### [Amazon Bedrock](claude-in-amazon-bedrock.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta | Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

#### [Amazon Bedrock (bedrock-runtime)](claude-on-amazon-bedrock-legacy.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta<sup>1</sup> | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

1. Available through the InvokeModel API. Send the beta in the request body, as the `bedrock-runtime` page’s [Send a beta through InvokeModel](claude-on-amazon-bedrock-legacy.md#send-a-beta-through-invokemodel) section shows.

#### [Claude Platform on AWS](claude-platform-on-aws.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta | Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Claude Models on Google Cloud (Anthropic managed)](google-cloud/anthropic-managed.md), [Claude Models on Google Cloud (Google managed)](google-cloud/google-managed.md), [Microsoft Foundry (hosted on Anthropic)](claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta | Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Haiku 5.5 |

#### [Microsoft Foundry (hosted on Azure)](claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](working-with-messages.md) | Beta | Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5 |

### Required beta headers

[Beta headers overview](../../api-reference/beta-headers.md)

Beta headers allow you to access experimental features and new model capabilities before they become part of the standard API.

* `compact-2026-09-04`
