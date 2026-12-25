---
title: "Claude Code now reads AGENTS.md when a project has no CLAUDE.md"
source_url: https://claude.com/changelog/claude-code-reads-agents-md
description: "In a project with no CLAUDE.md, Claude Code now reads AGENTS.md instead, so projects that already keep their instructions there work as they are."
published: 2026-09-18
---

# Claude Code now reads AGENTS.md when a project has no CLAUDE.md

In a project with no CLAUDE.md, Claude Code now reads AGENTS.md instead, so projects that already keep their instructions there work as they are.

In a project with no `CLAUDE.md`, Claude Code now reads `AGENTS.md` instead. If your team keeps one instructions file for several coding tools, you don't need a second copy, and there's nothing to set up when someone opens the project for the first time.

You can change it under **Project instructions** in `/config`.

Requires Claude Code 2.1.277 or later, or 2.1.281 or later in some setups, such as on Amazon Bedrock or with telemetry off.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/memory.md#agentsmd), [Release notes](../../claude-code/changelog.md#21277)
