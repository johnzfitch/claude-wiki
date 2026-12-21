---
title: "Reminding a quiet agent to send progress updates - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/examples/reminding-a-quiet-agent-to-send-progress-updates"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:20Z"
tags: ["agents", "api"]
---

2.  [Thinking](build-with-claude-thinking.md)
3.  [Examples](build-with-claude-thinking-examples.md)

# Reminding a quiet agent to send progress updates

Count silent tool-calling steps, and send a turn-scoped system message that asks Claude for an update.

Feature  
- [Progress updates](build-with-claude-thinking-progress-updates.md)

Feature of  
- [Thinking](build-with-claude-thinking.md)

Status  
Beta

Models  
- Claude Fable 5.2Includes Mythos
- Claude Opus 5.5
- Claude Sonnet 5.5
- [Some other models](build-with-claude-thinking-progress-updates.md#feature-availability)

APIs  
- Messages API
- Managed Agents

Platforms  
- All platforms

Header  
- 
  Copy`thinking-display-updates-2026-08-18`

ZDR  
- Eligible

[Availability details](build-with-claude-thinking-progress-updates.md#feature-availability)[Details](build-with-claude-thinking-progress-updates.md#feature-availability)

[Turn-scoped system messages](build-with-claude-mid-conversation-system-messages.md#turn-scoped-system-messages) give Claude an instruction that lasts until the next user message. During a long run of tool calls, an agent can go quiet while a person waits. Send a reminder only after several silent steps, so that it arrives only when it’s needed.

## Count silent steps and send the reminder

The loop asks for [progress updates](build-with-claude-thinking-progress-updates.md) with `display`, counts steps that show the user nothing, and appends the reminder after the tool results.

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

REMINDER = (
    "The user hasn't heard from you in a while: "
    "say in a few words what you're doing, then continue."
)
QUIET_LIMIT = 5
MAX_REMINDERS = 3
FILES = {
    "app.py": "from db import connect\nconnect()\n",
    "db.py": "def connect():\n    raise TimeoutError\n",
}

tools: list[BetaToolParam] = [
    {
        "name": "read_file",
        "description": "Read a text file from the project.",
        "input_schema": {
            "type": "object",
            "properties": {"path": {"type": "string"}},
            "required": ["path"],
        },
    }
]
messages: list[BetaMessageParam] = [
    {"role": "user", "content": "Find out why app.py fails at startup."}
]
quiet_steps = 0
reminders = 0

while True:
    response = client.beta.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        betas=[
            "thinking-display-updates-2026-08-18",
            "mid-conversation-system-clear-at-2026-08-21",
        ],
        tools=tools,
        messages=messages,
        # Progress updates come back with text
        thinking={"type": "adaptive", "display": "updates"},
    )
    messages.append({"role": "assistant", "content": response.content})

    spoke = False
    results: list[BetaToolResultBlockParam] = []
    for block in response.content:
        match block.type:
            case "text" if block.text:
                print(block.text)
                spoke = True
            case "thinking" if block.thinking:
                print(f"[update] {block.thinking}")
                spoke = True
            case "tool_use":
                path = str(block.input.get("path"))
                results.append(
                    {
                        "type": "tool_result",
                        "tool_use_id": block.id,
                        "content": FILES.get(path, f"File not found: {path}"),
                        "is_error": path not in FILES,
                    }
                )
    if response.stop_reason != "tool_use":
        break
    messages.append({"role": "user", "content": results})

    if spoke:
        quiet_steps = reminders = 0
    else:
        quiet_steps += 1
    if quiet_steps >= QUIET_LIMIT and reminders < MAX_REMINDERS:
        messages.append(
            {
                "role": "system",
                "content": REMINDER,
                "clear_at": "next_user_message",
            }
        )
        quiet_steps = 0
        reminders += 1
```

## What you’ll notice

- **Display setting:** Under `"updates"`, any `thinking` block with text is a progress update. Under `"omitted"`, every block is empty, so the count would be wrong.
- **A cap on reminders:** If the turn stays quiet, stop after two or three. Claude Sonnet 5.5 can read frequent text after tool results as a prompt injection.
- **Nothing is removed:** Each reminder stays in `messages`, so the prompt cache keeps matching and later thinking blocks stay valid. [Rules and errors for turn-scoped messages](build-with-claude-mid-conversation-system-messages.md#rules-and-errors-for-turn-scoped-messages) has the rules.
- **Without turn-scoped messages:** Where they aren’t available, ask for regular updates in the system prompt. [Keep users informed during long turns](../../10-Prompting-Guides/build-with-claude-prompt-engineering-prompting-claude-fable-5-2.md#keep-users-informed-during-long-turns) has the line for Claude Fable 5.2.
- **Measured effect:** In Anthropic’s testing on Claude Opus 5.5, the reminder roughly halved the share of coding tasks with a long silent stretch. Cost didn’t change measurably.

[PreviousThink across tool calls](build-with-claude-thinking-examples-think-with-tools-across-turns.md)[NextCompare effort levels](build-with-claude-thinking-examples-comparing-effort-levels.md)
