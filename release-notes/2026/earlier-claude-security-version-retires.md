---
title: "Earlier Claude Security version retires"
source_url: https://claude.com/changelog/earlier-claude-security-version-retires
description: "The earlier version of Claude Security is retired, and most Enterprise projects have moved automatically to the latest version."
published: 2026-11-23
---

# Earlier Claude Security version retires

The earlier version of Claude Security is retired, and most Enterprise projects have moved automatically to the latest version.

The earlier version of Claude Security is retired, so you can no longer open it or start scans there. Most projects in Claude Enterprise organizations have moved automatically to the latest version, which is in public beta and scans repositories as code changes. Some projects weren't moved, including ones you had archived.

Findings are copied with their status, but scan history and schedules aren't. Members with **View all projects** can now see moved projects that were private. If a project arrives paused, its owner can click **Resume scans**. Resuming turns on continuous monitoring, and projects that had a schedule on normally start it by themselves, both charged at token cost.

Webhooks other than Slack get a new signing secret and signature format, so update any receiver that checks signatures or its messages are dropped. Organization-wide webhooks aren't copied, so an organization owner creates them again on the **Webhooks** page. Moved projects and findings have new IDs in the API. If a project hasn't moved, contact your account team.

- **Launch stage:** Deprecated
- **Product:** Claude Security
- **Department:** Security
- **Account type:** Enterprise
- **Related links:** [Open Claude Security](https://claude.ai/security), [Help Center](../../help/team-security/use-claude-security.md)
