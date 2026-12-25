---
title: "Models overview"
source_url: https://platform.claude.com/docs/en/models/overview
description: "Claude is a family of state-of-the-art large language models developed by Anthropic. This guide introduces the available models and compares their performance."
updated: 2026-12-14
---

# Models overview

Claude is a family of state-of-the-art large language models developed by Anthropic. Compare the current lineup, find the model ID for every platform, and open each model's page for its full specs and resources.

- [Choosing a model](../about-claude/models/choosing-a-model.md)
- [Pricing](../about-claude/pricing.md)
- [Migration guide](../about-claude/models/migration-guide.md)

## Latest models

If you’re unsure which model to use, start with [Claude Opus 5.6](opus-5-6/overview.md) for most workloads. Use [Claude Fable 5.2](fable-5-2/overview.md) for demanding reasoning and long-horizon agentic work, or when your evals on Claude Opus 5.6 at higher effort still fall short. All current models support text and image input, text output, multilingual capabilities, and tool use. If your organization uses zero data retention, check the [data retention requirements](../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements) before you choose Claude Opus 5.6 or Claude Fable 5.2.

| Feature | Claude Fable 5.2 | Claude Opus 5.6 | Claude Sonnet 5.6 | Claude Haiku 5.5 |
| :--- | :--- | :--- | :--- | :--- |
| Description | For demanding reasoning and long-horizon agentic work | For long-running agentic coding and knowledge work | The best combination of speed and intelligence | For high-volume, latency-sensitive tasks such as classification, extraction, and routing |
| Model page | [Claude Fable 5.2](fable-5-2/overview.md) | [Claude Opus 5.6](opus-5-6/overview.md) | [Claude Sonnet 5.6](sonnet-5-6/overview.md) | [Claude Haiku 5.5](haiku-5-5/overview.md) |
| Comparative latency | Moderate | Moderate | Fast | Fastest |
| [Pricing](../about-claude/pricing.md) | $8 / input MTok, $40 / output MTok | $4 / input MTok, $20 / output MTok | $2 / input MTok, $10 / output MTok | From $0.10 / input MTok, From $0.50 / output MTok |
| Claude API ID | `claude-fable-5-2` | `claude-opus-5-6` | `claude-sonnet-5-6` | `claude-haiku-5-5` |
| [Thinking](../build-with-claude/thinking.md) | Adaptive (always on) | Adaptive (always on) | Adaptive (always on) | Adaptive |
| [Default effort](../build-with-claude/effort.md) | `high` | `medium` | `medium` | `medium` |
| [Context window](../build-with-claude/context-windows.md) | 1M tokens | 1M tokens | 1M tokens | 1M tokens |
| Max output | 128K tokens | 128K tokens | 128K tokens | 128K tokens |
| Reliable knowledge cutoff | Jun 2026 | Oct 2026 | Oct 2026 | Jun 2026 |
| Training data cutoff | Jun 2026 | Oct 2026 | Oct 2026 | Jun 2026 |
| [Retirement](../about-claude/model-deprecations.md) | Not sooner than November 9, 2027 | Not sooner than December 21, 2027 | Not sooner than December 21, 2027 | Not sooner than October 7, 2027 |
| Claude API alias | `claude-fable-5-2` | `claude-opus-5-6` | `claude-sonnet-5-6` | `claude-haiku-5-5` |
| [Amazon Bedrock ID](../build-with-claude/claude-in-amazon-bedrock.md) | `global.anthropic.claude-fable-5-2` | `global.anthropic.claude-opus-5-6` | `global.anthropic.claude-sonnet-5-6` | `anthropic.claude-haiku-5-5` |
| [Claude Models on Google Cloud (Google managed) ID](../build-with-claude/google-cloud/google-managed.md) | `claude-fable-5-2` | `claude-opus-5-6` | `claude-sonnet-5-6` | `claude-haiku-5-5` |
| [Microsoft Foundry ID](../build-with-claude/claude-in-microsoft-foundry.md) | `claude-fable-5-2` | `claude-opus-5-6` | `claude-sonnet-5-6` | `claude-haiku-5-5` |
| [Claude Platform on AWS ID](../build-with-claude/claude-platform-on-aws.md) | `claude-fable-5-2` | `claude-opus-5-6` | `claude-sonnet-5-6` | `claude-haiku-5-5` |
| [Claude Models on Google Cloud (Anthropic managed) ID](../build-with-claude/google-cloud/anthropic-managed.md) | `claude-fable-5-2` | `claude-opus-5-6` | `claude-sonnet-5-6` | `claude-haiku-5-5` |

* **Comparative latency:** Relative to the current lineup. Actual latency depends on prompt length, output length, and thinking effort.
* **Pricing:** Base price per million tokens. Batch API requests are 50% off; prompt cache reads cost 10% of the base input price (2.5% on Claude Fable 5.2 and Claude Fable 5.1, 5% on Claude Opus 5.6, Claude Opus 5.5, Claude Sonnet 5.6, and Claude Sonnet 5.5). See Pricing for cache writes, long-context, and per-platform pricing.
* **Claude API ID:** Every Claude model ID is a pinned snapshot, including the dateless IDs used from the 4.6 generation on.
* **Thinking:** Adaptive thinking lets the model decide how much to think, steered by effort. Extended thinking is the manual thinking.type “enabled” + budget_tokens mode on earlier models; it is deprecated on Claude Opus 4.6 and Claude Sonnet 4.6 and not accepted on later models.
* **Default effort:** The effort parameter’s default on the Claude API. Set effort explicitly to use a different level.
* **Context window:** 1M tokens is roughly 555k words or 2.5M Unicode characters on the current tokenizer (introduced with Claude Opus 4.7); models before it fit about 750k words in 1M tokens. 200k tokens is roughly 150k words.
* **Max output:** Synchronous Messages API limit. On the Message Batches API, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5, Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, and Claude Sonnet 4.6 support up to 300k output tokens with the output-300k-2026-03-24 beta header.
* **Reliable knowledge cutoff:** The date through which the model’s knowledge is most extensive and reliable. Training data cutoff (under Additional details) is the broader range of data used. See Anthropic’s Transparency Hub for details.
* **Retirement:** Anthropic’s commitment for the platforms that Anthropic operates. Partner-operated platforms set their own dates.
* **Claude API alias:** For models before the 4.6 generation, the alias is a convenience pointer that resolves to the dated ID. Dateless IDs are their own pinned snapshot; the alias row repeats them.
* **Amazon Bedrock ID:** The ID on Bedrock’s bedrock-mantle endpoint; a model that Bedrock serves only on its bedrock-runtime endpoint shows its inference profile ID instead. Bedrock offers global endpoints (dynamic routing) and regional endpoints (guaranteed data routing) for Claude Sonnet 4.5 and later, and sets its own lifecycle dates.
* **Claude Models on Google Cloud (Google managed) ID:** Claude Models on Google Cloud (Google managed) offers global, multi-region, and regional endpoints, and sets its own lifecycle dates.
* **Microsoft Foundry ID:** Foundry deployments default to the Claude API model ID (the alias, where one exists); the deployment name is what you send. Foundry follows the Claude API lifecycle schedule.
* **Claude Platform on AWS ID:** Claude Platform on AWS uses the Claude API model IDs (the dateless form where the Claude API has an alias), not Bedrock-style IDs, and follows Anthropic’s first-party model lifecycle.

See [Model IDs and versioning](../about-claude/models/model-ids-and-versions.md) and [Pricing](../about-claude/pricing.md).

Once you’ve picked a model, [learn how to make your first API call](../get-started.md). To understand how model IDs, aliases, and snapshots work, see [Model IDs and versioning](../about-claude/models/model-ids-and-versions.md). For the reliable-knowledge and training-data cutoffs behind each model, see Anthropic’s [Transparency Hub](../../company/transparency.md).

## All models

Older models might still be available, but where possible, you should default to the [latest models](#latest-models). To move to a newer model, see [Migration guides](../about-claude/models/migration-guide.md). For retirement dates, see [Model deprecations](../about-claude/model-deprecations.md).

| Model | Capabilities: Context window | Capabilities: Max output | Base tokens: Input | Base tokens: Output |
| :--- | :--- | :--- | :--- | :--- |
| [Claude Fable 5.2](fable-5-2/overview.md) | 1M tokens | 128K tokens | $8 / MTok | $40 / MTok |
| [Claude Opus 5.6](opus-5-6/overview.md) | 1M tokens | 128K tokens | $4 / MTok | $20 / MTok |
| [Claude Sonnet 5.6](sonnet-5-6/overview.md) | 1M tokens | 128K tokens | $2 / MTok | $10 / MTok |
| [Claude Haiku 5.5](haiku-5-5/overview.md) | 1M tokens | 128K tokens | From $0.10 / MTok | From $0.50 / MTok |
| [Claude Mythos 5.2](mythos-5-2/overview.md) ([limited availability](../../help/safeguards/cyber-verification-program.md)) | 1M tokens | 128K tokens | $8 / MTok | $40 / MTok |
| [Claude Fable 5.1](fable-5-1/overview.md) | 1M tokens | 128K tokens | $10 / MTok | $50 / MTok |
| [Claude Mythos 5.1](mythos-5-1/overview.md) ([limited availability](../../help/safeguards/cyber-verification-program.md)) | 1M tokens | 128K tokens | $10 / MTok | $50 / MTok |
| [Claude Fable 5](fable-5/overview.md) | 1M tokens | 128K tokens | $10 / MTok | $50 / MTok |
| [Claude Mythos 5](mythos-5/overview.md) ([limited availability](../../help/safeguards/cyber-verification-program.md)) | 1M tokens | 128K tokens | $10 / MTok | $50 / MTok |
| [Claude Opus 5.5](opus-5-5/overview.md) | 1M tokens | 128K tokens | $4 / MTok | $20 / MTok |
| [Claude Opus 5](opus-5/overview.md) | 1M tokens | 128K tokens | $5 / MTok | $25 / MTok |
| [Claude Opus 4.8](opus-4-8/overview.md) | 1M tokens | 128K tokens | $5 / MTok | $25 / MTok |
| [Claude Opus 4.7](opus-4-7/overview.md) | 1M tokens | 128K tokens | $5 / MTok | $25 / MTok |
| [Claude Opus 4.6](opus-4-6/overview.md) | 1M tokens | 128K tokens | $5 / MTok | $25 / MTok |
| [Claude Opus 4.5](opus-4-5/overview.md) | 200K tokens | 64K tokens | $5 / MTok | $25 / MTok |
| Claude Opus 4.1 ([retired, except on Claude Models on Google Cloud (Google managed) and Bedrock](../about-claude/model-deprecations.md)) | 200K tokens | 32K tokens | $15 / MTok | $75 / MTok |
| Claude Opus 4 ([retired, except on Claude Models on Google Cloud (Google managed)](../about-claude/model-deprecations.md)) | 200K tokens | 32K tokens | $15 / MTok | $75 / MTok |
| [Claude Sonnet 5.5](sonnet-5-5/overview.md) | 1M tokens | 128K tokens | $2 / MTok | $10 / MTok |
| [Claude Sonnet 5](sonnet-5/overview.md) | 1M tokens | 128K tokens | $2 / MTok | $10 / MTok |
| [Claude Sonnet 4.6](sonnet-4-6/overview.md) | 1M tokens | 128K tokens | $3 / MTok | $15 / MTok |
| Claude Sonnet 4.5 ([retired, except on Amazon Bedrock (bedrock-runtime)](../about-claude/model-deprecations.md)) | 200K tokens | 64K tokens | $3 / MTok | $15 / MTok |
| Claude Sonnet 4 ([retired, except on Claude Models on Google Cloud (Google managed)](../about-claude/model-deprecations.md)) | 200K tokens | 64K tokens | $3 / MTok | $15 / MTok |
| [Claude Haiku 4.5](haiku-4-5/overview.md) | 200K tokens | 64K tokens | $1 / MTok | $5 / MTok |

* **MTok:** Million tokens. $5 / MTok is $5 for every million tokens.
* **Limited access:** Available only to organizations verified through Anthropic’s verification programs, such as the [Cyber Verification Program](../../help/safeguards/cyber-verification-program.md). To request access, apply to the program that covers your use case.
* **Retired:** May still be available on other cloud platforms. See [Model deprecations](../about-claude/model-deprecations.md) for more.

## Using the Models API

You can query model capabilities and token limits programmatically with the [Models API](../../api-reference/models/list.md). The response includes [`max_input_tokens`](../../api-reference/models.md#model_info.max_input_tokens), [`max_tokens`](../../api-reference/models.md#model_info.max_tokens), and a [`capabilities`](../../api-reference/models.md#model_info.capabilities) object for every available model.

Each model in the response also has a [`line`](../../api-reference/models.md#model_info.line) field, which names the model line it belongs to. Claude Opus 4.5 and Claude Opus 4.6 both report `opus`. Use `line` to group models, for example, in a model picker. `line` is `null` when a model belongs to no line. Read `line` instead of inferring it from the model’s `id`. Anthropic might add more lines, so don’t treat the set of values as fixed.

Each model’s `capabilities` object includes [`thinking.types.disabled`](../../api-reference/models.md#thinking_types.disabled), which reports whether the model accepts `thinking: {type: "disabled"}`, the setting that [turns thinking off](../build-with-claude/thinking/turn-off.md). `supported` is `false` when the model rejects `"disabled"` with a 400 error, and `true` on a model that doesn’t support thinking. Even when `supported` is `true`, the API can still reject a `"disabled"` request for another reason. One such reason is an [effort](../build-with-claude/effort.md) level that the model doesn’t allow with thinking off.

Each model’s `capabilities` object also includes [`thinking.types.between_tools`](../../api-reference/models.md#thinking_types.between_tools), which reports whether the model accepts `thinking: {type: "between_tools"}`, the setting that [turns off up-front thinking](../build-with-claude/thinking/turn-off.md). `supported` is `false` when the model rejects `"between_tools"` with a 400 error. Even when `supported` is `true`, the API can still reject a `"between_tools"` request for another reason, such as an [effort](../build-with-claude/effort.md) level that the model doesn’t allow with `"between_tools"`. For Claude Sonnet 5.5, for example, the Models API reports `thinking.types.between_tools.supported` as `true` and `thinking.types.disabled.supported` as `false`.

Each model’s `capabilities` object also includes [`server_tools`](../../api-reference/models.md#model_capabilities.server_tools), which reports whether the model accepts the [web search](../agents-and-tools/tool-use/web-search-tool.md) and [code execution](../agents-and-tools/tool-use/code-execution-tool.md) tools. It doesn’t cover other server tools, such as web fetch. `server_tools.web_search.supported` and `server_tools.code_execution.supported` are `true` when the model accepts at least one version of that tool, not necessarily every version. `server_tools.supported` is `true` when the model accepts at least one of the two tools. Even when a tool is supported, your organization’s settings can still cause a request that uses it to fail. For example, an administrator can [disable web search](../agents-and-tools/tool-use/web-search-tool.md#how-to-use-web-search).

The top-level [`code_execution`](../../api-reference/models.md#model_capabilities.code_execution) capability is a different check. It reports whether code that Claude runs in the code execution tool can call the request’s other tools, as in [programmatic tool calling](../agents-and-tools/tool-use/programmatic-tool-calling.md). For Claude Haiku 4.5, for example, the Models API reports `server_tools.code_execution.supported` as `true` and `code_execution.supported` as `false`.

Each model’s `capabilities` object also includes `async_tools`, which reports whether the model supports [async tools](../agents-and-tools/tool-use/async-tools.md). With async tools, you answer a slow tool call right away and send its result later. When `async_tools.supported` is `false`, a request returns a 400 error if it has the `wait_20261101` tool or a `tool_result` block with `status: "running"`. Even when `supported` is `true`, the API can still reject such a request for another reason. Examples are a call that [can’t be async](../agents-and-tools/tool-use/make-tool-calls-async.md#which-calls-can-be-async) and an organization with HIPAA readiness enabled.

The API reference lists the List Models endpoint’s parameters and full response.

(See the `models/list` method in [the API reference](../../api-reference/models/list.md).)

## Prompt and output performance

Current Claude models excel at reasoning, coding, multilingual tasks, long-context handling, honesty, and image processing. For general and model-specific prompting guidance, see [Prompting best practices](../build-with-claude/prompt-engineering/claude-prompting-best-practices.md).

Claude’s engaging responses suit applications that need rich, human-like interactions. If you prefer shorter responses, use [prompt engineering](../build-with-claude/prompt-engineering/overview.md) to guide the model toward the length you want.

## Get started with Claude

Whether you’re a developer looking to integrate Claude into your applications or a user wanting to experience the power of AI firsthand, the following resources can help.

- [Start building with Claude](../home.md): Choose a model, pick how you build, and install an SDK.
- [Quickstart](../get-started.md): Learn how to make your first API call in minutes.
- [Choosing a model](../about-claude/models/choosing-a-model.md): Establish criteria and pick the right model for your use case.
- [Pricing](../about-claude/pricing.md): Complete pricing, including batch discounts and prompt caching rates.
- [Model deprecations](../about-claude/model-deprecations.md): Lifecycle status and retirement commitments for every model.
- [Claude Console](../home.md): Craft and test prompts directly in your browser.

Looking to chat with Claude? Visit [claude.ai](https://claude.ai). If you have questions, contact the [support team](https://support.claude.com/) or the [Discord community](https://www.anthropic.com/discord).
