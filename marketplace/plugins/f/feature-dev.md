---
title: "Feature Dev"
source_url: https://claude.com/marketplace/plugins/feature-dev
description: "Comprehensive feature development workflow with specialized agents for codebase exploration, architecture design, and quality review"
updated: 2026-12-28
---

# Feature Dev

Comprehensive feature development workflow with specialized agents for codebase exploration, architecture design, and quality review

[Add to Claude](https://claude.ai/plugins/id/81caeb93-9dc4-426d-b730-d7cc4697571e%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install feature-dev@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/feature-dev)
- **Listed:** November 2025

A structured 7-phase workflow for building features systematically. Rather than jumping into code, this plugin guides you through understanding the existing codebase, clarifying requirements, designing architecture thoughtfully, and conducting quality reviews before and after implementation.

The plugin deploys three specialized agents: **code-explorer** traces execution paths and maps architecture layers to understand existing patterns; **code-architect** proposes multiple implementation approaches with clear trade-offs; and **code-reviewer** catches bugs, security issues, and convention violations with confidence-scored findings.

**How to use:** Run `/feature-dev` followed by a description of what you want to build. For example: `/feature-dev Add user authentication with OAuth` or simply `/feature-dev` to start the guided workflow. The plugin will walk you through discovery, codebase exploration, clarifying questions, architecture design, implementation, quality review, and a final summary.

## What’s included

### Commands

- **/feature-dev**: Guided feature development with codebase understanding and architecture focus

### Agents

- **code-architect**: Designs feature architectures by analyzing existing codebase patterns and conventions, then providing comprehensive implementation blueprints with specific files to create/modify, component designs, d…
- **code-explorer**: Deeply analyzes existing codebase features by tracing execution paths, mapping architecture layers, understanding patterns and abstractions, and documenting dependencies to inform new development…
- **code-reviewer**: Reviews code for bugs, logic errors, security vulnerabilities, code quality issues, and adherence to project conventions, using confidence-based filtering to report only high-priority issues that trul…
