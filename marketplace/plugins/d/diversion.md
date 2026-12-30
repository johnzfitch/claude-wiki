---
title: "Diversion"
source_url: https://claude.com/marketplace/plugins/diversion
description: "Diversion is scalable version control for game development, Unreal Engine, Unity, 3D and AI, a modern alternative to Perforce, Git, and SVN. With this plugin, Claude uses Diversion to commit, branch, and merge, and can tell you why code changed by reading the Claude Code conversations linked to your commits. To link your own conversations, turn on transcript upload in the plugin settings…"
updated: 2026-12-30
---

# Diversion

Diversion is scalable version control for game development, Unreal Engine, Unity, 3D and AI, a modern alternative to Perforce, Git, and SVN. With this plugin, Claude uses Diversion to commit, branch, and merge, and can tell you why code changed by reading the Claude Code conversations linked to your commits. To link your own conversations, turn on transcript upload in the plugin settings. Requires a Diversion account and Diversion installed on your computer.

[Add to Claude](https://claude.ai/plugins/id/20a6b8c7-7f45-4c7b-9461-f4a3ff318426%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Diversion
- **Categories:** Engineering, Software and SaaS, Claude history, Code
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/diversioncompany/diversion-ai-plugins/tree/HEAD/plugins/diversion)
- **Listed:** December 2026
- **More info:** [Developer website](https://docs.diversion.dev/advanced/coding-agent-plugins), [Documentation](https://docs.diversion.dev/advanced/coding-agent-plugins), [Support](https://github.com/DiversionCompany/diversion-ai-plugins/issues), [Privacy policy](https://www.diversion.dev/privacy-policy), [Terms of service](https://www.diversion.dev/terms-of-service)

## What’s included

### Commands

- **/ask**: Ask why a commit, file, or feature changed. Claude finds the relevant commits, reads the conversations linked to them, and summarizes the answer.
- **/checkpoint-status**: Check whether this session's transcript is uploaded and ready to link to your next commit.

### Agents

- **ask-analyst**: Use whenever the user asks anything that requires reading the AI conversations captured for Diversion commits, or general questions about repo files that benefit from blame + linked-trajectory analysi…
- **ask-analyst-git**: Git-workspace counterpart of ask-analyst. Use whenever the user asks anything that requires reading the AI conversations captured for commits in a \`.git/\` repo continuously synced to Diversion, or gen…

### Hooks

- **PostToolUse**: Runs after a tool call
- **SessionEnd**: Runs when a session ends
- **SessionStart**: Runs when a session starts
