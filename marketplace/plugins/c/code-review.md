---
title: "Code Review"
source_url: https://claude.com/marketplace/plugins/code-review
description: "Automated code review for pull requests using multiple specialized agents with confidence-based scoring"
updated: 2026-12-28
---

# Code Review

Automated code review for pull requests using multiple specialized agents with confidence-based scoring

[Add to Claude](https://claude.ai/plugins/id/59d0c87c-3069-45e4-9a6a-d5a577b71374%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install code-review@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Pull requests
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/code-review)
- **Listed:** November 2025

Automates pull request code review using multiple specialized agents working in parallel. Five independent reviewers analyze your changes from different angles: CLAUDE.md compliance checking, bug detection, git history context analysis, previous PR comment review, and code comment verification. Each finding is scored on a 0-100 confidence scale, and only high-confidence issues (default threshold: 80) are posted as comments, dramatically reducing false positives and review noise.

The plugin intelligently filters out PRs that don't need review—closed, draft, automated, or already-reviewed pull requests are automatically skipped. Comments include direct GitHub links with full SHA hashes and line number ranges for easy navigation to the exact code in question.

**How to use:** Run `/code-review` on any PR branch to launch the full automated review. The system will analyze your changes, score potential issues, and post actionable feedback directly to GitHub. You can customize the confidence threshold or focus areas (security, performance, accessibility) by editing the command configuration.

## What’s included

### Commands

- **/code-review**: Code review a pull request
