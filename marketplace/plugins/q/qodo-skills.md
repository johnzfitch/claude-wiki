---
title: "Qodo Skills"
source_url: https://claude.com/marketplace/plugins/qodo-skills
description: "Qodo Skills: AI agents that integrate code quality, testing, security, and compliance checks into your SDLC."
updated: 2026-12-28
---

# Qodo Skills

Qodo Skills: AI agents that integrate code quality, testing, security, and compliance checks into your SDLC.

Claude Code:

```
claude plugin install qodo-skills@claude-plugins-official
```

- **Install in:** Claude Code
- **Source:** [GitHub](https://github.com/qodo-ai/qodo-skills.git)

Qodo Skills brings shift-left code review capabilities into your development workflow. It connects Claude Code to the Qodo platform, letting you fetch and enforce repository-specific coding rules before you commit, and resolve Qodo PR review issues directly from your terminal. Rules are organized by severity—ERROR (mandatory), WARNING (recommended), and RECOMMENDATION (optional)—and are scoped hierarchically across organization, repository, and path levels.

The plugin includes two core skills: **get-qodo-rules** fetches your team's coding standards from the Qodo API and applies them during code generation, refactoring, and review tasks. **qodo-pr-resolver** pulls Qodo review comments from open pull requests and lets you fix issues interactively or in batch mode, with automatic commits and PR summary comments. It supports GitHub, GitLab, Bitbucket, and Azure DevOps.

**How to use:** Say get qodo rules or load coding rules before writing or modifying code to enforce your team's standards. To resolve PR feedback, say resolve pr, qodo fix, or fix qodo issues while on a branch with an open pull request. The resolver will display outstanding issues and let you choose manual review or auto-fix mode.
