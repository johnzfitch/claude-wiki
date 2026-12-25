---
title: "Claude Security plugin triages findings"
source_url: https://claude.com/changelog/claude-security-plugin-triages-findings
description: "The Claude Security plugin for Claude Code now triages findings you already have, analyzes a repository's attack surface, and reviews pull requests in GitHub Actions, in beta."
published: 2026-11-24
---

# Claude Security plugin triages findings

The Claude Security plugin for Claude Code now triages findings you already have, analyzes a repository's attack surface, and reviews pull requests in GitHub Actions, in beta.

The [Claude Security plugin](https://claude.com/marketplace/plugins/claude-security) for Claude Code now triages a findings list you already have. It takes findings from your existing scanners as a SARIF file, checks each one, and returns the ones it judges valid, in fix order. Check what it rejects, and use only a list from a source you trust.

The plugin now analyzes a repository's attack surface, and it also reviews pull requests in GitHub Actions. Pull request review runs through the plugin's GitHub Action, which needs a GitHub-hosted Linux runner on GitHub.com and Claude API access or a third-party provider. It can't sign in with a Claude subscription.

Use pull request review only in a repository where you trust everyone who can push, because text or code in a pull request can steer the scan, have it run that code, and use the job's credential. In a public repository, its results can disclose a live vulnerability.

By default, the GitHub Action's job fails on pull requests from forks. With the sample workflow, Dependabot pull requests pass with no scan, and so do draft pull requests from a branch of your repository until they're marked ready for review. You review and apply any suggested patch or fix yourself.

The plugin runs on a paid plan, the Claude API, Amazon Bedrock, Google Cloud's Agent Platform, or Microsoft Foundry. On Pro, turn on dynamic workflows in `/config` before you use it.

To install the plugin, run `/plugin install claude-security@claude-plugins-official` in Claude Code, as the [Claude Security plugin docs](../../claude-code/claude-security.md) show. For pull request review, add the workflow file to your repository. Each run of triage or attack surface analysis counts toward your usage, and pull request review counts toward the account that owns the job's credential.

- **Launch stage:** Beta
- **Product:** Claude Code, Claude Security
- **Feature:** Plugins
- **Department:** Engineering, Security
- **Account type:** Individual, Team, Enterprise, API
- **Related links:** [Get the plugin](https://claude.com/marketplace/plugins/claude-security), [Docs](../../claude-code/claude-security.md)
