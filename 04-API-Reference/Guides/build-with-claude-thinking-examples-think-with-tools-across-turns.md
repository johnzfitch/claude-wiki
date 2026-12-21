---
title: "Build an agent that thinks across tool calls - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/examples/think-with-tools-across-turns"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:06Z"
tags: ["agents", "api"]
---

2.  [Thinking](build-with-claude-thinking.md)
3.  [Examples](build-with-claude-thinking-examples.md)

# Build an agent that thinks across tool calls

Build a small inventory agent that reasons between tool calls and keeps its reasoning from one turn to the next.

Feature  
- [Thinking](build-with-claude-thinking.md)

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

ZDR  
- Eligible

HIPAA  
- Eligible

[Availability details](build-with-claude-thinking.md#feature-availability)[Details](build-with-claude-thinking.md#feature-availability)

/claude-api walk me through building an agent that thinks across tool calls, as this page⁠ describes

Follow along with this tutorialFollow along

claude.ai/codeWeb



You build an agent that answers questions about a shop’s stock by looking up records with one tool. Along the way, you see where [thinking](build-with-claude-thinking.md) shows up in a tool loop, what to send back, and what it costs. The records are made up, and the thinking and answer text in each output is an illustration.

## Prerequisites

- The [SDK](../Other/cli-sdks-libraries-overview.md) for your language
- A credential for the Claude API, from [Authentication](../Other/manage-claude-authentication.md)

## Ask a question with a tool available

Define a `get_record` tool and send a question with adaptive thinking. Set `display` to `"summarized"` so that thinking blocks have text to print. The system prompt asks Claude to reflect before it acts.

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

get_record: ToolParam = {
    "name": "get_record",
    "description": "Get a product or supplier record by ID.",
    "input_schema": {
        "type": "object",
        "properties": {"id": {"type": "string"}},
        "required": ["id"],
    },
}

SYSTEM = (
    "After each tool result, reflect on what it shows and "
    "plan your next step before you act."
)

messages: list[MessageParam] = []


def send() -> Message:
    response = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        thinking={"type": "adaptive", "display": "summarized"},
        system=SYSTEM,
        tools=[get_record],
        messages=messages,
    )
    for block in response.content:
        match block.type:
            case "thinking" if block.thinking:
                print(f"[thinking] {block.thinking}")
            case "tool_use":
                print(f"[tool_use] {block.input['id']}")
            case "text":
                print(f"[text] {block.text}")
    return response


def ask(question: str) -> None:
    print(f"> {question}")
    messages.append({"role": "user", "content": question})
    send()


ask("Will product MUG-7 sell out before a reorder lands?")
```

Output



```python
> Will product MUG-7 sell out before a reorder lands?
[thinking] I need the stock and sales for MUG-7 first.
[text] I'll start with the product record.
[tool_use] MUG-7
```

The response ends with a tool call and has no answer. The thinking block comes first, when there’s one. Claude can skip it when the next step is obvious. A note before the call prints as text, or as thinking when it’s a [progress update](build-with-claude-thinking-progress-updates.md).

## Return tool results with the thinking

The program stops at the first call. Add a loop that runs each call and returns the result. Before the result, add the whole response to `messages`, so that its thinking blocks go back unchanged.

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
client = anthropic.Anthropic()

RECORDS = {
    "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2": "lead time: 4 weeks, minimum order: 200 units",
}

get_record: ToolParam = {
    "name": "get_record",
    "description": "Get a product or supplier record by ID.",
    "input_schema": {
        "type": "object",
        "properties": {"id": {"type": "string"}},
        "required": ["id"],
    },
}

SYSTEM = (
    "After each tool result, reflect on what it shows and "
    "plan your next step before you act."
)

messages: list[MessageParam] = []


def send() -> Message:
    response = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        thinking={"type": "adaptive", "display": "summarized"},
        system=SYSTEM,
        tools=[get_record],
        messages=messages,
    )
    for block in response.content:
        match block.type:
            case "thinking" if block.thinking:
                print(f"[thinking] {block.thinking}")
            case "tool_use":
                print(f"[tool_use] {block.input['id']}")
            case "text":
                print(f"[text] {block.text}")
    return response


def ask(question: str) -> None:
    print(f"> {question}")
    messages.append({"role": "user", "content": question})
    while True:
        response = send()
        # Send the response back whole, thinking blocks included
        messages.append({"role": "assistant", "content": response.content})
        if response.stop_reason != "tool_use":
            break
        results: list[ToolResultBlockParam] = [
            {
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": RECORDS.get(str(block.input["id"]), "Not found"),
            }
            for block in response.content
            if block.type == "tool_use"
        ]
        messages.append({"role": "user", "content": results})


ask("Will product MUG-7 sell out before a reorder lands?")
```

Output



```python
> Will product MUG-7 sell out before a reorder lands?
[thinking] I need the stock and sales for MUG-7 first.
[text] I'll start with the product record.
[tool_use] MUG-7
[thinking] 140 units at 45 a week is about 3 weeks. I need the lead time for SUP-2.
[text] Stock covers about 3 weeks. Next, I'll check the supplier.
[tool_use] SUP-2
[thinking] The lead time is 4 weeks, so there's a gap of about 1 week.
[text] Yes. MUG-7 sells out in about 3 weeks, and a reorder takes 4.
```

The three requests are one assistant turn. Claude thinks again after each result, which is [interleaved thinking](build-with-claude-thinking-interleaved.md). If the loop edited or rebuilt the thinking blocks, the API would return a 400 error. [Thinking with tool use](build-with-claude-thinking-reference-tool-use.md) has the rules.

## Ask a follow-up question

The agent answers one question. Ask a second one with the same `messages`. The history already holds the earlier thinking, so nothing else changes.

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
client = anthropic.Anthropic()

RECORDS = {
    "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2": "lead time: 4 weeks, minimum order: 200 units",
}

get_record: ToolParam = {
    "name": "get_record",
    "description": "Get a product or supplier record by ID.",
    "input_schema": {
        "type": "object",
        "properties": {"id": {"type": "string"}},
        "required": ["id"],
    },
}

SYSTEM = (
    "After each tool result, reflect on what it shows and "
    "plan your next step before you act."
)

messages: list[MessageParam] = []


def send() -> Message:
    response = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        thinking={"type": "adaptive", "display": "summarized"},
        system=SYSTEM,
        tools=[get_record],
        messages=messages,
    )
    for block in response.content:
        match block.type:
            case "thinking" if block.thinking:
                print(f"[thinking] {block.thinking}")
            case "tool_use":
                print(f"[tool_use] {block.input['id']}")
            case "text":
                print(f"[text] {block.text}")
    return response


def ask(question: str) -> None:
    print(f"> {question}")
    messages.append({"role": "user", "content": question})
    while True:
        response = send()
        # Send the response back whole, thinking blocks included
        messages.append({"role": "assistant", "content": response.content})
        if response.stop_reason != "tool_use":
            break
        results: list[ToolResultBlockParam] = [
            {
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": RECORDS.get(str(block.input["id"]), "Not found"),
            }
            for block in response.content
            if block.type == "tool_use"
        ]
        messages.append({"role": "user", "content": results})


ask("Will product MUG-7 sell out before a reorder lands?")
ask("How about MUG-9? Can both share one order?")
```

Output



```python
> Will product MUG-7 sell out before a reorder lands?
...
> How about MUG-9? Can both share one order?
[tool_use] MUG-9
[thinking] 300 units at 30 a week is 10 weeks. Both come from SUP-2, with a 200-unit minimum.
[text] MUG-9 has about 10 weeks of stock. Both come from SUP-2, so they can share an order.
```

Claude doesn’t look up the supplier again, because that result is in the history. The first response of this turn has no thinking block, and the loop handles that with no special case. Keep adding to the history and don’t edit it, because [preserved thinking](build-with-claude-preserved-thinking.md) ties each block to what came before it.

## Measure the thinking in each turn

The summaries don’t show what the thinking cost. Add up the output tokens and thinking tokens across the requests of each turn.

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
client = anthropic.Anthropic()

RECORDS = {
    "MUG-7": "stock: 140, weekly sales: 45, supplier: SUP-2",
    "MUG-9": "stock: 300, weekly sales: 30, supplier: SUP-2",
    "SUP-2": "lead time: 4 weeks, minimum order: 200 units",
}

get_record: ToolParam = {
    "name": "get_record",
    "description": "Get a product or supplier record by ID.",
    "input_schema": {
        "type": "object",
        "properties": {"id": {"type": "string"}},
        "required": ["id"],
    },
}

SYSTEM = (
    "After each tool result, reflect on what it shows and "
    "plan your next step before you act."
)

messages: list[MessageParam] = []


def send() -> Message:
    response = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        thinking={"type": "adaptive", "display": "summarized"},
        system=SYSTEM,
        tools=[get_record],
        messages=messages,
    )
    for block in response.content:
        match block.type:
            case "thinking" if block.thinking:
                print(f"[thinking] {block.thinking}")
            case "tool_use":
                print(f"[tool_use] {block.input['id']}")
            case "text":
                print(f"[text] {block.text}")
    return response


def ask(question: str) -> None:
    print(f"> {question}")
    messages.append({"role": "user", "content": question})
    output = thinking = 0
    while True:
        response = send()
        output += response.usage.output_tokens
        if details := response.usage.output_tokens_details:
            thinking += details.thinking_tokens
        # Send the response back whole, thinking blocks included
        messages.append({"role": "assistant", "content": response.content})
        if response.stop_reason != "tool_use":
            break
        results: list[ToolResultBlockParam] = [
            {
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": RECORDS.get(str(block.input["id"]), "Not found"),
            }
            for block in response.content
            if block.type == "tool_use"
        ]
        messages.append({"role": "user", "content": results})
    print(f"Turn: {output} output tokens, {thinking} for thinking")


ask("Will product MUG-7 sell out before a reorder lands?")
ask("How about MUG-9? Can both share one order?")
```

Output



```python
> Will product MUG-7 sell out before a reorder lands?
...
Turn: 595 output tokens, 99 for thinking
> How about MUG-9? Can both share one order?
...
Turn: 733 output tokens, 148 for thinking
```

These counts come from one run on Claude Opus 5.5. Thinking is part of the output total, and it returns as input on later requests. To change how much Claude thinks, adjust [effort](build-with-claude-effort.md) and compare the counts.

## What you built

The loop has the three habits that every agent with thinking needs: read blocks by type, send each response back whole, and only add to the history. Before production, handle the other [stop reasons](build-with-claude-handling-stop-reasons.md), such as `max_tokens`, and limit the number of requests in a turn. The [tool runner](../Agents-Tools/agents-and-tools-tool-use-tool-runner.md) runs the same loop for you.

[PreviousStream summaries](build-with-claude-thinking-examples-streaming-thinking-summaries.md)[NextRemind a quiet agent](build-with-claude-thinking-examples-reminding-a-quiet-agent-to-send-progress-updates.md)
