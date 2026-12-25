---
title: "Inference hooks can now check uploaded files"
source_url: https://claude.com/changelog/inference-hooks-check-uploaded-files
description: "File checks, now in beta for Inference hooks, let your organization's endpoint deny covered file uploads in claude.ai before Claude stores them."
published: 2026-12-04
---

# Inference hooks can now check uploaded files

File checks, now in beta for Inference hooks, let your organization's endpoint deny covered file uploads in claude.ai before Claude stores them.

[Inference hooks](inference-hooks-out-of-beta.md) can now check files uploaded in chats and classic projects in claude.ai. Your organization's endpoint can use a file's details, Microsoft sensitivity label, or content to allow or deny it before Claude stores it.

File checks are in beta on Claude Enterprise and off by default. An Owner turns on **Check files** in [**Organization settings > Data and privacy > Inference hooks**](https://claude.ai/admin-settings/inference-hooks). See [the docs](../../api-guides/manage-claude/inference-hooks-file-checks.md) for more details.

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Security and compliance
- **Department:** Security
- **Account type:** Enterprise
- **Related links:** [File checks docs](../../api-guides/manage-claude/inference-hooks-file-checks.md), [Inference hooks docs](../../api-guides/manage-claude/inference-hooks.md)
