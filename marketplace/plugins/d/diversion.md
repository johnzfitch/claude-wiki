---
title: "Diversion"
source_url: https://claude.com/marketplace/plugins/diversion
description: "Link Claude Code conversations to commits in Diversion and synced Git repos to ask why a change was made. Session recording is off by default. Run /plugin configure diversion@diversion, turn on \"Record sessions\" and restart Claude Code. Requires dv."
updated: 2026-12-28
---

# Diversion

Link Claude Code conversations to commits in Diversion and synced Git repos to ask why a change was made. Session recording is off by default. Run /plugin configure diversion@diversion, turn on "Record sessions" and restart Claude Code. Requires dv.

[Add to Claude](https://claude.ai/plugins/id/20a6b8c7-7f45-4c7b-9461-f4a3ff318426%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Diversion
- **Categories:** Engineering, Claude history, Code, Pull requests
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/diversioncompany/diversion-ai-plugins/tree/HEAD/plugins/diversion)
- **Listed:** December 2026
- **More info:** [Developer website](https://docs.diversion.dev/advanced/coding-agent-plugins), [Documentation](https://docs.diversion.dev/advanced/coding-agent-plugins), [Support](https://github.com/DiversionCompany/diversion-ai-plugins/issues), [Privacy policy](https://www.diversion.dev/privacy-policy), [Terms of service](https://www.diversion.dev/terms-of-service)

## What’s included

### Commands

- **/ask**: Investigate AI conversations behind commits, files, or features. A sub-agent blames files, walks the commit log, fetches the linked Claude Code transcripts for any commits it discovers, and synthesize…
- **/checkpoint-status**: Show the Diversion plugin checkpoint state for the current session.

### Agents

- **ask-analyst**: Use whenever the user asks anything that requires reading the AI conversations captured for Diversion commits, or general questions about repo files that benefit from blame + linked-trajectory analysi…
- **ask-analyst-git**: Git-workspace counterpart of ask-analyst. Use whenever the user asks anything that requires reading the AI conversations captured for commits in a \`.git/\` repo continuously synced to Diversion, or gen…

### Hooks

- **PostToolUse**: Runs after a tool call
- **SessionEnd**: Runs when a session ends
- **SessionStart**: Runs when a session starts
