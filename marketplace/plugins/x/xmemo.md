---
title: "XMemo"
source_url: https://claude.com/marketplace/plugins/xmemo
description: "XMemo is the Memory OS for AI agents. Give Claude a user-owned memory it shares with your other AI tools, so you can switch AIs and keep everything: projects, decisions, preferences, and progress."
updated: 2026-12-28
---

# XMemo

XMemo is the Memory OS for AI agents. Give Claude a user-owned memory it shares with your other AI tools, so you can switch AIs and keep everything: projects, decisions, preferences, and progress.

[Add to Claude](https://claude.ai/plugins/id/6ecce200-c6d0-49c9-ac82-4993a627db32%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** AI models and agents, Notes and memory
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/yonro/xmemo-claude-plugin)
- **Listed:** October 2026
- **More info:** [Developer website](https://xmemo.dev/integrations/claude), [Documentation](https://docs.xmemo.dev/docs/mcp/claude-code), [Support](https://xmemo.dev/support), [Privacy policy](https://xmemo.dev/legal/privacy), [Terms of service](https://xmemo.dev/legal/tos)

## What’s included

### Connectors

- **Xmemo**: Connects to xmemo.dev

### Skills

- **audit-progress**: Audit implementation or project progress against the approved XMemo plan, checkpoint, decisions, and current evidence. Use when Claude must verify another agent's completion report, reconcile multi-ag…
- **brainstorm**: Run a structured XMemo-grounded brainstorm that recalls prior goals, constraints, decisions, and failed approaches; generates distinct options; tests them; and converges on a user-approved direction.
- **checkpoint**: Save one verified XMemo working checkpoint for the current project now, replacing the previous one, so the next session or agent can continue from an exact next action. Use when the user asks to check…
- **distill-session**: Turn an important Claude conversation or work session into concise, retrieval-ready XMemo outcomes. Use when summarizing key points, preserving decisions and rationale, extracting TODOs and unresolved…
- **get-started**: Get a new XMemo user from install to a useful first result in under a minute. Use when the user has just installed or connected XMemo, is new to it, asks what XMemo can do or how to start, or when an…
- **handoff-work**: Prepare or receive a professional XMemo handoff between Claude sessions or compatible AI agents such as Claude, Codex, GitHub Copilot, or Kiro. Use when switching agents, transferring unfinished work,…
- **memory-steward**: Use XMemo to recall and preserve durable project context, decisions, plans, TODOs, checkpoints, and cross-agent handoffs. Use when resuming work, distilling an important conversation, reviewing a brai…
- **plan-project**: Design or revise an evidence-gated project plan and executable Markdown plan using XMemo context and the live workspace. Use when starting a project, turning goals or a brainstorm into PROJECT_PLAN.md…
- **resume-work**: Resume a project or unfinished task from XMemo by recovering the latest verified checkpoint, relevant decisions, TODOs, blockers, and exact next action. Use at the start of a new Claude session, after…
- **review-plan**: Review a proposed plan against XMemo's saved goals, decisions, constraints, lessons, project state, and acceptance criteria. Use for architecture plans, implementation plans, launch plans, or plans pr…

### Hooks

- **PostToolBatch**
- **PreCompact**: Runs before a conversation is compacted
- **SessionEnd**: Runs when a session ends
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
- **StopFailure**
- **TaskCompleted**
