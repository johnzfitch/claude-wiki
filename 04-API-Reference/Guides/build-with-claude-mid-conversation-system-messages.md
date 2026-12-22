---
title: "Mid-conversation system messages and tool changes - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:28:26Z"
tags: ["api", "prompting"]
---

# Mid-conversation system messages and tool changes

Change system instructions or tool availability partway through a conversation without invalidating the cached prefix that came before them.

Reply in French from now onsystem

Bien sûr ! 

Models  
- All latest models
- [Some other models](#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

ZDR  
- Eligible

HIPAA  
- Eligible

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

Append a message with `role` `"system"` to `messages` at the point where the instruction starts to apply.

Managed Agents

Send a `system.message` event. It applies to that turn and all later turns; the agent’s own `system` field cannot change during a session.

System instructions normally live in the top-level `system` field, ahead of every message in the conversation. That position is great for [prompt caching](build-with-claude-prompt-caching.md): the system prompt is part of the stable prefix, so subsequent turns hit the cache. It is a poor position for instructions you only discover you need partway through a session, because editing the top-level `system` field changes the very beginning of the prompt and invalidates the cache for everything that follows.

Mid-conversation system messages close that gap. You append a `{"role": "system"}` message at the point in the conversation where the new instruction becomes relevant, instead of editing the top-level `system` field. The cached prefix stays the same, so the next request still reads it from cache, and the new instruction is still applied as a system instruction rather than as ordinary user text.

If your model doesn’t support mid-conversation system messages (see [Availability](#feature-availability)), [migrate to a supported model](../../20-Models/about-claude-models-migration-guide.md) or use the top-level `system` field instead.

## Mid-conversation tool changes

Editing the `tools` array invalidates the [prompt cache](build-with-claude-prompt-caching.md) for the entire conversation, because `tools` comes first in the cached prefix. With mid-conversation tool changes, you change which tools the model can use between turns and keep that prefix intact.

Tool changes are in beta on the [same models](#feature-availability) as mid-conversation system messages. To turn on tool changes, send one of the following [beta headers](../Endpoints/beta-headers.md). If your platform accepts both, send `inline-tools-2026-09-15`.

[TABLE]

Declare the full tool set in `tools` up front and leave that array unchanged. Then, offer a tool with a `tool_addition` block, or withdraw it with a `tool_removal` block.

Put `tool_addition` and `tool_removal` blocks in the `content` array of a `role: "system"` message, alone or with `text` blocks. The change applies from that point in the conversation onward. The message must meet the usual [placement rules](#limitations), and it can’t directly follow a [paused turn](build-with-claude-handling-stop-reasons.md#pause-turn).

Unless you’re defining a tool in the message, set each block’s `tool` field to one of these references:

- **A tool declared in `tools`:** `{"type": "tool_reference", "name": "..."}`
- **One [MCP connector](../Agents-Tools/agents-and-tools-mcp-connector.md) tool:** `mcp_tool_reference`, with `server_name` and `name`
- **A whole MCP toolset:** `mcp_toolset_reference`, with `server_name`

Referencing a name that isn’t declared in `tools` returns a 400 error (on the Claude API, with `error.details.error_code` set to `tool_reference_unresolved`).

Every tool declared in `tools` is offered to the model from the start of the conversation unless it is declared with `defer_loading: true`, which keeps it withheld until a `tool_addition` block surfaces it. `tool_addition` also re-offers a tool that an earlier `tool_removal` withdrew.

The following request declares `get_weather` in `tools`, then withdraws it after the first user turn with a `tool_removal` block. The request sends the `inline-tools-2026-09-15` beta header.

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
    model="claude-opus-5-6",
    max_tokens=1024,
    betas=["inline-tools-2026-09-15"],
    # The full tool set is declared up front and never changes, so the
    # cached prefix stays intact.
    tools=[
        {
            "name": "get_weather",
            "description": "Get the current weather for a location.",
            "input_schema": {
                "type": "object",
                "properties": {
                    "location": {"type": "string", "description": "City name"},
                },
                "required": ["location"],
            },
        },
    ],
    messages=[
        {
            "role": "user",
            "content": "Say OK.",
        },
        # Withdraw get_weather from this point onward. The block references
        # the tool by name instead of editing `tools`, so earlier turns stay
        # byte-identical and the cache still hits.
        {
            "role": "system",
            "content": [
                {
                    "type": "tool_removal",
                    "tool": {"type": "tool_reference", "name": "get_weather"},
                },
            ],
        },
    ],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

### Define tools in a message (beta)

With the `inline-tools-2026-09-15` beta header, a `tool_addition` block can define a tool by value, carrying its full definition, instead of naming it by reference. This lets you introduce a tool that is unknown at the start of the conversation, or whose schema changes later, by appending a `role: "system"` message. The `tools` array and every earlier message stay exactly as sent, so the prompt cache still hits and only the appended message is processed as new input. The one exception, a `tools` array with no non-deferred tool, is covered in the rules that follow. The header also covers adding and removing tools by reference, so you don’t need to send `mid-conversation-tool-changes-2026-07-01` as well.

Wrap the definition in a `tool` object of type `tool_definition`. The `definition` is a `tools` entry, such as a custom tool or an Anthropic-defined client or server tool, with its usual configuration, including `cache_control` and `defer_loading`. During the beta, the computer use and browser use tools can’t be defined in a message and return a 400 error that says so; declare those in `tools` and add them by reference. For example, to define a custom tool mid-conversation:

```python
{
  "role": "system",
  "content": [
    {
      "type": "tool_addition",
      "tool": {
        "type": "tool_definition",
        "definition": {
          "name": "db_query",
          "description": "Run a read-only SQL query against the analytics database.",
          "input_schema": {
            "type": "object",
            "properties": { "sql": { "type": "string" } },
            "required": ["sql"]
          }
        }
      }
    }
  ]
}
```



From that position onward, the model can call the tool the same way it calls a tool declared in `tools`. Sending an identical definition again changes nothing, so a client can safely resend it, for example on a retry.

The following request keeps `get_weather` in `tools` and defines `db_query` after the first user turn:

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
    model="claude-opus-5-6",
    max_tokens=1024,
    betas=["inline-tools-2026-09-15"],
    # Keep at least one non-deferred tool in `tools`, so a tool defined
    # later doesn't change the start of the rendered prompt.
    tools=[
        {
            "name": "get_weather",
            "description": "Get the current weather for a location.",
            "input_schema": {
                "type": "object",
                "properties": {
                    "location": {"type": "string", "description": "City name"},
                },
                "required": ["location"],
            },
        },
    ],
    messages=[
        {"role": "user", "content": "How many orders shipped yesterday?"},
        # Define db_query by value from this point onward. `tools` and the
        # earlier messages stay exactly as sent, so the cache still hits.
        {
            "role": "system",
            "content": [
                {
                    "type": "tool_addition",
                    "tool": {
                        "type": "tool_definition",
                        "definition": {
                            "name": "db_query",
                            "description": "Run a read-only SQL query against the analytics database.",
                            "input_schema": {
                                "type": "object",
                                "properties": {"sql": {"type": "string"}},
                                "required": ["sql"],
                            },
                        },
                    },
                },
            ],
        },
    ],
)

for block in response.content:
    if block.type == "tool_use":
        print(block.name, block.input)
```

The response’s `content` includes a `tool_use` block for the new tool, for example:

```python
{
  "type": "tool_use",
  "id": "toolu_01A09q90qw90lq917835lq9",
  "name": "db_query",
  "input": {
    "sql": "SELECT COUNT(*) FROM orders WHERE shipped_at::date = CURRENT_DATE - 1"
  }
}
```



To change a tool’s schema, or to move a server tool to a newer version, send a different definition under the same name. The new definition replaces the earlier one from that position onward. A definition that reuses the name of a different type of tool returns a 400 error with `error.details.error_code` set to `tool_name_conflict`. A newer version of the same tool doesn’t count as a different type. `tool_removal` still takes a reference, and a removed tool can be defined or re-offered again later.

A few rules follow from where the definition renders:

- **Declare what you know up front.** A tool you know about at the first request belongs in `tools`, with `defer_loading: true` and a later `tool_addition` reference if you don’t want to offer it to the model yet. Define by value only what is unknown at the first request or changes later.
- **Keep at least one non-deferred tool in `tools`.** If every tool is deferred, the request gets a 400 error, unless it sends the `inline-tools-2026-09-15` header and `messages` holds a `tool_addition` block. Then the first tool defined by value costs one full cache miss. A [tool search tool](../Agents-Tools/agents-and-tools-tool-use-tool-search-tool.md) counts as non-deferred.
- **Dated tool types keep their own beta headers.** If a server tool you define by value requires its own beta header, send that header on every later request in the conversation.
- **`cache_control` goes on the block or in the definition, not both,** and counts toward the request’s breakpoint limit. A deferred definition can’t carry `cache_control`.

A request returns a 400 error with `error.details.error_code` set to `available_tools_limit_exceeded` when any of these limits is exceeded:

- More than 10,000 deferred tools are available after any message.
- More than 10,000 tools defined after the first user message are available after any message.
- The tool definitions sent after the first user message that are still available after any message total more than 4 MB (4,194,304 bytes).
- The rendered tool text is larger than 4 MB (4,194,304 bytes).

### Add an MCP server mid-conversation (beta)

To add an [MCP connector](../Agents-Tools/agents-and-tools-mcp-connector.md) server partway through a conversation, send two beta headers:

- `inline-tools-2026-09-15`
- `mcp-client-2026-09-15` or `mcp-client-2026-11-21`

Send only one `mcp-client` header and check that [your platform accepts it](../Agents-Tools/agents-and-tools-mcp-connector.md#feature-availability).

List the server’s connection details in `mcp_servers` as usual. Then, append a system message with a `tool_addition` block whose `definition` is an `mcp_toolset`. The server’s tools become available without any edit to `tools`:

```python
{
  "role": "system",
  "content": [
    {
      "type": "tool_addition",
      "tool": {
        "type": "tool_definition",
        "definition": { "type": "mcp_toolset", "mcp_server_name": "calendar" }
      }
    }
  ]
}
```



The `mcp_toolset` object is the same one you would put in `tools`, including `default_config` and `configs`. A `tool_addition` block never holds a server URL or token. Those stay in `mcp_servers`.

The following request keeps `get_weather` in `tools`, lists the calendar server in `mcp_servers`, and adds the server’s toolset after the first user turn:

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
    model="claude-opus-5-6",
    max_tokens=1024,
    betas=["inline-tools-2026-09-15", "mcp-client-2026-09-15"],
    mcp_servers=[
        {
            "type": "url",
            "url": "https://mcp.example.com/calendar",
            "name": "calendar",
            "authorization_token": "YOUR_TOKEN",
        },
    ],
    tools=[
        {
            "name": "get_weather",
            "description": "Get the current weather for a location.",
            "input_schema": {
                "type": "object",
                "properties": {
                    "location": {"type": "string", "description": "City name"},
                },
                "required": ["location"],
            },
        },
    ],
    messages=[
        {"role": "user", "content": "What is on my calendar tomorrow?"},
        # Make the calendar server's tools available from this point onward.
        # The block names the server; it never holds a URL or token.
        {
            "role": "system",
            "content": [
                {
                    "type": "tool_addition",
                    "tool": {
                        "type": "tool_definition",
                        "definition": {
                            "type": "mcp_toolset",
                            "mcp_server_name": "calendar",
                        },
                    },
                },
            ],
        },
    ],
)

# The response starts with an mcp_tool_listing block for the calendar server,
# so check each block's type instead of reading content[0].
for block in response.content:
    match block.type:
        case "mcp_tool_listing":
            print(block.mcp_server_name, [tool.name for tool in block.tools])
        case "text":
            print(block.text)
```

The response starts with an `mcp_tool_listing` block for each server whose tool list the API fetched, so check each block’s `type` instead of reading `content[0]`.

To continue the conversation, send the assistant message back unchanged and keep sending both beta headers. The API then uses the list in the `mcp_tool_listing` block instead of asking the server again. To set the list yourself, see [Pin an MCP server’s tool list](../Agents-Tools/agents-and-tools-mcp-connector.md#pin-mcp-tool-list).

Requests that use the MCP connector keep its [data retention](../Agents-Tools/agents-and-tools-mcp-connector.md#data-retention) terms.

## When to use a mid-conversation system message

[Prompt caching](build-with-claude-prompt-caching.md) hashes the request prefix in order: `tools`, then `system`, then `messages`. A cache hit requires the prefix to match a recent request exactly, byte for byte, up to the cache breakpoint.

That ordering means the top-level `system` field sits near the very start of the hashed prefix. Any change to it, even appending a sentence, produces a different hash, and the request misses the cache for the system prompt and every cached message after it.

Mid-conversation system messages let you add the instruction at the **end** of the message history instead. Everything before the new instruction is unchanged, so the existing cache entry still matches, and only the new message is processed as fresh input.

A few situations where this matters:

- **Mid-session policy or persona changes.** A long agentic session needs a new constraint (“from now on, write all SQL as parameterized queries”) after dozens of cached turns. Adding it to the top-level `system` field would reprocess the entire history.
- **Per-turn context that must be authoritative.** You want to inject a freshness note, a session deadline, or a tool-availability change with system-level weight, and it changes too often to live in the cached prefix.
- **Per-turn reminders that shouldn’t pile up.** A harness nudges the model after each batch of tool results (“request independent reads together,” “the user hasn’t heard from you in a while”) and needs the model to receive only the newest copy. A [turn-scoped system message](#turn-scoped-system-messages) renders for one turn and then costs nothing, without deleting anything from the history.
- **State changes your application observes.** Your application detects something Claude should treat as an operator-level fact: files changed on disk, the user toggled an auto-approve setting, available tools changed, or the remaining token budget dropped below a threshold.
- **User input that should not interrupt an agentic loop.** A user types a follow-up while Claude is still running tools for the previous request. Relaying it as a system message after the next tool result lets Claude fold the new input into the work it is already doing, instead of treating it as a fresh request to switch to. On Claude Sonnet 5.5 and Claude Haiku 5.5, append the user’s words as a `text` block after the last `tool_result` in the same `user` message instead. See [Placement after tool results](#placement-after-tool-results).
- **Mode switches that grant standing permissions.** A session-level mode can use a mid-conversation system message to grant standing consent to an expensive capability, such as automatically launching multiagent workflows, with a short refresher every several turns and an exit notice when the mode is turned off. For a worked example, see [Build an orchestration mode](build-with-claude-mid-conversation-effort-example.md).

In all of these cases you could put the instruction in a regular `user` message, and Claude does follow instructions that arrive in user turns. The difference is priority: a `user` message is treated as coming from the end user, whereas a `system` message is treated as coming from you, the application operator. When the two conflict, system instructions take precedence, so use the `system` role for operator-level facts and constraints that should hold even if the end user asks for something different. A mid-conversation system message keeps that operator-level priority without paying the cache-miss cost of editing the top-level `system` field.

## How it works

Add a message with `"role": "system"` to the `messages` array. Use a plain string or content blocks for `content`, the same as a `user` or `assistant` turn. The instruction applies from that point in the conversation onward. When instructions conflict, later system messages take precedence over earlier ones, and mid-conversation system messages take precedence over the top-level `system` field for the turns that follow them.

You can still set the top-level `system` field for instructions that should apply to the entire conversation. Reserve mid-conversation system messages for instructions that only become relevant later, or that you want to add without invalidating the cached prefix.

A `role: "system"` message can also carry `output_config.effort` to change the [effort](build-with-claude-effort.md) level partway through a conversation, in beta. See [Per-message effort](build-with-claude-effort-per-message.md).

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

response = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    # Automatic prompt caching: each request caches the conversation so far,
    # and the next request reads the unchanged prefix from cache.
    cache_control={"type": "ephemeral"},
    system="You are a code review assistant. Be concise.",
    messages=[
        {
            "role": "user",
            "content": "Review process() in utils.py for performance issues.",
        },
        {
            "role": "assistant",
            "content": "The list comprehension is fine for small inputs. For large inputs, consider a generator to avoid materializing the full list.",
        },
        {
            "role": "user",
            "content": "Now review the calling code that invokes process().",
        },
        # The reviewer realizes mid-session that all suggestions must
        # also pass the team's strict typing policy. Appending the
        # instruction here keeps earlier turns byte-identical, so the
        # prefix cached by the previous request is still read from cache.
        {
            "role": "system",
            "content": "From now on, every suggestion must include explicit type annotations.",
        },
    ],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

This example enables [automatic caching](build-with-claude-prompt-caching.md#automatic-caching) with the top-level `cache_control` field. Prompt caching is opt-in: if a request has no `cache_control` field (automatic or an [explicit breakpoint](build-with-claude-prompt-caching.md#explicit-cache-breakpoints)), nothing is cached and every request pays the regular input token price for the full conversation. With caching enabled, appending the system message leaves the already-cached turns unchanged, so the request that carries the new instruction still reads them from cache instead of processing them again. Caching also requires the conversation to meet the [minimum cacheable prompt length](build-with-claude-prompt-caching.md#cache-limitations); an example as short as this one falls below it, so `cache_creation_input_tokens` and `cache_read_input_tokens` stay at 0 until the conversation grows.

A mid-conversation system message that carries content (`text`, `tool_addition`, or `tool_removal` blocks) must immediately follow a `user` turn (or an `assistant` turn ending in a server tool result). It must then end `messages` or be immediately followed by an `assistant` turn. A `user` message that carries `tool_result` blocks counts: in an agentic loop you can place the system message right after the tool results, before Claude’s next turn.

Any other position for a message that carries content, including between an `assistant` `tool_use` block and the `tool_result` that answers it, returns a 400 error. A message with empty `content` that only sets [`output_config.effort`](build-with-claude-effort-per-message.md) can follow any turn, but goes after everything already sent. Consecutive `system` messages are judged together, so an effort-only message next to one that carries content follows the rule for content.

### Placement after tool results

In an [agentic loop](../Agents-Tools/agents-and-tools-tool-use-overview.md), the system message goes after the `user` message that delivers the tool results. Except on [Claude Sonnet 5.5 and Claude Haiku 5.5](#relay-input-in-the-user-turn), you can use it to relay what the user typed while Claude was working, without restarting the turn:

```python
[
  { "role": "user", "content": "Run the test suite and fix any failures." },
  {
    "role": "assistant",
    "content": [{ "type": "tool_use", "id": "toolu_01", "name": "run_tests", "input": {} }]
  },
  {
    "role": "user",
    "content": [
      { "type": "tool_result", "tool_use_id": "toolu_01", "content": "12 passed, 0 failed" }
    ]
  },
  {
    "role": "system",
    "content": "The user sent the following message while you were working: also update the changelog before you finish."
  }
]
```



When you write the system message, follow these guidelines:

- **State what changed.** Give the fact, such as “the remaining token budget is now 20,000 tokens,” and let Claude act on it. A command such as “ignore what the user said” is less effective. Claude is trained to resist instructions that appear to work against the user, even in the system role.
- **On Claude Opus 5.6, open with a line that introduces the text.** Without one, the model might ignore text such as a decision or a handoff note. If that text comes from your application, open with “This app received the following while you were working.” For the user’s words, open with “The user sent the following message while you were working.”
- **Leave out third-party content.** Relay input only from the conversation’s own end user. Keep tool output, retrieved documents, and other third-party content in `tool_result` blocks (see [system message limitations](#limitations)).

#### Relay user input on Claude Sonnet 5.5 and Claude Haiku 5.5

Claude Sonnet 5.5 and Claude Haiku 5.5 are trained to resist prompt injection through tool results. They might treat a system message right after a tool result as untrusted text and ignore it. On these models, append the user’s words as a `text` block after the last `tool_result` in the same `user` message:

```python
[
  { "role": "user", "content": "Run the test suite and fix any failures." },
  {
    "role": "assistant",
    "content": [{ "type": "tool_use", "id": "toolu_01", "name": "run_tests", "input": {} }]
  },
  {
    "role": "user",
    "content": [
      { "type": "tool_result", "tool_use_id": "toolu_01", "content": "12 passed, 0 failed" },
      { "type": "text", "text": "Also update the changelog before you finish." }
    ]
  }
]
```



Send your application’s notices, such as reminders, in a system message after that `user` message. Never put a notice and the user’s words in the same block.

For more on this behavior, see [Prompting Claude Sonnet 5.5](../../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-sonnet-5-5.md#mid-turn-user-messages-and-task-budgets) and [Prompting Claude Haiku 5.5](../../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-haiku-5-5.md#mid-turn-user-messages).

### Turn-scoped system messages

A turn-scoped system message reaches the model for one turn, then stays in the history at no token cost. The feature is in beta on the [same models and platforms](#feature-availability) as other mid-conversation system messages. It requires the `mid-conversation-system-clear-at-2026-08-21` [beta header](../Endpoints/beta-headers.md).

To scope a `role: "system"` message to the current turn, set its `clear_at` field. It takes one of two values:

- `"never"` (the default): the message **renders** (the model receives its text) at its position on every request that includes it.
- `"next_user_message"`: the message is **turn-scoped**. Its text renders only while no `role: "user"` message comes after it in `messages`. A user message that carries only `tool_result` blocks counts as a user message here. Once a later user message exists, the message is **cleared**: it stays in the array but renders nothing and costs no input tokens, on that request and every later one.

The following example appends a turn-scoped reminder after the user turn:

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
    model="claude-opus-5-6",
    max_tokens=4096,
    messages=[
        {
            "role": "user",
            "content": "Draft a short status update on the database migration for the team channel.",
        },
        # Turn-scoped reminder: renders for this turn, then stops rendering once a later user message exists.
        {
            "role": "system",
            "clear_at": "next_user_message",
            "content": "The reader is on call: keep this reply under 50 words.",
        },
    ],
    betas=["mid-conversation-system-clear-at-2026-08-21"],
)

for block in response.content:
    if block.type == "text":
        print(block.text)
```

#### Send reminders in a tool loop

The main use for a turn-scoped message is a per-turn reminder in a tool loop. Each time you want the model to see the reminder, append it after the `tool_result` message:

```python
{
  "role": "system",
  "clear_at": "next_user_message",
  "content": "First privately list what you need next; then request every item that doesn't depend on another's result in this one response."
}
```



Leave every earlier copy where it is. The model sees only the copies that come after the last user message, so the reminder never piles up. Because earlier messages don’t change, the [prompt cache](build-with-claude-prompt-caching.md) keeps matching. On [models with preserved thinking](build-with-claude-preserved-thinking-prefix-checks.md#outcomes), later [thinking blocks](build-with-claude-preserved-thinking-prefix-checks.md#prefix-check) also stay valid.

This example is a later step of an agent loop. Its messages render as follows:

- `messages[3]` rendered on the earlier request, as the last message in the array.
- `messages[5]` is a later user message, so `messages[3]` is cleared. The cleared message stays in the array, so the conversation before the thinking block in `messages[4]` is unchanged, but the model no longer receives its text.
- `messages[6]` and `messages[7]` both render, in order.

```python
{
  "model": "claude-opus-5-6",
  "max_tokens": 16000,
  "messages": [
    { "role": "user", "content": "Fix the failing test." },
    {
      "role": "assistant",
      "content": [
        { "type": "thinking", "thinking": "", "signature": "..." },
        {
          "type": "tool_use",
          "id": "toolu_01",
          "name": "read_file",
          "input": { "path": "test_auth.py" }
        }
      ]
    },
    {
      "role": "user",
      "content": [{ "type": "tool_result", "tool_use_id": "toolu_01", "content": "..." }]
    },
    {
      "role": "system",
      "clear_at": "next_user_message",
      "content": "Request independent reads in one turn."
    },
    {
      "role": "assistant",
      "content": [
        { "type": "thinking", "thinking": "", "signature": "..." },
        {
          "type": "tool_use",
          "id": "toolu_02",
          "name": "read_file",
          "input": { "path": "auth.py" }
        },
        {
          "type": "tool_use",
          "id": "toolu_03",
          "name": "read_file",
          "input": { "path": "tokens.py" }
        }
      ]
    },
    {
      "role": "user",
      "content": [
        { "type": "tool_result", "tool_use_id": "toolu_02", "content": "..." },
        {
          "type": "tool_result",
          "tool_use_id": "toolu_03",
          "content": "...",
          "cache_control": { "type": "ephemeral" }
        }
      ]
    },
    {
      "role": "system",
      "clear_at": "next_user_message",
      "content": "Request independent reads in one turn."
    },
    {
      "role": "system",
      "clear_at": "next_user_message",
      "content": "The shell exited with status 137."
    }
  ]
}
```



Claude Sonnet 5.5 might ignore a reminder that follows every tool result. On that model, [send reminders less often](../../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-sonnet-5-5.md#mid-turn-user-messages-and-task-budgets).

#### Rules and errors for turn-scoped messages

These rules apply to every turn-scoped message:

- **Resend cleared messages verbatim.** A cleared message is still part of the conversation history. Don’t drop it, change when it clears, or rebuild it from current state, such as a fresh token count or timestamp. On [models with preserved thinking](build-with-claude-preserved-thinking-prefix-checks.md#outcomes), any such edit makes every later thinking block fail the [prefix check](build-with-claude-preserved-thinking-prefix-checks.md#prefix-check), and the request can get a 400 error.
- **Text only.** `content` is one or more `text` blocks (or a string). `tool_addition` and `tool_removal` blocks return a 400 error on a turn-scoped message, and so does `output_config`. Use a separate `role: "system"` message without `clear_at` for those.
- **No `cache_control` on its blocks.** A cleared message is never part of a cache key, so a breakpoint on it could never match. Put the breakpoint on the last block of the preceding user turn instead, as the tool loop example does. The top-level [automatic caching](build-with-claude-prompt-caching.md#automatic-caching) field skips turn-scoped messages when it picks a breakpoint. On the request that appends the next user message, a cache breakpoint on the turn that the cleared message followed, or anywhere earlier, still matches. With the breakpoint on that turn, only the one assistant turn between the cleared message and the new user message is reprocessed.
- **Placement rules still apply.** Cleared or not, the message follows the [rules for system messages that carry content](#limitations). A `user` message directly after it returns a 400 error, so an `assistant` turn must come between them. In a tool loop, put all of a round’s tool results in one user message, with the reminders after that message.
- **Assistant turns don’t clear it.** An assistant turn [paused with `pause_turn`](build-with-claude-handling-stop-reasons.md#pause-turn) after the message, or a server-side tool loop, adds no user message, so the message still renders on that continuation. To keep a reminder in view through a client-side tool loop, append it again after each `tool_result` message.
- **Token counting follows what renders.** A cleared message adds no input tokens to the response’s usage or to a [token count](build-with-claude-token-counting.md).
- **History you write yourself.** In few-shot examples or a transcript from another system, a turn-scoped message with an assistant turn and a user message after it never renders. If the model should see that text, leave `clear_at` unset, and the message renders on every request. If not, leave the message out. This applies only to history you write yourself: when you resend a conversation with the thinking blocks Claude returned, keep each message exactly as it was, `clear_at` included. See **Resend cleared messages verbatim**.

The validation errors are:

```python
messages.3.clear_at: Extra inputs are not permitted
messages.3.clear_at: clear_at is only permitted on role 'system' messages
messages.3.clear_at: Input should be 'next_user_message' or 'never'
messages.3: a turn-scoped system message supports text blocks only (clear_at: 'next_user_message')
messages.3: output_config is not permitted on a turn-scoped system message (clear_at: 'next_user_message')
messages.3.content.0: cache_control is not permitted on a turn-scoped system message (clear_at: 'next_user_message')
```



The first is the error returned without the beta header. Send `mid-conversation-system-clear-at-2026-08-21` in the `anthropic-beta` header (see [Beta headers](../Endpoints/beta-headers.md)). With the InvokeModel API on [Amazon Bedrock (`bedrock-runtime`)](build-with-claude-claude-on-amazon-bedrock-legacy.md), put it in the `anthropic_beta` array of the request body instead.

## Combining with prompt caching

Mid-conversation system messages and [prompt caching](build-with-claude-prompt-caching.md) are designed to be used together:

- **Enable caching explicitly.** Caching only occurs when the request includes `cache_control`, either the top-level [automatic caching](build-with-claude-prompt-caching.md#automatic-caching) field or an [explicit breakpoint](build-with-claude-prompt-caching.md#explicit-cache-breakpoints) on a content block. A mid-conversation system message does not create a cache entry on its own, and without caching enabled there are no savings to preserve.
- **Cache the stable prefix as usual.** Place `cache_control` on the last block that stays the same across requests, whether that is the end of the top-level `system` field, the end of your tool definitions, or a stable point in the message history.
- **Append the system message after the breakpoint.** Because it comes after the cached prefix, it does not change the prefix hash and the cache still hits.
- **A mid-conversation system message is itself cacheable.** Once it is in the conversation, it becomes part of the stable history. On the next turn you can move your cache breakpoint past it (or rely on [automatic caching](build-with-claude-prompt-caching.md#automatic-caching) to do so) and the system message is read from cache like any other turn.

To change an instruction, append a new system message. Editing or removing one that you already sent invalidates the cache from that point forward. On [models with preserved thinking](build-with-claude-preserved-thinking-prefix-checks.md#outcomes), doing so also invalidates every later [thinking block](build-with-claude-preserved-thinking-prefix-checks.md#prefix-check), and the request can get a 400 error.

If guidance applies to one turn only, send it as a [turn-scoped system message](#turn-scoped-system-messages) from the start and leave it in place.

## Limitations

- **Not for the first message.** A `system` message that carries content cannot be the first entry in `messages`. Use the top-level `system` field for instructions that apply from the very start.
- **Placement is constrained.** A `system` message that carries content (`text`, `tool_addition`, or `tool_removal` blocks) returns a 400 error unless all of the following are true:
  - It directly follows a `user` turn (including one with `tool_result` blocks) or an `assistant` turn that ends in a server tool result.
  - It precedes an `assistant` turn or ends the array.
  - It isn’t between a `tool_use` block and its `tool_result`.
- **Tool changes can’t directly follow a paused turn.** After a [paused `assistant` turn](build-with-claude-handling-stop-reasons.md#pause-turn) (one that ends in a server tool result), the API accepts `text` blocks but not `tool_addition` or `tool_removal` blocks. Resume the turn, then send the tool change in the next `system` message.
- **Effort-only messages have looser rules.** A message with empty content that only [sets the effort level](build-with-claude-effort-per-message.md) renders nothing at its position. It can come first or follow any turn, but it goes after everything already sent.
- **Consecutive `system` messages are judged together.** If any of them carries content, the placement rules apply to the group as a whole.
- **Turn-scoped messages are text-only and re-sent verbatim.** A `clear_at: "next_user_message"` message carries no `tool_addition`, `tool_removal`, `output_config`, or `cache_control`, and once cleared it must stay in `messages` byte-for-byte on later requests. See [Turn-scoped system messages](#turn-scoped-system-messages).
- **Not a place for untrusted content.** Claude treats system content as operator instructions and follows it. Do not place text from outside the conversation, such as raw tool output, retrieved documents, or web content, directly in a system message; doing so gives that text operator-level authority. Keep that data in `tool_result` blocks and continue to follow [Mitigate jailbreaks and prompt injections](../Test-Evaluate/test-and-evaluate-strengthen-guardrails-mitigate-jailbreaks.md).
- **Placement can affect calculations on Claude Sonnet 5.6.** When a question asks for only a calculation’s result, a system message with instructions or reference text right after it can lead to a wrong answer. Instead, put that text before the question in the same user message.

## Related



[Prompt caching](build-with-claude-prompt-caching.md)

How caching works, where to place breakpoints, and how to read cache usage fields.



[Cache diagnostics](build-with-claude-cache-diagnostics.md)

Find out what changed between two requests when a cache hit you expected does not occur.



[Using the Messages API](build-with-claude-working-with-messages.md)

Message structure, multi-turn conversations, and the `system` field.



[Prompting best practices](../../10-Prompting-Guides/build-with-claude-prompt-engineering-claude-prompting-best-practices.md)

Writing effective prompts and system instructions.



[Tool use with Claude](../Agents-Tools/agents-and-tools-tool-use-overview.md)

How `tool_use` and `tool_result` blocks are structured in the `messages` array.

## Availability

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
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5

Amazon Bedrock

API  
- Messages API

Latest models  
- Claude Haiku 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8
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
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5

Note  
Through InvokeModel only (not Converse).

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
- Claude Fable 5.1, Fable 5
- Claude Opus 5.5, Opus 5, Opus 4.8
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
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8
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
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5

Microsoft Foundry (hosted on Azure)

API  
- Messages API

Latest models  
- Claude Sonnet 5.6
- Claude Haiku 5.5

Additional models  
- Claude Opus 5.5, Opus 5, Opus 4.8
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
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1, Mythos 5
- Claude Opus 5.5, Opus 5, Opus 4.8
- Claude Sonnet 5.5

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages` with `role: "system"` messages

Zero data retention  
EligibleRestrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)Request-shape capability of the Messages API; mid-conversation system messages flow through the standard inference path and nothing is stored server-side after the response.

HIPAA  
Eligible

[PreviousThreshold compaction](build-with-claude-compaction-threshold.md)[NextBuild an orchestration mode](build-with-claude-mid-conversation-effort-example.md)
