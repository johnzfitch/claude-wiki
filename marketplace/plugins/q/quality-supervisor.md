---
title: "Quality Supervisor"
source_url: https://claude.com/marketplace/plugins/quality-supervisor
description: "Agentic QA quality-intelligence for Qase: coverage gaps, failure triage and root-cause, flakiness vs. regression, release-readiness gating, a visual quality pulse for any period, branch impact analysis with a regression checklist, and linking autotests to Qase cases by meaning — driven through the Qase MCP server, with Qase as the system of record."
updated: 2026-12-28
---

# Quality Supervisor

Agentic QA quality-intelligence for Qase: coverage gaps, failure triage and root-cause, flakiness vs. regression, release-readiness gating, a visual quality pulse for any period, branch impact analysis with a regression checklist, and linking autotests to Qase cases by meaning — driven through the Qase MCP server, with Qase as the system of record.

[Add to Claude](https://claude.ai/plugins/id/d140eee6-58f8-4162-b21e-16c920c8f88d%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, Code, Logs and errors, Automation and workflows
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/qase-tms/qase-quality-supervisor)
- **Listed:** August 2026
- **More info:** [Developer website](https://github.com/qase-tms/qase-quality-supervisor), [Privacy policy](https://qase.io/privacy)

## What’s included

### Connectors

- **Qase**: Connects to mcp.qase.io

### Skills

- **analyzing-change-impact**: Analyze what a feature branch changes and produce a QA-facing impact analysis plus a regression/new checklist, grounded in the project's existing Qase cases. Use when the user asks for an impact analy…
- **analyzing-test-coverage**: Find where a Qase project's test coverage is thin. Use when the user asks about test coverage or coverage gaps; what isn't tested, untested areas, or what is missing tests; which cases are still manua…
- **analyzing-test-flakiness**: Find genuinely flaky tests in a Qase project — cases that both pass and fail — and separate them from tests that are simply broken. Use when the user asks which tests are flaky, unreliable, unstable,…
- **assessing-release-readiness**: Produce an evidence-backed go / no-go assessment for a Qase release scope — a milestone, a test plan, or a set of runs. Use when the user asks whether they are ready to ship, release, or cut a version…
- **linking-test-cases**: Link a repository's autotests to Qase test cases by meaning: propose a mapping for confirmation, write the confirmed case IDs into the test code in each Qase reporter's own syntax, and mark the linked…
- **prioritizing-automation-candidates**: Rank a Qase project's manual test cases by how much manual QA time automating them would save, recommend at which layer to automate each (e2e, API, unit), and — with the team's own effort figures — co…
- **reporting-quality-pulse**: Build a visual "Quality Pulse" report card for a Qase project over any period the user chooses — daily, weekly, biweekly, monthly, sprint, or a custom date range. A styled HTML card summarizing test e…
- **triaging-test-failures**: Triage the failures in a Qase test run: cluster them by error signature, separate real product bugs from automation, environment, and flaky noise, and file defects. Use when the user asks to triage a…

### Commands

- **/quality-report**: Run a full Quality Supervisor sweep on a Qase project and produce a consolidated quality report.

### Agents

- **quality-supervisor**: Autonomous QA quality supervisor for Qase. Routes quality questions to the right analysis — coverage gaps, failure triage, flakiness, or release readiness — and produces evidence-backed reports. Invok…

### Hooks

- **PreToolUse**: Runs before a tool call
