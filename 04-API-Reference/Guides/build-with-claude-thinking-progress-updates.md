---
title: "Progress updates - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/thinking/progress-updates"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-21T06:27:07Z"
tags: ["api"]
---

**The display setting for progress updates is in beta**Send the `thinking-display-updates-2026-08-18` beta with each request.

1.  [Build](../Other/home.md)
2.  [Thinking](build-with-claude-thinking.md)

# Progress updates

Show the short notes that Claude writes between tool calls, and keep its reasoning hidden.

`read_file`**

Checking the token refresh

`read_file`

Feature of  
- [Thinking](build-with-claude-thinking.md)

Status  
Beta

Models  
- Claude Fable 5.2Includes Mythos
- Claude Opus 5.5
- Claude Sonnet 5.5
- [Some other models](#feature-availability)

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

[Availability details](#feature-availability)[Details](#feature-availability)

Usage differs by product

Messages API

Set `thinking.display` to `"updates"`.

Managed Agents

Not availableAn agent has no `thinking` field, so it has no display setting.

/claude-api show progress updates in this project's agent, as this page⁠ describes

Add to my projectAdd

claude.ai/codeWeb



Progress updates are short notes that Claude writes between tool calls, on what it found and what it does next. They’re written for the person who’s watching the agent, and aren’t reasoning. Show them as a status line so that a long task doesn’t look stalled.

## When to use progress updates

Use progress updates when you:

- Have an agent interface that goes quiet during long runs of tool calls
- Want a status line for each step, with no reasoning on screen
- Switched models, and the notes between tool calls stopped showing as text

[Show a summary of the thinking](build-with-claude-thinking.md#show-a-summary-of-the-thinking) when you want to show the reasoning too. Give Claude a [custom tool](../Agents-Tools/agents-and-tools-tool-use-implement-tool-use.md) that sends a message when people need exact text partway through, such as code.

The display setting for progress updates is available only on the Messages API. With Managed Agents, follow an agent’s progress with [session events](../Other/managed-agents-events-and-streaming.md).

## What progress updates do

A progress update comes back as its own thinking block, right before the tool call that it introduces. By default, that block is empty, so an app that shows only text blocks looks silent. One value of `thinking.display` fills in the updates and leaves the reasoning blocks empty.

Available on models including Claude Fable 5.2 and Claude Opus 5.5. See [Availability](#feature-availability) for all supported models.

## Show progress updates

Set `display` to `"updates"`, send the beta, and show every thinking block that has text. This request returns a tool result, and its system prompt asks for a note before each call.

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

tool_use_id = "toolu_01D7FLrfh4GYq7yT1ULFeyMV"

response = client.beta.messages.create(
    model="claude-opus-5-5",
    max_tokens=16000,
    thinking={"type": "adaptive", "display": "updates"},
    betas=["thinking-display-updates-2026-08-18"],
    system="Before each tool call, say what you found and what comes next.",
    tools=[
        {
            "name": "read_file",
            "description": "Read a file in the repository.",
            "input_schema": {
                "type": "object",
                "properties": {"path": {"type": "string"}},
                "required": ["path"],
            },
        }
    ],
    messages=[
        {
            "role": "user",
            "content": "Logins fail after an hour. Find out why.",
        },
        # Claude's first response. Send it back whole, with
        # any thinking blocks.
        {
            "role": "assistant",
            "content": [
                {
                    "type": "tool_use",
                    "id": tool_use_id,
                    "name": "read_file",
                    "input": {"path": "auth.py"},
                }
            ],
        },
        {
            "role": "user",
            "content": [
                {
                    "type": "tool_result",
                    "tool_use_id": tool_use_id,
                    "content": ("from session import retry  # tokens last 3600s"),
                }
            ],
        },
    ],
)

for block in response.content:
    match block.type:
        case "thinking" if block.thinking:
            print(f"Update: {block.thinking}")
        case "tool_use":
            print(f"Tool call: {block.name}")
        case "text":
            print(block.text)
```

Claude can skip a progress update or write a short remark as a text block, so handle both cases.

## Send the updates back

Add the whole response to `messages`, as with any thinking block. The text of a progress update is a summary, and the block gives Claude its full note on the next request.

## Ask for more updates

Say in the system prompt when you want progress updates, such as before the first tool call and at the end. Claude writes fewer at higher [effort](build-with-claude-effort.md) and in long chains of calls. If a turn still goes quiet, follow [Reminding a quiet agent to send progress updates](build-with-claude-thinking-examples-reminding-a-quiet-agent-to-send-progress-updates.md).

## Considerations

- **Cost:** Progress updates are billed as output tokens at their full length, whether or not you show them. [Thinking pricing](build-with-claude-thinking-pricing.md) has the usage fields.
- **Timing:** In a stream, a pause of several seconds before a progress update is normal.
- **Interrupted responses:** A response that’s cut off can end with a progress update that says so. [Progress updates reference](build-with-claude-thinking-progress-updates-reference.md) shows how to continue.
- **Related feature:** [Interleaved thinking](build-with-claude-thinking-interleaved.md) is reasoning between tool calls. A response can have interleaved thinking, progress updates, or both.

## Reference



[Progress updates reference](build-with-claude-thinking-progress-updates-reference.md)

Which models write progress updates, where the blocks sit, how they stream, and how to handle responses that stop early.

## Examples



[Reminding a quiet agent to send progress updates](build-with-claude-thinking-examples-reminding-a-quiet-agent-to-send-progress-updates.md)

Count silent tool-calling steps, and send a turn-scoped system message that asks Claude for an update.

## Availability

Cloud platform  
Cloud platform: Claude API

Claude API

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`thinking-display-updates-2026-08-18`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1

Amazon Bedrock

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`thinking-display-updates-2026-08-18`

Latest models  
- Claude Opus 5.5
- Claude Sonnet 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1

Amazon Bedrock (bedrock-runtime)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`thinking-display-updates-2026-08-18`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1

Note  
Send the beta in the `anthropic_beta` array of the request body.

Claude Platform on AWS

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`thinking-display-updates-2026-08-18`

Latest models  
- Claude Fable 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5

Additional models  
- Claude Fable 5.1, Fable 5

Claude Models on Google Cloud (Anthropic managed)

Status  
Beta

APIs  
- Messages API

- Managed Agents

Beta header  
- 
  Copy`thinking-display-updates-2026-08-18`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1

Claude Models on Google Cloud (Google managed)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`thinking-display-updates-2026-08-18`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1

Microsoft Foundry (hosted on Azure)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`thinking-display-updates-2026-08-18`

Latest models  
- Claude Opus 5.5
- Claude Sonnet 5.5

Microsoft Foundry (hosted on Anthropic)

Status  
Beta

API  
- Messages API

Beta header  
- 
  Copy`thinking-display-updates-2026-08-18`

Latest models  
- Claude Fable 5.2
- Claude Mythos 5.2
- Claude Opus 5.5
- Claude Sonnet 5.5

Additional models  
- Claude Fable 5.1, Fable 5
- Claude Mythos 5.1

### Data handling

[Data handling overview](../Other/manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages` with `thinking`

Zero data retention  
EligibleRestrictions apply to [Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)

[PreviousAdaptive thinking](build-with-claude-thinking-adaptive.md)[NextInterleaved thinking](build-with-claude-thinking-interleaved.md)
