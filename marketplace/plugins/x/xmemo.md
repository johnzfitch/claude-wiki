---
title: "XMemo"
source_url: https://claude.com/marketplace/plugins/xmemo
description: "XMemo is the Memory OS for AI agents. Give Claude a user-owned memory it shares with your other AI tools, so you can switch AIs and keep everything: projects, decisions, preferences, and progress."
updated: 2027-01-01
---

# XMemo

XMemo is the Memory OS for AI agents. Give Claude a user-owned memory it shares with your other AI tools, so you can switch AIs and keep everything: projects, decisions, preferences, and progress.

[Add to Claude](https://claude.ai/plugins/id/6ecce200-c6d0-49c9-ac82-4993a627db32%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** AI models and agents, Notes and memory, Automation and workflows
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/yonro/xmemo-claude-plugin)
- **Listed:** October 2026
- **More info:** [Developer website](https://xmemo.dev/integrations/claude), [Documentation](https://docs.xmemo.dev/docs/mcp/claude-code), [Support](https://xmemo.dev/support), [Privacy policy](https://xmemo.dev/legal/privacy), [Terms of service](https://xmemo.dev/legal/tos)

## What’s included

### Connectors

- **Xmemo**: Connects to xmemo.dev

### Skills

- **checkpoint**: Save where the current work stands in XMemo so any later session or AI tool can continue. Use when the user says save progress, checkpoint, pause here, or is about to stop or switch machines, or when…
- **handoff**: Pass work between Claude and another AI tool or teammate through XMemo, with real receipts. Use when the user wants to hand work to ChatGPT, Codex, or a colleague, asks Claude to accept or finish work…
- **my-workflows**: Save and reuse the user's own repeatable processes in XMemo. Use when the user wants steps turned into an SOP, checklist, or workflow to reuse, says "the way I usually do it" or "use my usual process"…
- **plan-project**: Plan, review, or check project work against what the user already decided in XMemo. Use when the user wants options compared, a project or execution plan written, a plan reviewed before work starts, o…
- **recall**: Look something up in XMemo, the user's own memory and Knowledge Bases. Use before any XMemo search, and whenever the user asks what they decided, prefer, or noted before, wants past lessons applied to…
- **remember**: Save or change what XMemo remembers across chats. Use every time the user says "remember", "note that", "from now on", or "I prefer", even for a small wish about your answers. Do this first: following…
- **resume-work**: Pick up unfinished work from XMemo in a new conversation. Use when the user asks where they left off, what they last worked on, what is still open, what changed since last time, or to continue a proje…
- **setup**: Set up XMemo or fix its connection. Use when the user says "set up XMemo", has just installed it, asks what it can do, wants Claude to use XMemo in every conversation, wants to change or remove that i…

### Commands

- **/audit-progress**: Earlier name, now /xmemo:plan-project
- **/brainstorm**: Earlier name, now /xmemo:plan-project
- **/distill-session**: Earlier name, now /xmemo:remember
- **/get-started**: Earlier name, now /xmemo:setup
- **/handoff-work**: Earlier name, now /xmemo:handoff
- **/memory-steward**: Earlier name, now /xmemo:recall
- **/review-plan**: Earlier name, now /xmemo:plan-project

### Hooks

- **PostToolBatch**
- **PreCompact**: Runs before a conversation is compacted
- **SessionEnd**: Runs when a session ends
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
- **StopFailure**
- **TaskCompleted**
