---
title: "Ralph Loop | Claude by Anthropic"
source_url: "https://www.claude.com/plugins/ralph-loop"
category: "08-Plugins-Skills"
fetched_at: "2026-12-20T06:23:03Z"
last_modified: "Sun, 20 Dec 2026 06:21:16 GMT"
tags: ["plugins"]
---

# Ralph Loop

Continuous self-referential AI loops for interactive iterative development, implementing the Ralph Wiggum technique. Run Claude in a while-true loop with the same prompt until task completion.

[Add to Claude](https://claude.ai/plugins/id/48e3588f-27ee-4b25-b847-871b82501868%40anthropic-plugin-directory)

(opens in new tab)

- 

  Developer tier

  Verified plugins come from developers whose identity Anthropic has verified. [Learn more](https://claude.com/docs/connectors/verification).

  Verified
- 

  Install in
  Claude Code
- 

  Categories [Claude history](https://www.claude.com/marketplace/plugins?topic=topic-claude-history)
- 

  Installs 196,527

- 

  Safety and access Can run code without asking
- 

  Source [GitHub](https://github.com/anthropics/claude-plugins-official/tree/c9308d8f85c0dd11919e9c9620743e5246980241/plugins/ralph-loop)
- 

  Version v1.0.1 (Dec 18, 2026)
- 

  Listed January 2026

Ralph Loop enables iterative, self-referential AI development loops where Claude works on the same task repeatedly until completion. The plugin intercepts session exits via a stop hook and automatically re-feeds your prompt while preserving all file modifications and git history between iterations. This creates autonomous improvement cycles where Claude can refine its work based on test failures and previous attempts.

The technique is ideal for well-defined projects with clear success criteria, greenfield development with automated verification, and any task amenable to iterative refinement. Claude reads its own past work to inform improvements, creating a powerful feedback loop for autonomous problem-solving.

**How to use:** Start an iterative session with `/ralph-loop "your prompt here" --max-iterations 10 --completion-promise "DONE"`. The loop continues until Claude outputs the completion promise or reaches the iteration limit. Cancel anytime with `/cancel-ralph`. Write prompts with explicit completion criteria and success metrics for best results.

## What’s included


Commands (3)

- /cancel-ralphCancel active Ralph Loop

- /helpExplain Ralph Loop plugin and available commands

- /ralph-loopStart Ralph Loop in current session


Hooks (1)

- StopRuns when Claude finishes responding

## Related plugins

[View all plugins](https://www.claude.com/marketplace/plugins)

### [Productivity](https://www.claude.com/marketplace/plugins/productivity)

Anthropic verified

Manage tasks, plan your day, and build up memory of important context about your work. Syncs with your calendar, email, and chat to keep everything organized and on track.


Add Productivity in Claude (opens in new tab)

### [Enterprise Search](https://www.claude.com/marketplace/plugins/enterprise-search)

Anthropic verified

Search across all of your company's tools in one place. Find anything across email, chat, documents, and wikis without switching between apps.


Add Enterprise Search in Claude (opens in new tab)

### [Lovable](https://www.claude.com/marketplace/plugins/lovable)

Anthropic verified

Build, run and grow real apps from Claude with Lovable. Bundles the official Lovable MCP server (remote, OAuth 2.1) with 13 skills: launch pages, a CRM filled with lookalike customers, research and hiring trackers, plain-language answers from an app's live database, a workspace security review, root-cause fixes shipped live, and idea, spreadsheet or Claude Design to a working app. Every skill asks before spending credits and before publishing.


Add Lovable in Claude (opens in new tab)

### [Session Report](https://www.claude.com/marketplace/plugins/session-report)

Anthropic verified

Generate an explorable HTML report of Claude Code session usage — tokens, cache efficiency, subagents, skills, and the most expensive prompts — from local ~/.claude/projects transcripts.


Add Session Report in Claude (opens in new tab)

### [Project Artifact](https://www.claude.com/marketplace/plugins/project-artifact)

Anthropic verified

Generate and publish a project status artifact — an opinionated, tabbed status page (overview & success criteria, the workstream sequence, next steps, plus background / plan / risks & open questions / decisions-FAQ when they earn a tab) published via the built-in Artifact tool to a default-private claude.ai page the user can share with teammates. Each artifact is backed by a per-project config, so 'refresh the artifact' re-gathers live state, redeploys the same URL, and reports only the delta.


Add Project Artifact in Claude (opens in new tab)

### [Cognee Memory](https://www.claude.com/marketplace/plugins/cognee-memory)

Anthropic verified

Cognee knowledge graph memory for Claude Code — session-aware storage, auto-routing recall, and persistent learning across sessions. Supports local mode and Cognee Cloud.


Add Cognee Memory in Claude (opens in new tab)

View more
