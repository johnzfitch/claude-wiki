---
title: "What's new in Claude Sonnet 5.6"
source_url: https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6
description: "What changes from Claude Sonnet 5.5 to Claude Sonnet 5.6: breaking changes, behavior differences, feature support, and refusals."
---

# What's new in Claude Sonnet 5.6

Let Claude check what would break

```text
/claude-api list what breaks moving to claude-sonnet-5-6. Don’t edit code.
```

Claude Sonnet 5.6 offers the best combination of speed and intelligence for well-scoped coding, agent, and enterprise workloads. It [defaults to `medium` effort](#behavior-differences), whereas Claude Sonnet 5.5 defaults to `high`.

These changes can break code written for Claude Sonnet 5.5:

* [Thinking can’t be disabled](#thinking-cant-be-disabled)
* [Responses can start with thinking blocks](#responses-can-start-with-thinking-blocks)
* [Editing earlier turns returns an error by default](#editing-earlier-turns-returns-an-error-by-default)
* [Structured outputs have a new stop reason for rare schema mismatches](#structured-outputs-have-a-new-stop-reason-for-rare-schema-mismatches)
* [Most nonstandard schema keywords return an error](#most-nonstandard-schema-keywords-return-an-error)
* [Computer use requires the toolset](#computer-use-requires-the-toolset)
* [The advisor tool accepts fewer advisors](#the-advisor-tool-accepts-fewer-advisors)
* [Some MCP server names return an error](#some-mcp-server-names-return-an-error)
* [Extended batch output isn’t available](#extended-batch-output-isnt-available)

To update your code, follow the [Claude Sonnet 5.6 migration guide](migration-guide.md). If you use a cloud platform, first check your [platform’s model ID and setup](migration-guide.md#update-the-model-id).

## Breaking changes

### Thinking can’t be disabled

Claude Sonnet 5.6 runs every request with [adaptive thinking](../../build-with-claude/thinking.md). The setting that turns thinking off on Claude Sonnet 5.5, `thinking: {"type": "between_tools"}`, returns a 400 error. The message starts with this sentence:

```text
"thinking.type.between_tools" is not supported for this model.
```

If your code runs with thinking off, check the [advice for your use case](migration-guide.md#thinking-cant-be-disabled). Then, [move to adaptive thinking at `low` effort](migration-guide.md#thinking-cant-be-disabled). To use adaptive thinking, omit the `thinking` (csharp, go: `Thinking`) field or send `thinking: {"type": "adaptive"}`.

### Responses can start with thinking blocks

After you move to adaptive thinking, code that ran with thinking off can still break, with no API error. On Claude Sonnet 5.6, a response can start with `thinking` blocks, and thinking counts toward `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`). The model’s [progress updates between tool calls](../../build-with-claude/thinking/progress-updates.md) come back empty by default.

To handle these changes, [update how you read responses](migration-guide.md#responses-can-start-with-thinking-blocks).

### Editing earlier turns returns an error by default

When you send a thinking block back, the API checks that the system prompt, tools, and messages before it haven’t changed. On Claude Sonnet 5.6, a Messages API request that fails this check returns a [“bound to a different conversation” 400 error](../../../api-reference/errors.md#thinking-block-bound-to-a-different-conversation) by default. Leaving an empty thinking block out of the history can fail the check, and so can a change in an MCP server’s tool list.

The same request might succeed on Claude Sonnet 5.5, so [check whether your code edits earlier turns](migration-guide.md#editing-earlier-turns-returns-an-error-by-default) before you switch. If another fix on this page changes your tools, apply it in new conversations.

### Structured outputs have a new stop reason for rare schema mismatches

A response that doesn’t match your schema can have the stop reason `schema_enforcement_failed`, which Claude Sonnet 5.5 doesn’t return. Amazon Bedrock returns an error instead. This applies to [structured outputs](../../build-with-claude/structured-outputs.md) and [strict tool use](../../agents-and-tools/tool-use/strict-tool-use.md). To learn more, see [Troubleshooting structured outputs](../../build-with-claude/structured-outputs/troubleshooting.md#the-stop-reason-is-schema_enforcement_failed).

Before you parse JSON or run a strict tool call, [check the stop reason and handle failures](migration-guide.md#structured-outputs-have-a-new-stop-reason-for-rare-schema-mismatches).

### Most nonstandard schema keywords return an error

With structured outputs or strict tool use, Claude Sonnet 5.6 returns a 400 error for most keywords that aren’t part of JSON Schema. [Remove or replace nonstandard keywords](migration-guide.md#most-nonstandard-schema-keywords-return-an-error) such as `nullable`, even if Claude Sonnet 5.5 accepts them.

### Computer use requires the toolset

Claude Sonnet 5.6 returns a 400 error for the `computer_20251124` tool, which Claude Sonnet 5.5 accepts on Amazon Bedrock. If you use that tool, [move to the `computer_toolset_20260801` toolset](migration-guide.md#computer-use-requires-the-toolset) and update your agent loop.

### The advisor tool accepts fewer advisors

With the [advisor tool](../../agents-and-tools/tool-use/advisor-tool.md), which is in beta, Claude Sonnet 5.6 returns a 400 error if the advisor is Claude Sonnet 5.5. If you use that advisor, [switch to a supported one](migration-guide.md#the-advisor-tool-accepts-fewer-advisors), such as Claude Sonnet 5.6 itself.

### Some MCP server names return an error

With the [MCP connector](../../agents-and-tools/mcp-connector.md), Claude Sonnet 5.6 returns a 400 error for some server names that Claude Sonnet 5.5 accepts. For example, `localhost:8080` fails because it contains a colon. Short names made of ASCII letters, digits, hyphens, and underscores need no change. Test any other name, and [rename the server if the API rejects it](migration-guide.md#some-mcp-server-names-return-an-error).

### Extended batch output isn’t available

On Claude Sonnet 5.5, the `output-300k-2026-03-24` beta header [raises the output limit for batch requests](../../build-with-claude/batch-processing.md#extended-output-beta). The header has no effect on Claude Sonnet 5.6, so a request with `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) over the standard limit returns an error. If you send the header, [keep batch output within the standard limit](migration-guide.md#extended-batch-output-isnt-available).

## Behavior differences

These differences can affect your application even when the API returns no error:

* **Effort:** The default [effort level](../../build-with-claude/effort.md#effort-levels) is `high` on Claude Sonnet 5.5 and `medium` on Claude Sonnet 5.6. To stay at `high`, set it explicitly. A level doesn’t mean the same amount of thinking on each model, so [test several levels on your own tasks](migration-guide.md#recommended-changes).
* **Thinking summaries:** With `display: "summarized"`, Claude Sonnet 5.5 streams each summary during the reasoning. Claude Sonnet 5.6 returns each summary after the reasoning ends, and the rest of the response still streams. If you stream, update your client to [show progress and avoid timeouts](../../build-with-claude/thinking/reference/blocks.md#summaries-that-dont-stream) during the wait.
* **Model switches:** Claude Sonnet 5.5’s thinking blocks carry over to [several other models](../../build-with-claude/preserved-thinking.md#which-model-switches-keep-the-reasoning). Claude Sonnet 5.6’s blocks carry over only to Claude Opus 5.6, so the API drops them from requests to other models. [Keep sending the full history](migration-guide.md#other-changes) so that Claude Sonnet 5.6 can read its blocks if you switch back.
* **Context editing:** This beta feature can [clear old tool results](../../build-with-claude/context-editing.md) from a conversation. Claude Sonnet 5.5 gets a warning first. Claude Sonnet 5.6 doesn’t, so [check that your agent saves the results it needs](migration-guide.md#other-changes) in time.

### The API adds the model’s speed to the system prompt

The API adds a short note to the system prompt that tells Claude Sonnet 5.6 its approximate writing speed. The model uses this speed to make rough time estimates. For a task that you give it, the estimate usually assumes that the model does the work. Its plans might also leave out timelines and waiting periods, such as for a rollout. If you need a timeline, ask for one and say who will do the work.

The model gets the note even if you send no system prompt, and no request parameter turns it off. You aren’t billed for the note’s text, but it counts toward the context window and any [task budget](../../build-with-claude/task-budgets.md). The model might mention its speed or repeat the note.

## Feature support

Reasoning carries over from more models. Claude Sonnet 5.6 reads thinking blocks from Claude Opus 5.5 and Claude Opus 5. Claude Sonnet 5.5 can’t read those blocks. A conversation that moves to Claude Sonnet 5.6 from either Opus model or from Claude Sonnet 5.5 [keeps its reasoning](migration-guide.md#other-changes). One that moves from Claude Opus 5.6 doesn’t.

Claude Sonnet 5.6 has higher [schema complexity limits](../../build-with-claude/structured-outputs/schema-rules.md#explicit-limits). A request can have 256 strict tools, compared with 20 on Claude Sonnet 5.5.

With `display: "titles"`, Claude Sonnet 5.6 can stream short titles that say what it’s working on, so your interface can show progress. These [thinking titles](../../build-with-claude/thinking/titles.md) take the place of the thinking summary and are in beta on Claude 4 and later models.

## Refusals and fallback

When a safety classifier declines a request, you get a normal response with `stop_reason: "refusal"`. The response can also name a [refusal category](../../build-with-claude/refusals-and-fallback/reference/categories.md). Expect these differences from Claude Sonnet 5.5:

* **Biology:** Claude Sonnet 5.6 can decline more biology requests than Claude Sonnet 5.5 does. These refusals have the `"bio"` category, which beneficial life sciences work can also trigger. If they block your organization’s work on the Claude API, apply to the [Life Sciences Verification Program](../../../news/2026/life-sciences-verification-program.md).

* **Cryptography and math research:** Claude Sonnet 5.6’s safeguards can decline research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes.

  The safeguards can also decline [other research in cryptography, math, and theoretical computer science](../../build-with-claude/refusals-and-fallback/reference/categories.md#math-research-refusals) that might indirectly help break deployed cryptography. This includes some benign research that seems unrelated to cryptography. All these refusals have the `"cryptanalysis"` category, which Claude Sonnet 5.5 doesn’t return.

[Server-side fallback](../../build-with-claude/refusals-and-fallback/server-side-fallback.md) can retry a refused request on Claude Sonnet 5.5, in addition to Claude Sonnet 5. The feature is in beta on [the platforms that support it](../../build-with-claude/refusals-and-fallback/server-side-fallback.md#availability).

With `fallbacks: "default"`, [the refusal’s category determines the model](migration-guide.md#refusals-and-fallback), and some categories have none. Claude Sonnet 5.6 has a default for `"bio"` and `"cryptanalysis"` refusals, which go to Claude Sonnet 5.5. If you name your own fallback models, you can add `claude-sonnet-5-5` to the list. Neither setting retries a `"general_harms"` or `"reasoning_extraction"` refusal.

## More on Claude Sonnet 5.6

- [Claude Sonnet 5.6](overview.md): Model IDs, limits, and prices.
- [Prompting Claude Sonnet 5.6](../../build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6.md): What to change in your prompts.
- [Claude Sonnet 5.6 migration guide](migration-guide.md): What to change in your code.
