---
title: "Extended thinking troubleshooting - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/extended-thinking/troubleshooting"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:13Z"
tags: ["api"]
---

2.  [Thinking](build-with-claude-thinking.md)
3.  [Extended thinking](build-with-claude-extended-thinking.md)

# Extended thinking troubleshooting

Fix errors about budget_tokens and “enabled”, and thinking that’s missing between tool calls.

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

## Claude doesn’t think after tool results

Send the `interleaved-thinking-2025-05-14` beta. [Interleaving by model](build-with-claude-extended-thinking-reference.md#interleaving-by-model), in Extended thinking reference, lists the models where it works. Without the beta, Claude thinks once, at the start of the turn. Claude Opus 4.6 ignores the beta, so use [adaptive thinking](build-with-claude-thinking-adaptive.md) there.

## A response has no thinking block, and there was no error

Send the assistant turn back whole, starting with its thinking block. When the turn in progress doesn’t start with one, the API serves the request with thinking off. This happens when code drops the block during a tool loop or when the request ends with a prefill.

## Changing effort doesn’t change the thinking

Change `budget_tokens`. With extended thinking, the budget sets the depth of thinking. On Claude Opus 4.5, effort shapes the whole response and works together with the budget.

## Cache hits drop to zero

Keep `budget_tokens` the same for the whole conversation. The value is part of the cached prompt, so a change makes cached messages miss.

## Errors

These errors are 400 `invalid_request_error` responses.

### Extended thinking not supported

```
"thinking.type.enabled" is not supported for this model. Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```



The model has no extended thinking. Follow [Extended thinking migration](build-with-claude-extended-thinking-migration.md).

### Budget not less than `max_tokens`

```
`max_tokens` must be greater than `thinking.budget_tokens`. Please consult our documentation at https://platform.claude.com/docs/en/build-with-claude/extended-thinking#max-tokens-and-context-window-size-with-extended-thinking
```



The budget is equal to or larger than `max_tokens`, and interleaving isn’t in effect. Raise `max_tokens` or lower the budget.

### Budget under the minimum

```
thinking.enabled.budget_tokens: Input should be greater than or equal to 1024
```



The budget is under the minimum. Set `budget_tokens` to 1,024 or more.

### Budget larger than the context window

```
`thinking.budget_tokens` should not exceed maximum possible tokens in the context window.
```



With the interleaved thinking beta, the budget is larger than the model’s context window. Lower the budget to the context window size or less.

### Forced tool use

```
Thinking may not be enabled when tool_choice forces tool use.
```



`tool_choice` is `any` or a named tool. Set `tool_choice` to `auto` or `none`.

## More on extended thinking



[Extended thinking](build-with-claude-extended-thinking.md)

A deprecated setting for earlier models. Set a fixed thinking budget with `budget_tokens` where adaptive thinking isn’t available.



[Migration](build-with-claude-extended-thinking-migration.md)

Move requests that set `budget_tokens` to adaptive thinking and effort.

## Reference



[Extended thinking reference](build-with-claude-extended-thinking-reference.md)

Budget rules, model support, interleaving, turn structure, and caching for extended thinking.
