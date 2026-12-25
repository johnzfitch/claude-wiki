---
title: "Long idle conversations get summarized in VS Code and the desktop app"
source_url: https://claude.com/changelog/idle-compaction-vs-code-and-desktop
description: "Conversations of 200K tokens or more left idle for about an hour are summarized, so your next message sends the summary."
published: 2026-10-30
---

# Long idle conversations get summarized in VS Code and the desktop app

Conversations of 200K tokens or more left idle for about an hour are summarized, so your next message sends the summary.

Idle compaction also runs in the VS Code extension, and in Claude Desktop's Code tab for sessions on your machine or over SSH.

Leave a conversation of 200K tokens or more idle for about an hour and it gets summarized, so if the prompt cache has expired, your next message sends the summary instead of the whole conversation.

You'll see a notice that says `a summary written while you were away`. To turn it off, set `idleCompaction` to `false` in `settings.json`.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Surface:** Desktop, IDE
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/settings-reference.md#idlecompaction)
