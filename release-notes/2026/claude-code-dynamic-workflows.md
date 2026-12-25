---
title: "Dynamic workflows let Claude Code run hundreds of subagents"
source_url: https://claude.com/changelog/claude-code-dynamic-workflows
description: "Claude writes its own orchestration script, fans a big job out to parallel subagents, and checks the work first."
published: 2026-05-28
---

# Dynamic workflows let Claude Code run hundreds of subagents

Claude writes its own orchestration script, fans a big job out to parallel subagents, and checks the work first.

Some jobs are too big for one agent in one pass: a bug hunt across a whole service, or a migration that touches hundreds of files. Claude Code can now write an orchestration script and run tens to hundreds of subagents in parallel in a single session, checking the results before anything reaches you.

Ask Claude to create a workflow, or turn on the `ultracode` setting. Dynamic workflows are available as a research preview on Max, Team, and Enterprise plans.

- **Launch stage:** Beta
- **Product:** Claude Code
- **Department:** Engineering
- **Related links:** [Blog](../../blog/2026/dynamic-workflows-in-claude-code.md), [Docs](../../claude-code/workflows.md)
