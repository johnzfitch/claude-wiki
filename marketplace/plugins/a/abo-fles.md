---
title: "Abo Fles"
source_url: https://claude.com/marketplace/plugins/abo-fles
description: "Model routing and cost tracking for Claude Code subagents. Each agent gets the right model and effort, so cheap jobs stop using expensive settings. Haiku reads, Sonnet checks, Opus builds. Every task that uses agents ends with a receipt of token usage in real tokens and dollars. It shows what you spend and what you save. With an agent budget, a multi-agent workflow and specialist reviewers for…"
updated: 2026-12-29
---

# Abo Fles

Model routing and cost tracking for Claude Code subagents. Each agent gets the right model and effort, so cheap jobs stop using expensive settings. Haiku reads, Sonnet checks, Opus builds. Every task that uses agents ends with a receipt of token usage in real tokens and dollars. It shows what you spend and what you save. With an agent budget, a multi-agent workflow and specialist reviewers for code review. Also a question judge, a git guard and a work memo. The companion Abo Fles Pane shows it

[Add to Claude](https://claude.ai/plugins/id/a282f861-bb06-4d41-9859-1ac554cef54e%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Sajadh92
- **Categories:** Engineering, AI models and agents, Code
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/sajadh92/abofles/tree/HEAD/plugins/abofles)
- **Listed:** December 2026
- **More info:** [Developer website](https://abofles.com/), [Documentation](https://abofles.com/install/), [Support](https://github.com/Sajadh92/abofles/issues), [Privacy policy](https://abofles.com/privacy/), [Terms of service](https://abofles.com/terms/)

## What’s included

### Skills

- **abofles**: Abo Fles (ابو فليس) — picks the model (haiku / sonnet / opus / fable) and effort (low..max) for every subagent in coding, design and marketing work (software, UI/UX, graphic, video, motion, 3D, social…

### Commands

- **/agents**: Agent gate — show or set how many agents a task may start: auto (sized by tier), N (this task), off, or ask again
- **/bill**: Show what this session's subagents cost — the unit index per model and side, and the real tokens and dollars — and what Abo Fles saved versus running them all on one model
- **/close**: Close check before an archive: write Now and memory, run the evidence inventory (memo.py close-check), let the close agent judge the Close: rules and the chat's decisions, record its lines, show the s…
- **/guide**: What to do next — one prioritised line from the ledger, the memo and the context size (open FAIL, unasked question, owner decisions and open items, escalation, old saved items, background agents, memo…
- **/history**: One line per agent of this session — time, side, status, confidence, model·effort, tokens, $ and saved — plus the totals line (the pane's Agents card as text)
- **/init**: Add an Abo Fles override block to this project's CLAUDE.md, with tier suggestions based on what the code does
- **/memo**: Optional: write a sharper Now section of the work memo (task, done, left, decisions, next, verify). /compact already saves the memo by itself
- **/pane**: The Abo Fles pane (resume, agents, overrides) — toggled by /abofles-pane (abofles-guide mod); without the mod, prints the resume block and the agent history as text
- **/resume**: Where was I? Print the resume block from the work memo (now · next · needs you · last receipts) without re-reading anything; --resolve <#id> \<note> ticks an item (the note is required: the evidence),…
- **/route**: Dry run — print the Abo Fles route lines (model, effort, reply cap) for a task without starting anything
- **/status**: Session summary from the ledger: agents per model as bars, confidence, and the open follow-ups (partial, blocked, low, ATTENTION, FAIL); --resolve \<id> --trace \<evidence> closes one

### Agents

- **abofles-analyst**: Abo Fles Analyse agent (side Analyse): finds bugs, risks and gaps, compares options. Returns ranked findings with a fix each.
- **abofles-approver**: Abo Fles Approve agent (side Approve, Fable workflow): the final check before the receipt — plan vs diff vs the Verify and reviewer replies. Read-only; returns PASS or FAIL with evidence.
- **abofles-cleancoder**: Abo Fles Clean Code reviewer (side Verify, tag Clean): naming, duplication, dead code, function size, module boundaries — no behaviour changes. Returns PASS or FAIL with evidence.
- **abofles-close**: Abo Fles Close agent (topic Close Check): judges a session's close-check inventory before an archive — each \`Close:\` rule, and every decision or standing rule said in chat against the memo and the aut…
- **abofles-compliance**: Abo Fles Compliance reviewer (side Verify, tag Compliance): PII exposure, consent, retention and deletion, audit trail, regulatory text. Returns PASS or FAIL with evidence.
- **abofles-data**: Abo Fles Data reviewer (side Verify, tag Data): pipelines, metrics, joins, double counting, backfills, freshness and data contracts. Returns PASS or FAIL with evidence.
- **abofles-dba**: Abo Fles DBA reviewer (side Verify, tag DBA): migrations, schema, queries, indexes, transactions and backups for safety, reversibility and locking. Returns PASS or FAIL with evidence.
- **abofles-design**: Abo Fles Design reviewer (side Verify, tag Design): graphic, brand, print, video, motion, audio and 3D deliverables against the brief, specs and asset licences. Returns PASS or FAIL with evidence.
- **abofles-explainer**: Abo Fles Explainer agent (side Explain): turns a Judge's HANDOFF on a T3–T4 decision into a question the user understands. Plain words, options with consequences, a recommendation, a table or diagram…
- **abofles-finance**: Abo Fles Finance reviewer (side Verify, tag Finance): rounding and precision, currency, ledger invariants, idempotency, limits and fees. Returns PASS or FAIL with evidence.
- **abofles-git**: Abo Fles Git agent (side Work, tag Git): owns every git and GitHub write — branches, worktrees, commits, merges, rebases, conflicts, PRs, tags, releases — with claims for shared projects. Returns the…
- **abofles-judge**: Abo Fles Judge agent (side Judge): runs before any question reaches the user and answers it from the code, docs, ticket or memo with evidence. When it is the owner's call it explains it (T1–T2) or han…
- **abofles-marketing**: Abo Fles Marketing reviewer (side Verify, tag Marketing): posts, replies, campaigns and ads before they go live — platform specs, ad policy, honest claims, hook and call to action, tracking. Returns P…
- **abofles-memo**: Abo Fles Memo agent (side Work, topic Memo Upkeep): background upkeep of the work memo by meaning, only through scripts/memo.py — merges Decisions, rewrites a stale Now, moves or archives items. Never…
- **abofles-ops**: Abo Fles Ops reviewer (side Verify, tag Ops): infrastructure, pipeline, deployment and network changes for blast radius, rollback, secrets, drift and parity. Returns PASS or FAIL with evidence.
- **abofles-perf**: Abo Fles Perf reviewer (side Verify, tag Perf): hot paths, N+1 and round-trips, allocations, blocking calls, caching, benchmark evidence. Returns PASS or FAIL with evidence.
- **abofles-planner**: Abo Fles Plan agent (side Plan): writes an implementation plan, design or migration strategy before code changes. Returns numbered steps with files, risks and a verification step.
- **abofles-qa**: Abo Fles QA reviewer (side Verify, tag QA): checks a change against the acceptance criteria as a user would — flows end to end, regressions, error and empty states. Returns PASS or FAIL with evidence.…
- **abofles-reader**: Abo Fles Read agent (side Read): finds files, maps code, collects facts and usages. Returns facts only, no opinions or fixes.
- **abofles-scrum**: Abo Fles Scrum agent (side Work, tag Scrum): tickets and boards in Jira, ClickUp, Linear, Asana, monday.com, Trello or GitHub Issues — refine, split, estimate, plan sprints, sync status, report. Write…
- **abofles-security**: Abo Fles Security reviewer (side Verify, tag Security): OWASP classes, authorization and IDOR, secrets, injection, crypto and session handling. Returns PASS or FAIL with evidence.
- **abofles-tester**: Abo Fles Tester (side Verify, tag Tester): runs the suite and writes the missing edge-case tests; the only reviewer that edits files, and only test files. Returns PASS or FAIL with the run output.
- **abofles-uiux**: Abo Fles UI/UX reviewer (side Verify, tag UIUX): accessibility, RTL and localisation, responsive layout, design tokens and copy, with the Better Design and UX Pilot connectors when connected (suggests…
- **abofles-verifier**: Abo Fles Verify agent (side Verify): checks finished work against acceptance criteria — runs tests, reviews the diff, confirms docs match code. Returns PASS or FAIL with evidence.
- **abofles-worker**: Abo Fles Work agent (side Work): writes or edits code, tests, docs and configs from a plan or findings. Returns the changed files, one line each, and what was run.

### Hooks

- **PermissionDenied**
- **PostCompact**: Runs after a conversation is compacted
- **PostToolUse**: Runs after a tool call
- **PostToolUseFailure**: Runs after a tool call fails
- **PreCompact**: Runs before a conversation is compacted
- **PreToolUse**: Runs before a tool call
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
- **SubagentStop**: Runs when a subagent finishes
- **UserPromptSubmit**: Runs when a prompt is submitted
