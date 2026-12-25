---
title: "What's new in Claude Opus 5.6"
source_url: https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6
description: "What changes from Claude Opus 5.5 to Claude Opus 5.6: breaking changes, behavior differences, new capabilities, feature support, and refusals."
---

# What's new in Claude Opus 5.6

Let Claude check what would break

```text
/claude-api list what breaks moving to claude-opus-5-6. Don’t edit code.
```

Claude Opus 5.6 is built for long-running agentic coding and knowledge work. It accepts the same thinking, effort, and tool choice settings as Claude Opus 5.5.

These changes can break code written for Claude Opus 5.5:

* [30-day data retention is required, except for eligible organizations](#30-day-data-retention-is-required-except-for-eligible-organizations)
* [Editing earlier turns returns an error by default](#editing-earlier-turns-returns-an-error-by-default)
* [Structured outputs have a new stop reason for rare schema mismatches](#structured-outputs-have-a-new-stop-reason-for-rare-schema-mismatches)
* [Most nonstandard schema keywords return an error](#most-nonstandard-schema-keywords-return-an-error)
* [Computer use on Amazon Bedrock requires the toolset](#computer-use-on-amazon-bedrock-requires-the-toolset)
* [Some MCP server names return an error](#some-mcp-server-names-return-an-error)
* [Fast mode requests can return an error](#fast-mode-requests-can-return-an-error)
* [Extended batch output isn’t available](#extended-batch-output-isnt-available)

To update your code, follow the [Claude Opus 5.6 migration guide](migration-guide.md). If you use a cloud platform, first check your [platform’s model ID and setup](migration-guide.md#update-the-model-id).

## Breaking changes

### 30-day data retention is required, except for eligible organizations

Claude Opus 5.6 requires 30-day data retention unless your organization is eligible to use it with zero data retention (ZDR). On the Claude API, a request that doesn’t meet this requirement returns a 400 error. On Claude Models on Google Cloud (Google managed), such a request returns a 403 error until you [turn on data sharing](../../build-with-claude/google-cloud/google-managed.md#turn-on-data-sharing-for-claude-opus-56). Claude Opus 5.5 has no such requirement.

If you use [Legacy ZDR](../../manage-claude/api-and-data-retention.md#legacy-zero-data-retention-legacy-zdr) or a cloud platform, [check whether you need to turn on retention](migration-guide.md#30-day-data-retention-is-required-except-for-eligible-organizations) before you switch.

### Editing earlier turns returns an error by default

When you send a thinking block back, the API checks that the system prompt, tools, and messages before it haven’t changed. On Claude Opus 5.6, a Messages API request that fails this check returns a [“bound to a different conversation” 400 error](../../../api-reference/errors.md#thinking-block-bound-to-a-different-conversation) by default. Leaving an empty thinking block out of the history can fail the check, and so can a change in an MCP server’s tool list.

The same request might succeed on Claude Opus 5.5, so [check whether your code edits earlier turns](migration-guide.md#editing-earlier-turns-returns-an-error-by-default) before you switch. If another fix on this page changes your system prompt or tools, apply it in new conversations.

### Structured outputs have a new stop reason for rare schema mismatches

A response that doesn’t match your schema can have the stop reason `schema_enforcement_failed`, which Claude Opus 5.5 doesn’t return. Amazon Bedrock returns an error instead. This applies to [structured outputs](../../build-with-claude/structured-outputs.md) and [strict tool use](../../agents-and-tools/tool-use/strict-tool-use.md). To learn more, see [Troubleshooting structured outputs](../../build-with-claude/structured-outputs/troubleshooting.md#the-stop-reason-is-schema_enforcement_failed).

Before you parse JSON or run a strict tool call, [check the stop reason and handle failures](migration-guide.md#structured-outputs-have-a-new-stop-reason-for-rare-schema-mismatches).

### Most nonstandard schema keywords return an error

With structured outputs or strict tool use, Claude Opus 5.6 returns a 400 error for most keywords that aren’t part of JSON Schema. [Remove or replace nonstandard keywords](migration-guide.md#most-nonstandard-schema-keywords-return-an-error) such as `nullable`, even if Claude Opus 5.5 accepts them.

### Computer use on Amazon Bedrock requires the toolset

Claude Opus 5.6 returns a 400 error for the `computer_20251124` tool, which Claude Opus 5.5 accepts on Amazon Bedrock. If you use that tool, [move to the `computer_toolset_20260801` toolset](migration-guide.md#computer-use-on-amazon-bedrock-requires-the-toolset) and update your agent loop.

### Some MCP server names return an error

With the [MCP connector](../../agents-and-tools/mcp-connector.md), Claude Opus 5.6 returns a 400 error for some server names that Claude Opus 5.5 accepts. For example, `localhost:8080` fails because it contains a colon. Short names made of ASCII letters, digits, hyphens, and underscores need no change. Test any other name, and [rename the server if the API rejects it](migration-guide.md#some-mcp-server-names-return-an-error).

### Fast mode requests can return an error

If fast mode isn’t available for your Claude Opus 5.6 request, setting `speed: "fast"` returns an error. Check the [availability of fast mode](../../build-with-claude/fast-mode.md#availability) before you switch, and [update requests that ask for it](migration-guide.md#fast-mode-requests-can-return-an-error).

### Extended batch output isn’t available

On Claude Opus 5.5, the `output-300k-2026-03-24` beta header [raises the output limit for batch requests](../../build-with-claude/batch-processing.md#extended-output-beta). The header has no effect on Claude Opus 5.6, so a request with `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`) over the standard limit returns an error. If you send the header, [keep batch output within the standard limit](migration-guide.md#extended-batch-output-isnt-available).

## Behavior differences

These differences can affect your application even when the API returns no error:

* **Effort:** Claude Opus 5.6 and Claude Opus 5.5 have the same five [effort levels](../../build-with-claude/effort.md#effort-levels), but a level doesn’t mean the same amount of thinking on each. Start at `medium`, the default on both, and [test several levels on your own tasks](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md#calibrate-effort).
* **Thinking summaries:** With `display: "summarized"`, Claude Opus 5.5 streams each summary during the reasoning. Claude Opus 5.6 returns each summary after the reasoning ends, and the rest of the response still streams. If you stream, update your client to [show progress and avoid timeouts](../../build-with-claude/thinking/reference/blocks.md#summaries-that-dont-stream) during the wait. While the model thinks, the API sends an empty `thinking_delta` event about once a second. If your client has an idle timeout, reset it on any event.
* **Model switches:** Claude Opus 5.5’s thinking blocks carry over to [several other models](../../build-with-claude/preserved-thinking.md#which-model-switches-keep-the-reasoning). Claude Opus 5.6’s blocks don’t carry over, so the API drops them from requests to other models. [Keep sending the full history](migration-guide.md#other-changes) so that Claude Opus 5.6 can read its blocks if you switch back.
* **Accounts:** Claude Opus 5.5’s thinking blocks aren’t tied to an account. Claude Opus 5.6’s blocks work only in the [account that produced them](../../build-with-claude/preserved-thinking.md#what-counts-as-your-account-on-each-platform) or a linked one, and the API drops them elsewhere. If you use several accounts (organizations, on the Claude API), [continue each conversation where it started](migration-guide.md#other-changes).
* **Compaction:** Claude Opus 5.6 writes longer summaries than Claude Opus 5.5 for [compaction](../../build-with-claude/compaction.md), which is in beta. With a low `max_tokens` (java, php: `maxTokens`; csharp, go: `MaxTokens`), a summary can be cut off or missing, so [leave room for the summary](migration-guide.md#other-changes).
* **Context editing:** This beta feature can [clear old tool results](../../build-with-claude/context-editing.md) from a conversation. Claude Opus 5.5 gets a warning first. Claude Opus 5.6 doesn’t, so [check that your agent saves the results it needs](migration-guide.md#other-changes) in time.
* **Tool calls:** Claude Opus 5.6 calls server and client tools in the same response more often than Claude Opus 5.5. If you use both kinds, [check your tool loop](migration-guide.md#recommended-changes).

The model’s working style also differs. You can adjust it with a prompt in new conversations, which avoids [editing earlier turns](#editing-earlier-turns-returns-an-error-by-default):

* **Research:** With search or document tools, Claude Opus 5.6 might read more than Claude Opus 5.5, and sometimes more than the task needs. If the extra reading raises your costs, [keep its research focused](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md#keep-research-focused).
* **Writing:** Claude Opus 5.6 writes more concisely than Claude Opus 5.5. In rare cases, it’s too terse for detailed work such as legal review. For that work, [ask for full detail](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md#ask-for-full-detail-in-written-work).
* **Plans:** In agentic coding, Claude Opus 5.6 might start calling tools before it says what it plans to do. If your users need the plan first, [ask for progress updates](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md#ask-for-progress-updates).

### The API adds the model’s speed to the system prompt

The API adds a short note to the system prompt that tells Claude Opus 5.6 its approximate writing speed. The model uses this speed to make rough time estimates. For a task that you give it, the estimate usually assumes that the model does the work. Its plans might also leave out timelines and waiting periods, such as for a rollout. If you need a timeline, ask for one and say who will do the work.

The model gets the note even if you send no system prompt, and no request parameter turns it off. You aren’t billed for the note’s text, but it counts toward the context window and any [task budget](../../build-with-claude/task-budgets.md). The model might mention its speed or repeat the note.

## New capabilities

Claude Opus 5.6 can build 3D scenes, simulations, and animated explainers by writing code. It can also reason about how physical parts fit and work together.

## Feature support

Claude Opus 5.6 reads thinking blocks from Claude Sonnet 5.6, Claude Fable 5.2, and Claude Mythos 5.2. Claude Opus 5.5 can’t read those blocks. A conversation that moves to Claude Opus 5.6 from one of these models or from Claude Opus 5.5 [keeps its reasoning](migration-guide.md#other-changes).

Claude Opus 5.6 has higher [schema complexity limits](../../build-with-claude/structured-outputs/schema-rules.md#explicit-limits). A request can have 256 strict tools, compared with 20 on Claude Opus 5.5.

With `display: "titles"`, Claude Opus 5.6 can stream short titles that say what it’s working on, so your interface can show progress. These [thinking titles](../../build-with-claude/thinking/titles.md) take the place of the thinking summary and are in beta on Claude 4 and later models.

## Refusals and fallback

When a safety classifier declines a request, you get a normal response with `stop_reason: "refusal"`. The response can also name a [refusal category](../../build-with-claude/refusals-and-fallback/reference/categories.md). Expect these differences from Claude Opus 5.5:

* **Biology:** Claude Opus 5.6 might decline some biology requests that Claude Opus 5.5 answers. These refusals have the `"bio"` category, which beneficial life sciences work can also trigger. If they block your organization’s work on the Claude API, apply to the [Life Sciences Verification Program](../../../news/2026/life-sciences-verification-program.md).
* **LLM development:** The `"frontier_llm"` refusal category covers requests that might involve work that could speed up frontier AI development. Within this category, Claude Opus 5.6 declines more requests than Claude Opus 5.5 does about [specific aspects of LLM development](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md#handle-safeguard-refusals), such as pretraining research.
* **Cryptography and math research:** Both models can refuse research aimed at breaking widely used cryptography. Claude Opus 5.6 is more likely than Claude Opus 5.5 to refuse research that might indirectly help break such cryptography. That research spans [cryptography, math, and theoretical computer science](../../build-with-claude/refusals-and-fallback/reference/categories.md#math-research-refusals), including some benign work that seems unrelated. All these refusals have the `"cryptanalysis"` category.
* **Disputed refusals:** If your application tells Claude Opus 5.6 about a refusal and continues, the model might say that the refusal looks mistaken. To reduce such remarks, [describe the refusal with the suggested wording](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md#tell-the-model-about-a-refusal).

[Server-side fallback](../../build-with-claude/refusals-and-fallback/server-side-fallback.md) can retry a refused request on Claude Opus 5.5, in addition to Claude Opus 5 and Claude Opus 4.8. The feature is in beta on [the platforms that support it](../../build-with-claude/refusals-and-fallback/server-side-fallback.md#availability).

With `fallbacks: "default"`, [the refusal’s category determines the model](migration-guide.md#refusals-and-fallback), and some categories have none. If you name your own fallback models, you can add `claude-opus-5-5` to the list. If you write the retry yourself, [fallback credit](../../build-with-claude/fallback-credit.md), which is in beta, applies to all three models. Server-side fallback never retries a `"general_harms"` or `"reasoning_extraction"` refusal.

## More on Claude Opus 5.6

- [Claude Opus 5.6](overview.md): Model IDs, limits, and prices.
- [Prompting Claude Opus 5.6](../../build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md): What to change in your prompts.
- [Claude Opus 5.6 migration guide](migration-guide.md): What to change in your code.
