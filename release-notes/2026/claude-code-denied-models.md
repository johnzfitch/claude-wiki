---
title: "Admins can block specific models in Claude Code"
source_url: https://claude.com/changelog/claude-code-denied-models
description: "A new managed setting blocks specific models, even when your list of available models allows them."
published: 2026-09-25
---

# Admins can block specific models in Claude Code

A new managed setting blocks specific models, even when your list of available models allows them.

Admins can now block specific models in Claude Code with the `deniedModels` managed setting, even when `availableModels` allows them.

If your team approves each model before it's used, set `availableModelsMatch` to `exact` and an `availableModels` entry allows only the version it names, so new releases stay blocked until you list them.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Feature:** Admin controls
- **Department:** IT and admins
- **Account type:** Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/model-config.md)
