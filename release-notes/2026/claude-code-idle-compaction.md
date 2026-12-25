---
title: "Claude Code now summarizes long conversations you leave idle"
source_url: https://claude.com/changelog/claude-code-idle-compaction
description: "Leave a long terminal conversation idle and Claude Code compacts it before the prompt cache runs out."
published: 2026-10-14
---

# Claude Code now summarizes long conversations you leave idle

Leave a long terminal conversation idle and Claude Code compacts it before the prompt cache runs out.

Step away from a long conversation in the terminal and Claude Code acts before the cache runs out. After about 54 minutes idle, a conversation of 200K tokens or more gets compacted, just ahead of the one-hour prompt cache expiry, so your next message doesn't have to reprocess all of it.

You'll see a line that starts with `Compacted while idle`. `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` moves the 200K-token minimum, and `"idleCompaction": false` in `settings.json` switches it off. Either needs Claude Code 2.1.290 or later.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Surface:** CLI
- **Department:** Engineering
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/settings-reference.md), [Release notes](../../claude-code/changelog.md#21290)
