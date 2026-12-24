---
title: "What's new in Claude Fable 5.2 - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2"
category: "20-Models"
fetched_at: "2026-12-18T06:27:07Z"
tags: ["billing", "models"]
---

2.  [Claude models](about-claude-models-overview.md)
3.  [Claude Fable 5.2](models-fable-5-2-overview.md)

# What’s new in Claude Fable 5.2

Breaking changes, feature support, pricing, and availability for Claude Fable 5.2 and Claude Mythos 5.2, compared with Claude Fable 5.1 and Claude Mythos 5.1.

Claude Fable 5.2 is built for demanding reasoning and long-horizon agentic work. For most workloads, start with the latest Claude Opus model (see [Choosing the right model](about-claude-models-choosing-a-model.md)), and move to Claude Fable 5.2 when your evals on a Claude Opus model at higher effort still don’t meet your requirements.

Four changes from Claude Fable 5.1 can break your code:

- [Failed prefix checks return a 400 error](#editing-earlier-turns-invalidates-thinking-blocks).
- [Only Claude Fable 5.2 and Claude Mythos 5.2 read Claude Fable 5.2 thinking blocks](#thinking-blocks-are-tied-to-the-model-that-produced-them).
- The earlier [`computer_20251124` computer use tool returns an error](#computer-20251124-is-not-supported) on every platform except Amazon Bedrock.
- With the advisor tool, a Claude Fable 5.2 executor [needs a Claude Fable 5.2 or Claude Mythos 5.2 advisor](#advisor-tool-pairs).

## Models

| Model | Claude API ID | Description | Availability |
|:---|:---|:---|:---|
| Claude Fable 5.2 | `claude-fable-5-2` | For demanding reasoning and long-horizon agentic work | All customers on the Claude API (for other platforms, see [Availability](#availability)) |
| Claude Mythos 5.2 | `claude-mythos-5-2` | Same capabilities as Claude Fable 5.2 | Organizations verified through Anthropic’s verification programs, such as the [Cyber Verification Program](../21-Account-Support/cyber-verification-program-claude-help-center.md) |

Claude Fable 5.2 and Claude Mythos 5.2 share these specs:

- **Context window and output:** a [1M token context window](../04-API-Reference/Guides/build-with-claude-context-windows.md) (default and maximum) and 128k max output tokens.
- **Thinking:** [adaptive thinking](../04-API-Reference/Guides/build-with-claude-thinking.md) is always on. Use the [effort parameter](../04-API-Reference/Guides/build-with-claude-effort.md) to control thinking depth.
- **Tokenizer:** the tokenizer introduced with Claude Opus 4.7. See [Token counting](../04-API-Reference/Guides/build-with-claude-token-counting.md#token-counts-on-claude-fable-5).

For all current models, see [Models overview](about-claude-models-overview.md).

## Breaking changes

### Editing earlier turns invalidates thinking blocks

On Claude Fable 5.2 and Claude Mythos 5.2, a request that fails the API’s prefix check gets a [400 error](../04-API-Reference/Endpoints/errors.md#thinking-block-conversation-mismatch). The prefix check tests whether anything before a thinking block has changed since the model produced it. It covers the `system` prompt, the `tools`, and every earlier message (see [What must stay the same, and why](../04-API-Reference/Guides/build-with-claude-preserved-thinking-prefix-checks.md#prefix-check)). The error message says `The block is bound to a different conversation`.

Nothing changes for you if Claude Code, claude.ai, [Claude Managed Agents](../04-API-Reference/Other/managed-agents-overview.md), or the [Claude Agent SDK](../05-Agent-SDK/agent-sdk-overview.md) builds your requests.

If your own code builds your requests, nothing changes for you either, as long as all of these are true:

- Your code keeps `system` and `tools` the same for the whole conversation.
- Your code only adds to `messages`. It never changes, reorders, or removes an earlier message.
- Your code [sends each assistant turn back exactly as the API returned it](../04-API-Reference/Guides/build-with-claude-preserved-thinking-change-tools-or-instructions.md#append-assistant-turns-exactly-as-returned): every block, in the same order.
- Your code does none of the things listed in [If your code changes the system prompt, tools, or history](../04-API-Reference/Guides/build-with-claude-preserved-thinking-prefix-checks.md#what-to-check).

Otherwise, test your code before you switch:

- **Code on Claude Fable 5.1:** Follow the [prefix check section](models-fable-5-2-migration-guide.md#fable-5-2-preserved-thinking) of the migration guide.
- **Code on Claude Mythos 5.1:** Follow [Migrating to Claude Mythos 5.2 from Claude Mythos 5.1](models-fable-5-2-migration-guide.md#migrating-from-claude-mythos-5-1-to-claude-mythos-5-2).

For what counts as an edit, see [What counts as a change](../04-API-Reference/Guides/build-with-claude-preserved-thinking-prefix-checks.md#what-counts-as-an-edit). To make each change without an edit, see [Change tools or instructions without failing the prefix check](../04-API-Reference/Guides/build-with-claude-preserved-thinking-change-tools-or-instructions.md).

To drop the affected thinking blocks and continue without the 400 error, send the `thinking-binding-controls-2026-08-01` beta header and set `thinking.block_binding.prefix_mismatch_behavior` to `"drop_block"`. The response then lists each dropped block in a top-level `input_transformations` array. Treat `"drop_block"` as a stopgap while you fix the edit, because [dropping blocks can raise output tokens](../04-API-Reference/Guides/build-with-claude-preserved-thinking-fix-bound-to-a-different-conversation.md#drop-block-cost).

### Only Claude Fable 5.2 and Claude Mythos 5.2 read Claude Fable 5.2 thinking blocks

Every thinking block records which model produced it, and a model reads only its own blocks and some other models’ blocks. On the Claude API and Claude Models on Google Cloud (Google managed), Claude Fable 5.2 and Claude Mythos 5.2 read each other’s thinking blocks. On those platforms, they also read blocks from Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5, Claude Fable 5, and Claude Mythos 5. They read blocks from [earlier Claude Opus, Claude Sonnet, and Claude Haiku models](../04-API-Reference/Guides/build-with-claude-preserved-thinking.md#earlier-models) too. No other model reads their blocks.

- **Moving onto Claude Fable 5.2 or Claude Mythos 5.2** from one of those models keeps the conversation’s reasoning on the Claude API and Claude Models on Google Cloud (Google managed). So does moving between Claude Fable 5.2 and Claude Mythos 5.2.
- **Moving from Claude Fable 5.2 or Claude Mythos 5.2 to any other model** loses their reasoning for the turns that run there. That includes Claude Opus 5.5, Claude Fable 5.1, Claude Mythos 5.1, and Claude Fable 5.2’s [fallback models](../04-API-Reference/Guides/build-with-claude-fallback-credit.md#where-it-works).

When a request carries a block the current model can’t read, the API drops the block before the model receives it. The request succeeds, and dropped blocks aren’t billed. With the `thinking-binding-controls-2026-08-01` beta header, the response lists the drop in `input_transformations`. See [Switch models and back](../04-API-Reference/Guides/build-with-claude-preserved-thinking.md#switching-models).

### Use the computer use toolset instead of `computer_20251124`

Claude Fable 5.1 accepts [computer use](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-computer-use-tool.md) both as the `computer_toolset_20260801` toolset and, with the `computer-use-2025-11-24` beta header, as the earlier `computer_20251124` tool. Claude Fable 5.2 and Claude Mythos 5.2 support computer use through the toolset. A request to either model that declares a `computer_20251124` tool returns a 400 `invalid_request_error` on every platform except Amazon Bedrock. There, both models accept the earlier tool: with the InvokeModel API, send `computer-use-2025-11-24` in the `anthropic_beta` array of the request body.

To move an existing integration, follow [Migrate from `computer_20251124`](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-computer-use-tool.md#migrate-from-computer-20251124).

### A Claude Fable 5.2 executor needs a Claude Fable 5.2 or Claude Mythos 5.2 advisor

With the [advisor tool](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-advisor-tool.md), which is in beta, the advisor must be at least as capable as the executor. A Claude Fable 5.2 or Claude Mythos 5.2 executor accepts only Claude Fable 5.2 or Claude Mythos 5.2 as its advisor. Any other advisor, including Claude Fable 5.1 and Claude Mythos 5.1, returns a 400 `invalid_request_error`.

If you use the advisor tool and move the executor to one of these models, set the `model` in the advisor tool definition to `claude-fable-5-2` or `claude-mythos-5-2` in the same change. Changing the advisor’s `model` is an edit to `tools`, so make the change in new conversations. A request that sends earlier thinking blocks back after the change fails the [prefix check](#editing-earlier-turns-invalidates-thinking-blocks) and returns a 400 error, unless you set `thinking.block_binding.prefix_mismatch_behavior` to `"drop_block"` (beta, `thinking-binding-controls-2026-08-01` header). To keep your current executor and change only the advisor, set the advisor’s `model` to `claude-fable-5-2`: every executor model accepts it. A Claude Fable 5.2 advisor returns its advice encrypted, so if your code reads the advice text, see [Result variants](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-advisor-tool.md#result-variants). See also [Model compatibility](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-advisor-tool.md#model-compatibility).

## Thinking and tool choice

Two Messages API rules apply to every Claude Fable 5.2 request. Neither is a change if you come from Claude Fable 5.1, Claude Mythos 5.1, or Claude Opus 5.5. From Claude Fable 5 or Claude Mythos 5, where adaptive thinking is already always on, only the forced tool use rule is a breaking change. From Claude Opus 5 or an earlier Claude Opus model, both are. The [Claude Fable 5.2 and Claude Mythos 5.2 migration guide](models-fable-5-2-migration-guide.md) covers each path.

- **Adaptive thinking is always on.** `thinking: {"type": "enabled"}` with `budget_tokens` and `thinking: {"type": "disabled"}` both return a 400 error. Omit `thinking` or send `{"type": "adaptive"}`, and use [effort](../04-API-Reference/Guides/build-with-claude-effort.md) to control thinking depth.
- **Forced tool use isn’t supported.** `tool_choice` set to `{"type": "any"}` or `{"type": "tool", "name": "..."}` returns a 400 `invalid_request_error`. For schema-valid JSON, keep `tool_choice: {"type": "auto"}` and set `strict: true` with [strict tool use](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md), or use [JSON outputs](../04-API-Reference/Guides/build-with-claude-structured-outputs.md#usage). In an organization with [customer-managed encryption keys](../04-API-Reference/Other/manage-claude-cmek.md), [structured outputs](../04-API-Reference/Guides/build-with-claude-structured-outputs.md) aren’t available for Claude Fable 5.2 or Claude Mythos 5.2. That covers both strict tool use and JSON outputs. There, leave out `strict` and validate the tool input in your code.

## Feature support

Claude Fable 5.2 supports these API features, among others:

- **Effort:** all five [effort levels](../04-API-Reference/Guides/build-with-claude-effort.md#effort-levels): `low`, `medium`, `high`, `xhigh`, and `max`. The API default is `high`. Start there, because most of the gain in capability is already present at `high`. Step up to `xhigh` for your hardest long-running coding and agentic work, where you’ve measured a gain. Reserve `max` for measuring the model’s ceiling and for the rare task where time and tokens don’t matter. See [Recommended effort levels for Claude Fable 5.2](../04-API-Reference/Guides/build-with-claude-effort.md#recommended-effort-levels-for-claude-fable-5-2).
- **Compaction on demand (beta):** with the `compact-2026-09-04` beta header, you choose when to replace older turns with a summary. See [Compaction on demand](../04-API-Reference/Guides/build-with-claude-compaction-on-demand.md).
- **Mid-conversation tool changes (beta):** you add or remove tools in a `role: "system"` message instead of editing `tools`. On the Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), and Microsoft Foundry, send the `inline-tools-2026-09-15` beta header. The `mid-conversation-tool-changes-2026-07-01` header works for changes that name a tool by reference, on the platforms that [Mid-conversation system messages and tool changes](../04-API-Reference/Guides/build-with-claude-mid-conversation-system-messages.md) lists. See [Mid-conversation tool changes](../04-API-Reference/Guides/build-with-claude-mid-conversation-system-messages.md#mid-conversation-tool-changes).
- **Computer use:** through the `computer_toolset_20260801` toolset. The earlier `computer_20251124` tool returns a 400 error on every platform except Amazon Bedrock. There, Claude Fable 5.2 and Claude Mythos 5.2 also accept the earlier tool. See the [computer use breaking change](#computer-20251124-is-not-supported) and [Computer use tool](../04-API-Reference/Agents-Tools/agents-and-tools-tool-use-computer-use-tool.md).

Compaction on demand and mid-conversation tool changes help you keep the history append-only, which the [prefix check](#editing-earlier-turns-invalidates-thinking-blocks) requires. See each feature’s page for model and platform availability.

[Fast mode](../04-API-Reference/Guides/build-with-claude-fast-mode.md) is available for Claude Fable 5.2 in Messages API requests on the Claude API, [Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md), [Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md), and [Claude in Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md). On Claude in Microsoft Foundry, it’s available for deployments hosted on Anthropic, with its own model ID, `claude-fable-5-2-fast`.

Fast mode is also available for Claude Mythos 5.2 in Messages API requests. [Availability of fast mode](../04-API-Reference/Guides/build-with-claude-fast-mode.md#feature-availability) lists every platform where Claude Mythos 5.2 has fast mode.

### Thinking blocks stay with the account that produced them

Thinking blocks that Claude Fable 5.2 and Claude Mythos 5.2 produce work only in the account that produced them, or in an account linked to it. When another account sends one of these blocks, the API drops the block before the model receives it, and the request succeeds. On the Claude API and Claude Models on Google Cloud (Google managed), with the `thinking-binding-controls-2026-08-01` beta header, the response lists each dropped block in `input_transformations` with `reason: "organization_binding_mismatch"`. See [Accounts and cloud platforms](../04-API-Reference/Guides/build-with-claude-preserved-thinking.md#account-bound-thinking) in Preserved thinking.

## Behavior differences

A few Claude Fable 5.2 behaviors show up without any code change. Check them when you carry prompts over. For guidance on each, see [Prompting Claude Fable 5.2](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md):

- **Prompt lines that ask for less thinking don’t stop the model from thinking at `medium` effort and above.** Claude Fable 5.1 usually follows a line such as “answer directly without deliberating.” In Anthropic’s testing, such a line didn’t stop Claude Fable 5.2 from thinking at `medium` and above. At `high` and above, the model thinks before almost every reply. If easy requests take too long or cost too much, use a lower effort level for those turns. See [Calibrate effort](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md#calibrate-effort).
- **A turn can end before the work is done.** On long, multistep tasks, the model sometimes ends a turn with a list of what remains, an offer to continue, or a stop at an ordinary obstacle. This occurs more often at `low` and `medium` effort. See [Finish the whole task](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md#finish-the-whole-task).
- **What the prompt says about code ownership matters.** In Anthropic’s testing on small coding tasks, when a prompt said nothing about who owns the code, the model tended to add to the existing structure and to report nearby problems instead of fixing them. See [Say who owns the code](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md#say-who-owns-the-code).
- **Long runs of tool calls can pass with little user-facing text.** The model might also make its first tool call without saying what it’s about to do. See [Keep users informed during long turns](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md#keep-users-informed-during-long-turns).
- **How much the model delegates to subagents depends on your harness and tasks.** In an agentic coding product whose prompts invite delegation, the model delegates readily. Subagents can account for a large part of what a session costs. See [Set expectations for subagents](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md#set-expectations-for-subagents).
- **The model follows style rules closely.** A hard limit on sentence length can make the model’s prose choppy. See [Review prompts and harnesses designed for earlier models](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md#review-instructions-written-for-earlier-models).

## Refusals, fallback, and billing

Claude Fable 5.2 runs safety classifiers, and everything in [Refusals and fallback](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback.md) applies.

- **Refusals:** a declined request returns HTTP 200 with `stop_reason: "refusal"` and a [`stop_details`](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback.md#refusal-response) object naming the policy area that fired.
- **Fallback:** retry a refused request on another model with [server-side fallback](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback.md#server-side-fallback), the [SDK middleware](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback.md#client-side-fallback), or your own retry. Server-side fallback is in beta on the Claude API and Claude Models on Google Cloud (Anthropic managed). With it, `fallbacks: "default"` retries a declined request on the model Anthropic recommends for that category. For categories with no recommended fallback, such as `reasoning_extraction`, the refusal stands. For Claude Fable 5.2’s permitted fallback targets, see [Fallback credit](../04-API-Reference/Guides/build-with-claude-fallback-credit.md#where-it-works).
- **Billing:** whether a refusal that arrives before any output is billed depends on its refusal category, and it counts against your rate limits either way. See [How refusals are billed](../04-API-Reference/Guides/build-with-claude-refusals-and-fallback.md#how-refusals-are-billed). [Fallback credit](../04-API-Reference/Guides/build-with-claude-fallback-credit.md) refunds the prompt-cache cost of switching models.

## Pricing

Claude Fable 5.2 and Claude Mythos 5.2 share these prices, in USD:

| Base input | 5m cache writes | 1h cache writes | Cache reads   | Output      |
|:-----------|:----------------|:----------------|:--------------|:------------|
| \$8 / MTok | \$10 / MTok     | \$16 / MTok     | \$0.20 / MTok | \$40 / MTok |

Input and output cost less than on Claude Fable 5.1 and Claude Mythos 5.1. Claude Fable 5.1 and Claude Mythos 5.1 cost \$10 USD per million input tokens and \$50 USD per million output tokens. Cache reads (hits and refreshes) cost 0.025 times the base input price, the same multiplier as on those models. [Batch processing](../04-API-Reference/Guides/build-with-claude-batch-processing.md) is \$4 USD per million input tokens and \$20 USD per million output tokens. [Fast mode](../04-API-Reference/Guides/build-with-claude-fast-mode.md) for Claude Fable 5.2 and Claude Mythos 5.2 costs \$16 USD per million input tokens and \$80 USD per million output tokens. See [Fast mode pricing](../17-Billing-Plans/about-claude-pricing.md#fast-mode-pricing). See [Pricing](../17-Billing-Plans/about-claude-pricing.md) for data residency and tool pricing.

## Availability

Claude Fable 5.2 is available on:

- **Claude API:** all customers, as `claude-fable-5-2`
- **AWS:** [Claude Platform on AWS](../04-API-Reference/Guides/build-with-claude-claude-platform-on-aws.md), as `claude-fable-5-2`
- **Amazon Bedrock:** `global.anthropic.claude-fable-5-2` or `us.anthropic.claude-fable-5-2`, on the [`bedrock-runtime` endpoint](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md#api-model-ids) only
- **Google Cloud:** [Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md), as `claude-fable-5-2`, and [Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md), as `claude-fable-5-2`
- **Microsoft Foundry:** [Claude in Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md), as `claude-fable-5-2`, on Anthropic infrastructure (see [Hosting options](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md#hosting-options))

Claude Mythos 5.2 is available only to organizations verified through Anthropic’s verification programs, such as the [Cyber Verification Program](../21-Account-Support/cyber-verification-program-claude-help-center.md). It’s available on:

- **Claude API:** as `claude-mythos-5-2`
- **Amazon Bedrock:** `global.anthropic.claude-mythos-5-2` or `us.anthropic.claude-mythos-5-2`, on the [`bedrock-runtime` endpoint](../04-API-Reference/Guides/build-with-claude-claude-on-amazon-bedrock-legacy.md#api-model-ids) only
- **Google Cloud:** [Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md), as `claude-mythos-5-2`, and [Claude Models on Google Cloud (Google managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-google-managed.md), as `claude-mythos-5-2`
- **Microsoft Foundry:** [Claude in Microsoft Foundry](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md), as `claude-mythos-5-2`, on Anthropic infrastructure

To request access, apply to the program that covers your use case, or contact your account team.

Claude Fable 5.2 and Claude Mythos 5.2 require 30-day data retention and aren’t available under legacy zero data retention (Legacy ZDR) unless expressly authorized by Anthropic. Both are [Covered Models](https://support.claude.com/en/articles/15425695). See [Model-specific data retention requirements](../04-API-Reference/Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements).

## Migrate from Claude Fable 5.1

To migrate from Claude Fable 5.1, update your model ID:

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
model = "claude-fable-5-1"  # Before
model = "claude-fable-5-2"  # After
```

Then review these items:

1.  **Check whether your code edits history.** If your code builds the `messages` array itself, run the test in the migration guide’s [prefix check section](models-fable-5-2-migration-guide.md#fable-5-2-preserved-thinking).
2.  **Check model switches.** If a router or fallback moves conversations between models, expect every model except Claude Mythos 5.2 to drop Claude Fable 5.2’s thinking blocks, Claude Fable 5.1 and Claude Opus 5.5 included. See [Only Claude Fable 5.2 and Claude Mythos 5.2 read Claude Fable 5.2 thinking blocks](#thinking-blocks-are-tied-to-the-model-that-produced-them).
3.  **Move computer use to the toolset.** If you use the `computer_20251124` tool anywhere except Amazon Bedrock, Claude Fable 5.2 returns a 400 error for that tool. Declare `computer_toolset_20260801` instead. For the change itself, see [Use the computer use toolset instead of `computer_20251124`](#computer-20251124-is-not-supported).
4.  **Update the advisor.** If you use the advisor tool with Claude Fable 5.2 as the executor, set the advisor’s `model` to `claude-fable-5-2` or `claude-mythos-5-2`. See [A Claude Fable 5.2 executor needs a Claude Fable 5.2 or Claude Mythos 5.2 advisor](#advisor-tool-pairs).
5.  **Rerun your evals.** Include an effort sweep that starts at the default, `high`. See [Recommended effort levels for Claude Fable 5.2](../04-API-Reference/Guides/build-with-claude-effort.md#recommended-effort-levels-for-claude-fable-5-2).

See the [Claude Fable 5.2 and Claude Mythos 5.2 migration guide](models-fable-5-2-migration-guide.md) for step-by-step instructions, including from Claude Mythos 5.1 and from Claude Opus models. For model-specific prompting patterns, see [Prompting Claude Fable 5.2](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md).

## Next steps



[Models overview](about-claude-models-overview.md)

Specs and pricing for every current Claude model.



[Migration guide](models-fable-5-2-migration-guide.md)

Move code from Claude Fable 5.1, Claude Mythos 5.1, and Claude Opus models to Claude Fable 5.2 or Claude Mythos 5.2.



[Prompting Claude Fable 5.2](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md)

Prompting patterns specific to Claude Fable 5.2.

[PreviousClaude Fable 5.2](models-fable-5-2-overview.md)[NextPrompting Claude Fable 5.2](../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md)
