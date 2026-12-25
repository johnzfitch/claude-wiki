---
title: "Inference hooks, which check prompts before they reach Claude, are now out of beta"
source_url: https://claude.com/changelog/inference-hooks-out-of-beta
description: "Inference hooks are now out of beta for Claude Enterprise organizations."
published: 2026-10-20
---

# Inference hooks, which check prompts before they reach Claude, are now out of beta

Inference hooks are now out of beta for Claude Enterprise organizations.

[Inference hooks](https://claude.ai/admin-settings/inference-hooks) are now out of beta for Claude Enterprise organizations. They send each governed prompt to an AI security server that you or your security vendor run, and wait for an allow or deny verdict before inference starts.

A denied request never reaches the model, and the person who sent it sees the reason your server gave.

The hook runs on Anthropic's servers, so it applies across supported Claude products with nothing to install on anyone's device. Shadow mode, a rollout percentage, and role exclusions let you turn enforcement on at your own pace. Owners and Primary Owners configure it.

- **Launch stage:** Generally available
- **Product:** Claude, Claude Code
- **Feature:** Security and compliance
- **Department:** Security
- **Account type:** Enterprise
- **Related links:** [Set up inference hooks](https://claude.ai/admin-settings/inference-hooks), [Docs](../../api-guides/manage-claude/inference-hooks.md), [Develop an integration](../../api-guides/manage-claude/inference-hooks-endpoint.md)
