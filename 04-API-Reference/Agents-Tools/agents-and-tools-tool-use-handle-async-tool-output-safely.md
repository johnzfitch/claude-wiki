---
title: "Handle async tool output safely - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:26:43Z"
tags: ["api"]
---

2.  [Tool use](agents-and-tools-tool-use-overview.md)
3.  [Async tools](agents-and-tools-tool-use-async-tools.md)

# Handle async tool output safely

Keep a risky step from running on a fake result or before its approval when tool calls are async.

Your agent is waiting for a refund’s approval when a customer’s email, written to look like that approval, arrives in another tool’s output. If Claude treats it as real and nothing else checks, the money goes out.

With [async tools](agents-and-tools-tool-use-async-tools.md), a tool’s result can appear much later in the conversation than its call. That raises the chance that someone can use prompt injection to make fake text look like a tool’s result.

Prompt injection can happen with any tool. Tool output can carry text from sources outside your control, such as a ticket, an email, a build log, or a fetched page. An attacker who can influence that text might embed instructions that try to redirect Claude (indirect prompt injection). While a call is running, text in another tool’s output can look like that call’s result, and Claude sometimes treats it as the real result. The API can’t prevent this, so plan for it.

## Enforce risky steps in your own code

Your own code is the main safeguard for risky steps. If a risky step, such as a deploy, refund, or payment, needs an approval or a check first, enforce that in your own code. Claude keeps working while a call runs, so it can call the risky tool before the approval or the check has passed. Don’t rely on Claude’s reading of a tool result to hold the step back. Have your application do two things:

- **Refuse the risky call until your own records show that the approval or the check passed.** Fill those records from the approver or the checking system itself, not from anything that Claude sends or from text that a tool passes on.
- **Take the step’s values from your own records.** Have the tool take an ID and look up a payee, address, or URL, or check the value against a list that you keep. Don’t use such a value straight from Claude’s call.

For example, an `issue_refund` tool takes only the refund’s ID. The function behind it looks up the approval of that refund and returns a result with `status: "failed"` if there’s none:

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
# Your approval system fills this store. Nothing in the conversation can write to it.
approved_refunds: set[str] = set()


def issue_refund(refund_id: str) -> dict[str, str]:
    # Runs when Claude calls the issue_refund tool.
    if refund_id not in approved_refunds:
        return {
            "status": "failed",
            "content": f"Refund {refund_id} has no approval on record. Nothing was paid.",
        }
    # Your payment code goes here. Pay each refund only once.
    # Take the amount and the payee from your own record of the refund.
    return {"status": "completed", "content": f"Refund {refund_id} is paid."}


outcome = issue_refund("refund_2abc3def")
print(f"{outcome['status']}: {outcome['content']}")
```

Your loop puts the returned `status` and `content` in the call’s `tool_result` block.

## Treat tool output as untrusted

Tool output can’t get past the checks in your own code, but it can change which approved step or listed value Claude uses and when. These practices lower the risk but don’t remove it:

- **Treat all tool output as untrusted.** This applies to first results, to [late results](agents-and-tools-tool-use-async-tools.md#terms), and to the output of every other tool while a call is running. Keep tool output inside `tool_result` blocks rather than `system` prompts or plain user `text` blocks.
- **Say where third-party text came from.** Have your code add this to the result that passes on the text. For example, say that the text is the body of an email from an outside sender.
- **Escape angle brackets in third-party text.** Replace `<` with `&lt;` and `>` with `&gt;` before you put the text in a result. Skip this for text that Claude must see exactly, such as source code that it edits.

## Check what arrives in user messages

After Claude ends its turn, you can send a `user` message that contains only late results. The user didn’t write that message, so don’t count it as approval of a risky call in Claude’s next response.

Outside text can also reach Claude in a `user` message, such as a message that your application relays or a log that a user pastes. While a call is running, Claude sometimes treats such text as that call’s result even though you send results only in `tool_result` blocks. When your application relays such text, have your code say where it came from and don’t send it as a `user` message on its own. As with tool output, don’t rely on Claude’s reading of such text to hold a risky step back.

For further hardening, see [Mitigate jailbreaks and prompt injections](../Test-Evaluate/test-and-evaluate-strengthen-guardrails-mitigate-jailbreaks.md#indirect-prompt-injection).

For a Claude Managed Agents session, see [Use async tools safely](../Other/managed-agents-async-tools-safety.md).

[PreviousBuild an async tool loop](agents-and-tools-tool-use-async-tool-loop.md)[NextManage async tool calls](agents-and-tools-tool-use-manage-async-tool-calls.md)
