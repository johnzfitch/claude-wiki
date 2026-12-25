---
title: "Your security tools can now check prompts before they reach Claude"
source_url: https://claude.com/changelog/inference-hooks-beta
description: "Each governed prompt in claude.ai, Cowork, and Claude Code waits for your AI security server's allow or deny verdict."
published: 2026-08-05
---

# Your security tools can now check prompts before they reach Claude

Each governed prompt in claude.ai, Cowork, and Claude Code waits for your AI security server's allow or deny verdict.

Your data loss prevention tools can now check prompts before they reach Claude.

Point Claude at [your organization's AI security server](https://claude.ai/admin-settings/inference-hooks) and each governed prompt across claude.ai, Cowork, and Claude Code is held for the server's allow or deny verdict, using the policies your compliance team already has.

Requests are signed, failure handling is configurable, and every denial lands in the compliance Activity Feed. Inference hooks are in beta for Enterprise organizations, and setup needs the Owner or Primary Owner role.

- **Launch stage:** Beta
- **Product:** Claude, Claude Code
- **Feature:** Security and compliance
- **Department:** Security
- **Account type:** Enterprise
- **Related links:** [Set up inference hooks](https://claude.ai/admin-settings/inference-hooks), [Blog](../../blog/2026/claude-enterprise-inference-hooks.md), [Docs](../../api-guides/manage-claude/inference-hooks.md)
