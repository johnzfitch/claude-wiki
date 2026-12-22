---
title: "What's new in Claude Opus 5.6 - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6"
category: "20-Models"
fetched_at: "2026-12-22T06:27:27Z"
tags: ["models"]
---

2.  [Claude models](about-claude-models-overview.md)
3.  [Claude Opus 5.6](models-opus-5-6-overview.md)

# What’s new in Claude Opus 5.6

What changes from Claude Opus 5.5 to Claude Opus 5.6: breaking changes, behavior differences, new capabilities, feature support, and refusals.

/claude-api list what breaks moving to claude-opus-5-6. Don’t edit code.

claude.ai/codeWeb



Claude Opus 5.6 is built for long-running agentic coding and knowledge work. It accepts the same thinking, effort, and tool choice settings as Claude Opus 5.5.

These changes can break code written for Claude Opus 5.5:

- [30-day data retention is required, except for eligible organizations](#data-retention)
- [Editing earlier turns returns an error by default](#editing-earlier-turns)
- [Structured outputs can stop without matching your schema](#schema-checks)
- [Most nonstandard schema keywords return an error](#schema-keywords)
- [Computer use on Amazon Bedrock requires the toolset](#computer-use-toolset)
- [Some MCP server names return an error](#mcp-server-names)
- [Fast mode requests can return an error](#fast-mode)
- [Extended batch output isn’t available](#extended-batch-output)

To update your code, follow the [Claude Opus 5.6 migration guide](models-opus-5-6-migration-guide.md). If you use a cloud platform, first check your [platform’s model ID and setup](models-opus-5-6-migration-guide.md#use-the-claude-opus-5-6-model-id).

## Breaking changes

### 30-day data retention is required, except for eligible organizations

Claude Opus 5.6 requires 30-day data retention unless your organization is eligible to use it with zero data retention (ZDR). On the Claude API, a request that doesn’t meet this requirement returns a 400 error. On Claude Models on Google Cloud (Google managed), such a request returns a 403 error until you [turn on data sharing](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md#data-sharing). Claude Opus 5.5 has no such requirement.

If you use [Legacy ZDR](../04-API-Reference/Other/manage-claude-api-and-data-retention.md#zero-data-retention-zdr-scope) or a cloud platform, [check whether you need to turn on retention](models-opus-5-6-migration-guide.md#data-retention) before you switch.

### Editing earlier turns returns an error by default

When you send a thinking block back, the API checks that the system prompt, tools, and messages before it haven’t changed. On Claude Opus 5.6, a Messages API request that fails this check returns a [“bound to a different conversation” 400 error](../04-API-Reference/Endpoints/errors.md#thinking-block-conversation-mismatch) by default. Leaving an empty thinking block out of the history can fail the check, and so can a change in an MCP server’s tool list.

The same request might succeed on Claude Opus 5.5, so [check whether your code edits earlier turns](models-opus-5-6-migration-guide.md#keep-earlier-turns-unchanged) before you switch. If another fix on this page changes your system prompt or tools, apply it in new conversations.

### Structured outputs can stop without matching your schema

With [structured outputs](../04-API-Reference/Guides/build-with-claude-structured-outputs.md) or [strict tool use](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md), Claude Opus 5.6 can fail to produce output that matches your schema. The response then ends with the `schema_enforcement_failed` stop reason. Amazon Bedrock returns an error instead.

Before you parse JSON or run a strict tool call, [check the stop reason and handle failures](models-opus-5-6-migration-guide.md#schema-checks).

### Most nonstandard schema keywords return an error

With structured outputs or strict tool use, Claude Opus 5.6 returns a 400 error for most keywords that aren’t part of JSON Schema. [Remove or replace nonstandard keywords](models-opus-5-6-migration-guide.md#schema-keywords) such as `nullable`, even if Claude Opus 5.5 accepts them.

### Computer use on Amazon Bedrock requires the toolset

Claude Opus 5.6 returns a 400 error for the `computer_20251124` tool, which Claude Opus 5.5 accepts on Amazon Bedrock. If you use that tool, [move to the `computer_toolset_20260801` toolset](models-opus-5-6-migration-guide.md#computer-use-on-amazon-bedrock) and update your agent loop.

### Some MCP server names return an error

With the [MCP connector](../04-API-Reference/Agents-Tools/agents-and-tools-mcp-connector.md), Claude Opus 5.6 returns a 400 error for some server names that Claude Opus 5.5 accepts. For example, `localhost:8080` fails because it contains a colon. Short names made of ASCII letters, digits, hyphens, and underscores need no change. Test any other name, and [rename the server if the API rejects it](models-opus-5-6-migration-guide.md#mcp-server-names).

### Fast mode requests can return an error

If fast mode isn’t available for your Claude Opus 5.6 request, setting `speed: "fast"` returns an error. Check the [availability of fast mode](../04-API-Reference/Guides/build-with-claude-fast-mode.md#feature-availability) before you switch, and [update requests that ask for it](models-opus-5-6-migration-guide.md#fast-mode).

### Extended batch output isn’t available

On Claude Opus 5.5, the `output-300k-2026-03-24` beta header [raises the output limit for batch requests](../04-API-Reference/Guides/build-with-claude-batch-processing.md#extended-output-beta). The header has no effect on Claude Opus 5.6, so a request with `max_tokens` over the standard limit returns an error. If you send the header, [keep batch output within the standard limit](models-opus-5-6-migration-guide.md#batch-output).

## Behavior differences

These differences can affect your application even when the API returns no error:

- **Effort:** Claude Opus 5.6 and Claude Opus 5.5 have the same five [effort levels](../04-API-Reference/Guides/build-with-claude-effort.md#effort-levels), but a level doesn’t mean the same amount of thinking on each. Start at `medium`, the default on both, and [test several levels on your own tasks](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5-6.md#calibrate-effort).
- **Thinking summaries:** With `display: "summarized"`, Claude Opus 5.5 streams each summary during the reasoning. Claude Opus 5.6 returns each summary after the reasoning ends, and the rest of the response still streams. If you stream, update your client to [show progress and avoid timeouts](../04-API-Reference/Guides/build-with-claude-thinking-reference-blocks.md#summaries-that-dont-stream) during the wait. While the model thinks, the API sends an empty `thinking_delta` event about once a second. If your client has an idle timeout, reset it on any event.
- **Model switches:** Claude Opus 5.5’s thinking blocks carry over to [several other models](../04-API-Reference/Guides/build-with-claude-preserved-thinking.md#which-model-switches-keep-reasoning). Claude Opus 5.6’s blocks don’t carry over, so the API drops them from requests to other models. [Keep sending the full history](models-opus-5-6-migration-guide.md#switching-models) so that Claude Opus 5.6 can read its blocks if you switch back.
- **Accounts:** Claude Opus 5.5’s thinking blocks aren’t tied to an account. Claude Opus 5.6’s blocks work only in the [account that produced them](../04-API-Reference/Guides/build-with-claude-preserved-thinking.md#accounts-by-platform) or a linked one, and the API drops them elsewhere. If you use several accounts (organizations, on the Claude API), [continue each conversation where it started](models-opus-5-6-migration-guide.md#replay-thinking-blocks-through-the-producing-account).
- **Compaction:** Claude Opus 5.6 writes longer summaries than Claude Opus 5.5 for [compaction](../04-API-Reference/Guides/build-with-claude-compaction.md), which is in beta. With a low `max_tokens`, a summary can be cut off or missing, so [leave room for the summary](models-opus-5-6-migration-guide.md#compaction-max-tokens).
- **Context editing:** This beta feature can [clear old tool results](../04-API-Reference/Guides/build-with-claude-context-editing.md) from a conversation. Claude Opus 5.5 gets a warning first. Claude Opus 5.6 doesn’t, so [check that your agent saves the results it needs](models-opus-5-6-migration-guide.md#context-editing-warning) in time.
- **Tool calls:** Claude Opus 5.6 calls server and client tools in the same response more often than Claude Opus 5.5. If you use both kinds, [check your tool loop](models-opus-5-6-migration-guide.md#recommended-changes-from-claude-opus-5-5).

The model’s working style also differs. You can adjust it with a prompt in new conversations, which avoids [editing earlier turns](#editing-earlier-turns):

- **Research:** With search or document tools, Claude Opus 5.6 might read more than Claude Opus 5.5, and sometimes more than the task needs. If the extra reading raises your costs, [keep its research focused](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5-6.md#keep-research-focused).
- **Writing:** Claude Opus 5.6 writes more concisely than Claude Opus 5.5. In rare cases, it’s too terse for detailed work such as legal review. For that work, [ask for full detail](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5-6.md#full-detail-in-written-work).
- **Plans:** In agentic coding, Claude Opus 5.6 might start calling tools before it says what it plans to do. If your users need the plan first, [ask for progress updates](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5-6.md#user-facing-progress-updates).

### The API adds the model’s speed to the system prompt

The API adds a short note to the system prompt that tells Claude Opus 5.6 its approximate writing speed. The model uses this speed to make rough time estimates. For a task that you give it, the estimate usually assumes that the model does the work. Its plans might also leave out timelines and waiting periods, such as for a rollout. If you need a timeline, ask for one and say who will do the work.

The model gets the note even if you send no system prompt, and no request parameter turns it off. You aren’t billed for the note’s text, but it counts toward the context window and any [task budget](../04-API-Reference/Guides/build-with-claude-task-budgets.md). The model might mention its speed or repeat the note.

## New capabilities

Claude Opus 5.6 can build 3D scenes, simulations, and animated explainers by writing code. It can also reason about how physical parts fit and work together.

## Feature support

Claude Opus 5.6 reads thinking blocks from Claude Sonnet 5.6, Claude Fable 5.2, and Claude Mythos 5.2. Claude Opus 5.5 can’t read those blocks. A conversation that moves to Claude Opus 5.6 from one of these models or from Claude Opus 5.5 [keeps its reasoning](models-opus-5-6-migration-guide.md#switching-models).

Claude Opus 5.6 has higher [schema complexity limits](../04-API-Reference/Guides/build-with-claude-structured-outputs-schema-rules.md#explicit-limits). A request can have 256 strict tools, compared with 20 on Claude Opus 5.5.

With `display: "titles"`, Claude Opus 5.6 can stream short titles that say what it’s working on, so your interface can show progress. These [thinking titles](../04-API-Reference/Guides/build-with-claude-thinking-titles.md) take the place of the thinking summary and are in beta on Claude 4 and later models.

## Refusals and fallback

When a safety classifier declines a request, you get a normal response with `stop_reason: "refusal"`. The response can also name a [refusal category](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-reference-categories.md). Expect these differences from Claude Opus 5.5:

- **Biology:** Claude Opus 5.6 might decline some biology requests that Claude Opus 5.5 answers. These refusals have the `"bio"` category, which beneficial life sciences work can also trigger. If they block your organization’s work on the Claude API, apply to the [Life Sciences Verification Program](../19-Reference/life-sciences-verification-program.md).
- **LLM development:** The `"frontier_llm"` refusal category covers requests that might involve work that could speed up frontier AI development. Within this category, Claude Opus 5.6 declines more requests than Claude Opus 5.5 does about [specific aspects of LLM development](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5-6.md#safeguard-refusals), such as pretraining research.
- **Cryptography and math research:** Both models can refuse research aimed at breaking widely used cryptography. Claude Opus 5.6 is more likely than Claude Opus 5.5 to refuse research that might indirectly help break such cryptography. That research spans [cryptography, math, and theoretical computer science](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-reference-categories.md#math-research-refusals), including some benign work that seems unrelated. All these refusals have the `"cryptanalysis"` category.
- **Disputed refusals:** If your application tells Claude Opus 5.6 about a refusal and continues, the model might say that the refusal looks mistaken. To reduce such remarks, [describe the refusal with the suggested wording](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5-6.md#after-a-classifier-stop).

[Server-side fallback](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-server-side-fallback.md) can retry a refused request on Claude Opus 5.5, in addition to Claude Opus 5 and Claude Opus 4.8. The feature is in beta on [the platforms that support it](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback-server-side-fallback.md#feature-availability).

With `fallbacks: "default"`, [the refusal’s category determines the model](models-opus-5-6-migration-guide.md#fallback-models), and some categories have none. If you name your own fallback models, you can add `claude-opus-5-5` to the list. If you write the retry yourself, [fallback credit](../04-API-Reference/Guides/build-with-claude-fallback-credit.md), which is in beta, applies to all three models. Server-side fallback never retries a `"general_harms"` or `"reasoning_extraction"` refusal.

## More on Claude Opus 5.6



[Claude Opus 5.6](models-opus-5-6-overview.md)

Model IDs, limits, and prices.



[Prompting Claude Opus 5.6](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5-6.md)

What to change in your prompts.

[Claude Opus 5.6 migration guide](models-opus-5-6-migration-guide.md)

What to change in your code.

[PreviousClaude Opus 5.6](models-opus-5-6-overview.md)[NextPrompting Claude Opus 5.6](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5-6.md)
