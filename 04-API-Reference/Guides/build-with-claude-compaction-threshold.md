---
title: "Compaction at a token threshold - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/compaction-threshold"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-18T06:27:08Z"
tags: ["api"]
---

2.  [Compaction](build-with-claude-compaction.md)

# Compaction at a token threshold

Have the API summarize older context automatically, inside an ordinary request, when the conversation reaches a token threshold you set.

Threshold reachedSummarized

Status  
Beta

Models  
- All latest models
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

Header  
- [Varies](#feature-availability)

ZDR  
- Eligible

HIPAA  
- Not eligible

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

Opt in with a `compact_20260112` edit; compaction starts at 150,000 input tokens by default.

Managed Agents

Always onIt compacts the session’s conversation history to fit the context window.

Threshold compaction is the automatic kind of compaction: you set a token threshold on your ordinary requests, and the API summarizes older context partway through a request once the threshold is reached. It is supported alongside on-demand compaction, where you decide when the summary is written (see [Compaction on demand](build-with-claude-compaction-on-demand.md)). To choose between them, see [Choose how to compact](build-with-claude-compaction.md#choose-how-to-compact).

Compaction extends the effective context length for long-running conversations and tasks by automatically summarizing older context when approaching the context window limit. It also keeps the active context small: as a conversation grows, response quality degrades, so compaction replaces older content with a concise summary.



For a deeper look at why long contexts degrade and how compaction helps, see [Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).

This is ideal for:

- Chat-based, multi-turn conversations where you want users to use one chat for a long period of time
- Task-oriented prompts that require a lot of follow-up work (often tool use) that might exceed the context window

## How compaction works

When compaction is enabled, Claude automatically summarizes your conversation when it reaches the configured token threshold. The API:

1.  Detects when input tokens reach your specified trigger threshold.
2.  Generates a summary of the current conversation.
3.  Creates a `compaction` block containing the summary.
4.  Continues the response with the compacted context.

On subsequent requests, append the response to your messages. The API automatically drops all content blocks prior to the `compaction` block, continuing the conversation from the summary.

## Basic usage

Enable compaction by adding the `compact_20260112` strategy to `context_management.edits` in your Messages API request.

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

messages = [{"role": "user", "content": "Help me build a website"}]

response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=messages,
    context_management={"edits": [{"type": "compact_20260112"}]},
)

# Append the response (including any compaction block) to continue the conversation
messages.append({"role": "assistant", "content": response.content})
```

## Parameters

| Parameter | Type | Default | Description |
|:---|:---|:---|:---|
| `type` | string | Required | Must be `"compact_20260112"` |
| `trigger` | object | `{"type": "input_tokens", "value": 150000}` | When to trigger compaction. `input_tokens` is the only supported trigger type. `value` must be at least 50,000 tokens. |
| `pause_after_compaction` | boolean | `false` | Whether to pause after generating the compaction summary |
| `instructions` | string | `null` | Custom summarization prompt. Completely replaces the default prompt when provided. |

### Trigger configuration

Configure when compaction triggers using the `trigger` parameter:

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
messages = [{"role": "user", "content": "Help me build a website"}]
response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=messages,
    context_management={
        "edits": [
            {
                "type": "compact_20260112",
                "trigger": {"type": "input_tokens", "value": 150000},
            }
        ]
    },
)
```

### Custom summarization instructions

The default summarization prompt varies by model. Each default instructs Claude to write a summary inside `<summary></summary>` tags with the information needed to continue the task in a future context window. For example, this is one of the default prompts:

```
You have written a partial transcript for the initial task above. Please write a summary of the transcript. The purpose of this summary is to provide continuity so you can continue to make progress towards solving the task in a future context, where the raw history above may not be accessible and will be replaced with this summary. Write down anything that would be helpful, including the state, next steps, learnings etc. You must wrap your summary in a <summary></summary> block.
```



You can provide custom instructions through the `instructions` parameter. Custom instructions don’t supplement the default prompt. They replace it completely:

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
messages = [{"role": "user", "content": "Help me build a website"}]
response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=messages,
    context_management={
        "edits": [
            {
                "type": "compact_20260112",
                "instructions": "Focus on preserving code snippets, variable names, and technical decisions.",
            }
        ]
    },
)
```

On some models, a request with custom `instructions` summarizes from the visible conversation only, without earlier thinking blocks. Those models are Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.5, Claude Sonnet 5.5, and Claude Haiku 5.5.

### Pausing after compaction

Use `pause_after_compaction` to pause the API after generating the compaction summary. This allows you to add additional content blocks (such as preserving recent messages or specific instruction-oriented messages) before the API continues with the response.

When enabled, the API returns a message with the `compaction` stop reason after generating the compaction block:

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
messages = [{"role": "user", "content": "Help me build a website"}]
response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=messages,
    context_management={
        "edits": [{"type": "compact_20260112", "pause_after_compaction": True}]
    },
)

# Check if compaction triggered a pause
if response.stop_reason == "compaction":
    # Response contains only the compaction block
    messages.append({"role": "assistant", "content": response.content})

    # Continue the request
    response = client.beta.messages.create(
        betas=["compact-2026-01-12"],
        model="claude-opus-5-5",
        max_tokens=4096,
        messages=messages,
        context_management={"edits": [{"type": "compact_20260112"}]},
    )
```

The API pauses even if no summary is generated. The `compaction` block’s `content` is then `null`, so keep the original messages when you continue. If safeguards block the summary, `content` is also `null` and the stop reason is `refusal` instead of `compaction`. [`stop_details`](build-with-claude-handling-stop-reasons.md#refusal) gives the policy category, if there is one. Continue the same way in both cases: look for the `compaction` block instead of testing `stop_reason`, as the [example that preserves recent messages](#examples) does.

#### Enforcing a total token budget

When a model works on long tasks with many tool-use iterations, total token consumption can grow significantly. You can combine `pause_after_compaction` with a compaction counter to estimate cumulative usage and gracefully conclude the task once a budget is reached.

The request combines the `trigger` from [Trigger configuration](#trigger-configuration) with `pause_after_compaction` from [Pausing after compaction](#pausing-after-compaction).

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
messages = [{"role": "user", "content": "Help me build a website"}]
TRIGGER_THRESHOLD = 100_000
TOTAL_TOKEN_BUDGET = 3_000_000
n_compactions = 0

response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=messages,
    context_management={
        "edits": [
            {
                "type": "compact_20260112",
                "trigger": {"type": "input_tokens", "value": TRIGGER_THRESHOLD},
                "pause_after_compaction": True,
            }
        ]
    },
)

if response.stop_reason == "compaction":
    n_compactions += 1
    messages.append({"role": "assistant", "content": response.content})

    # Estimate total tokens consumed; prompt wrap-up if over budget
    if n_compactions * TRIGGER_THRESHOLD >= TOTAL_TOKEN_BUDGET:
        messages.append(
            {
                "role": "user",
                "content": "Please wrap up your current work and summarize the final state.",
            }
        )
```

## Working with compaction blocks

When compaction is triggered, the API returns a `compaction` block at the start of the assistant response.

A long-running conversation might result in multiple compactions. The last compaction block reflects the final state of the prompt, replacing content prior to it with the generated summary.

Output



```python
{
  "content": [
    {
      "type": "compaction",
      "content": "Summary of the conversation: The user requested help building a web scraper..."
    },
    {
      "type": "text",
      "text": "Based on our conversation so far..."
    }
  ]
}
```

### Passing compaction blocks back

You must pass the `compaction` block back to the API on subsequent requests to continue the conversation with the shortened prompt. The simplest approach is to append the entire response content to your messages:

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
messages = [{"role": "user", "content": "Help me build a website"}]
response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=messages,
    context_management={"edits": [{"type": "compact_20260112"}]},
)
# After receiving a response with a compaction block
messages.append({"role": "assistant", "content": response.content})

# Continue the conversation
messages.append({"role": "user", "content": "Now add error handling"})

response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=messages,
    context_management={"edits": [{"type": "compact_20260112"}]},
)
```

In Python, use `client.beta.messages`, as the samples on this page do. If you call `client.messages` and serialize blocks yourself, a plain `model_dump()` adds `text: null` and `citations: null` to the `compaction` block. The API then rejects the request with a 400 error (`Extra inputs are not permitted`). Use `to_dict()` or `model_dump(exclude_none=True)` instead.

When the API receives a `compaction` block, all content blocks before it are ignored. You can either:

- Keep the original messages in your list and let the API handle removing the compacted content
- Manually drop the compacted messages and only include the compaction block onward

With async tools, only the first option is always safe because a tool call can still be running at the `compaction` block. Before you drop messages, see [When an async tool call is still running](#when-an-async-tool-call-is-still-running).

If no summary is generated, the block’s `content` is `null` and the API ignores the block. Nothing is compacted, so keep the original messages.

Thinking blocks from before a `compaction` block aren’t carried forward, so the summary is all the model has of that earlier work. If you write your own `instructions`, tell the model what the summary must retain; see [Tell the model what to preserve in compaction summaries](../../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-1.md#tell-the-model-what-to-preserve-in-compaction-summaries).

### Streaming

The compaction block streams differently from text blocks. You receive a `content_block_start` event, followed by a single `content_block_delta` with the complete summary content (no intermediate streaming), and then a `content_block_stop` event.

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
messages = [{"role": "user", "content": "Help me build a website"}]

with client.beta.messages.stream(
    betas=["compact-2026-01-12"],
    model="claude-opus-5-5",
    max_tokens=4096,
    messages=messages,
    context_management={"edits": [{"type": "compact_20260112"}]},
) as stream:
    for event in stream:
        match event.type:
            case "content_block_start":
                block = event.content_block
                match block.type:
                    case "compaction":
                        print("Compaction started...")
                    case "text":
                        print("Text response started...")

            case "content_block_delta":
                delta = event.delta
                match delta.type:
                    case "compaction_delta":
                        print(f"Compaction complete: {len(delta.content or '')} chars")
                    case "text_delta":
                        print(delta.text, end="", flush=True)

    # Get the final accumulated message
    message = stream.get_final_message()
    messages.append({"role": "assistant", "content": message.content})
```

### Prompt caching

Compaction works well with [prompt caching](build-with-claude-prompt-caching.md). You can add a `cache_control` breakpoint on compaction blocks to cache the summarized content.

```python
{
  "role": "assistant",
  "content": [
    {
      "type": "compaction",
      "content": "[summary text]",
      "cache_control": { "type": "ephemeral" }
    },
    {
      "type": "text",
      "text": "Based on our conversation..."
    }
  ]
}
```



#### Maximizing cache hits with system prompts

When compaction occurs, the summary becomes new content that needs to be written to the cache. Without additional cache breakpoints, this would also invalidate any cached system prompt, requiring it to be re-cached along with the compaction summary.

To maximize cache hit rates, add a `cache_control` breakpoint at the end of your system prompt. This keeps the system prompt cached separately from the conversation, so when compaction occurs:

- The system prompt cache remains valid and is read from cache
- Only the compaction summary needs to be written as a new cache entry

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
messages = [{"role": "user", "content": "Help me build a website"}]
response = client.beta.messages.create(
    betas=["compact-2026-01-12"],
    model="claude-opus-5-5",
    max_tokens=4096,
    system=[
        {
            "type": "text",
            "text": "You are a helpful coding assistant...",
            "cache_control": {
                "type": "ephemeral"
            },  # Cache the system prompt separately
        }
    ],
    messages=messages,
    context_management={"edits": [{"type": "compact_20260112"}]},
)
```

This keeps long system prompts cached across multiple compaction events throughout a conversation.

## Understanding usage

Compaction requires an additional sampling step, which contributes to rate limits and billing. The API returns detailed usage information in the response:

Output



```python
{
  "usage": {
    "input_tokens": 23000,
    "output_tokens": 1000,
    "iterations": [
      {
        "type": "compaction",
        "input_tokens": 180000,
        "output_tokens": 3500
      },
      {
        "type": "message",
        "input_tokens": 23000,
        "output_tokens": 1000
      }
    ]
  }
}
```

The `iterations` array shows usage for each sampling iteration. When compaction occurs, you’ll see a `compaction` iteration followed by the main `message` iteration. The top-level `input_tokens` and `output_tokens` match the `message` iteration exactly in this example because there is only one non-compaction iteration. The final iteration’s token counts reflect the effective context size after compaction.



The top-level `input_tokens` and `output_tokens` do not include compaction iteration usage. They reflect the sum of all non-compaction iterations. To calculate total tokens consumed and billed for a request, sum across all entries in the `usage.iterations` array.

To track cost or audit usage when compaction is enabled, aggregate across `usage.iterations` instead of reading only `usage.input_tokens` and `usage.output_tokens`. With the compaction beta enabled, every response includes `usage.iterations`, even if no compaction occurred. A `compaction` entry appears only when a new compaction is triggered during the request. Re-applying a previous `compaction` block incurs no additional compaction cost, and the top-level usage fields remain accurate in that case.

## Combining with other features

### Server tools

When using server tools (such as web search), the compaction trigger is checked at the start of each sampling iteration. Compaction might occur multiple times within a single request depending on your trigger threshold and the amount of output generated.

### Message threads

A [message thread](build-with-claude-message-threads.md) accepts the `compact_20260112` edit in one form: `pause_after_compaction` set to `true` and no `instructions`. You can set `trigger`. This form is available on the Claude API, Claude Platform on AWS, and Claude in Microsoft Foundry. Any other form returns a 400 error.

A thread is append-only, so you can’t replace its earlier turns with a summary. The API doesn’t store the response that contains the `compaction` block, so you can’t append that response and continue the thread. Instead, start a new thread from the summary. For create requests, continue requests, and replay, see [How message threads work](build-with-claude-message-threads.md#how-message-threads-work).

With async tools, a new thread from the summary can’t accept the later results of a tool call that’s still running. Before you follow these steps, see [When an async tool call is still running](#when-an-async-tool-call-is-still-running).

Follow these steps:

1.  Send the edit and the beta headers `message-threads-2026-08-12` and `compact-2026-01-12` on every request of the thread, starting with the create request. They are fixed fields, so keep them the same, `trigger` included (see [What to send on each request](build-with-claude-message-threads.md#what-to-send)). Below the trigger, the thread works as usual.
2.  Look for a `compaction` block in each response. When the input tokens reach the trigger, the API writes the summary and stops. The response contains a `compaction` block, and `stop_reason` is `"compaction"`. It might contain other blocks too, for example those of server tools. The API doesn’t store this response or the request’s messages, so a continue request from this response’s `id` returns a 404 error.
3.  Check the block’s `content`. If it is `null`, there is no summary. Stop here and see [When a thread gets no summary](#when-a-thread-gets-no-summary).
4.  Send a create request with `system`, `tools`, the edit (still with `pause_after_compaction` set to `true`), and the same beta headers. Make its first message an `assistant` message that contains only the `compaction` block. Leave out the other blocks of that response and every message from before the block. The summary covers the whole conversation, including the new messages of the request that reached the trigger, such as your `tool_result` blocks. You don’t need to send those messages again.
5.  Continue the new thread from its first response `id`. Your copy of the conversation now starts at the `assistant` message that contains the block: replay from there after a 404 error.

The following example shows the body of the create request in step 4:

```python
{
  "model": "claude-opus-5-5",
  "max_tokens": 1024,
  "cache_control": { "type": "ephemeral" },
  "system": "You are a support agent for Acme. Keep replies short.",
  "thread": { "type": "create" },
  "context_management": {
    "edits": [{ "type": "compact_20260112", "pause_after_compaction": true }]
  },
  "messages": [
    {
      "role": "assistant",
      "content": [
        {
          "type": "compaction",
          "content": "Summary of the conversation: the user asked about a late order. The agent confirmed that it shipped on Monday. The user then asked how long standard shipping usually takes."
        }
      ]
    }
  ]
}
```



You can also keep recent turns word for word: add them as messages after that `assistant` message, and end with a `user` message. On the models named in [What to send on each request](build-with-claude-message-threads.md#what-to-send), leave the `thinking` and `redacted_thinking` blocks out of the turns that you add.

These limits apply:

- Put the block in an `assistant` message, with no messages before it, and don’t end the request with an `assistant` message that contains anything besides the block. Otherwise, the API might serve the request but not store it, and the next continue request returns a 404 error.
- Don’t send the `task-budgets-2026-03-13` beta header for [task budgets](build-with-claude-task-budgets.md) on a thread that uses this edit. With that header, the block might contain a value in `encrypted_content`, and the API serves but doesn’t store a create request with such a block. If you need task budgets, send the conversation without `thread`.
- Send the edit on every request that contains a `compaction` block. Without it, the request returns a 400 error.
- Use a model that supports threshold compaction. Claude Opus 4.5, Claude Sonnet 4.5, and Claude Haiku 4.5 don’t, and a request with the edit returns a 400 error on them. See [API support for threshold compaction](#availability-feature-support).

#### When a thread gets no summary

The API stops at the trigger even if it writes no summary. The block’s `content` is then `null`, and `stop_reason` is `"compaction"`, or `"refusal"` if safeguards blocked the summary. So look for the block, and don’t test `stop_reason` alone. The API stored nothing from the request that reached the trigger, so [After a refusal](build-with-claude-message-threads.md#after-a-refusal) doesn’t apply.

Don’t start a thread from a block whose `content` is `null`. The API ignores such a block and returns no error, so the new thread holds none of the conversation. With the `compact-2026-09-04` beta header, the request returns a 400 error instead.

Do one of the following:

- Send the same request again. For a continue request, keep the same `previous_message_id`. The API makes another summary call, which might fail again, for example when the request has `tools` (see [Current limitations](#current-limitations)). If `stop_reason` is `"refusal"`, the same request might be refused again, so prefer the other two options.
- Write your own summary (see [Compact a conversation](build-with-claude-message-threads.md#compaction)). With async tools, don’t use this option while a tool call is running: see [When an async tool call is still running](#when-an-async-tool-call-is-still-running).
- Send the full conversation without `thread`. That request accepts `instructions`.

### When an async tool call is still running

With [async tools](../Agents-Tools/agents-and-tools-tool-use-async-tools.md), a tool call can still be running at the `compaction` block. An async call can have several `tool_result` blocks, and it’s running while the latest one before the `compaction` block has `status: "running"`.

In that case, pass the block back as usual and keep all the original messages before it. Keep them even after the call ends. The call then accepts its later results as usual with or without a summary in the block. Claude still receives the call and its latest result. Of those messages, only that call and that result count toward input tokens if the block has a summary. Without those messages, the API can’t pair the call’s later `tool_result` blocks with the call, and the request returns the [`unexpected tool_use_id` error](../Agents-Tools/agents-and-tools-tool-use-async-tool-errors.md#unexpected-tool-use-id-found-in-tool-result-blocks).

If a later `compaction` block has a summary and no call was running at it, you can drop all the messages before that later block. That also undoes any [`tool_addition` or `tool_removal` block](build-with-claude-mid-conversation-system-messages.md#mid-conversation-tool-changes) among them.

#### On a message thread

Each time a response contains a `compaction` block, do the following after step 3 and before step 4 of [Message threads](#message-threads):

- Look for a tool call whose latest `tool_result` block has `status: "running"`. Search your own copy of every message that you sent on the thread, including the request that reached the trigger.
- If you find one, skip steps 4 and 5. Send the full conversation without `thread` but still with the edit: keep the messages before the block and pass the block back after them. Go on without `thread` until a later `compaction` block has a summary and no call is running at it. Then, take steps 4 and 5 from that block. [Async tools on a message thread](../Agents-Tools/agents-and-tools-tool-use-async-tools-with-other-features.md#async-tools-on-a-message-thread) has the other rules for threads.

A new thread that starts from the block can’t accept such a call’s later results even if you add the call’s turns after the block. Such a thread keeps no record of running calls. If the block has a summary, the API serves a create request that keeps the messages before the block. But it doesn’t store that request as a thread, and the response doesn’t say so. Each continue request after it returns a 404 error.

If the block has no summary (see [When a thread gets no summary](#when-a-thread-gets-no-summary)), don’t write your own while a call is running. A thread that starts from your summary doesn’t contain the call, so the call’s later results have no call to answer. Sending the same request again or sending the full conversation without `thread` keeps the call. If `stop_reason` is `"refusal"`, send the full conversation without `thread`.

#### When you keep only the last messages

The second example in [Examples](#examples) replaces your message list with the block and the last three messages. Before it does, run two more checks at each compaction:

- Check whether a tool call was still running at the `compaction` block. The start of [When an async tool call is still running](#when-an-async-tool-call-is-still-running) describes this check.
- Check whether one of the last three messages has a `tool_result` block for a call from before them.

In either case, the calls need the original messages, so keep your list, append the response, and continue the request. The sample in [Pausing after compaction](#pausing-after-compaction) shows those last two steps. Find the block as the second example does rather than by `stop_reason`.

### Token counting

The token counting endpoint (`/v1/messages/count_tokens`) applies existing `compaction` blocks in your prompt but does not trigger new compactions. Use it to check your effective token count after previous compactions:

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
messages = [{"role": "user", "content": "Help me build a website"}]
count_response = client.beta.messages.count_tokens(
    betas=["compact-2026-01-12"],
    model="claude-opus-5-5",
    messages=messages,
    context_management={"edits": [{"type": "compact_20260112"}]},
)

print(f"Current tokens: {count_response.input_tokens}")
print(f"Original tokens: {count_response.context_management.original_input_tokens}")
```

## Examples

Here’s a complete example of a long-running conversation with compaction:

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

messages: list[dict] = []


def chat(user_message: str) -> str:
    messages.append({"role": "user", "content": user_message})

    response = client.beta.messages.create(
        betas=["compact-2026-01-12"],
        model="claude-opus-5-5",
        max_tokens=4096,
        messages=messages,
        context_management={
            "edits": [
                {
                    "type": "compact_20260112",
                    "trigger": {"type": "input_tokens", "value": 100000},
                }
            ]
        },
    )

    # Append response (compaction blocks are automatically included)
    messages.append({"role": "assistant", "content": response.content})

    # Return the text content
    return next((block.text for block in response.content if block.type == "text"), "")


# Run a long conversation
print(chat("Briefly, help me build a Python web scraper"))
print(chat("Briefly, add support for JavaScript-rendered pages"))
print(chat("Briefly, add rate limiting and error handling"))
# Continue calling chat() for as long as the conversation needs
```

When you reinsert an earlier assistant turn after the compaction block, that turn’s thinking blocks fail the [prefix check](build-with-claude-thinking.md#preserved-in-conversation) on some models. Those models are Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.5, Claude Sonnet 5.5, and Claude Haiku 5.5. The blocks fail because they were produced when the full history was present.

To avoid the failure, do one of the following:

- **Strip the blocks:** Remove the `thinking` and `redacted_thinking` blocks from the turns you reinsert. The preserved text and tool blocks can stay as they are.
- **Have the API drop the blocks:** Send `thinking.block_binding.prefix_mismatch_behavior: "drop_block"`. This needs the `thinking-binding-controls-2026-08-01` beta header (see [Beta headers](../Endpoints/beta-headers.md)).
- **Don’t reinsert earlier turns:** Let the API summarize everything.

On Claude Sonnet 5.5 and Claude Haiku 5.5, `block_binding` works only with `thinking: {"type": "adaptive"}`. With any other thinking setting on those two models, strip the blocks.

With async tools, the next example needs two more checks at each compaction: see [When you keep only the last messages](#when-you-keep-only-the-last-messages).

Here’s an example that uses `pause_after_compaction` to preserve the prior exchange and the current user message (three messages total) instead of summarizing them. It keeps their text and tool blocks unchanged, removes the `thinking` and `redacted_thinking` blocks from the preserved assistant turn, and drops that turn if nothing else is left:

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
from typing import Any

client = anthropic.Anthropic()

messages: list[dict[str, Any]] = []


def chat(user_message: str) -> str:
    messages.append({"role": "user", "content": user_message})

    response = client.beta.messages.create(
        betas=["compact-2026-01-12"],
        model="claude-opus-5-5",
        max_tokens=4096,
        messages=messages,
        context_management={
            "edits": [
                {
                    "type": "compact_20260112",
                    "trigger": {"type": "input_tokens", "value": 100000},
                    "pause_after_compaction": True,
                }
            ]
        },
    )

    # Look for the compaction block, not the stop reason:
    # stop_reason is "refusal", not "compaction", if the summary was blocked
    compaction_block = next(
        (block for block in response.content if block.type == "compaction"), None
    )

    # Replace the history only if a summary was generated
    if compaction_block is not None and compaction_block.content is not None:
        # Preserve the prior exchange + current user message (3 messages)
        # by including them after the compaction block, without thinking
        # blocks; an assistant turn left with no content is dropped
        preserved_messages = [
            {
                **message,
                "content": [
                    block
                    for block in message["content"]
                    if block.type not in ("thinking", "redacted_thinking")
                ],
            }
            if message["role"] == "assistant"
            else message
            for message in messages[-3:]
        ]
        preserved_messages = [
            message for message in preserved_messages if message["content"]
        ]

        # Build new message list: compaction + preserved messages
        new_assistant_content = [compaction_block]
        messages_after_compaction = [
            {"role": "assistant", "content": new_assistant_content}
        ] + preserved_messages

        # Update the message list to reflect the compaction
        messages.clear()
        messages.extend(messages_after_compaction)

    if compaction_block is not None:
        # Continue the request, with the full history if there is no summary
        response = client.beta.messages.create(
            betas=["compact-2026-01-12"],
            model="claude-opus-5-5",
            max_tokens=4096,
            messages=messages,
            context_management={"edits": [{"type": "compact_20260112"}]},
        )

    # Append the final response
    messages.append({"role": "assistant", "content": response.content})

    # Return the text content
    return next((block.text for block in response.content if block.type == "text"), "")


# Run a long conversation
print(chat("Briefly, help me build a Python web scraper"))
print(chat("Briefly, add support for JavaScript-rendered pages"))
print(chat("Briefly, add rate limiting and error handling"))
# Continue calling chat() for as long as the conversation needs
```

## Current limitations

- **Same model for summarization:** The model specified in your request is used for summarization. There is no option to use a different (for example, cheaper) model for the summary.

- **Compaction might fail when tools are defined:** When your request includes `tools`, the model occasionally calls a tool during the internal summarization step instead of writing a summary. When this occurs, the response contains a `compaction` block with `content: null`. To prevent this, set [`instructions`](#custom-summarization-instructions) to a prompt that explicitly tells the model not to call tools, for example:

  ```
  Summarize the transcript inside <summary></summary> tags. Include relevant information in the summary for continuing the task in the next context window. Do not call any tools while writing this summary; respond with text only.
  ```

  

  A [message thread](build-with-claude-message-threads.md) doesn’t accept `instructions`. For threads, see [When a thread gets no summary](#when-a-thread-gets-no-summary).

## Next steps



[Context editing](build-with-claude-context-editing.md)

Automatically manage conversation context as it grows with context editing.

[Context windows](build-with-claude-context-windows.md)

Learn about context window sizes and management strategies.



[Session memory compaction recipe (Claude Cookbook)](https://platform.claude.com/cookbook/misc-session-memory-compaction)

Explore a practical implementation that manages long-running conversations with instant session memory compaction using background threading and prompt caching.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

Messages API  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Mythos 5.2, Mythos 5.1, Mythos 5, Mythos Preview
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5

Requires `compact-2026-01-12`

Managed Agents  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Mythos 5.2, Mythos 5.1, Mythos 5, Mythos Preview
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5, Haiku 4.5

Amazon Bedrock

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`compact-2026-01-12`

Latest models  
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8, Opus 4.7
- Claude Sonnet 5

Amazon Bedrock (bedrock-runtime)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`compact-2026-01-12`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5, Sonnet 4.6

Claude Platform on AWS

Status  
Beta

Messages API  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5

Requires `compact-2026-01-12`

Managed Agents  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5, Haiku 4.5

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

Messages API  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Mythos 5.2, Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5

Requires `compact-2026-01-12`

Managed Agents  
- Claude Fable 5.2, Fable 5.1, Fable 5
- Claude Mythos 5.2, Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 5.5, Haiku 4.5

Claude Models on Google Cloud (Google managed)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`compact-2026-01-12`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5, Sonnet 4.6

Microsoft Foundry (hosted on Azure)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`compact-2026-01-12`

Latest models  
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Opus 5, Opus 4.8
- Claude Sonnet 5

Microsoft Foundry (hosted on Anthropic)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`compact-2026-01-12`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5, Sonnet 4.6

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages` with `context_management`

Zero data retention  
EligibleExcludes [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)Server-side compaction results are returned and round-tripped statelessly through the API response.

HIPAA  
Not eligible

[PreviousKeep thinking blocks valid](build-with-claude-compaction-thinking-blocks.md)[NextMid-conversation changes](build-with-claude-mid-conversation-system-messages.md)
