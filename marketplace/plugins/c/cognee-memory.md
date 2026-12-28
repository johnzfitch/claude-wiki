---
title: "Cognee Memory"
source_url: https://claude.com/marketplace/plugins/cognee-memory
description: "Cognee knowledge graph memory for Claude Code — session-aware storage, auto-routing recall, and persistent learning across sessions. Supports local mode and Cognee Cloud."
updated: 2026-12-28
---

# Cognee Memory

Cognee knowledge graph memory for Claude Code — session-aware storage, auto-routing recall, and persistent learning across sessions. Supports local mode and Cognee Cloud.

[Add to Claude](https://claude.ai/plugins/id/e855dd5c-9530-43a0-aa8c-3799dbaa2e3b%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, Claude history, Code, Notes and memory
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/topoteretes/cognee-integrations/tree/HEAD/integrations/claude-code)
- **Listed:** September 2026
- **More info:** [Developer website](https://docs.cognee.ai/), [Documentation](https://github.com/topoteretes/cognee-integrations/tree/main/integrations/claude-code), [Support](https://github.com/topoteretes/cognee-integrations/issues), [Privacy policy](https://www.cognee.ai/privacy-notice)

## What’s included

### Skills

- **cognee-code**: Index a code repository into Cognee's code graph and query it deterministically (callers, impact analysis, paths, endpoints). Use for structural code questions, "index this repo", and checking what a…
- **cognee-digest**: A multi-day digest of the user's own coding-agent sessions — sessions per day and project, most-edited files, and every lesson Cognee distilled into the knowledge graph in that window. Use only when t…
- **cognee-forget**: Forget data stored in Cognee memory. Use when the user asks to forget, delete, or remove something from memory (e.g. "forget what we talked about tennis", "delete that from memory"). Finds the documen…
- **cognee-remember**: Store data permanently in the Cognee knowledge graph. Accepts a data category (user, project, or agent) to tag the data with the correct node_set for filtered retrieval.
- **cognee-search**: Search Cognee memory. Session memory is automatically searched on every prompt via hooks. Use this skill explicitly for permanent knowledge graph search, filtered category search, or when you need mor…
- **cognee-standup**: A standup or status update built from the coding-agent sessions Cognee recorded — prompts, tool calls, edited files, what was left open — per project. Use only when the user explicitly asks for a stan…
- **cognee-switch-datasets**: Switch this session to another Cognee dataset. Lists the datasets you can write to, lets you pick one, syncs the current session into its dataset, then starts a fresh Cognee session bound to the chose…
- **cognee-sync**: Sync session cache entries into the permanent Cognee knowledge graph. Run this to make session memory searchable, or it runs automatically at session end.
- **cognee-timeline**: A dated chronology of one topic across the user's recorded coding-agent sessions — the lessons the graph learned about it and the prompts that named it, oldest first. Use only when the user explicitly…

### Agents

- **cognee-recall**: Searches Cognee memory (the permanent knowledge graph, and an indexed repository's code graph) to retrieve relevant context. Can filter by data category (user, project, agent). Memory is auto-recalled…

### Hooks

- **PostToolUse**: Runs after a tool call
- **PreCompact**: Runs before a conversation is compacted
- **PreToolUse**: Runs before a tool call
- **SessionEnd**: Runs when a session ends
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
- **StopFailure**
- **UserPromptSubmit**: Runs when a prompt is submitted
