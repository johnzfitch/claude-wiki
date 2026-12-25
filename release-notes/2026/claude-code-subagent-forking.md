---
title: "Forked subagents in Claude Code now start out knowing your conversation"
source_url: https://claude.com/changelog/claude-code-subagent-forking
description: "A forked subagent inherits the full conversation and prompt cache, so it starts with everything you already covered."
published: 2026-08-13
---

# Forked subagents in Claude Code now start out knowing your conversation

A forked subagent inherits the full conversation and prompt cache, so it starts with everything you already covered.

A subagent in Claude Code can now start out knowing what you've already discussed. Forking is on by default: a subagent started with `subagent_type: "fork"` inherits the full conversation and its prompt cache, instead of starting from a blank context.

In interactive sessions, agent spawns that aren't teammates also run in the background by default, so you can keep working while they go.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/sub-agents.md)
