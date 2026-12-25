---
title: "Manage agents as code with ant apply"
source_url: https://claude.com/changelog/ant-apply
description: "Describe agents, environments, skills, memory stores, and deployments in files, run ant apply, and approve the plan."
published: 2026-09-03
---

# Manage agents as code with ant apply

Describe agents, environments, skills, memory stores, and deployments in files, run ant apply, and approve the plan.

Your agents can now change through the same review as your code. Version 1.30.0 of the `ant` CLI adds `ant apply`: describe agents, environments, skills, memory stores, and deployments in files in your repository, run the command, and approve the plan it prints.

Commit the `claude-lock.json` lockfile it writes so later runs, on your machine or in CI, update the same resources instead of creating new ones.

- **Product:** Claude Platform, Claude Managed Agents
- **Surface:** CLI
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/cli-sdks-libraries/cli/apply.md), [CLI scripting docs](../../api-guides/cli-sdks-libraries/cli/scripting.md), [Release notes](../../api-guides/release-notes/overview.md#september-3-2026)
