---
title: "CoSens"
source_url: https://claude.com/marketplace/plugins/cosens
description: "CoSens Memory and RSI: recall and save durable context, upload documents, and reuse Recipes learned from completed work."
updated: 2026-12-28
---

# CoSens

CoSens Memory and RSI: recall and save durable context, upload documents, and reuse Recipes learned from completed work.

[Add to Claude](https://claude.ai/plugins/id/9c7eba5f-cc6a-4977-a1bc-a26a5038ca1a%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** PreSeen AI
- **Categories:** Files and documents, Notes and memory
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/preseen/cosens-plugin/tree/HEAD/plugins/directory/claude/cosens)
- **Listed:** December 2026
- **More info:** [Developer website](https://cosens.ai/docs/), [Documentation](https://cosens.ai/docs/), [Privacy policy](https://cosens.ai/privacy/), [Terms of service](https://cosens.ai/terms/)

## What’s included

### Connectors

- **Cosens**: Connects to rsi.cosens.ai

### Skills

- **document**: Upload authorized long files and documents to cosens with document_upload so they become searchable memory.
- **recall**: Retrieve durable project, user, and decision context from cosens before substantial work.
- **remember**: Save short, confirmed-durable preferences, decisions, conventions, and summaries to cosens with memory_write.
- **workflow**: Use the CoSens RSI tools to reuse Recipes before a task and learn reusable methods.

### Hooks

- **PreCompact**: Runs before a conversation is compacted
- **PreToolUse**: Runs before a tool call
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
- **UserPromptSubmit**: Runs when a prompt is submitted
