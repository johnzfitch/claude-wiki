---
title: "Verity by Codacy"
source_url: https://claude.com/marketplace/plugins/verity-by-codacy
description: "A pair programmer for coding agents. Verity works alongside the agent, catches logic errors, intent gaps and security flaws before the code reaches Git, and hands the fix back. On logic where the order of events matters, such as payments and authentication, formal verification searches for the sequence that breaks your rule, and only a bug it reproduces on the real code blocks. What it catches…"
updated: 2026-12-28
---

# Verity by Codacy

A pair programmer for coding agents. Verity works alongside the agent, catches logic errors, intent gaps and security flaws before the code reaches Git, and hands the fix back. On logic where the order of events matters, such as payments and authentication, formal verification searches for the sequence that breaks your rule, and only a bug it reproduces on the real code blocks. What it catches feeds a knowledge base the next session builds on.

[Add to Claude](https://claude.ai/plugins/id/5b39d04e-6795-43a8-9d7f-4a10bdc1e4f2%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Codacy
- **Categories:** Engineering, Code, Pull requests
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/codacy/verity/tree/HEAD/plugins/verity)
- **Listed:** December 2026
- **More info:** [Developer website](https://verity.md/), [Privacy policy](https://verity.md/privacy)

## What’s included

### Skills

- **analyze**: Run an independent AI review of the current change on demand — a second opinion on quality, security, and whether the code matches its stated intent. Use when the user asks to review, check, or analyz…
- **feedback**: Send the user's feedback about Verity to the Verity team, verbatim. Use only when the user explicitly asks to send feedback.
- **init**: Set Verity up in this project: ask the setup questions in the session (sign in, and the Standard: use the team's, or write project rules from a repo profile), sign in, and run the install with those a…
- **insights**: Report project quality metrics from accumulated run data, and manage the Standard's evolution suggestions. Use when the user asks for quality trends or metrics, or whether the Standard should change.
- **learn**: View and manage the durable project knowledge Verity has accumulated — decisions, patterns, gotchas, and conventions extracted from past analysis runs. Use when the user asks what Verity has learned,…
- **memory**: Browse, query, and extend the project knowledge graph at .verity/memory/ — typed nodes and edges covering decisions, patterns, security constraints, and gotchas. Use to pull prior context on files you…
- **prove**: Formally verify a small, risky piece of code with a Lean 4 model written by the Verity service: rank candidates from git history and the user's hint, CONFIRM with the user which code to model, have th…
- **reflect**: Capture a durable learning at the end of a task: draft a concrete, cited observation from what actually happened and record it straight into the project knowledge base. Use at natural task-completion…
- **rule**: Write a team rule for this repository's Verity Standard from what the user wants checked: find the code it is about, draft the rule with the Verity service, try it on real files, and add it after the…
- **setup**: Configure Verity for this project: create or update the project Standard and authenticate. Static analysis is Trivy only and needs no setup. Use when setting Verity up for the first time, or when the…
- **status**: Show Verity quality status for this project: Standard version, last run summary, quality trend, and pending items. Use when the user asks how the project is doing, what Verity found recently, or wheth…

### Hooks

- **PostCompact**: Runs after a conversation is compacted
- **PreToolUse**: Runs before a tool call
- **SessionEnd**: Runs when a session ends
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
- **UserPromptSubmit**: Runs when a prompt is submitted
