---
title: "Claude Ship is now available in beta"
source_url: https://claude.com/changelog/claude-ship-unblocks-pull-requests
description: "Claude Ship is now available for GitHub repositories on Team and Enterprise plans. It brings together Code Review, which is already generally available, with PR Steward and Claude Approvals, both in public beta."
published: 2026-11-23
---

# Claude Ship is now available in beta

Claude Ship is now available for GitHub repositories on Team and Enterprise plans. It brings together Code Review, which is already generally available, with PR Steward and Claude Approvals, both in public beta.

Claude Ship is now available for GitHub repositories on Team and Enterprise plans. It is made up of Code Review, which is already generally available, and two new agents in public beta: PR Steward and Claude Approvals.

PR Steward works on failing checks, merge conflicts, and review feedback, and is designed not to approve or merge pull requests. Claude Approvals applies an approval policy your team writes as a file in the repository, and is designed to approve only the changes that policy allows.

An admin turns on Code Review and PR Steward by repository in organization settings. Claude Approvals starts when a policy file is merged to the default branch, and an Owner can turn it off. You can start in observe mode, which reports what your policy would decide. Your settings and GitHub branch rules determine what merges, and a change can merge without a person's review if your policy and rules allow it.

The agents are billed on tokens through usage credits, separately from your plan's included usage, including in observe mode. PR Steward has no spend limit of its own until you set one. A policy can start billed reviews even where Code Review is off, and turning off usage credits doesn't stop an agent that's on.

The agents aren't available to organizations with zero data retention, the HIPAA configuration, or customer-managed encryption keys, and organizations with FERPA or Access Transparency settings can't start Claude Approvals.

You can also run the new `/ship` command, rolling out in Claude Code. When a change is finished, Claude opens the pull request, reviews it, and works on feedback and failing checks while your session stays open. Monitoring isn't available on native Windows. This counts as regular Claude Code usage.

- **Launch stage:** Beta
- **Product:** Claude Code
- **Department:** Engineering
- **Account type:** Team, Enterprise
- **Related links:** [Blog](../../blog/2026/introducing-claude-ship.md), [Docs](../../claude-code/claude-ship.md)
