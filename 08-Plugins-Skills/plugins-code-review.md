---
title: "Code Review | Claude by Anthropic"
source_url: "https://www.claude.com/plugins/code-review"
category: "08-Plugins-Skills"
fetched_at: "2026-12-22T06:26:27Z"
tags: ["plugins"]
---

# Code Review

Automated code review for pull requests using multiple specialized agents with confidence-based scoring

[Add to Claude](https://claude.ai/plugins/id/59d0c87c-3069-45e4-9a6a-d5a577b71374%40anthropic-plugin-directory)

(opens in new tab)

- 

  Developer tier

  Verified plugins come from developers whose identity Anthropic has verified. [Learn more](https://claude.com/docs/connectors/verification).

  Verified
- 

  Install in
  Claude Code
- 

  Categories [Engineering](https://www.claude.com/marketplace/plugins?department=department-engineering), [Code](https://www.claude.com/marketplace/plugins?topic=topic-code), [Pull requests](https://www.claude.com/marketplace/plugins?topic=topic-pull-requests)
- 

  Installs 438,525

- 

  Source [GitHub](https://github.com/anthropics/claude-plugins-official/tree/c9308d8f85c0dd11919e9c9620743e5246980241/plugins/code-review)
- 

  Version v1.0.1 (Dec 18, 2026)
- 

  Listed November 2025

Automates pull request code review using multiple specialized agents working in parallel. Five independent reviewers analyze your changes from different angles: CLAUDE.md compliance checking, bug detection, git history context analysis, previous PR comment review, and code comment verification. Each finding is scored on a 0-100 confidence scale, and only high-confidence issues (default threshold: 80) are posted as comments, dramatically reducing false positives and review noise.

The plugin intelligently filters out PRs that don't need review—closed, draft, automated, or already-reviewed pull requests are automatically skipped. Comments include direct GitHub links with full SHA hashes and line number ranges for easy navigation to the exact code in question.

**How to use:** Run `/code-review` on any PR branch to launch the full automated review. The system will analyze your changes, score potential issues, and post actionable feedback directly to GitHub. You can customize the confidence threshold or focus areas (security, performance, accessibility) by editing the command configuration.

## What’s included

/code-reviewCode review a pull requestCommand

## Related plugins

[View all plugins](https://www.claude.com/marketplace/plugins)

### [Superpowers](https://www.claude.com/marketplace/plugins/superpowers)

Anthropic verified

Core skills library for Claude Code: TDD, debugging, collaboration patterns, and proven techniques


Add Superpowers in Claude (opens in new tab)

### [Supabase](https://www.claude.com/marketplace/plugins/supabase-connector)

Anthropic verified

Auto-connect

Manage databases, authentication, and storage


Add Supabase in Claude (opens in new tab)

### [Playwright](https://www.claude.com/marketplace/plugins/playwright)

Anthropic verified

Browser automation and end-to-end testing MCP server by Microsoft. Enables Claude to interact with web pages, take screenshots, fill forms, click elements, and perform automated browser testing workflows.


Add Playwright in Claude (opens in new tab)

### [Cloudflare](https://www.claude.com/marketplace/plugins/cloudflare-connector)

Anthropic verified

Build websites and applications, and manage your Cloudflare account


Add Cloudflare in Claude (opens in new tab)

### [Atlassian](https://www.claude.com/marketplace/plugins/atlassian-connector)

Anthropic verified

Auto-connect

Search, read and update Jira, Confluence, Bitbucket, Loom and other Atlassian apps with your existing Atlassian permissions.


Add Atlassian in Claude (opens in new tab)

### [Figma](https://www.claude.com/marketplace/plugins/figma-connector)

Anthropic verified

Auto-connect

Generate diagrams and better code from Figma context


Add Figma in Claude (opens in new tab)

View more
