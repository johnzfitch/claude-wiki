---
title: "Turn off thinking troubleshooting - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/turn-off/troubleshooting"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:08Z"
tags: ["api"]
---

2.  [Thinking](build-with-claude-thinking.md)
3.  [Turn off thinking](build-with-claude-thinking-turn-off.md)

# Turn off thinking troubleshooting

Fix errors about “disabled” and “between_tools”, and output problems when thinking is off.

Feature  
- [Turning off thinking](build-with-claude-thinking-turn-off.md)

Feature of  
- [Thinking](build-with-claude-thinking.md)

Models  
- Claude Sonnet 5.5
- Claude Haiku 5.5
- [Some other models](build-with-claude-thinking-turn-off.md#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

ZDR  
- Eligible

HIPAA  
- Eligible

[Availability details](build-with-claude-thinking-turn-off.md#feature-availability)[Details](build-with-claude-thinking-turn-off.md#feature-availability)

## Tool calls or XML tags show in the text

Use adaptive thinking at a lower [effort](build-with-claude-effort.md) level. With thinking off, Claude Opus 5 can write a tool call into its text or include `<thinking>` and other internal tags. A tool call in text never runs, and it stays in the history for later turns.

If thinking has to stay off, remove any instruction that tells the model not to think, because such instructions make the tags more likely. The same holds for `"between_tools"` on Claude Sonnet 5.5. [Prompting Claude Opus 5](../../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-opus-5.md#running-with-thinking-disabled) and [Prompting Claude Sonnet 5.5](../../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-sonnet-5-5.md#running-without-up-front-thinking) have more fixes.

## Claude skips a tool call when the output is JSON

Use adaptive thinking for requests that combine JSON output with your own tools. With thinking off, Claude Haiku 5.5 can skip a call that it needs.

## Thinking blocks still come back

Send the blocks back unchanged with the rest of the turn. With `"between_tools"`, the notes that Claude writes between tool calls are [progress updates](build-with-claude-thinking-progress-updates.md), which arrive as `thinking` blocks with summary text.

## Errors

In these messages, “thinking is disabled” covers `"between_tools"` too. “Enable thinking” means adaptive thinking: leave out `thinking` or send `{"type": "adaptive"}`.

These errors are 400 `invalid_request_error` responses.

### Model always thinks

```
"thinking.type.disabled" is not supported for this model. Use "thinking.type.adaptive" and to minimize thinking, set "output_config.effort" to "low".
```



The model always thinks. It returns the same message for `"between_tools"`, with that name in it. Leave out `thinking` and lower effort.

### Model takes `between_tools`

```
To turn thinking off on this model, send "thinking": {"type": "between_tools"} instead of {"type": "disabled"}. The model does not think before responding. The short updates it writes between tool calls come back as thinking blocks.
```



Claude Sonnet 5.5 takes `"between_tools"` in place of `"disabled"`. Send `{"type": "between_tools"}` at `high` effort or lower.

### `between_tools` not supported

```
"thinking.type.between_tools" is not supported for this model.
```



Only Claude Sonnet 5.5 accepts `"between_tools"`. Send a value that the model accepts. [Thinking types by model](build-with-claude-thinking-reference-configuration.md#thinking-types-by-model), in Thinking configuration, lists them.

### Effort too high

```
output_config.effort '{level}' is not supported when thinking is disabled on this model. Use effort 'high' or below, or enable thinking.
```



The request has `xhigh` or `max` effort with thinking off, on Claude Opus 5, Claude Sonnet 5.5, or Claude Haiku 5.5. Lower effort to `high` or use adaptive thinking.

### Effort changed during the conversation

```
messages.{i}: output_config.effort '{level}' differs from the '{current}' in effect before it; effort cannot change when thinking is disabled on this model. Use effort '{current}', or enable thinking.
```



A [per-message effort](build-with-claude-effort-per-message.md) change sets another level while thinking is off. Remove that change or use adaptive thinking.

### Extra field

```
thinking.{type}.{field}: Extra inputs are not permitted
```



The request sends `display`, `budget_tokens`, or `block_binding` with `"disabled"` or `"between_tools"`. Send `type` alone.

### Claude Mythos Preview always thinks

```
"thinking.type.disabled" is not supported for this model. Thinking defaults to adaptive mode when not specified; use "thinking.type.enabled" with "budget_tokens" for extended thinking.
```



Claude Mythos Preview always thinks. Leave out `thinking` and lower effort.

## More on turning off thinking



[Turn off thinking](build-with-claude-thinking-turn-off.md)

Get an answer with no up-front thinking, on the models that allow it.
