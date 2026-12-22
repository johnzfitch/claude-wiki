---
title: "Claude Sonnet 5.6 migration guide - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide"
category: "20-Models"
fetched_at: "2026-12-22T06:29:03Z"
tags: ["models"]
---

2.  [Claude models](about-claude-models-overview.md)
3.  [Claude Sonnet 5.6](models-sonnet-5-6-overview.md)

# Claude Sonnet 5.6 migration guide

Switch to Claude Sonnet 5.6 from earlier Sonnet models or a Haiku model with this migration guide. The guidance to enable Claude Sonnet 5.6 includes the new model ID, settings that return errors, thinking changes, and a checklist for each starting model.

Migrating from

Migrating from: Claude Sonnet 5.5Claude Sonnet 5Claude Sonnet 4.6Claude Sonnet 4.5Claude Sonnet 4Claude Haiku 5.5Claude Haiku 4.5Claude Sonnet 5.5Claude Sonnet 5Claude Sonnet 4.6Claude Sonnet 4.5Claude Sonnet 4Claude Haiku 5.5Claude Haiku 4.5

/claude-api migrate this project to claude-sonnet-5-6

Migrate an existing projectMigrate

claude.ai/codeWeb





This guide covers migrating [Messages API](../04-API-Reference/Guides/build-with-claude-working-with-messages.md) code. If you use [Claude Managed Agents](../04-API-Reference/Other/managed-agents-overview.md), follow the [steps for moving an agent to a new model](../04-API-Reference/Other/managed-agents-migration.md#prepare-for-the-new-model).

The biggest changes from Claude Sonnet 5.5 are that [thinking can’t be disabled](#turn-off-up-front-thinking) and that [edits to earlier turns](#keep-earlier-turns-unchanged) return errors by default. The default effort also drops from `high` to `medium`. The [price per token](../17-Billing-Plans/about-claude-pricing.md) is the same.

Other starting models need more steps, so select yours under **Migrating from**. For a Sonnet model before Claude Sonnet 4, select Claude Sonnet 4.

The biggest changes from Claude Sonnet 5 are that [thinking can’t be disabled](#turn-off-up-front-thinking) and that [forced tool use](#forced-tool-use) and [edits to earlier turns](#keep-earlier-turns-unchanged) return errors. The default effort also drops from `high` to `medium`. [Input and output prices](../17-Billing-Plans/about-claude-pricing.md) are the same.

The biggest change from Claude Sonnet 4.6 is that [thinking is always on](#turn-off-up-front-thinking), even in requests that don’t ask for it. Thinking budgets, sampling parameters, and forced tool use return errors. The [price per token](../17-Billing-Plans/about-claude-pricing.md) is lower, but the same text produces about 30 percent more tokens.

The biggest change from Claude Sonnet 4.5 is that [thinking is always on](#turn-off-up-front-thinking), even in requests that don’t ask for it. Thinking budgets, sampling parameters, prefill, and forced tool use return errors. The [price per token](../17-Billing-Plans/about-claude-pricing.md) is lower, but the same text produces about 30 percent more tokens.

The biggest change from Claude Sonnet 4 is that [thinking is always on](#turn-off-up-front-thinking), even in requests that don’t ask for it. Thinking budgets, sampling parameters, prefill, and forced tool use return errors. The [price per token](../17-Billing-Plans/about-claude-pricing.md) is lower, but the same text produces about 30 percent more tokens. These steps also cover earlier Sonnet models, such as Claude Sonnet 3.7.

The biggest changes from Claude Haiku 5.5 are that [thinking can’t be disabled](#turn-off-up-front-thinking) and that [forced tool use](#forced-tool-use) and [edits to earlier turns](#keep-earlier-turns-unchanged) return errors. The [price per token](../17-Billing-Plans/about-claude-pricing.md) is higher.

The biggest change from Claude Haiku 4.5 is that [thinking is always on](#turn-off-up-front-thinking), even in requests that don’t ask for it. Thinking budgets, sampling parameters, prefill, and forced tool use return errors. The [price per token](../17-Billing-Plans/about-claude-pricing.md) is higher, and the same text produces about 30 percent more tokens.

Use the [migration checklist](#migration-checklist) to track your changes. To plan the move, read [What’s new in Claude Sonnet 5.6](models-sonnet-5-6-whats-new-sonnet-5-6.md) and check [how long your model stays available](about-claude-model-deprecations.md).

## Update the model ID

Replace your current model ID, such as `claude-sonnet-5-5``claude-sonnet-5``claude-sonnet-4-6``claude-sonnet-4-5``claude-sonnet-4-20250514``claude-haiku-5-5``claude-haiku-4-5`, with the ID for your platform:

| Platform | Claude Sonnet 5.6 |
|----|----|
| Claude API | `claude-sonnet-5-6` |
| Amazon Bedrock (`bedrock-runtime`) | `global.anthropic.claude-sonnet-5-6` |
| Claude Platform on AWS | `claude-sonnet-5-6` |
| Claude Models on Google Cloud (Anthropic managed) | `claude-sonnet-5-6` |
| Claude Models on Google Cloud (Google managed) | `claude-sonnet-5-6` |
| Microsoft Foundry | `claude-sonnet-5-6` |

The new ID is fixed, with no date suffix or separate alias. Check that the rest of your setup supports it:

- **SDK constants:** To get the model’s constant, update to the [latest version of your SDK](../04-API-Reference/Other/cli-sdks-libraries-overview.md#latest-versions).
- **Frameworks and gateways:** If yours adapts requests by model ID, use a release that recognizes the new one. Otherwise, it might send settings that the model rejects.
- **Amazon Bedrock endpoints:** The ID is for `bedrock-runtime` (the `InvokeModel` and `Converse` APIs). If you call `bedrock-mantle` and its [supported models](../04-API-Reference/Guides/build-with-claude-claude-in-amazon-bedrock.md#supported-models) don’t include Claude Sonnet 5.6, call `bedrock-runtime` instead. Before you change endpoints, check [support for the features you use](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md#feature-support), such as token counting.
- **Amazon Bedrock regions:** The `global` prefix lets AWS route your requests worldwide. To keep them in one geography, you need that geography’s prefix. Before you switch, [check which prefixes Claude Sonnet 5.6 takes](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md#api-model-ids), because it might not take yours.
- **Microsoft Foundry:** Deploy the model with **Custom settings**, and choose its [hosting option](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md#hosting-options), which determines where your prompts are processed. The default, **Hosted on Azure**, [doesn’t support some features](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md#additional-features-not-supported-when-hosted-on-azure) and isn’t available to every Azure subscription.

## Request requirements

A request that breaks one of these rules can return a 400 error:

- **Thinking:** Omit `thinking`, or set its type to [`"adaptive"`](../04-API-Reference/Guides/build-with-claude-thinking.md). You can’t [turn thinking off](#turn-off-up-front-thinking) or set a thinking budget.
- **Earlier turns:** When you send thinking blocks back, [keep everything before them unchanged](#keep-earlier-turns-unchanged).
- **Tool choice:** Use `auto` or `none`. In place of `any` or `tool`, use an [alternative to forced tool use](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-implement-tool-use.md#alternatives-to-forced-tool-use).
- **Sampling parameters:** Omit [`temperature`, `top_p`, and `top_k`](../04-API-Reference/Guides/build-with-claude-thinking-reference-configuration.md#sampling-parameters).
- **Prefill:** Don’t end `messages` with a prefilled assistant turn.

This request follows the rules and sets [effort](../04-API-Reference/Guides/build-with-claude-effort.md), the only request parameter that controls how much the model thinks:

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
    model="claude-sonnet-5-6",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "Analyze the trade-offs between microservices and monolithic architectures",
        }
    ],
    output_config={"effort": "medium"},
)

print(f"Stop reason: {response.stop_reason}")
for block in response.content:
    if block.type == "text":
        print(block.text)
```

## Breaking changes

These changes can make a request fail or break the code that handles its response.

### Thinking can’t be disabled

Claude Sonnet 5.6 [accepts only adaptive thinking](models-sonnet-5-6-whats-new-sonnet-5-6.md#thinking-cant-be-disabled), in which the model determines when and how much to think. A request that turns thinking off returns a 400 `invalid_request_error`:

```
"thinking.type.between_tools" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```



```
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```



A request that omits `thinking` runs without thinking on your current model. On Claude Sonnet 5.6, it runs with thinking and returns no error.

If your code runs without thinking, follow these steps:

1.  Send `thinking: {"type": "adaptive"}`, or omit the field.
2.  Start at `low` effort. At that level, the model thinks less, can skip thinking on simpler requests, and checks its work less.
3.  Raise `max_tokens` by [the amount for your use case](#thinking-off-use-cases).
4.  [Handle thinking blocks](#thinking-in-responses) in responses.

Before, on Claude Sonnet 5.5:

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
client.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=4096,
    thinking={"type": "between_tools"},
    output_config={"effort": "high"},
    messages=[{"role": "user", "content": "..."}],
)
```

Before, on a model such as Claude Sonnet 5:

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
client.messages.create(
    model="claude-sonnet-5",
    max_tokens=4096,
    thinking={"type": "disabled"},
    output_config={"effort": "high"},
    messages=[{"role": "user", "content": "..."}],
)
```

After, on Claude Sonnet 5.6:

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
client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=20000,
    thinking={"type": "adaptive"},
    output_config={"effort": "low"},
    messages=[{"role": "user", "content": "..."}],
)
```

Thinking takes time and uses output tokens. This table shows how much room to add at `low` effort for code that ran without thinking:

| Use case | Recommendation | Raise `max_tokens` by |
|----|----|----|
| Coding, agents, and documents | Move to Claude Sonnet 5.6. | About 16,000 |
| Classifiers | Move to Claude Sonnet 5.6. | About 1,024 |
| Chat and support | Test first, because replies can start later. | About 1,024 |

If the new limit is greater than 21,333, the SDK requires you to [stream the response](../04-API-Reference/Guides/build-with-claude-thinking-reference-configuration.md#long-requests).

If you need fast responses, try these options in order:

1.  Use `low` effort.
2.  If responses are still too slow, [prompt the model to think less](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-sonnet-5-6.md#migrate-from-thinking-off). This can lower quality, especially on tasks that need reasoning.
3.  Only if neither is fast enough, stay on Claude Sonnet 5.5 with thinking off.use Claude Sonnet 5.5, which [turns thinking off](../04-API-Reference/Guides/build-with-claude-thinking-turn-off.md) with `"between_tools"` instead of `"disabled"`.

### Thinking budgets return an error

Claude Sonnet 5.6 rejects `thinking: {"type": "enabled", "budget_tokens": N}` with a 400 error:

```
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```



Replace the budget with adaptive thinking and an effort level. There’s no fixed mapping from a budget to a level, so test two or three levels, starting at `medium`. To keep getting thinking text, also [ask for summaries](#show-thinking-text).

Before, on a model such as Claude Sonnet 4.6:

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
client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16000,
    thinking={"type": "enabled", "budget_tokens": 10000},
    messages=[{"role": "user", "content": "..."}],
)
```

After, on Claude Sonnet 5.6:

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
client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    output_config={"effort": "medium"},  # or "max", "xhigh", "high", "low"
    messages=[{"role": "user", "content": "..."}],
)
```

### Responses can start with thinking blocks

Any response from Claude Sonnet 5.6 [can start with `thinking` blocks](models-sonnet-5-6-whats-new-sonnet-5-6.md#responses-can-start-with-thinking-blocks). Check that your code handles them:

- **Read content blocks by `type`:** Code that reads `content[0].text` breaks when a `thinking` block comes first.
- **Send the blocks back:** In tool-use loops, [pass each `thinking` block back unchanged](../04-API-Reference/Guides/build-with-claude-thinking-reference-blocks.md#send-thinking-blocks-back), including empty ones.
- **Check the stop reason:** Thinking is [billed as output](../04-API-Reference/Guides/build-with-claude-thinking-pricing.md) and counts toward `max_tokens`. A response can stop with [`stop_reason: "max_tokens"`](../04-API-Reference/Guides/build-with-claude-thinking-troubleshooting.md#stopped-at-max-tokens) before any text.

#### Show thinking text or progress updates

By default, a `thinking` block has a signature and no text. That hides the model’s reasoning and the [progress updates](../04-API-Reference/Guides/build-with-claude-thinking-progress-updates.md) that it writes between tool calls. An interface that showed those updates with `between_tools` stops showing them.Your current model returns those updates in `text` blocks. On Claude Sonnet 5.6, an update longer than a sentence or two arrives in a `thinking` block, so your interface stops showing it.

To get the text, set `display` in your [thinking configuration](../04-API-Reference/Guides/build-with-claude-thinking-reference-configuration.md#display-values) to one of these values:

- **`"updates"`:** Returns only a summary of each progress update. It requires the `thinking-display-updates-2026-08-18` beta header.
- **`"summarized"`:** Returns summaries of the reasoning along with the progress updates. This is your current model’s default.

Then, render `text` blocks and non-empty `thinking` blocks in the order that they arrive. You can also [ask for progress updates](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-sonnet-5-6.md#user-facing-progress-updates) in your prompt.

### Editing earlier turns returns an error by default

When you send a thinking block back, the API [checks that nothing before it has changed](models-sonnet-5-6-whats-new-sonnet-5-6.md#editing-earlier-turns): the system prompt, the tools, and every earlier message. By default, a request that fails this [prefix check](../04-API-Reference/Guides/build-with-claude-preserved-thinking-prefix-checks.md#prefix-check) returns a [“bound to a different conversation” 400 error](../04-API-Reference/Endpoints/errors.md#thinking-block-conversation-mismatch).

Your current model [might accept the same request](../04-API-Reference/Guides/build-with-claude-preserved-thinking-prefix-checks.md#possible-400-error)doesn’t run the check, so code that works there can still fail. Before you switch, make your conversations append-only:

1.  [Check your code for edits](../04-API-Reference/Guides/build-with-claude-preserved-thinking-prefix-checks.md#what-to-check). If a product such as the Claude Agent SDK manages your history, you [might have nothing to change](../04-API-Reference/Guides/build-with-claude-preserved-thinking-prefix-checks.md#who-is-affected).
2.  Replace each edit. For example, you can [change instructions or tools without an edit](../04-API-Reference/Guides/build-with-claude-preserved-thinking-change-tools-or-instructions.md).
3.  If an MCP server’s tool list can change, [pin the list](../04-API-Reference/Agents-Tools/agents-and-tools-mcp-connector.md#pin-mcp-tool-list).
4.  Test on Claude Sonnet 5.6, outside a batch. A [failing batch item](../04-API-Reference/Guides/build-with-claude-preserved-thinking-fix-bound-to-a-different-conversation.md#batches) returns no error by default, and the API can drop its failing blocks.

Some steps in this guide change your system prompt or tools. Make those changes in new conversations, because the check also covers your current model’s thinking blocks. If a running conversation needs an edit or already has one, finish it on your current model or [drop the failing blocks](#drop-failing-blocks).You can make those changes as you switch. If a conversation already holds blocks from a [model with preserved thinking](../04-API-Reference/Guides/build-with-claude-preserved-thinking-prefix-checks.md#outcomes), also [drop the failing blocks](#drop-failing-blocks).

#### If you can’t avoid an edit

Send the `thinking-binding-controls-2026-08-01` beta header, and set `prefix_mismatch_behavior` to `"drop_block"` until the conversation ends:

```python
{
  "model": "claude-sonnet-5-6",
  "max_tokens": 16000,
  "thinking": {
    "type": "adaptive",
    "block_binding": { "prefix_mismatch_behavior": "drop_block" }
  },
  "messages": [{ "role": "user", "content": "..." }]
}
```



The API drops the failing thinking blocks and lists them in the response’s top-level `input_transformations` array. Treat `"drop_block"` as a stopgap, because [dropping blocks can raise output tokens](../04-API-Reference/Guides/build-with-claude-preserved-thinking-fix-bound-to-a-different-conversation.md#drop-block-cost).

### Forced tool use is not supported

Claude Sonnet 5.6 rejects a `tool_choice` of type `any` or `tool` with a 400 error, including on the [token counting](../04-API-Reference/Guides/build-with-claude-token-counting.md) endpoint:

```
tool_choice: type "tool" and "any" are not supported for this model.
```



To replace forced tool use, follow these steps:

1.  Send `tool_choice: {"type": "auto"}`. The model can then answer without calling the tool, so handle that case in your code.
2.  Say in the prompt when to use the tool.
3.  Mark the tool `strict: true`, and set `additionalProperties: false` on every object in its schema. [Strict tool use](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md) supports a [subset of JSON Schema](../04-API-Reference/Guides/build-with-claude-structured-outputs-schema-rules.md#json-schema-limitations).
4.  For the strict tool, update your [schema keywords](#schema-keywords) and [response handling](#schema-checks).

Before, on a model such as Claude Sonnet 5:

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
client.messages.create(
    model="claude-sonnet-5",
    max_tokens=1024,
    tools=tools,
    tool_choice={"type": "tool", "name": "get_weather"},
    messages=[{"role": "user", "content": "What's the weather in Paris?"}],
)
```

After, on Claude Sonnet 5.6:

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
client.messages.create(
    model="claude-sonnet-5-6",
    max_tokens=1024,
    # turn on strict tool use
    tools=[{**tool, "strict": True} for tool in tools],
    tool_choice={"type": "auto"},
    messages=[
        {
            "role": "user",
            "content": "What's the weather in Paris? Use the get_weather tool.",
        }
    ],
)
```

In your own request, set an effort level and [leave room for thinking](#thinking-off-use-cases), or the response can stop before the tool call. Set `strict: true` only on tools that need it. The MCP, computer use, and browser use toolsets don’t accept it.

### Sampling parameters return an error

Claude Sonnet 5.6 returns a 400 error if the request body has `temperature`, `top_p`, or `top_k`, even at their default values. Remove them, and guide the model with your prompt instead. API versions before `2026-10-21` return the error only for a non-default value, or for `temperature` and `top_p` together.

### Prefill returns an error

Claude Sonnet 5.6 rejects a prefilled last assistant turn with a 400 error:

```
This model does not support assistant message prefill. The conversation must end with a user message.
```



Replace each prefill according to what it was for:

- **Output format:** Use [structured outputs](../04-API-Reference/Guides/build-with-claude-structured-outputs.md), and update your [schema keywords](#schema-keywords) and [response handling](#schema-checks). For classification, you can use tools with enum fields instead.
- **Preambles:** Ask in the system prompt for a direct answer.
- **Unwanted refusals:** Clear instructions in the user message are usually enough.
- **Continuations:** Move them to the user message, for example “Your previous response was interrupted and ended with `[previous_response]`. Continue from where you left off.”
- **Context reminders:** Put them in the user turn.

### Structured outputs can stop without matching your schema

With [structured outputs](../04-API-Reference/Guides/build-with-claude-structured-outputs.md) or [strict tool use](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md), Claude Sonnet 5.6 can [fail to match your schema](models-sonnet-5-6-whats-new-sonnet-5-6.md#schema-checks). You then get a 200 response with the `schema_enforcement_failed` stop reason, and the output is missing or unfinished. Amazon Bedrock instead reports the failure as a 400 error, or as an `error` event if you stream the response.

Discard the [invalid output](../04-API-Reference/Guides/build-with-claude-structured-outputs-output-that-never-matches.md), and retry a limited number of times. A retry rarely helps when your source text lacks a value that the schema requires.

To make failures less likely, update your requests:

- **Allow for missing values:** If the schema requires a value that your source text lacks, the model can make one up or fail to match the schema. Allow `null` for that value, such as with a `{"type": "null"}` branch in `anyOf`. Asking for `null` in your prompt isn’t enough.
- **Leave room in `max_tokens`:** A response can use more output tokens than it returns. Allow about twice the output that you expect, including thinking.

Then, move to the [latest version of your SDK](../04-API-Reference/Other/cli-sdks-libraries-overview.md#latest-versions), and update the code that reads responses:

- **Check the stop reason first:** Use a JSON output only at `end_turn`, and run tool calls only at `tool_use`.
- **Read JSON from the last `text` block:** An earlier block can hold unfinished JSON.
- **Read values by key:** Fields might not follow your schema’s order.
- **Catch parse errors:** In Python and TypeScript, `client.messages.parse()` can raise a JSON error.
- **Retry 429 and 529 errors:** The API can return them when it [compiles a JSON output schema](../04-API-Reference/Guides/build-with-claude-structured-outputs-later-models.md#schema-compilation).

If you stream, make two more changes:

- **Raise short idle timeouts:** Output arrives in larger pieces, with up to 30 seconds between events.
- **Discard unfinished tool calls:** If a call has no `content_block_stop` event, don’t run it or send it back. That stream can end with an `error` event.

### Most nonstandard schema keywords return an error

With structured outputs or strict tools, most [keywords that aren’t part of JSON Schema](models-sonnet-5-6-whats-new-sonnet-5-6.md#schema-keywords) return a 400 error. Remove them, and replace `nullable` with an `anyOf` that lists the original schema and `{"type": "null"}`. Changing a tool’s schema in a running conversation [counts as an edit](#keep-earlier-turns-unchanged).

The other [JSON Schema limitations](../04-API-Reference/Guides/build-with-claude-structured-outputs-schema-rules.md#json-schema-limitations) still apply, but the [complexity limits](../04-API-Reference/Guides/build-with-claude-structured-outputs-schema-rules.md#explicit-limits) are higher than on Claude 5.5 and earlier models. A request can have 256 strict tools instead of 20, and the limits on optional and union-type parameters don’t apply.

### The `output_format` parameter can return an error

The deprecated `output_format` parameter returns a 400 error without the `structured-outputs-2025-11-13` beta header. [Move its value](../04-API-Reference/Guides/build-with-claude-structured-outputs.md#migrating-from-the-beta) to `output_config.format`.

### Computer use requires the toolset

Claude Sonnet 5.6 supports [computer use](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-computer-use-tool.md) through the `computer_toolset_20260801` toolset and returns a 400 error for every earlier tool version. This [affects code on Amazon Bedrock](models-sonnet-5-6-whats-new-sonnet-5-6.md#computer-use-toolset), where your current model accepts `computer_20251124`.

To move from an earlier version, follow these steps:

1.  Replace the tool with the toolset, and remove the tool’s beta header.
2.  [Update your request and agent loop](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-computer-use-tool.md#migrate-from-computer-20251124). With the toolset, Claude can send several actions in one turn.
3.  Remove any `fine-grained-tool-streaming-2025-05-14` beta header, which returns a 400 error with the toolset. Instead, set `eager_input_streaming: true` on each user-defined tool that needs it.

### Earlier tool versions need an update

Claude Sonnet 5.6 accepts only the `text_editor_20250728` version of the [text editor tool](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-text-editor-tool.md). Name the tool `str_replace_based_edit_tool`, and remove any code for the `undo_edit` command. If you use code execution, also [upgrade to `code_execution_20260521`](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#upgrade-to-latest-tool-version).

### The advisor tool accepts fewer advisors

With the [advisor tool](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-advisor-tool.md), which is in beta, Claude Sonnet 5.6 [accepts only these advisors](models-sonnet-5-6-whats-new-sonnet-5-6.md#advisor-tool):

- Claude Mythos 5.2, Claude Mythos 5.1, Claude Mythos 5
- Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5
- Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5
- Claude Sonnet 5.6 itself

Replace any other advisor, such as Claude Sonnet 5.5 or Claude Opus 4.8, or the request returns a 400 error. The advice comes back encrypted in an `advisor_redacted_result` block, so your code can’t read it.

### Some MCP server names return an error

With the [MCP connector](../04-API-Reference/Agents-Tools/agents-and-tools-mcp-connector.md), Claude Sonnet 5.6 [rejects a server name](models-sonnet-5-6-whats-new-sonnet-5-6.md#mcp-server-names) that’s empty, is too long, or contains an unsupported character, such as the colon in `localhost:8080`. The 400 error gives the limits. Short names made of ASCII letters, digits, hyphens, and underscores, such as `example-mcp`, need no change. To test other names, send Claude Sonnet 5.6 a request that lists those servers.

To fix a rejected name, rename the server in `mcp_servers` and `tools`. In a running conversation, also update the `server_name` of each `mcp_tool_use` block that you send back. Because that edits earlier turns, [use `"drop_block"`](#drop-failing-blocks) until the conversation ends.

### Extended batch output isn’t available

The `output-300k-2026-03-24` beta header [doesn’t raise Claude Sonnet 5.6’s output limit](models-sonnet-5-6-whats-new-sonnet-5-6.md#extended-batch-output). In [batch requests](../04-API-Reference/Guides/build-with-claude-batch-processing.md#extended-output-beta), keep `max_tokens` at 128,000 or less, and split longer output across requests. Otherwise, the API creates the batch, but each request over the limit gets an `errored` result.

### Responses can stop at the context window limit

When a response fills the context window, Claude Sonnet 5.6 stops with `model_context_window_exceeded`. Add that value to the code that [handles stop reasons](../04-API-Reference/Guides/build-with-claude-handling-stop-reasons.md).

### Google Cloud regional endpoints don’t serve the model

On Claude Models on Google Cloud (Google managed), regional endpoints don’t serve Claude Sonnet 5.6. Use a [global or multi-region endpoint](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md#global-multi-region-and-regional-endpoints).

## Other changes

These changes can affect your application even when every request succeeds:

- **Default effort:** A request that sets no effort level runs at `medium`, down from `high`. Set `high` to stay at that level, or [test several levels](#recommended-changes).


- **Thinking summaries:** Each summary [arrives only after the reasoning ends](../04-API-Reference/Guides/build-with-claude-thinking-reference-blocks.md#summaries-that-dont-stream). If you stream summaries, [show progress another way](../04-API-Reference/Guides/build-with-claude-thinking-reference-blocks.md#showing-progress) or replace them with [thinking titles](../04-API-Reference/Guides/build-with-claude-thinking-titles.md), which are in beta. If you use LiteLLM or a client that waits for text, [avoid timeouts while Claude thinks](../04-API-Reference/Guides/build-with-claude-thinking-reference-blocks.md#avoiding-timeouts).
- **Model switches:** When a router, rollback, or fallback [moves a conversation to another model](../04-API-Reference/Guides/build-with-claude-preserved-thinking.md#switching-models), keep sending the full history. The API drops the thinking blocks that the target model can’t read, and doesn’t bill for them.
  - **To Claude Sonnet 5.6:** Reasoning carries over only from Claude Sonnet 5.5 or earlier, Claude Opus 5.5 or earlier, and Claude Haiku 5.5 or earlier.
  - **From Claude Sonnet 5.6:** Reasoning carries over only to Claude Opus 5.6. If the conversation returns, Claude Sonnet 5.6 reads its own blocks again.

- **Accounts:** Claude Sonnet 5.6’s thinking blocks [work only in the account that produced them](../04-API-Reference/Guides/build-with-claude-preserved-thinking.md#account-bound-thinking) or in a linked account. In any other account, the API drops them, so replay each stored conversation through its original account.


- **Context editing:** Unlike Claude 5.5 and earlier models, Claude Sonnet 5.6 gets no warning before [`clear_tool_uses_20250919`](../04-API-Reference/Guides/build-with-claude-context-editing.md) clears old tool results. The model might then fetch them again. Both Claude Sonnet 5.5 and Claude Sonnet 5.6 can make up cleared values. [Check that your agent keeps the results it needs](../04-API-Reference/Guides/build-with-claude-context-editing.md#using-with-the-memory-tool).
- **Removed tools:** Dropping a tool from the request mid-conversation [counts as an edit](#keep-earlier-turns-unchanged). Even when that returns no error, Claude Sonnet 5.6 might keep calling the tool. Instead, [remove the tool with a `tool_removal` block](../04-API-Reference/Guides/build-with-claude-preserved-thinking-change-tools-or-instructions.md#tool-changes), which is in beta.
- **Token counts:** The API can add a different number of tokens for your system prompt and tools, so compare token usage on a few whole requests. The tokenizer is the same as your current model’s.

- **Rate limits:** On the Claude API, Claude Sonnet 5.6 shares its [rate limits](../04-API-Reference/Endpoints/rate-limits.md) with Claude Sonnet 5.5, including any custom limits. It has its own [ramp limit](../04-API-Reference/Endpoints/rate-limits.md#ramp-limits), so move heavy traffic gradually.

### Changes from earlier releases

Claude Sonnet 5.6 also includes these changes from models released after yours:

- **Tokenizer:** The same text produces about 30 percent more tokens, depending on the content. Revisit `max_tokens` and your cost estimates.
- **Images:** The [limits for each image](../04-API-Reference/Guides/build-with-claude-vision.md#evaluate-image-size) rise from 1,568 to 2,576 pixels on the long edge, and from 1,568 to 4,784 visual tokens.
  - **Cost:** A 2,000×1,500 image uses about 2.5 times as many tokens.
  - **Coordinates:** If you [rescale point or bounding-box coordinates](../04-API-Reference/Guides/build-with-claude-vision-coordinates.md#rescale-coordinates-when-you-cannot-pre-resize), use the higher limits. The lower ones can give wrong coordinates with no error.
- **Priority Tier:** Claude Sonnet 5.6 doesn’t support [Priority Tier](../04-API-Reference/Endpoints/service-tiers.md#supported-models). If you have a commitment, plan capacity without it.

- **Tool input:** Tool call arguments can be escaped differently, so read them with a standard JSON parser. String values also keep their trailing newlines, so check code that needs an exact match.
- **Context and output:** The [context window and output limit](models-sonnet-5-6-overview.md) are larger. Thinking from earlier turns [stays in context](../04-API-Reference/Guides/build-with-claude-thinking-reference-context-and-caching.md#blocks-kept-by-model) and is billed as input, so long conversations can cost more.

- **Prompt caching:** The [minimum cacheable prompt](../04-API-Reference/Guides/build-with-claude-prompt-caching.md#cache-limitations) drops from 1,0244,096 to 512 tokens, so you can cache shorter prompts.
- **Mid-conversation changes:** Partway through a conversation, you can [add system messages](../04-API-Reference/Guides/build-with-claude-mid-conversation-system-messages.md) and, in beta, [change tools](../04-API-Reference/Guides/build-with-claude-mid-conversation-system-messages.md#mid-conversation-tool-changes).

### Refusals and fallback

Claude Sonnet 5.6’s safety classifiers can refuse requests that your current model answers. Check for `stop_reason: "refusal"` before you read the content. The response’s `stop_details` can name one of these [refusal categories](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-reference-categories.md). If you opt in to default fallback, the category determines which model retries the request:

| Category | Meaning | Default fallback |
|----|----|----|
| `"cyber"` | The request could enable cyber harm, such as malware or exploit development. | Claude Sonnet 5 |
| `"cryptanalysis"` | The request could help with research aimed at breaking widely used cryptography. [Benign research in math and related fields](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-reference-categories.md#math-research-refusals) can also trigger this category. | Claude Sonnet 5.5 |
| `"bio"` | The request could enable biological harm, such as dangerous lab methods. | Claude Sonnet 5.5 |
| `"frontier_llm"` | The request might involve work that could speed up frontier AI development. | Claude Sonnet 5 |
| `"reasoning_extraction"` | The request asks the model to reproduce its internal reasoning in the response text. | None |
| `"general_harms"` | The request falls under another usage-policy area. Benign work can also trigger this category. | None |

For background on `"frontier_llm"` refusals, see Anthropic’s [post on AI research safeguards](../19-Reference/expanding-safeguards-ai-research.md).

Your current model has no `"cryptanalysis"` category and no default fallback for `"bio"`. If your code branches on the category, add `"cryptanalysis"`.

You can retry a refused request on another model in two ways:

- **On the server:** To use the default fallback, send `fallbacks: "default"` and the `server-side-fallback-2026-07-01` beta header. [Server-side fallback](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-server-side-fallback.md) is in beta on [the platforms that support it](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-server-side-fallback.md#feature-availability). The fallback model must also accept the request. For example, Claude Sonnet 5 doesn’t accept mid-conversation tool changes.
- **In your client:** Use the [SDK middleware](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-client-side-fallback.md) or [your own retry](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-examples-retrying-a-refused-request-on-another.md).

If you name your own fallback models or redeem a [fallback credit](../04-API-Reference/Guides/build-with-claude-fallback-credit.md) on your own retry, the permitted models are `claude-sonnet-5-5` and `claude-sonnet-5`. A `general_harms` or `reasoning_extraction` refusal stands even if you name fallback models. For `reasoning_extraction`, [change the prompt](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-reference-categories.md#reasoning-extraction) instead. For costs, see [Refusals and fallback pricing](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-pricing.md).

Some kinds of work need extra care:

- **Life sciences:** The model has a [broader biology safeguard](models-sonnet-5-6-whats-new-sonnet-5-6.md#biology-safeguards) than Claude Sonnet 5.5. If your organization’s work gets `"bio"` refusals on the Claude API, apply to the [Life Sciences Verification Program](../19-Reference/life-sciences-verification-program.md).
- **Security:** If legitimate security work gets `"cyber"` refusals, apply to the [Cyber Verification Program](https://support.claude.com/en/articles/14604842-real-time-cyber-safeguards-on-claude-opus-and-sonnet). The program doesn’t lift cryptography refusals.
- **Cryptography and math research:** Claude Sonnet 5.6 can refuse [research in cryptography, math, and theoretical computer science](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-reference-categories.md#math-research-refusals) that might indirectly help break deployed cryptography. This includes some benign research that seems unrelated to cryptography. These refusals have the `"cryptanalysis"` category, so default fallback retries them on Claude Sonnet 5.5.

## Recommended changes

These changes help you get the best results for your cost:

- **Test several effort levels:** Compare quality and cost on your own tasks, because a level might not produce the same amount of thinking as on other models.
  - Start with `output_config.effort` at `medium` (the default), or at `low` if your code ran without thinking.
  - Of the [five effort levels](../04-API-Reference/Guides/build-with-claude-effort.md#recommended-effort-levels), try `max` last. It can use many more tokens without a better result, or reach `max_tokens` and return no text.
  - To change the level mid-conversation, use per-message effort, which is in beta on [supported platforms](../04-API-Reference/Guides/build-with-claude-effort-per-message.md#feature-availability).
- **Review your prompts:** Instructions that you wrote for another model can work differently on this one.
  - Check them against [Prompting Claude Sonnet 5.6](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-sonnet-5-6.md). Also apply [Prompting best practices](../10-Prompting-Guides/build-with-claude-prompt-engineering-claude-prompting-best-practices.md).
  - Remove [instructions to write out reasoning](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-reference-categories.md#reasoning-extraction), such as in `<thinking>` tags. They can cause a `"reasoning_extraction"` refusal.
  - Ask for a timeline if you need one, and say who will do the work. When you give the model a task, its [time estimates](models-sonnet-5-6-whats-new-sonnet-5-6.md#time-estimates) usually assume that it does the work itself.

- **Remove beta headers:** Claude Sonnet 5.6 doesn’t need some headers that your code might send.
  - Remove `context-1m-2025-08-07`. Also remove `output-128k-2025-02-19` and `token-efficient-tools-2025-02-19`.
  - Remove `interleaved-thinking-2025-05-14`. Adaptive thinking runs between tool calls automatically.
  - Replace `fine-grained-tool-streaming-2025-05-14` with [`eager_input_streaming: true`](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-fine-grained-tool-streaming.md) on each user-defined tool that needs it. With a computer use or browser use toolset, the header returns a 400 error.

## Migration checklist

Other starting models need more steps than Claude Sonnet 5.5, so select yours under **Migrating from**.

If a step changes your system prompt or tools, apply it [in new conversations](#keep-earlier-turns-unchanged).

To migrate to Claude Sonnet 5.6, make these changes:

To migrate to Claude Sonnet 5.6, make these changes:

To migrate to Claude Sonnet 5.6, make these changes:

To migrate to Claude Sonnet 5.6, make these changes:

To migrate to Claude Sonnet 5.6, make these changes:

To migrate to Claude Sonnet 5.6, make these changes:

To migrate to Claude Sonnet 5.6, make these changes:

- [Update the model ID](#use-the-claude-sonnet-5-6-model-id), and check that your platform, deployment, region, SDK, and any gateway support it.
- [Move code that runs without thinking](#turn-off-up-front-thinking) to adaptive thinking at `low` effort, and [raise its output limit](#thinking-off-use-cases).

- [Replace thinking budgets](#sonnet-46-breaking-changes) with an effort level.


- [Handle thinking blocks](#thinking-in-responses) in responses.
- [Set the thinking display](#show-thinking-text) if you show thinking text or the text between tool calls.
- [Keep earlier turns, the system prompt, and tools unchanged](#keep-earlier-turns-unchanged) if you send thinking blocks back.

- [Replace forced tool use](#forced-tool-use) with `auto` and strict tools.

- [Remove sampling parameters](#sampling-parameters), such as `temperature`.

- [Replace assistant prefills](#assistant-prefill).


- [Handle output that fails your schema](#schema-checks) if you use structured outputs or strict tools.
- [Remove nonstandard keywords](#schema-keywords) from those schemas.

- [Replace the `output_format` parameter](#output-format).


- [Move to the computer use toolset](#computer-use-toolset) if you use an earlier version of the tool.

- [Update the text editor and code execution tools](#tool-versions).

- [Replace any advisor](#advisor-tool) that the model rejects, and expect encrypted advice.


- [Rename any MCP server](#mcp-server-names) that the API rejects.

- [Limit batch requests](#extended-batch-output) to 128,000 output tokens.

- [Handle the context window stop reason](#stop-reasons).

- [Replace regional endpoints](#regional-endpoints) if you call the model through Claude Models on Google Cloud (Google managed).


- [Show progress and avoid timeouts](#thinking-summaries) if you stream thinking summaries, use LiteLLM, or have a client that waits for text.
- [Send the full history](#switching-models) when a conversation changes models.

- [Replay stored conversations](#replay-thinking-blocks-through-the-producing-account) through the account that produced them.


- [Test agents that clear tool results](#context-editing-warning).
- [Use `tool_removal` blocks](#other-changes) if you remove tools mid-conversation.
- [Compare token usage](#other-changes) on a few whole requests.

- [Move heavy traffic gradually](#other-changes) on the Claude API.

- [Budget for more text and image tokens](#other-differences), and update any code that rescales image coordinates.
- [Plan capacity without Priority Tier](#other-differences) if you have a commitment.

- [Check how you parse tool input](#tool-input-escaping).


- [Handle refusals](#safety-classifiers-and-fallback) in every category, and configure fallback.
- [Test several effort levels](#recommended-changes), set one, and measure your cost.
- [Review your prompts](#recommended-changes).

- [Remove beta headers](#remove-beta-headers) that the model doesn’t need.


- Test in a development environment before you switch production traffic.

## More on Claude Sonnet 5.6



[Claude Sonnet 5.6](models-sonnet-5-6-overview.md)

Model IDs, limits, and prices.



[What’s new in Claude Sonnet 5.6](models-sonnet-5-6-whats-new-sonnet-5-6.md)

Changes from Claude Sonnet 5.5.



[Prompting Claude Sonnet 5.6](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-sonnet-5-6.md)

What to change in your prompts.

[PreviousPrompting Claude Sonnet 5.6](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-sonnet-5-6.md)[NextClaude Haiku 5.5](models-haiku-5-5-overview.md)
