---
title: "Extended thinking migration - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/extended-thinking/migration"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:24Z"
tags: ["api"]
---

2.  [Thinking](build-with-claude-thinking.md)
3.  [Extended thinking](build-with-claude-extended-thinking.md)

# Extended thinking migration

Move requests that set budget_tokens to adaptive thinking and effort.

Feature  
- [Extended thinking](build-with-claude-extended-thinking.md)

Feature of  
- [Thinking](build-with-claude-thinking.md)

Status  
Legacy

Models  
- [Some models](build-with-claude-extended-thinking.md#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

[Availability details](build-with-claude-extended-thinking.md#feature-availability)[Details](build-with-claude-extended-thinking.md#feature-availability)

/claude-api migrate from extended thinking to adaptive thinking in this project, as this page⁠ describes

Migrate an existing projectMigrate

claude.ai/codeWeb



## Who needs to migrate

Migrate if your requests set `thinking.type` to `"enabled"` and one of these is true:

- You call Claude Opus 4.6 or Claude Sonnet 4.6. Requests work, but extended thinking is deprecated on these models.
- You’re moving to a Claude 4.7 or later model, such as Claude Opus 5.5. These models return a 400 error for `"enabled"`.

Claude Opus 4.5 and Claude Haiku 4.5 have only extended thinking. Keep `budget_tokens` there until you move to a model that has [adaptive thinking](build-with-claude-thinking-adaptive.md). Claude Opus 4.5 is deprecated, and [Model deprecations](../../20-Models/about-claude-model-deprecations.md) has its retirement date and replacement.

## Replace the budget with adaptive thinking

Remove `budget_tokens`, set the type to `"adaptive"`, and set the depth with `output_config.effort`. Before the change, the request has a budget:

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

prompt = (
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
    "tax is 8%. Which should the store apply first for the "
    "lowest total, and what do I pay?"
)

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16000,
    thinking={"type": "enabled", "budget_tokens": 10000},
    messages=[{"role": "user", "content": prompt}],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

After the change, effort controls the depth:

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

prompt = (
    "A $120 jacket is 25% off, and I have a $15 coupon. Sales "
    "tax is 8%. Which should the store apply first for the "
    "lowest total, and what do I pay?"
)

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},
    messages=[{"role": "user", "content": prompt}],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

The first request after the change misses the prompt cache, because the thinking settings are part of the cached prompt.

## Choose an effort level

Start from your model’s level in [Recommended effort levels](build-with-claude-effort.md#recommended-effort-levels), in Effort. Don’t translate the budget into a level. Compare levels on your own evaluations, as in [Comparing effort levels](build-with-claude-thinking-examples-comparing-effort-levels.md).

## Remove the interleaved thinking beta

Delete `interleaved-thinking-2025-05-14` from your betas. Adaptive thinking includes [interleaved thinking](build-with-claude-thinking-interleaved.md) with no beta.

## Handle responses with no thinking

Update code that expects a thinking block in every response.

| Behavior | Extended thinking | Adaptive thinking |
|----|----|----|
| When Claude thinks | At the start of each assistant turn | When the request calls for it |
| Depth | `budget_tokens` | `output_config.effort` |
| Thinking between tool calls | With a beta, on the models in [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model) | Always possible |
| Final assistant turn | Must start with a thinking block | Can start with any block |
| Forced tool use | Returns an error | Depends on the model |

If you also change models, check two defaults. Claude 4.7 and later models return empty thinking text until you set `display` to `"summarized"`. Claude 4.6 and later models keep earlier thinking blocks in the context and bill them as input, and Claude Haiku 4.5 strips them.

## Test before you move traffic

Run a sample of real requests. Compare answer quality, latency, and `usage.output_tokens_details.thinking_tokens` with your earlier results. If responses end with a `stop_reason` of `max_tokens`, raise `max_tokens` or lower the effort level.

## Checklist

Remove `budget_tokens` and set `thinking.type` to `"adaptive"`.

Set `output_config.effort` from your own evaluations.

Remove the `interleaved-thinking-2025-05-14` beta.

Read responses by block type, with or without thinking.

Set `display` if you show thinking text.

Check that `max_tokens` leaves room for thinking and the answer.

## Earlier versions

To roll back on Claude Opus 4.6 or Claude Sonnet 4.6, restore the budget between turns. The next request misses the cache. Claude 4.7 and later models have no rollback, because they reject `"enabled"`. For retirement dates, see [Model deprecations](../../20-Models/about-claude-model-deprecations.md).

## More on extended thinking



[Extended thinking](build-with-claude-extended-thinking.md)

A deprecated setting for earlier models. Set a fixed thinking budget with `budget_tokens` where adaptive thinking isn’t available.



[Troubleshooting](build-with-claude-extended-thinking-troubleshooting.md)

Fix errors about `budget_tokens` and `"enabled"`, and thinking that’s missing between tool calls.

## Reference



[Extended thinking reference](build-with-claude-extended-thinking-reference.md)

Budget rules, model support, interleaving, turn structure, and caching for extended thinking.
