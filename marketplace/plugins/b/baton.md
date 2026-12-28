---
title: "Baton"
source_url: https://claude.com/marketplace/plugins/baton
description: "Persistent memory for long-running work: tasks, decisions and next steps survive between Claude Code sessions. Runs in Claude Code (terminal, IDE, the desktop app's Code tab); in a claude.ai chat the hooks do not load. Every task is a folder with a logbook, and four local hooks keep it that way: a session opens on the board of what is whose move, a turn that leaves this session's work unrecorded…"
updated: 2026-12-28
---

# Baton

Persistent memory for long-running work: tasks, decisions and next steps survive between Claude Code sessions. Runs in Claude Code (terminal, IDE, the desktop app's Code tab); in a claude.ai chat the hooks do not load. Every task is a folder with a logbook, and four local hooks keep it that way: a session opens on the board of what is whose move, a turn that leaves this session's work unrecorded is handed back, a message that names a task brings up its record (and a long session is told to

[Add to Claude](https://claude.ai/plugins/id/369eecdf-8566-4d81-b20b-eb0b9f33b881%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Stanimir Tenev
- **Categories:** Operations, Files and documents, Notes and memory, Tickets and tasks
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/stanimirtenev/baton)
- **Listed:** October 2026
- **More info:** [Developer website](https://github.com/StanimirTenev/baton), [Documentation](https://github.com/StanimirTenev/baton), [Support](https://github.com/StanimirTenev/baton/issues), [Privacy policy](https://github.com/StanimirTenev/baton), [Terms of service](https://github.com/StanimirTenev/baton/blob/main/LICENSE)

## What’s included

### Skills

- **baton-doctor**: Check that Baton's hooks actually run on this machine, not only that Baton is installed - shows when each hook last ran. Use when the human asks whether Baton is working, when the session-start board…
- **baton-inventory**: Map the work already on this machine into Baton task folders. Use once right after installing Baton, or when asked to find where past work lives, to categorise it and to reconstruct the logbooks.
- **baton-key**: Walk the human through getting an OpenRouter key and storing it for Baton's review tools (baton_review, baton_sift, baton_corpus), without the key ever entering the conversation. Use when a review too…
- **baton-plan**: Start a large or multi-direction task the Baton way. Set the goal first, run up to two parallel research rounds from several angles, keep facts with sources apart from open questions, and build the pl…
- **baton-task**: Form the task before researching or acting on it. Recognise when a conversation has become a task or a decision, read back what was already done and decided, and write the goal and a checkable criteri…

### Hooks

- **PostToolBatch**
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
- **UserPromptSubmit**: Runs when a prompt is submitted
