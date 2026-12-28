---
title: "Claude Security plugin"
source_url: https://claude.com/marketplace/plugins/claude-security
description: "Find and fix vulnerabilities before attackers exploit them. A team of agents maps your code, hunts for exploitable flaws and challenges every finding, so you spend your time on real bugs. Get patches analyzed by a panel of agents, and apply them when you choose. Triage other scanners' results, build a threat model, review pull requests with a GitHub Action, and see your hosted Claude Security…"
updated: 2026-12-28
---

# Claude Security plugin

Find and fix vulnerabilities before attackers exploit them. A team of agents maps your code, hunts for exploitable flaws and challenges every finding, so you spend your time on real bugs. Get patches analyzed by a panel of agents, and apply them when you choose. Triage other scanners' results, build a threat model, review pull requests with a GitHub Action, and see your hosted Claude Security findings.

[Add to Claude](https://claude.ai/plugins/id/a800bba9-a6dd-4c1b-8aec-3ee7a1e798bd%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Logs and errors, Pull requests
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/claude-security)
- **Listed:** July 2026

The vulnerability detection and patching capabilities behind Claude Security, packaged for Claude Code. Scans run inside your session on your machine, against any repository you can clone.

Scan Codebase maps your repository's architecture, threat-models every component, fans research agents across the code, and verifies what they find. Each finding comes back with a severity, a CWE category, potential impact, reproduction steps, and a suggested path to remediation.

**How it works:** Install the plugin, run /claude-security, and choose an option.

- **Scan Codebase** covers the whole repository, including code you didn't write
- **Scan Changes** points the same analysis at a pull request, a single commit, or the changes on a branch. Research agents still read the whole repository for context rather than the diff alone. Run it in CI, or locally before you commit
- **Suggest Patches** turns confirmed findings into patches, with an adversarial panel reviewing each one. Output is a .patch file that Claude can apply and open a pull request with

In beta. Scans use the Claude access you already have. [Learn more here.](../../../claude-code/claude-security.md)

## What’s included

### Skills

- **attack-surface-analysis**: Attack surface analysis: a long audit in three stages (default attack surface reduction, early reachability audit, configuration interaction audit) that ends in reports and patch files, with every fin…
- **ci-review**: The scan that the plugin's GitHub Action runs.
- **claude-security**: Claude Security: scan the codebase (the whole repository or a scoped part of it), scan changes (this branch's or a pull request's diff, or one commit), triage existing findings (another scanner's SARI…
- **hosted**: Hosted Claude Security: list what it has open for this repository, show one of its findings from a link or an ID (also to fix it), check on a project, or say how to add this repository. Load it before…
- **install-cli**: Write the claude-security command to ~/.local/bin, to run a scan by name from your shell.
- **threat-model**: Claude Security plugin: create or update a repository's threat model, or check the findings of a report that this plugin wrote against how the system is deployed.

### Agents

- **attack-surface-redactor**: Restricted agent dispatched by the attack-surface-analysis skill to replace the credential values in a finished attack surface analysis's result files with [REDACTED]; not for direct invocation.
- **attack-surface-stage**: Runs one stage of an attack surface analysis end to end and returns that stage's report as its final message, for the session to save; dispatched by the attack-surface-analysis skill, not for direct i…
- **attack-surface-verifier**: Tries to prove the claims of one attack surface analysis stage wrong, with no sight of that stage's reasoning; dispatched within the attack-surface-analysis skill, not for direct invocation, scanning…
- **claude-security**: The orchestrator of the Claude Security plugin, for use only as the main agent of a session (claude --agent claude-security:claude-security), where it runs a scan end to end and can turn its findings…
- **explore**: Read-only code explorer that the plugin's other agents dispatch to map a codebase — locate files, trace how a flow is wired, find every caller of a symbol, answer "where does X happen".
- **finding-explainer**: Restricted agent dispatched by the GitHub Action's scan to explain one finding in plain words for the pull request's review; not for direct invocation.
- **patch-generator**: Implements the fix for one finding inside a scratch workspace clone, staged for review and delivery as a patch file; dispatched by the fix job, not for direct invocation.
- **patch-verifier**: The single verifier per fix round — reviews the workspace's staged diff against the finding, runs the tests, and states the three confidence claims a patch file must earn; dispatched by the fix job, n…
- **scan-component-researcher**: Restricted read-only vulnerability researcher dispatched by the Claude Security plugin's scan workflow to review one component of a repository; not for direct invocation or general exploration.
- **scan-context**: Restricted read-only agent dispatched by the Claude Security plugin's scan workflow to summarize the documents that guide a scan; not for direct invocation.
- **scan-inventory**: Restricted read-only planner dispatched by the Claude Security plugin's scan workflow to split the repository into components, brief each component's researcher and account for every top-level directo…
- **scan-loader**: Restricted read-only loader dispatched by the Claude Security scan workflow to return one JSON file from the run directory; not for direct invocation.
- **scan-path-checker**: Restricted read-only agent dispatched by the Claude Security plugin's scan workflow to check whether a few files of the scan root exist and to return one line of others; not for direct invocation.
- **scan-redactor**: Restricted agent dispatched by the Claude Security scan jobs to replace the credential values in a finished scan's report files with [REDACTED]; not for direct invocation.
- **scan-researcher**: Restricted read-only vulnerability researcher dispatched by the Claude Security scan workflow; not for direct invocation or general exploration.
- **scan-sheet-researcher**: Restricted security researcher dispatched by the Claude Security plugin's scan workflow for one job of a scan; not for direct invocation or general exploration.
- **scan-verifier**: Restricted read-only verifier dispatched by the Claude Security scan workflow to vote on one candidate finding; not for direct invocation.

### Hooks

- **PermissionRequest**: Runs when Claude asks for permission
- **PostToolUse**: Runs after a tool call
- **PostToolUseFailure**: Runs after a tool call fails
- **PreToolUse**: Runs before a tool call
- **UserPromptExpansion**
- **register.js**: Shows the Claude Security plugin's banner when the /claude-security menu opens in a terminal. Elsewhere it shows one plain line on auto mode, unless the session is in auto mode. Notes the id of the pr…
