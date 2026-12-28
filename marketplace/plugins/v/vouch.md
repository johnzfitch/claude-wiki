---
title: "Vouch"
source_url: https://claude.com/marketplace/plugins/vouch
description: "**Stage. Verify. Promote.**"
updated: 2026-12-28
---

# Vouch

\*\*Stage. Verify. Promote.\*\*

- **Developer tier:** Verified
- **Source:** [GitHub](https://github.com/hadifrt20/vouch)
- **Listed:** May 2026

## What’s included

### Skills

- **vouch-init**: Scaffold a new vouch pipeline project — interview-style. Produces pipeline.md describing stages, optional budget.json wallet, optional checklist.md witness template, and an initial state file. Use thi…
- **vouch-promote**: Tournament-gate ANY change to a Claude Code artifact. Candidates can be prompts, SKILL.md files, subagent definitions, MCP/settings configs, hooks, agent flows, full pipeline.md files — anything you'd…
- **vouch-resume**: Resume a failed or interrupted vouch run. Re-runs phases that are in failed/skipped state without disturbing completed phases. Useful after a crash, after topping up the budget, or after fixing whatev…
- **vouch-run**: Execute a vouch pipeline by running stages sequentially, debiting the budget per stage, spawning the vouch-stage subagent for the work, and optionally calling vouch-adversary on any Claim objects in t…
- **vouch-status**: Print a compact status dashboard for a vouch project — current run progress, phase breakdown, last-N runs, budget balance, latest adversary survival rate. Useful at any point during or after a run.
- **vouch-verify**: Run the vouch adversary against a list of Claims and write verified verdicts. Use this standalone (without /vouch-run) when you already have a JSON file of claims and want survival scores attached. In…
- **vouch-witness**: Evaluate a target document against a markdown checklist. Produces a witness report with per-section pass/fail, severity-weighted score, and follow-up questions sourced from the markdown — not from cod…

### Agents

- **vouch-adversary**: Verify a list of claim objects against one or more verification modes (source / contradiction / cross_reference / temporal). Returns the same claim list with verdicts, confidence_delta, and quotes att…
- **vouch-judge**: Compare two candidates under a named judging criterion and return a winner verdict. Candidates can be prompts, SKILL.md files, subagent definitions, settings/MCP configs, hooks, pipeline.md files, or…
- **vouch-stage**: Execute one stage of a vouch pipeline. Reads the stage description from pipeline.md, runs whatever the stage requires (LLM call, tool invocation, computation), and writes the result as JSON to the pat…
