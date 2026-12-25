---
title: "Organizations can curate Claude Code's model list and show contracted prices"
source_url: https://claude.com/changelog/claude-code-model-picker-setting
description: "A new setting curates the model list with an ordered, labeled set of models, including Amazon Bedrock and Google Cloud IDs."
published: 2026-08-25
---

# Organizations can curate Claude Code's model list and show contracted prices

A new setting curates the model list with an ordered, labeled set of models, including Amazon Bedrock and Google Cloud IDs.

Organizations can now decide which models developers see under `/model`, and show the prices they pay for them. A `modelPicker` setting curates the list with an ordered, labeled set of models, including Amazon Bedrock and Google Cloud model IDs, added to or replacing the built-in lineup.

The `modelPricing` managed setting makes `/cost`, the status line, and telemetry use your contracted rates instead of list price.

If your organization doesn't allow API keys, developers can now sign in to Claude Code with their Console account by running `/login`, so no one has to create an API key first.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Feature:** Admin controls
- **Department:** IT and admins
- **Account type:** Team, Enterprise, API
- **Related links:** [Docs](../../claude-code/model-config.md), [Costs docs](../../claude-code/costs.md)
