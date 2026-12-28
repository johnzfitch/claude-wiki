---
title: "PR Review Toolkit"
source_url: https://claude.com/marketplace/plugins/pr-review-toolkit
description: "Comprehensive PR review agents specializing in comments, tests, error handling, type design, code quality, and code simplification"
updated: 2026-12-28
---

# PR Review Toolkit

Comprehensive PR review agents specializing in comments, tests, error handling, type design, code quality, and code simplification

[Add to Claude](https://claude.ai/plugins/id/882b4d6f-72d6-44ec-a340-16aae54c673d%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install pr-review-toolkit@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Pull requests
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/pr-review-toolkit)
- **Listed:** November 2025

A comprehensive suite of six specialized agents for thorough pull request reviews. Each agent focuses on a specific aspect of code quality: comment accuracy, test coverage, error handling, type design, code guidelines, and simplification opportunities.

The toolkit includes: **Comment Analyzer** verifies documentation accuracy against actual code; **PR Test Analyzer** identifies gaps in test coverage and prioritizes missing tests by impact; **Silent Failure Hunter** detects hidden error handling issues and inadequate logging; **Type Design Analyzer** evaluates type invariants and encapsulation quality; **Code Reviewer** validates compliance with project guidelines; and **Code Simplifier** suggests clarity improvements while preserving functionality.

**How to use:** The agents activate based on your requests. Try prompts like "Check if the tests cover all edge cases" to trigger the test analyzer, "Review the error handling in this module" for silent failure detection, "Are my code comments accurate?" for documentation review, or "Review my code before I create this PR" for a comprehensive quality check across all dimensions.

## What’s included

### Commands

- **/review-pr**: Comprehensive PR review using specialized agents

### Agents

- **code-reviewer**: Use this agent when you need to review code for adherence to project guidelines, style guides, and best practices. This agent should be used proactively after writing or modifying code, especially bef…
- **code-simplifier**: Use this agent when code has been written or modified and needs to be simplified for clarity, consistency, and maintainability while preserving all functionality. This agent should be triggered automa…
- **comment-analyzer**: Use this agent when you need to analyze code comments for accuracy, completeness, and long-term maintainability. This includes (1) after generating large documentation comments or docstrings, (2) befo…
- **pr-test-analyzer**: Use this agent when you need to review a pull request for test coverage quality and completeness. This agent should be invoked after a PR is created or updated to ensure tests adequately cover new fun…
- **silent-failure-hunter**: Use this agent when reviewing code changes in a pull request to identify silent failures, inadequate error handling, and inappropriate fallback behavior. This agent should be invoked proactively after…
- **type-design-analyzer**: Use this agent when you need expert analysis of type design in your codebase. Specifically use it (1) when introducing a new type to ensure it follows best practices for encapsulation and invariant ex…
