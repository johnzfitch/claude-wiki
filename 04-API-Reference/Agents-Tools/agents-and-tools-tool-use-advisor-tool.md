---
title: "Advisor tool - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-22T06:27:27Z"
tags: ["agents", "api", "billing", "prompting"]
---

2.  [Tool use](agents-and-tools-tool-use-overview.md)

# Advisor tool

Pair a faster executor model with a higher-intelligence advisor model that provides strategic guidance mid-generation.

Executor

Advisor

Fix the schema first, then rerun the tests.

Status  
Beta

Models  
- All latest models
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- Claude API
- Claude Platform on AWS
- Google CloudAnthropic managed

Header  
- [Varies](#feature-availability)

ZDR  
- Eligible

HIPAA  
- Not eligible

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

Add an advisor tool (type `advisor_20260301`) to the request’s `tools`.

Managed Agents

Set `advisor` in the agent’s `multiagent` block; there are no `max_uses` or `max_tokens` options.

The advisor tool lets a faster, lower-cost **executor model** consult a higher-intelligence **advisor model** mid-generation for strategic guidance. The advisor reads the conversation and produces a plan or course correction, and the executor continues with the task.

This pattern fits long-horizon agentic workloads (coding agents, computer use, multistep research pipelines) where most turns are mechanical but having an excellent plan is crucial. You get close to advisor-solo quality while the bulk of token generation occurs at executor-model rates. For measured results, including how the benefit shrinks as the executor’s own capability approaches the advisor’s, see [Optimizing for cost and intelligence](../../20-Models/about-claude-models-optimizing-for-cost-and-intelligence.md).

## When to use it

The advisor fits these configurations:

- **You currently use Sonnet on complex tasks:** Add a higher-tier advisor. Opus keeps total cost similar or lower; Claude Fable 5.2 maximizes the quality lift.
- **You currently use Haiku and want a step up in intelligence:** Add an Opus or Fable advisor. Expect higher cost than Haiku alone, but lower than switching the executor to a larger model.

Results are task-dependent. Evaluate on your own workload.

The advisor is a weaker fit for single-turn Q&A (nothing to plan), pure pass-through model pickers where your users already choose their own cost and quality tradeoff, or workloads where every turn genuinely requires the advisor model’s full capability.

## Quick start



The advisor tool is in beta. Include the beta header `advisor-tool-2026-03-01` in your requests.

The following request pairs a Claude Sonnet executor with a Claude Opus advisor:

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

response = client.beta.messages.create(
    model="claude-sonnet-5",
    max_tokens=16000,
    betas=["advisor-tool-2026-03-01"],
    tools=[
        {
            "type": "advisor_20260301",
            "name": "advisor",
            "model": "claude-opus-5-6",
        }
    ],
    messages=[
        {
            "role": "user",
            "content": "Build a concurrent worker pool in Go with graceful shutdown. Keep it brief.",
        }
    ],
)

print(response)
```

The advice arrives in an `advisor_tool_result` block in the response’s `content`. This advisor returns [encrypted advice](#result-variants), which the executor can read but your application can’t. To read the advice yourself, use `claude-opus-4-8` as the advisor. For every valid pair of models, see [Model compatibility](#model-compatibility).

## How it works

When you add the advisor tool to your `tools` array, the executor model determines when to call it, like any other tool. When the executor calls the advisor:

1.  The executor emits a [`server_tool_use`](agents-and-tools-tool-use-server-tools.md) block with `name: "advisor"` and an empty `input`. The executor signals timing, and the server supplies context.
2.  Anthropic runs the advisor model server-side in a separate inference pass and gives it the executor’s transcript as quoted context.
3.  The advisor’s response returns to the executor as an `advisor_tool_result` block.
4.  The executor continues generating, informed by the advice.

All of this occurs inside a single `/v1/messages` request, with no extra round trips on your side. The exception is a turn that pauses mid-call, which you resume with a follow-up request (see [Resuming a paused turn](#resuming-a-paused-turn)).

The transcript that the advisor reads includes your system prompt, the tool definitions, earlier turns and tool results, and the executor’s text so far in this turn. Don’t rely on the advisor seeing the executor’s thinking blocks. A plan that appears only in thinking might not reach it.

The advisor runs under its own Anthropic-supplied system prompt, without tools or context management. The executor receives only the advice text, not the advisor’s thinking.

## Tool parameters

| Parameter | Type | Default | Description |
|----|----|----|----|
| `type` | string | *required* | Must be `"advisor_20260301"`. |
| `name` | string | *required* | Must be `"advisor"`. |
| `model` | string | *required* | The advisor model ID, such as `claude-opus-5-6`. Must form a [valid pair](#model-compatibility) with the executor. Advisor calls are billed at this model’s rates. |
| `max_uses` | integer | unlimited | Maximum number of advisor calls allowed in a single turn. Once the executor reaches this cap, further advisor calls return an `advisor_tool_result_error` with `error_code: "max_uses_exceeded"` and the executor continues without further advice. See [Cost control](#cost-control) for conversation-level limits. |
| `max_tokens` | integer | advisor model’s output cap | Caps the advisor’s total output (thinking plus text) per call. Minimum 1024. See [Capping advisor output](#capping-advisor-output). |
| `caching` | object \| null | `null` (off) | Enables [prompt caching](../Guides/build-with-claude-prompt-caching.md) for the advisor’s own transcript across calls within a conversation. See [Advisor prompt caching](#advisor-prompt-caching). |

The `max_uses` cap applies to a whole turn, and a turn can span several requests. A request continues the turn when it [resumes after `pause_turn`](#resuming-a-paused-turn) or when its last message contains only `tool_result` blocks. Advisor calls from earlier requests in that turn count against the cap.

The `caching` object has the shape `{"type": "ephemeral", "ttl": "5m" | "1h"}`. Unlike `cache_control` on content blocks, this is not a breakpoint marker. It is an on/off switch. The server determines where cache boundaries go.

The advisor tool also accepts the generic properties available on any tool definition: `cache_control`, `allowed_callers`, `defer_loading`, and `strict` (covered in [Structured outputs](../Guides/build-with-claude-structured-outputs.md)). See [Tool definition properties](agents-and-tools-tool-use-tool-reference.md#tool-definition-properties) in the Tool reference for their semantics.

## Response structure

### Successful advisor call

An advisor call adds two blocks to the assistant’s content: `server_tool_use`, then `advisor_tool_result`. This example shows the plaintext [result variant](#result-variants), from a Claude Opus 4.8 advisor:

```python
{
  "role": "assistant",
  "content": [
    {
      "type": "text",
      "text": "Let me consult the advisor on this."
    },
    {
      "type": "server_tool_use",
      "id": "srvtoolu_abc123",
      "name": "advisor",
      "input": {}
    },
    {
      "type": "advisor_tool_result",
      "tool_use_id": "srvtoolu_abc123",
      "content": {
        "type": "advisor_result",
        "text": "Use a channel-based coordination pattern. The tricky part is draining in-flight work during shutdown: close the input channel first, then wait on a WaitGroup..."
      }
    },
    {
      "type": "text",
      "text": "Here's the implementation. I'm using a channel-based coordination pattern to avoid writer starvation..."
    }
  ]
}
```



The `server_tool_use.input` field is always empty, so the executor can’t pass the advisor anything through it. The server builds the advisor’s view from the transcript.

### Result variants

A successful call returns either plaintext or encrypted advice, depending on the advisor model. The `content.type` field of the `advisor_tool_result` block names the variant:

| Variant | Advice | Advisor models |
|----|----|----|
| `advisor_result` | Plaintext, in `text` | Claude Opus 4.8, Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 5, and Claude Sonnet 4.6 |
| `advisor_redacted_result` | Encrypted, in `encrypted_content` | All other advisor models |

To read the advice yourself, choose a plaintext advisor that [your executor accepts](#model-compatibility). Some executors accept only advisors that return encrypted advice.

With `claude-opus-4-8` as the advisor, the advice is plaintext:

```python
{
  "type": "advisor_tool_result",
  "tool_use_id": "srvtoolu_abc123",
  "content": {
    "type": "advisor_result",
    "text": "Use a channel-based coordination pattern. The tricky part is draining in-flight work during shutdown: close the input channel first, then wait on a WaitGroup..."
  }
}
```



With `claude-opus-5-6` as the advisor, the advice is encrypted:

```python
{
  "type": "advisor_tool_result",
  "tool_use_id": "srvtoolu_abc123",
  "content": {
    "type": "advisor_redacted_result",
    "encrypted_content": "EqQBCkYIBRgCIiQ5ZjE0N2M2OC0yYWIxLTRkZTktYjA3ZC1hZTUyMzkxYjhkMmU..."
  }
}
```



Send either variant back unchanged in later requests. The server decrypts encrypted advice for the executor.

Both result variants carry a `stop_reason` field when you set [`max_tokens`](#capping-advisor-output) on the tool definition, and omit it when you do not. It holds the advisor sub-call’s stop reason, typically `"end_turn"`, or `"max_tokens"` when the cap is hit. The values match the top-level Messages API [`stop_reason`](../Guides/build-with-claude-handling-stop-reasons.md).

If you switch advisor models mid-conversation, handle both variants. A switch is an edit to `tools`, so if the conversation has thinking blocks, read [Multi-turn conversations](#multi-turn-conversations) first.

### Error results

If the advisor call fails, the result carries an error:

```python
{
  "type": "advisor_tool_result",
  "tool_use_id": "srvtoolu_abc123",
  "content": {
    "type": "advisor_tool_result_error",
    "error_code": "overloaded"
  }
}
```



The executor receives the error and continues without further advice. The request itself does not fail.

| `error_code` | Meaning |
|----|----|
| `max_uses_exceeded` | The turn reached the [`max_uses`](#tool-parameters) cap set on the tool definition. Further advisor calls in the same turn return this error. |
| `too_many_requests` | The advisor sub-inference was rate-limited. |
| `overloaded` | The advisor sub-inference hit capacity limits. |
| `prompt_too_long` | The transcript exceeded the advisor model’s context window. |
| `execution_time_exceeded` | The advisor sub-inference timed out. |
| `model_not_found` | The configured advisor model is not available. |
| `unavailable` | Any other advisor failure. |

Advisor rate limits draw from the same per-model bucket as direct calls to the advisor model. A rate limit on the advisor appears as `too_many_requests` inside the tool result. A rate limit on the executor fails the whole request with HTTP 429.

## Multi-turn conversations

Pass the full assistant content, including `advisor_tool_result` blocks, back to the API in later requests. Round-trip the result blocks verbatim. With the newest Opus model as the advisor, as in this example, the result block’s `content` is the encrypted `advisor_redacted_result` variant. In the next request, the server decrypts it and renders the advice into the executor’s prompt (see [Result variants](#result-variants)). The mechanics are identical for any advisor model.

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

tools = [
    {
        "type": "advisor_20260301",
        "name": "advisor",
        "model": "claude-opus-5-6",
    }
]

messages = [
    {
        "role": "user",
        "content": "Build a concurrent worker pool in Go with graceful shutdown. Keep it brief.",
    }
]

response = client.beta.messages.create(
    model="claude-sonnet-5",
    max_tokens=16000,
    betas=["advisor-tool-2026-03-01"],
    tools=tools,
    messages=messages,
)

# Append the full response content, including any advisor_tool_result blocks
messages.append({"role": "assistant", "content": response.content})

# Continue the conversation
messages.append({"role": "user", "content": "Now add a max-in-flight limit of 10."})

response = client.beta.messages.create(
    model="claude-sonnet-5",
    max_tokens=16000,
    betas=["advisor-tool-2026-03-01"],
    tools=tools,
    messages=messages,
)
```

You can drop the advisor tool from `tools` in a follow-up request while the message history still contains `advisor_tool_result` blocks. The API accepts the request and keeps the historical blocks, but the model cannot call the advisor in that request. Two conditions apply:

- **No advisor call is still pending.** See [Resuming a paused turn](#resuming-a-paused-turn).
- **You still send the `advisor-tool-2026-03-01` beta header.** The API needs it to accept those history blocks. That header covers the `advisor_tool_result` blocks, not thinking blocks.

**Exception: a history that also contains thinking blocks.** Removing the advisor tool is an [edit to `tools`](../Guides/build-with-claude-preserved-thinking-prefix-checks.md#what-counts-as-an-edit). So is changing its `model`, `max_uses`, `max_tokens`, or `caching`. An edit to `tools` invalidates the thinking blocks already in the history.

- **What happens:** If the executor model [runs the prefix check](../Guides/build-with-claude-preserved-thinking-prefix-checks.md#enforcement), the request can get a [400 error](../Endpoints/errors.md#thinking-block-conversation-mismatch).
- **How to continue:** Set `thinking.block_binding.prefix_mismatch_behavior` to `"drop_block"` on that request and on every later request in the conversation. The API then drops those thinking blocks. This setting is in beta and needs the `thinking-binding-controls-2026-08-01` beta header.



The advisor tool has no built-in conversation-level cap. To limit advisor calls across a conversation, count them client-side. When you reach your ceiling, remove the advisor tool from your `tools` array. You do not need to strip `advisor_tool_result` blocks from your message history. If your history also contains thinking blocks, read the preceding exception first. In that case, unless you set `"drop_block"`, the request can get a [400 error](../Endpoints/errors.md#thinking-block-conversation-mismatch).

### Resuming a paused turn

A response can end with `stop_reason: "pause_turn"` while an advisor call is still pending. When that occurs, the response contains the advisor’s `server_tool_use` block with no `advisor_tool_result` for it. To resume, append that assistant message to `messages` with its content unchanged, keeping the `server_tool_use` block, and send the request again with the same advisor tool and beta header. You do not need to add a user message or a `tool_result` block. The API runs the pending advisor call and continues the executor’s turn in the new response. A resumed turn can pause again. If it does, repeat the same step. Omitting the advisor tool from the resume request returns a 400 `invalid_request_error`, because the pending `server_tool_use` block has no tool definition to run against; include the tool whenever a call is pending. If instead the executor called one of your tools in the same turn, the response ends with `stop_reason: "tool_use"` while the advisor call is still pending. Send the `tool_result` blocks as usual, and the pending advisor call runs at the start of that next request. See [Mixing server tools and client tools in one turn](agents-and-tools-tool-use-server-tools.md#mixing-server-tools-and-client-tools-in-one-turn).

### Mid-conversation nudge for under-calling executors

If a Haiku executor has not called the advisor in its first assistant turn, add a short reminder. Send it as another user message before the second assistant turn. In Anthropic’s testing, the effect of this nudge on task pass rates depended on the executor:

- **Claude Haiku 4.5:** Pass rates rose by roughly 7 percentage points.
- **Sonnet:** Pass rates didn’t measurably change. If you nudge a Sonnet executor, follow the timing advice later in this section.
- **Opus:** Pass rates fell slightly, so don’t nudge Opus executors.

With the default `NUDGE_TURN` of 2, the reminder typically arrives after the model has oriented on the task but before it has committed to an approach.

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

NUDGE_TURN = 2  # inject before this assistant turn if no advisor call yet
NUDGE_TEXT = (
    "You have not consulted the advisor yet. If the task has a non-obvious "
    "design decision or a failure mode you haven't ruled out, call advisor "
    "now before committing to an approach."
)
MAX_TURNS = 10  # agent loop cap


def run_your_tools(content):
    # Replace with your tool dispatch. Returns one tool_result block for each tool_use block.
    return [
        {
            "type": "tool_result",
            "tool_use_id": block.id,
            "content": "Replace with your tool output.",
        }
        for block in content
        if block.type == "tool_use"
    ]


tools = [
    {
        "type": "advisor_20260301",
        "name": "advisor",
        "model": "claude-opus-5-6",
    },
    # ... your other tools
]
task = "Build a concurrent worker pool in Go with graceful shutdown."
messages = [{"role": "user", "content": task}]
advisor_called = False

for turn in range(1, MAX_TURNS + 1):
    response = client.beta.messages.create(
        model="claude-haiku-5-5",
        max_tokens=4096,
        betas=["advisor-tool-2026-03-01"],
        tools=tools,
        messages=messages,
    )
    messages.append({"role": "assistant", "content": response.content})
    advisor_called = advisor_called or any(
        block.type == "server_tool_use" and block.name == "advisor"
        for block in response.content
    )
    if response.stop_reason == "pause_turn":
        continue  # server tool pending; re-send to let the API complete it
    if response.stop_reason != "tool_use":
        # end_turn, or a stop such as max_tokens that needs handling
        # (explained after this example)
        break

    results = run_your_tools(response.content)  # list of tool_result blocks
    if results:
        messages.append({"role": "user", "content": results})
    # Skip this if your system prompt already tells the model to call sparingly.
    if turn == NUDGE_TURN - 1 and not advisor_called:
        messages.append({"role": "user", "content": NUDGE_TEXT})
```

The loop ends on any stop reason other than `tool_use` or `pause_turn`. If `max_tokens` cuts a response off, drop the truncated assistant turn from `messages` and [retry with a higher `max_tokens`](../Guides/build-with-claude-handling-stop-reasons.md#max-tokens). When that turn contains no `tool_use` block, you can instead keep it and [continue the response](../Guides/build-with-claude-handling-stop-reasons.md#ensuring-complete-responses) with a new user message. Re-sending the truncated assistant turn as the last message is a [prefill](../Endpoints/errors.md#prefill-not-supported), which Claude 4.6 and later models reject.

Append the nudge as its own user message after the tool results rather than as a sibling block in the same message. Consecutive user messages are valid. In Anthropic’s testing on Claude Haiku 4.5 and Sonnet executors they behaved equivalently to a sibling block. The separate-message shape also keeps the reminder clearly distinct from tool output.

**Trade-offs:** The nudge raises the call rate, which can push trivially simple tasks into an unnecessary consult. If your workload mixes simple and complex tasks, consider raising `NUDGE_TURN` to 3 so two-turn tasks complete before the nudge fires, or gate the nudge on a task-complexity signal you already compute. If your system prompt already contains restraint language (“reserve the advisor for genuine uncertainty”), skip the nudge entirely, because the two instructions conflict.

**Timing:** A nudge can trigger a call before the executor has read the problem or gathered context. That call can displace a better-timed one. Before you add the nudge, measure when your executor first calls the advisor. If it already calls reliably, typically starting at turn N, set `NUDGE_TURN` greater than N.

Anthropic’s tests of a nudge at turn 2 had these results:

- Most nudged attempts called the advisor immediately: 74 percent on Sonnet and 98 percent on Claude Haiku 4.5.
- On workloads whose first call normally came at turn 7 or later, the nudge correlated with a 3 to 4 percentage-point drop in task performance.
- On a browse workload with a baseline call rate of 86 percent, the nudge raised advisor use at no cost to task performance.

### Forcing an advisor call

To force an advisor call on a request, set `tool_choice` to `{"type": "tool", "name": "advisor"}`. The API returns a `400 invalid_request_error` in either of these cases:

- The executor is a [model that rejects forced tool use](agents-and-tools-tool-use-implement-tool-use.md#forcing-tool-use).
- The request uses manual [extended thinking](../Guides/build-with-claude-extended-thinking.md) (`thinking: {type: "enabled"}`) rather than [adaptive thinking](../Guides/build-with-claude-thinking-adaptive.md).

If you can’t force a call, prompt for one. For an Opus executor, follow [Increasing advisor calls on Opus executors](#increasing-advisor-calls-on-opus-executors). For other executors, use the [mid-conversation nudge](#mid-conversation-nudge-for-under-calling-executors). A prompt doesn’t guarantee a call, so measure how often your executor makes one.

## Streaming

The advisor sub-inference does not stream. The executor’s stream pauses while the advisor runs; then the full result arrives in a single event.

The `server_tool_use` block with `name: "advisor"` signals that an advisor call is starting. The pause starts when that block closes (`content_block_stop`). During the pause, the stream is quiet except for standard SSE `ping` keepalives emitted roughly every 30 seconds. Short advisor calls might show no pings.

When the advisor call completes, the `advisor_tool_result` arrives fully formed in a single `content_block_start` event (no deltas). Executor output then resumes streaming.

A `message_delta` event follows with the updated `usage.iterations` array reflecting the advisor’s token counts.

## Usage and billing

Advisor calls run as a separate sub-inference billed at the advisor model’s rates. Usage is reported in the `usage.iterations[]` array:

```python
{
  "usage": {
    "input_tokens": 1760,
    "cache_read_input_tokens": 412,
    "cache_creation_input_tokens": 0,
    "output_tokens": 531,
    "iterations": [
      {
        "type": "message",
        "input_tokens": 412,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0,
        "output_tokens": 89
      },
      {
        "type": "advisor_message",
        "model": "claude-opus-5-6",
        "input_tokens": 823,
        "cache_read_input_tokens": 0,
        "cache_creation_input_tokens": 0,
        "output_tokens": 1612
      },
      {
        "type": "message",
        "input_tokens": 1348,
        "cache_read_input_tokens": 412,
        "cache_creation_input_tokens": 0,
        "output_tokens": 442
      }
    ]
  }
}
```



Top-level `usage` fields reflect executor tokens only. Advisor tokens are not rolled into the top-level totals because they are billed at a different rate. Iterations with `type: "advisor_message"` are billed at the advisor model’s rates, and iterations with `type: "message"` are billed at the executor model’s rates.

Every top-level `usage` field is the sum of that field across all executor iterations, including `input_tokens`, `output_tokens`, and `cache_read_input_tokens`. Because each executor iteration re-sends the growing conversation, later iterations’ inputs include earlier iterations’ output, so summed `input_tokens` exceeds the size of any single prompt. Use `usage.iterations` for a full per-iteration breakdown when building cost-tracking logic.

Advisor output is typically 400 to 700 text tokens, or 1,400 to 1,800 tokens total including thinking. The cost savings come from the advisor not generating your full final output. The executor does that at its lower rate.

The top-level `max_tokens` applies to executor output only. It does not bound advisor sub-inference tokens. To cap advisor output directly, set [`max_tokens` on the tool definition](#capping-advisor-output). The advisor’s tokens also do not draw from any [task budget](../Guides/build-with-claude-task-budgets.md) applied to the executor.

[Priority Tier](../Endpoints/service-tiers.md) applies to each model independently. A Priority Tier commitment on the executor model does not extend to the advisor. Advisor calls run at Priority Tier only if your organization also holds a commitment on the advisor model.

## Advisor prompt caching

There are two independent caching layers.

### Executor-side caching

The `advisor_tool_result` block is cacheable like any other content block. A `cache_control` breakpoint placed after it in a later request hits. The executor’s prompt always contains the plaintext advice regardless of whether your client received `text` or `encrypted_content`, so caching behavior is identical for both result variants.

### Advisor-side caching

Set `caching` on the tool definition to enable prompt caching for the advisor’s own transcript across calls within the same conversation:

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
tools = [
    {
        "type": "advisor_20260301",
        "name": "advisor",
        "model": "claude-opus-5-6",
        "caching": {"type": "ephemeral", "ttl": "5m"},
    }
]
```

The advisor’s prompt on the Nth call is the (N-1)th call’s prompt with one more segment appended, so the prefix is stable across calls. With `caching` enabled, each advisor call writes a cache entry, and the next call reads up to that point and pays only for the delta. You’ll see `cache_read_input_tokens` become non-zero on the second and later `advisor_message` iterations.

**When to enable it:** The cache write costs more than the reads save when the advisor is called two or fewer times in each conversation. Caching breaks even at roughly three advisor calls and improves from there. Enable it for long agent loops, and keep it off for short tasks.

**Keep it consistent:** Set `caching` once and leave it for the whole conversation. Toggling it off and on mid-conversation causes cache misses. Each toggle is also an edit to `tools`. That edit can make the next request return a 400 error. [Multi-turn conversations](#multi-turn-conversations) explains when this happens and what to set.



[`clear_thinking`](../Guides/build-with-claude-context-editing.md) with a `keep` value other than `"all"` shifts the advisor’s quoted transcript each turn, causing advisor-side cache misses. This is a cost degradation only. Advice quality is unaffected. When thinking is on without explicit `clear_thinking` configuration, Opus models before Claude Opus 4.5, Sonnet models before Claude Sonnet 4.6, and Haiku models through Claude Haiku 4.5 default to `keep: {type: "thinking_turns", value: 1}`, which triggers this behavior. Claude Opus 4.5 and later Opus models, Claude Sonnet 4.6 and later Sonnet models, Claude Haiku 5.5, and Claude Fable and Claude Mythos models keep all turns by default. Set `keep: "all"` to preserve advisor cache stability.

## Combining with other tools

The advisor tool composes with other server-side and client-side tools. Add them all to the same `tools` array:

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
tools = [
    {
        "type": "web_search_20250305",
        "name": "web_search",
        "max_uses": 5,
    },
    {
        "type": "advisor_20260301",
        "name": "advisor",
        "model": "claude-opus-5-6",
    },
    {
        "name": "run_bash",
        "description": "Run a bash command",
        "input_schema": {
            "type": "object",
            "properties": {"command": {"type": "string"}},
        },
    },
]
```

The executor can search the web, call the advisor, and use your custom tools in the same turn. The advisor’s plan can inform which tools the executor reaches for next.

| Feature | Interaction |
|----|----|
| [Batch processing](../Guides/build-with-claude-batch-processing.md) | Supported. `usage.iterations` is reported per item. |
| [Token counting](../Guides/build-with-claude-token-counting.md) | Returns the executor’s first-iteration input tokens only. For a rough advisor estimate, call `client.beta.messages.count_tokens()` with `model` set to the advisor model and the same messages. |
| [Context editing](../Guides/build-with-claude-context-editing.md) | `clear_tool_uses` is not fully compatible with advisor tool blocks. With `clear_thinking`, see the earlier caching warning. |
| `pause_turn` | A dangling advisor call ends the response with `stop_reason: "pause_turn"` and a `server_tool_use` block with no result when no client `tool_use` block is awaiting your result in the same turn. The advisor runs on resumption. If the executor also called one of your tools in that turn, the response ends with `stop_reason: "tool_use"` instead, and the pending advisor call runs at the start of your next request, after you send the `tool_result` blocks. See [Resuming a paused turn](#resuming-a-paused-turn), [Mixing server tools and client tools in one turn](agents-and-tools-tool-use-server-tools.md#mixing-server-tools-and-client-tools-in-one-turn), and [The server-side loop and pause_turn](agents-and-tools-tool-use-server-tools.md#the-server-side-loop-and-pause-turn). |

## Best practices

### Prompting for coding and agent tasks

The advisor tool ships with a built-in description that nudges the executor to call it near the start of complex tasks and when it hits difficulty. For research tasks, no additional prompting is typically needed.

On coding and agent tasks, the advisor produces higher intelligence at similar cost when it reduces total tool calls and conversation length. Two timings drive this improvement:

1.  An early first advisor call, after a few exploratory reads are in the transcript.
2.  For difficult tasks, a final advisor call after file writes and test outputs are in the transcript.

If your agent exposes other planner-like tools (for example, a todo list tool), prompt the model to call the advisor before those tools so the advisor’s plan funnels into them. The [suggested system prompt](#suggested-system-prompt-for-coding-tasks) reinforces the early-call pattern. Add your own funnel-in sentence pointing at whichever planner tools your agent exposes.

#### Suggested system prompt for coding tasks

Without system-prompt steering, the executor tends to under-call the advisor in some domains, particularly coding tasks. For coding tasks where you want consistent advisor timing and around two to three calls for each task, prepend the following blocks to your executor system prompt before any other sentences that mention the advisor.

Timing guidance:

```
You have access to an `advisor` tool backed by a stronger reviewer model. It takes NO parameters — when you call advisor(), your entire conversation history is automatically forwarded. They see the task, every tool call you've made, every result you've seen.

Call advisor BEFORE substantive work — before writing, before committing to an interpretation, before building on an assumption. If the task requires orientation first (finding files, fetching a source, seeing what's there), do that, then call advisor. Orientation is not substantive work. Writing, editing, and declaring an answer are.

Also call advisor:
- When you believe the task is complete. BEFORE this call, make your deliverable durable: write the file, save the result, commit the change. The advisor call takes time; if the session ends during it, a durable result persists and an unwritten one doesn't.
- When stuck — errors recurring, approach not converging, results that don't fit.
- When considering a change of approach.

On tasks longer than a few steps, call advisor at least once before committing to an approach and once before declaring done. On short reactive tasks where the next action is dictated by tool output you just read, you don't need to keep calling — the advisor adds most of its value on the first call, before the approach crystallizes.
```



How the executor should treat the advice (place directly after the timing block):

```python
Give the advice serious weight. If you follow a step and it fails empirically, or you have primary-source evidence that contradicts a specific claim (the file says X, the paper states Y), adapt. A passing self-test is not evidence the advice is wrong — it's evidence your test doesn't check what the advice is checking.

If you've already retrieved data pointing one way and the advisor points another: don't silently switch. Surface the conflict in one more advisor call — "I found X, you suggest Y, which constraint breaks the tie?" The advisor saw your evidence but may have underweighted it; a reconcile call is cheaper than committing to the wrong branch.
```



#### Alternative system prompt for Haiku on coding workloads

Claude Haiku 4.5 applies the default advisor guidance conservatively. That keeps its call rate appropriately low on research and lookup workloads but gives up quality on coding workloads, where an early advisor consult is reliably worth its cost. On an internal coding benchmark, a close variant of the following block (the read-only carve-out in the Hard rule was added after measurement) raised Haiku pass rates by roughly 7.5 percentage points over the built-in default.

Use this block in place of the earlier timing and advice blocks when your Haiku executor runs predominantly coding or write-task workloads:

```python
Consult a stronger reviewer who sees your full conversation transcript.

No parameters. When you call advisor(), your entire history (task, every tool call and result) is automatically forwarded. The advisor sees exactly what you've done.

Call advisor BEFORE substantive work -- before writing, before committing to an interpretation, before building on an assumption. If the task requires orientation first (finding files, fetching a source, seeing what's there), do that, then call advisor. Orientation is not substantive work. Writing, editing, and declaring an answer are.

Also call advisor:
- When you believe the task is complete. BEFORE this call, make your deliverable durable: write the file, save the result, commit the change. The advisor call takes time; if the session ends during it, a durable result persists and an unwritten one doesn't.
- When stuck -- errors recurring, approach not converging, results that don't fit.
- When considering a change of approach.

On tasks longer than a few steps, call advisor at least once before committing to an approach and once before declaring done. On short reactive tasks where the next action is dictated by tool output you just read, you don't need to keep calling -- the advisor adds most of its value on the first call, before the approach crystallizes.

Give the advice serious weight. If you follow a step and it fails empirically, or you have primary-source evidence that contradicts a specific claim (the file says X, the paper states Y), adapt. A passing self-test is not evidence the advice is wrong -- it's evidence your test doesn't check what the advice is checking.

If you've already retrieved data pointing one way and the advisor points another: don't silently switch. Surface the conflict in one more advisor call -- "I found X, you suggest Y, which constraint breaks the tie?" The advisor saw your evidence but may have underweighted it; a reconcile call is cheaper than committing to the wrong branch.

Call advisor for design, architecture, and risk questions where you won't touch a file. If your response would be analysis or a recommendation with no other tool calls, call advisor first -- that judgment call is exactly where a second opinion is highest-value.

Hard rule: your first write_file, edit_file, or state-changing bash call on a task must be preceded by an advisor call in the same or an earlier turn. Read-only orientation commands (ls, cat, grep, find) are not state-changing. This is a checkpoint, not a difficulty judgment. It applies to one-line edits too.
```



**Caveat:** On an internal browse-comprehension benchmark (n = 1,266), a close variant of this block cost roughly 4 percentage points of accuracy relative to the built-in default. If your workload mixes coding with substantial lookup or retrieval, stay with the [suggested blocks](#suggested-system-prompt-for-coding-tasks), or gate the swap on a workload-type signal you already compute.

#### Increasing advisor calls on Opus executors

Opus executors typically call the advisor at an appropriate rate without additional prompting. If your Opus executor is under-calling on your workload, add the following checkpoint to your system prompt:

```python
Call advisor for design, architecture, and risk questions where you won't touch a file. If your response would be analysis or a recommendation with no other tool calls, call advisor first. That judgment call is exactly where a second opinion is highest-value. (This does not apply to simple factual lookups or arithmetic; those you answer directly.)

Hard rule: your first write_file, edit_file, or state-changing bash call on a task must be preceded by an advisor call in the same or an earlier turn. Read-only orientation commands (ls, cat, grep, find) are not state-changing. This is a checkpoint, not a difficulty judgment. It applies to one-line edits too.
```



**Caveat:** In Anthropic’s testing, a close variant of this block (the read-only carve-out in the Hard rule was added after measurement) raised pass rates on under-calling tasks by roughly 7 to 10 percentage points but caused Opus to over-call on tasks whose first action needs no planning. The net effect was roughly flat on a mixed workload. Only add it if you have observed Opus skipping the advisor on tasks where a consult would have helped. Do not add it as a default.

#### Trimming advisor output length

Advisor output is the advisor’s largest cost driver, and the top-level `max_tokens` does not bound it. The advisor receives both your system prompt and your user messages as quoted context about the executor’s task, so instructions that address the advisor directly are followed much more reliably than third-person descriptions. The most effective placement Anthropic tested is a line in the user message:

```
(Advisor: please keep your guidance under 80 words. I need a focused starting point, not a comprehensive plan.)
```



Your agent framework can prefix this line once and keep it there. The limit is a soft constraint. The advisor can exceed it, so ask for roughly 80 percent of your true ceiling.



In Anthropic’s testing this line also increased how often the executor consults the advisor, but the net effect was still lower total cost (more consults, each shorter).

Pair this approach with the timing guidance in [Suggested system prompt for coding tasks](#suggested-system-prompt-for-coding-tasks) (or the [alternative Haiku block](#alternative-system-prompt-for-haiku-on-coding-workloads) if you swapped it in) for the strongest cost-versus-quality tradeoff. For a hard ceiling rather than a soft request, see [Capping advisor output](#capping-advisor-output).

### Capping advisor output

Set `max_tokens` on the tool definition to cap the advisor’s total output (thinking plus text) for each call:

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
tools = [
    {
        "type": "advisor_20260301",
        "name": "advisor",
        "model": "claude-opus-5-6",
        "max_tokens": 2048,
    }
]
```

The minimum value is 1024. Setting `max_tokens` above the advisor model’s own output cap returns a 400 error. The cap applies to each advisor call independently and is not shared across calls in the same request.

This is not a hard truncation alone. The server also passes the advisor its remaining-token budget, so the advisor shapes its response to fit.

**Recommended starting point:** `max_tokens: 2048`. In Anthropic’s testing on a hard reasoning benchmark (n = 40 for each configuration), this reduced mean advisor output by roughly 7x compared with leaving the cap unset, with near-zero truncation and no detectable quality degradation. The minimum value of 1024 reduced output roughly 10x but truncated around 10 percent of calls. Accuracy differences across all configurations were within noise at this sample size. Validate on your own workload.

| `max_tokens` | Mean advisor output tokens | Calls truncated |
|--------------|----------------------------|-----------------|
| unset        | ~4,200 to 5,900            | n/a             |
| 2048         | ~630 to 840                | ~0%             |
| 1024         | ~370 to 480                | ~10%            |

Hard reasoning tasks elicit substantially longer advisor output than the [typical 1,400 to 1,800 tokens](#usage-and-billing) quoted earlier for lighter workloads. Use this table to size the savings ratio, not as a universal baseline for advisor output.

When the advisor does hit the cap, the result block carries `stop_reason: "max_tokens"` on both [result variants](#result-variants), whichever advisor model you use. Use `stop_reason` to detect truncated advice and decide whether to raise the cap or let the executor proceed with partial guidance. The API also appends `[Advisor output truncated at max_tokens=2048.]` (naming your cap) to the advice text, so the executor receives the truncation notice in its own context; with a plaintext `advisor_result` advisor that marker is visible to your client as well. Both signals appear only when you set `max_tokens` on the tool definition.

```python
{
  "type": "advisor_tool_result",
  "tool_use_id": "srvtoolu_abc123",
  "content": {
    "type": "advisor_redacted_result",
    "encrypted_content": "EqQBCkYIBRgCIiQ3YTAwMjY1Mi1mZjM5LTQ1NGUtODgxNC1kNjNjNTk1ZWI3Y...",
    "stop_reason": "max_tokens"
  }
}
```



Check `output_tokens` on the corresponding `advisor_message` entry in `usage.iterations` to see how close each call came to its cap.

Compared with the [prompt-based approach](#trimming-advisor-output-length), `max_tokens` is a hard ceiling rather than a soft request. Use `max_tokens` when you need a guaranteed bound for cost or latency. Use the prompt-based approach (or both together) when you want to bias toward brevity without risking a mid-thought cut.

### Pairing with effort settings

Lower [effort](../Guides/build-with-claude-effort.md) can make the executor [call the advisor less often](../../20-Models/about-claude-models-optimizing-for-cost-and-intelligence.md#advisor-strategy-escalate-hard-decisions). Compare effort levels on your own models and workload, with and without the advisor.

### Cost control

- For conversation-level budgets, count advisor calls client-side. When you reach your cap, remove the advisor tool from `tools`. You do not need to strip `advisor_tool_result` blocks from your message history. If you send earlier thinking blocks back, removing the tool can return a 400 error. To avoid it, set `prefix_mismatch_behavior` to `"drop_block"`, as [Multi-turn conversations](#multi-turn-conversations) explains.
- Enable `caching` only for conversations where you expect three or more advisor calls.

## Model compatibility

The executor model (the top-level `model` field) and the advisor model (the `model` field inside the tool definition) must form a valid pair. Otherwise, the API returns a `400 invalid_request_error` that names the pair.

In general, the advisor must be at least as capable as both the executor and Claude Sonnet 4.6. Look up your executor model to see exactly which advisors it accepts:

Differs by model

Featured models

Claude Fable 5.2

Claude Opus 5.6

Claude Sonnet 5.6

Claude Haiku 5.5

Additional models

Claude Fable 5.1

Claude Fable 5

Claude Opus 5.5

Claude Opus 5

Claude Opus 4.8

Claude Opus 4.7

Claude Opus 4.6

Claude Sonnet 5.5

Claude Sonnet 5

Claude Sonnet 4.6

Claude Haiku 4.5

Claude Fable 5.2

[Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) & [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md)For demanding reasoning and long-horizon agentic work

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)

[Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md)For long-running agentic coding and knowledge work

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)

[Claude Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md)The best combination of speed and intelligence

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)
- [Claude Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md) (`claude-sonnet-5-6`)

[Claude Haiku 5.5](../../20-Models/models-haiku-5-5-overview.md)For high-volume, latency-sensitive tasks such as classification, extraction, and routing

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)
- [Claude Opus 4.8](../../20-Models/models-opus-4-8-overview.md) (`claude-opus-4-8`)
- [Claude Opus 4.7](../../20-Models/models-opus-4-7-overview.md) (`claude-opus-4-7`)
- [Claude Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md) (`claude-sonnet-5-6`)
- [Claude Sonnet 5.5](../../20-Models/models-sonnet-5-5-overview.md) (`claude-sonnet-5-5`)
- [Claude Sonnet 5](../../20-Models/models-sonnet-5-overview.md) (`claude-sonnet-5`)
- [Claude Haiku 5.5](../../20-Models/models-haiku-5-5-overview.md) (`claude-haiku-5-5`)

[Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) & [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)

[Claude Fable 5](../../20-Models/models-fable-5-overview.md) & [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)

[Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)

[Claude Opus 5](../../20-Models/models-opus-5-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)

[Claude Opus 4.8](../../20-Models/models-opus-4-8-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)
- [Claude Opus 4.8](../../20-Models/models-opus-4-8-overview.md) (`claude-opus-4-8`)
- [Claude Opus 4.7](../../20-Models/models-opus-4-7-overview.md) (`claude-opus-4-7`)
- [Claude Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md) (`claude-sonnet-5-6`)
- [Claude Sonnet 5.5](../../20-Models/models-sonnet-5-5-overview.md) (`claude-sonnet-5-5`)

[Claude Opus 4.7](../../20-Models/models-opus-4-7-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)
- [Claude Opus 4.8](../../20-Models/models-opus-4-8-overview.md) (`claude-opus-4-8`)
- [Claude Opus 4.7](../../20-Models/models-opus-4-7-overview.md) (`claude-opus-4-7`)
- [Claude Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md) (`claude-sonnet-5-6`)
- [Claude Sonnet 5.5](../../20-Models/models-sonnet-5-5-overview.md) (`claude-sonnet-5-5`)

[Claude Opus 4.6](../../20-Models/models-opus-4-6-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)
- [Claude Opus 4.8](../../20-Models/models-opus-4-8-overview.md) (`claude-opus-4-8`)
- [Claude Opus 4.7](../../20-Models/models-opus-4-7-overview.md) (`claude-opus-4-7`)
- [Claude Opus 4.6](../../20-Models/models-opus-4-6-overview.md) (`claude-opus-4-6`)
- [Claude Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md) (`claude-sonnet-5-6`)
- [Claude Sonnet 5.5](../../20-Models/models-sonnet-5-5-overview.md) (`claude-sonnet-5-5`)
- [Claude Sonnet 5](../../20-Models/models-sonnet-5-overview.md) (`claude-sonnet-5`)
- [Claude Haiku 5.5](../../20-Models/models-haiku-5-5-overview.md) (`claude-haiku-5-5`)

[Claude Sonnet 5.5](../../20-Models/models-sonnet-5-5-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)
- [Claude Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md) (`claude-sonnet-5-6`)
- [Claude Sonnet 5.5](../../20-Models/models-sonnet-5-5-overview.md) (`claude-sonnet-5-5`)

[Claude Sonnet 5](../../20-Models/models-sonnet-5-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)
- [Claude Opus 4.8](../../20-Models/models-opus-4-8-overview.md) (`claude-opus-4-8`)
- [Claude Opus 4.7](../../20-Models/models-opus-4-7-overview.md) (`claude-opus-4-7`)
- [Claude Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md) (`claude-sonnet-5-6`)
- [Claude Sonnet 5.5](../../20-Models/models-sonnet-5-5-overview.md) (`claude-sonnet-5-5`)
- [Claude Sonnet 5](../../20-Models/models-sonnet-5-overview.md) (`claude-sonnet-5`)
- [Claude Haiku 5.5](../../20-Models/models-haiku-5-5-overview.md) (`claude-haiku-5-5`)

[Claude Sonnet 4.6](../../20-Models/models-sonnet-4-6-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)
- [Claude Opus 4.8](../../20-Models/models-opus-4-8-overview.md) (`claude-opus-4-8`)
- [Claude Opus 4.7](../../20-Models/models-opus-4-7-overview.md) (`claude-opus-4-7`)
- [Claude Opus 4.6](../../20-Models/models-opus-4-6-overview.md) (`claude-opus-4-6`)
- [Claude Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md) (`claude-sonnet-5-6`)
- [Claude Sonnet 5.5](../../20-Models/models-sonnet-5-5-overview.md) (`claude-sonnet-5-5`)
- [Claude Sonnet 5](../../20-Models/models-sonnet-5-overview.md) (`claude-sonnet-5`)
- [Claude Sonnet 4.6](../../20-Models/models-sonnet-4-6-overview.md) (`claude-sonnet-4-6`)
- [Claude Haiku 5.5](../../20-Models/models-haiku-5-5-overview.md) (`claude-haiku-5-5`)

[Claude Haiku 4.5](../../20-Models/models-haiku-4-5-overview.md)

**Supported advisor models**

- [Claude Mythos 5.2](../../20-Models/models-mythos-5-2-overview.md) (`claude-mythos-5-2`)
- [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) (`claude-fable-5-2`)
- [Claude Mythos 5.1](../../20-Models/models-mythos-5-1-overview.md) (`claude-mythos-5-1`)
- [Claude Fable 5.1](../../20-Models/models-fable-5-1-overview.md) (`claude-fable-5-1`)
- [Claude Mythos 5](../../20-Models/models-mythos-5-overview.md) (`claude-mythos-5`)
- [Claude Fable 5](../../20-Models/models-fable-5-overview.md) (`claude-fable-5`)
- [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) (`claude-opus-5-6`)
- [Claude Opus 5.5](../../20-Models/models-opus-5-5-overview.md) (`claude-opus-5-5`)
- [Claude Opus 5](../../20-Models/models-opus-5-overview.md) (`claude-opus-5`)
- [Claude Opus 4.8](../../20-Models/models-opus-4-8-overview.md) (`claude-opus-4-8`)
- [Claude Opus 4.7](../../20-Models/models-opus-4-7-overview.md) (`claude-opus-4-7`)
- [Claude Opus 4.6](../../20-Models/models-opus-4-6-overview.md) (`claude-opus-4-6`)
- [Claude Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md) (`claude-sonnet-5-6`)
- [Claude Sonnet 5.5](../../20-Models/models-sonnet-5-5-overview.md) (`claude-sonnet-5-5`)
- [Claude Sonnet 5](../../20-Models/models-sonnet-5-overview.md) (`claude-sonnet-5`)
- [Claude Sonnet 4.6](../../20-Models/models-sonnet-4-6-overview.md) (`claude-sonnet-4-6`)
- [Claude Haiku 5.5](../../20-Models/models-haiku-5-5-overview.md) (`claude-haiku-5-5`)

### Advisor data retention requirements

[Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements), such as Claude Opus 5.6, require 30-day data retention unless your organization qualifies to use them with zero data retention. This requirement also applies when a Covered Model is the advisor. If your organization or workspace doesn’t meet it, the request fails. For the error and your options, see [Data retention required](../Endpoints/errors.md#data-retention-required).

If you can’t meet the requirement for Claude Opus 5.6, use Claude Opus 5.5. It isn’t a Covered Model, and it can advise the same executors.

### Platform availability

The advisor tool is available in beta on the Claude API, on [Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md), and on [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md).

## Advisor on Claude Managed Agents

[Claude Managed Agents](../Other/managed-agents-overview.md) sessions support an advisor as well, configured as part of the agent rather than as a tool definition: set `"advisor": {"type": "enabled", "model": ...}` in the agent’s `multiagent` block, and the session’s primary thread can consult that model mid-turn. The setting takes no `max_uses`, `max_tokens`, or `caching` options, and advice is delivered as thread events on the session’s event stream rather than as `advisor_tool_result` blocks in the response. See [Give the session an advisor](../Other/managed-agents-multiagent-orchestration.md#give-the-session-an-advisor).

## Next steps



[Memory tool](agents-and-tools-tool-use-memory-tool.md)

Store and retrieve information across conversations with a client-side memory directory.



[Server tools](agents-and-tools-tool-use-server-tools.md)

Work with tools that Anthropic runs: `server_tool_use` blocks, `pause_turn` continuation, and domain filtering.



[Tool reference](agents-and-tools-tool-use-tool-reference.md)

Directory of Anthropic-provided tools and reference for optional tool definition properties.



[Effort](../Guides/build-with-claude-effort.md)

Control how many tokens Claude uses when responding with the `effort` parameter, trading off between response thoroughness and token efficiency.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

APIs  
- Messages APIRequires `advisor-tool-2026-03-01`
- Managed Agents

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5, Mythos Preview
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

Claude Platform on AWS

Status  
Beta

APIs  
- Messages APIRequires `advisor-tool-2026-03-01`
- Managed Agents

Latest models  
- Claude Fable 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`advisor-tool-2026-03-01`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.6
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Opus 4.6
- Claude Sonnet 5.5, Sonnet 5, Sonnet 4.6
- Claude Haiku 4.5

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages` with `advisor` tool

Zero data retention  
EligibleRestrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)Advisor model output is returned in the API response; nothing is stored server-side after the response.

HIPAA  
Not eligible

[PreviousCode execution tool](agents-and-tools-tool-use-code-execution-tool.md)[NextTool search tool](agents-and-tools-tool-use-tool-search-tool.md)
