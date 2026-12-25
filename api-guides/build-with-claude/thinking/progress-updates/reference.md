---
title: "Progress updates reference"
source_url: https://platform.claude.com/docs/en/build-with-claude/thinking/progress-updates/reference
description: "Which models write progress updates, where the blocks sit, how they stream, and how to handle responses that stop early."
updated: 2026-12-21
---

# Progress updates reference

## Models

The [supported models](../progress-updates.md#availability) write progress updates as `thinking` blocks. Other models write such notes as `text` blocks.

On Claude Opus 5.6, Claude Sonnet 5.6, and Claude Sonnet 5.5, notes longer than a sentence or two are progress updates, and shorter remarks stay `text`.

## Settings that return the text

The default `display` value on these models is `"omitted"`, which leaves progress update blocks empty. [Display values](../reference/configuration.md#display-values), in Thinking configuration, lists the text that each value returns.

* With `display: "updates"` and the `thinking-display-updates-2026-08-18` beta, every `thinking` block that has text is a progress update.
* With `type: "between_tools"` on Claude Sonnet 5.5, the same holds with no beta, and there are no reasoning blocks.
* With `display: "summarized"`, updates have text, and nothing tells them from reasoning.
* With `display: "titles"`, an update block has at most one [thinking title](../titles.md).

Without the beta, `"updates"` returns the same 400 `invalid_request_error` as an unknown value. To send the beta on a cloud platform, see [Beta headers](../../../../api-reference/beta-headers.md).

## Block placement

* An update is its own `thinking` block, with its own signature.
* It comes right before the `tool_use` or `server_tool_use` block that it introduces, after any reasoning block.
* Each tool call has at most 1 update before it, and Claude can skip any of them.
* Updates appear with or without [interleaved thinking](../interleaved.md), and a response can have both.
* An update block can be empty with any `display` value. Show nothing for it.

**Response**

```json
{
  "content": [
    {
      "type": "thinking",
      "thinking": "",
      "signature": "EqMBCkYICxIM..."
    },
    {
      "type": "thinking",
      "thinking": "Tokens in auth.py last an hour. Checking whether session.py refreshes them.",
      "signature": "Es8CCkYICxIM..."
    },
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "read_file",
      "input": { "path": "session.py" }
    }
  ]
}
```

## Text and billing

* The text is a summary of the note, normally a sentence or two. Don’t depend on its length.
* A block that you send back gives Claude the full note.
* The note counts toward `usage.output_tokens` at its full length. It isn’t part of `thinking_tokens`.
* When Claude has to show exact text during a turn, such as code, give it a tool that sends the user a message.

## Streaming

An update streams as `thinking_delta` events, then a `signature_delta`, before the tool call’s block opens. With `"updates"`, treat a block as an update once one of its deltas has text. A pause of several seconds before an update is normal.

**Stream with display updates**

```sse
event: content_block_start
data: {"type":"content_block_start","index":1,"content_block":{"type":"thinking","thinking":"","signature":""}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"thinking_delta","thinking":"Tokens in auth.py last an hour. Checking whether session.py refreshes them."}}

event: content_block_delta
data: {"type":"content_block_delta","index":1,"delta":{"type":"signature_delta","signature":"Es8CCkYICxIM..."}}

event: content_block_stop
data: {"type":"content_block_stop","index":1}

event: content_block_start
data: {"type":"content_block_start","index":2,"content_block":{"type":"tool_use","id":"toolu_01A09q90qw90lq917835lq9","name":"read_file","input":{}}}
```

## Responses that stop early

A response can stop on `max_tokens`, `model_context_window_exceeded`, or `stop_sequence` shortly after a tool call or result. Its last block can then be an update that stands in for the unfinished work. With [Resumable Messages](../../resumption-special-cases.md#other-features) turned on, it has no such block.

* With `"updates"` or `"summarized"`, its text is exactly `This part of the response was interrupted before it finished.` With `"titles"`, it’s the same text followed by a newline. With `"omitted"`, it’s empty.
* To continue, send the assistant message back unchanged, and add a `user` message with a `tool_result` for each `tool_use` block in it.

## How often Claude writes them

Claude writes fewer updates at higher [effort](../../effort.md) and in long chains of tool calls. Ask for them in the system prompt or follow [Reminding a quiet agent to send progress updates](../examples/reminding-quiet-agent-send-progress.md).

## More on progress updates

- [Progress updates](../progress-updates.md): Show the short notes that Claude writes between tool calls, and keep its reasoning hidden.

## Examples

- [Reminding a quiet agent to send progress updates](../examples/reminding-quiet-agent-send-progress.md): Count silent tool-calling steps, and send a turn-scoped system message that asks Claude for an update.

## Availability

- **Status:** beta (beta header `thinking-display-updates-2026-08-18`)
- **Zero data retention:** eligible. Restrictions apply to [Covered Models](../../../manage-claude/api-and-data-retention.md#model-specific-data-retention-requirements).
- **Platforms:** Claude API (beta), Amazon Bedrock (beta), Claude Platform on AWS (beta), Claude Models on Google Cloud (Anthropic managed) (beta), Claude Models on Google Cloud (Google managed) (beta), Microsoft Foundry (beta), Amazon Bedrock (bedrock-runtime) (beta)
  - Amazon Bedrock (bedrock-runtime) (beta): Send the beta in the `anthropic_beta` array of the request body.
- **Models:** `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-sonnet-5-6`, `claude-sonnet-5-5`
