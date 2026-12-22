---
title: "Preserved thinking - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/preserved-thinking"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:28:27Z"
tags: ["agents", "api"]
---

# Preserved thinking

On Claude models that run the prefix check, preserved thinking determines whether the model can use a thinking block you send back from an earlier turn.

Earlier content unchanged**

Turn 1 thinkingKept

Turn 2 thinkingKept

Safeguard of  
- [Thinking](build-with-claude-thinking.md)

Models  
- All latest models
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

[Availability details](#feature-availability)[Details](#feature-availability)

Claude can build on its reasoning from earlier turns when your code sends the thinking blocks back. *Preserved thinking* determines which of those blocks it can use. On [models with preserved thinking](build-with-claude-preserved-thinking-prefix-checks.md#outcomes), usable blocks stay in context and are billed as input. [Send assistant turns back exactly](build-with-claude-preserved-thinking-change-tools-or-instructions.md#append-assistant-turns-exactly-as-returned) as the API returned them.

If a request already failed with `The block is bound to a different conversation`, start at [Fix a thinking block bound to a different conversation](build-with-claude-preserved-thinking-fix-bound-to-a-different-conversation.md).

## What a thinking block is tied to

On these models, a thinking block is tied to the following:

- **What came before it:** `system`, `tools`, and every earlier message. If any of them changes, the block fails the [prefix check](build-with-claude-preserved-thinking-prefix-checks.md#prefix-check), and the request can get a 400 error. So only add to a conversation (see [Change tools or instructions without failing the prefix check](build-with-claude-preserved-thinking-change-tools-or-instructions.md)).
- **The model:** a model reads only some other models’ thinking blocks (see [Which model switches keep the reasoning](#which-model-switches-keep-reasoning)).
- **The account:** blocks from some models are tied to an account (see [Accounts and cloud platforms](#account-bound-thinking)).

[`prefix_mismatch_behavior`](build-with-claude-preserved-thinking-prefix-checks.md#preserved-thinking-controls) chooses whether a request that fails the prefix check gets a 400 error or the API drops the failing blocks. The response’s [`input_transformations`](build-with-claude-preserved-thinking-fix-bound-to-a-different-conversation.md#input-transformations) lists thinking blocks the API dropped or let through. Dropping thinking has a cost (see [What dropping thinking costs](build-with-claude-preserved-thinking-fix-bound-to-a-different-conversation.md#drop-block-cost)).

## Switch models and back

Change the model ID and keep sending the whole conversation. Don’t remove thinking, and don’t keep a separate history for each model.

A thinking block that the new model or account can’t use never causes an error. The API drops it for that request and doesn’t bill it, and Claude answers without that reasoning. For example, Claude Opus 5.5 can’t read Claude Fable 5.1’s blocks:

When you switch back, Claude Fable 5.1 reads its blocks again, because the API never changes your messages. A dropped block doesn’t count as a change to the conversation, so both models’ blocks stay valid. A switch loses reasoning permanently only if your code removes it.

When you plan a switch, do the following:

- **Look up the two models.** Even a switch to a more capable model can drop the reasoning, so check the [table of model switches](#which-model-switches-keep-reasoning).
- **Check your thinking setting.** A [thinking type that the new model doesn’t accept](#thinking-type-on-switch) causes a 400 error.
- **Keep the system prompt, tools, and earlier messages the same.** The exception is a [model that doesn’t accept system messages](#unchosen-switches-details). On a [model with preserved thinking](build-with-claude-preserved-thinking-prefix-checks.md#outcomes), a request that fails the [prefix check](build-with-claude-preserved-thinking-prefix-checks.md#prefix-check) can get a 400 error.

## Switches your code doesn’t make

A router, [a fallback after a refusal](#after-a-refusal), or a server-side fallback can switch models for you, and [another provider’s model can take a turn](#other-provider-turns). Keep sending the whole conversation. A turn that holds a `fallback` block has its own rule. For which blocks to leave out, see [Send the turn back](build-with-claude-refusals-and-fallback-server-side-fallback-responses.md#send-the-turn-back).

Any switch can pick a model that doesn’t accept system messages. See [When a model doesn’t accept system messages](#unchosen-switches-details).

## Accounts and cloud platforms

A move to another account or cloud platform works like a model switch: keep sending the full history.

Thinking blocks from the following models work only in the account that produced them or a linked one:

- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Sonnet 5.5
- Claude Haiku 5.5

In any other account, the API drops those blocks with no error. [What counts as your account](#accounts-by-platform) depends on the platform.

The API can also drop [blocks from an account that isn’t in good standing](#good-standing).

## Secrets and untrusted text

Send [a file your user wouldn’t expect Claude to trust](build-with-claude-preserved-thinking-change-tools-or-instructions.md#untrusted-text) only in a `tool_result` block. When you [remove secrets, personal data, or injected text](build-with-claude-preserved-thinking-change-tools-or-instructions.md#remove-sensitive-content) from your history, also remove every thinking block after the first place they appear. Claude then works without that reasoning.

## Have an agent check your code

In Claude Code, run `claude update`, then this prompt in the repository that builds your requests:

/claude-api preserved-thinking-migration

claude.ai/codeWeb



With another agent, give it [Change tools or instructions without failing the prefix check](build-with-claude-preserved-thinking-change-tools-or-instructions.md), and ask it to fix every place where your code changes `system`, `tools`, or an earlier message between requests.

## Technical details

### Which model switches keep the reasoning

Model switches work the same way on every platform. In the following table, a checkmark means the model you move to reads the blocks, and a dash means it can’t. After several switches, read one row for each model in your history.

[TABLE]

If a model has no row or no column, use [Earlier models](#earlier-models). To move a conversation between platforms, see [Accounts and cloud platforms](#account-bound-thinking).

### Earlier models, such as Claude Opus 5 and Claude Sonnet 5

Every Claude model reads blocks from Claude Opus 4.8, Claude Sonnet 5, Claude Haiku 4.5, and earlier Claude Opus, Claude Sonnet, and Claude Haiku models.

For a switch to an earlier model, use the following table:

| To Claude model | Reads blocks only from |
|:---|:---|
| Opus 4.8, Sonnet 5, Haiku 4.5, and earlier Opus, Sonnet, and Haiku models | Each other |
| Opus 5 | Itself, and the models in the first row |
| Fable 5 and Mythos 5 | Each other, Mythos Preview, Opus 5, and the models in the first row |

A switch from Claude Mythos Preview keeps the reasoning only if you move to Claude Fable 5 or Claude Mythos 5.

### Thinking settings on the new model

[Models with preserved thinking](build-with-claude-preserved-thinking-prefix-checks.md#outcomes) reject `thinking: {"type": "enabled"}` with a 400 error. When you move a conversation to one of them from a model whose requests set `"enabled"`, send `"adaptive"` instead. Leaving `thinking` out gives adaptive thinking on these models too.

If your requests set `"disabled"` or `"between_tools"`, check [which thinking types the new model accepts](build-with-claude-thinking-reference-configuration.md#thinking-types-by-model).

### When a model doesn’t accept system messages

Only [select models](build-with-claude-mid-conversation-system-messages.md#feature-availability) accept `role: "system"` messages. Claude Opus 4.7, for example, rejects them with a 400 error. Keep the messages in your stored history, and build each request in the code that picks the model, such as your router:

- **On a model that doesn’t accept them:** Leave them out. Move any instructions or tool changes the model needs to that request’s top-level system prompt and tools.
- **Back on a model that accepts them:** Send the full stored history again, with the original system prompt and tools. Otherwise, the request can fail the [prefix check](build-with-claude-preserved-thinking-prefix-checks.md#prefix-check) and get a 400 error.

On the Claude API, these temporary changes are safe on models without preserved thinking, because the check [skips those models and their blocks](build-with-claude-preserved-thinking-prefix-checks.md#enforcement).

### After a refusal

None of the [permitted fallback models](build-with-claude-refusals-and-fallback-reference-fallback-models.md#permitted-fallback-models) can read the refusing model’s thinking, so the fallback model answers without it. Back on the model you asked for, Claude reads both models’ thinking.

### A turn from another provider’s model

A turn from another provider’s model goes at the end, as `text` and `tool_use` content. Claude’s earlier thinking stays valid.

### What counts as your account on each platform

| Where you call Claude | Your account |
|:---|:---|
| Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), or Microsoft Foundry | Your organization |
| Amazon Bedrock | Your AWS account |
| Claude Models on Google Cloud (Google managed) | Your Google Cloud project |

### Blocks from an account that isn’t in good standing

The API can drop a thinking block that another account produced if that account is no longer in good standing. The request still succeeds, and the model answers without that block’s reasoning.

This rule applies to requests to the following models:

- Claude Fable and Claude Mythos models
- Claude Opus 5.6
- Claude Opus 5.5
- Claude Opus 5
- Claude Sonnet 5.6
- Claude Sonnet 5.5
- Claude Haiku 5.5

## Availability

The models with preserved thinking are in [What each model does when the prefix check fails](build-with-claude-preserved-thinking-prefix-checks.md#outcomes).

Cloud platform  
Cloud platform: Claude API

Claude API

APIs  
- Messages API
- Managed Agents

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Mythos 5.1
- Claude Opus 5.5
- Claude Sonnet 5.5

Amazon Bedrock

API  
- Messages API

Latest models  
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Opus 5.5
- Claude Sonnet 5.5

Amazon Bedrock (bedrock-runtime)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Mythos 5.1
- Claude Opus 5.5
- Claude Sonnet 5.5

Claude Platform on AWS

APIs  
- Messages API
- Managed Agents

Latest models  
- Claude Fable 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Opus 5.5
- Claude Sonnet 5.5

Claude Models on Google Cloud (Anthropic managed)

APIs  
- Messages API
- Managed Agents

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Mythos 5.1
- Claude Opus 5.5
- Claude Sonnet 5.5

Claude Models on Google Cloud (Google managed)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Mythos 5.1
- Claude Opus 5.5
- Claude Sonnet 5.5

Microsoft Foundry (hosted on Azure)

API  
- Messages API

Latest models  
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Opus 5.5
- Claude Sonnet 5.5

Microsoft Foundry (hosted on Anthropic)

API  
- Messages API

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1
- Claude Mythos 5.1
- Claude Opus 5.5
- Claude Sonnet 5.5

## Next steps



[Prefix checks on thinking blocks](build-with-claude-preserved-thinking-prefix-checks.md)

What the prefix check compares, what happens when a request fails it, and how to handle both cases.



[Change tools or instructions without failing the prefix check](build-with-claude-preserved-thinking-change-tools-or-instructions.md)

What to send instead of each change your code makes to a conversation.



[Fix a thinking block bound to a different conversation](build-with-claude-preserved-thinking-fix-bound-to-a-different-conversation.md)

Recover a failing conversation, and see what dropping thinking costs.

[PreviousRetry batch requests](build-with-claude-refusals-and-fallback-examples-retrying-refused-batch-requests.md)[NextPrefix checks](build-with-claude-preserved-thinking-prefix-checks.md)
