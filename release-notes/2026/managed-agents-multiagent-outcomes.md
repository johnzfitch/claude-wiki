---
title: "Claude Managed Agents can now delegate to specialist agents and grade the work"
source_url: https://claude.com/changelog/managed-agents-multiagent-outcomes
description: "A lead agent can now delegate to specialists, and a separate grader can hold the work to a rubric you write."
published: 2026-05-06
---

# Claude Managed Agents can now delegate to specialist agents and grade the work

A lead agent can now delegate to specialists, and a separate grader can hold the work to a rubric you write.

Two ways to take on bigger jobs with Claude Managed Agents are now in public beta, under the standard `managed-agents-2026-04-01` beta header.

- **Multiagent orchestration:** a lead agent breaks the job into pieces and hands each one to a specialist with its own model, prompt, and tools. The specialists work in parallel on a shared filesystem, and you can trace which agent did what in the Claude Console.
- **Outcomes:** you write a rubric for what success looks like. A separate grader checks the output against it in its own context window, says what needs to change, and the agent takes another pass.

Webhooks are supported too, so you can define an outcome, let the agent run, and get notified when it is done.

- **Launch stage:** Beta
- **Product:** Claude Platform, Claude Managed Agents
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Blog](../../blog/2026/new-in-claude-managed-agents.md), [Multiagent docs](../../api-guides/managed-agents/multiagent-orchestration.md), [Outcomes docs](../../api-guides/managed-agents/define-outcomes.md)
