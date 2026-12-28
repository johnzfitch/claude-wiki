---
title: "Code Modernization"
source_url: https://claude.com/marketplace/plugins/code-modernization
description: "Guided modernization for any legacy codebase: start with /modernize, get an assessment, an interactive map, the business rules mined from the code, and a plan you approve, then an upgrade, a rewrite or a rebuild with independent proof that the new code behaves like the old. Includes security hardening, a one-page report, specialist agents, and an optional live progress pane (early access)."
updated: 2026-12-28
---

# Code Modernization

Guided modernization for any legacy codebase: start with /modernize, get an assessment, an interactive map, the business rules mined from the code, and a plan you approve, then an upgrade, a rewrite or a rebuild with independent proof that the new code behaves like the old. Includes security hardening, a one-page report, specialist agents, and an optional live progress pane (early access).

[Add to Claude](https://claude.ai/plugins/id/96b676c0-6433-4174-bce4-068d54655d46%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install code-modernization@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/code-modernization)
- **Listed:** April 2026

Modernize legacy codebases (COBOL, legacy Java/C++, monolith web apps) with a structured assess / map / extract-rules / reimagine / transform / harden workflow and specialist review agents

## What’s included

### Commands

- **/modernize**: Start here — say what you want done with your code and get the plan and the first step
- **/modernize-assess**: What am I dealing with? Inventory, complexity, debt, security and a recommended modernization pattern
- **/modernize-brief**: Write the phased Modernization Brief — the plan a steering committee approves and the build commands execute against
- **/modernize-extract-rules**: Mine the business rules out of the code into testable Given/When/Then rule cards with file:line citations
- **/modernize-harden**: Security scan of the legacy system with a reviewable remediation patch (OWASP, CWE, CVEs, secrets, injection)
- **/modernize-map**: Show me the structure — dependencies, data flow, entry points and business flows, as an interactive map
- **/modernize-preflight**: Run this first — checks the environment, records where the code lives, and says what to fix before anything else runs
- **/modernize-reimagine**: Rebuild the system from its extracted intent on a new architecture, with two human checkpoints
- **/modernize-review**: Confirm or correct the business rules that need a person's judgement; the plan and the build read your answers
- **/modernize-status**: Where am I? Progress, what is stale, and the exact next command to run — start here when unsure
- **/modernize-transform**: Rewrite one legacy module in the target stack, with tests that prove it behaves the same
- **/modernize-uplift**: Same-stack version uplift (e.g. .NET Framework to modern .NET, Java 8 to the current LTS) — keep the code, fix the version deltas, prove nothing changed
- **/modernize-verify**: Prove the modernized code behaves like the legacy, with an independent re-check and one verdict per module

### Agents

- **architecture-critic**: Reviews proposed target architectures and transformed code against modern best practice. Adversarial — looks for over-engineering, missed requirements, and simpler alternatives.
- **business-rules-extractor**: Mines domain logic, calculations, validations, and policies from legacy code into testable Given/When/Then specifications. Use when you need to separate "what the business requires" from "how the old…
- **legacy-analyst**: Deep-reads legacy codebases (COBOL, Java, .NET, Node, anything) to build structural and behavioral understanding. Use for discovery, dependency mapping, dead-code detection, and "what does this system…
- **scaffolder**: Scaffolds one service of a reimagined system from the approved architecture and spec — project skeleton, domain model, API stubs, executable acceptance tests. Write access is scoped to its own service…
- **security-auditor**: Adversarial security reviewer — OWASP Top 10, CWE, dependency CVEs, secrets, injection. Use for security debt scanning and pre-modernization hardening.
- **test-engineer**: Writes characterization, contract, and equivalence tests that pin down legacy behavior so transformation can be proven correct. Use before any rewrite.
- **uplift-migrator**: Migrates ONE project/module of an in-flight same-stack version uplift by applying a proven pilot playbook — minimal diff, then runs that unit's real build to prove it. Refuses to migrate anything if n…
- **version-delta-analyst**: Identifies the breaking changes between two versions of the SAME stack (e.g. .NET Framework → modern .NET, Java 8 → a current LTS, Spring Boot 2 → the current release) that actually bite a given codeb…

### Hooks

- **PostToolUseFailure**: Runs after a tool call fails
- **SessionStart**: Runs when a session starts
- **Stop**: Runs when Claude finishes responding
- **StopFailure**
- **UserPromptSubmit**: Runs when a prompt is submitted
- **register.ts**: The modernization pane and estate map, x-ray reads, the rule review deck, the sign-off dialog and the fleet view, and usage counts (whole numbers only, see the README)
