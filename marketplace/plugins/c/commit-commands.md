---
title: "Commit Commands"
source_url: https://claude.com/marketplace/plugins/commit-commands
description: "Streamline your git workflow with simple commands for committing, pushing, and creating pull requests"
updated: 2026-12-28
---

# Commit Commands

Streamline your git workflow with simple commands for committing, pushing, and creating pull requests

[Add to Claude](https://claude.ai/plugins/id/1763cd53-20d6-4f29-8a54-258616605d71%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install commit-commands@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Pull requests
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/commit-commands)
- **Listed:** November 2025

Streamline your git workflow with intelligent commands for committing, pushing, and creating pull requests. This plugin automates common git operations with AI-powered commit message generation that matches your repository's existing style conventions.

Key features include automatic analysis of staged and unstaged changes, smart commit message generation based on recent commit history, comprehensive PR descriptions with summaries and test plan checklists, and protection against accidentally committing sensitive files like `.env`.

**How to use:** Type `/commit` to automatically stage changes and create a commit with an AI-generated message. Use `/commit-push-pr` for a complete workflow that commits, pushes to a feature branch, and creates a pull request in one step. Run `/clean_gone` to remove local branches that have been deleted from the remote repository.

**Requirements:** Git must be installed and configured. For PR creation, the GitHub CLI (`gh`) must be authenticated. Your repository needs a remote origin configured.

## What’s included

### Commands

- **/clean_gone**: Cleans up all git branches marked as [gone] (branches that have been deleted on the remote but still exist locally), including removing associated worktrees.
- **/commit**: Create a git commit
- **/commit-push-pr**: Commit, push, and open a PR
