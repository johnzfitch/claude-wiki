---
title: "Claude Sonnet 4.5 is now retired"
source_url: https://claude.com/changelog/claude-sonnet-4-5-retired
description: "Requests to Claude Sonnet 4.5 on the Claude API now return an error. Move any app that still calls it to Claude Sonnet 5.5."
published: 2026-11-30
---

# Claude Sonnet 4.5 is now retired

Requests to Claude Sonnet 4.5 on the Claude API now return an error. Move any app that still calls it to Claude Sonnet 5.5.

Claude Sonnet 4.5 is now retired on the Claude API. Calls to `claude-sonnet-4-5-20250929` or `claude-sonnet-4-5` return an error, so any app that still uses either ID stops working until you change it.

We recommend Claude Sonnet 5.5. Change the model in your requests to `claude-sonnet-5-5`, and follow the migration guide for the other changes to make.

Amazon Bedrock and Claude Models on Google Cloud (Google managed) set their own schedules, so dates there can differ.

- **Launch stage:** Deprecated
- **Product:** Claude Platform
- **Model:** Claude Sonnet
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Migration guide](../../api-guides/models/sonnet-5-6/migration-guide.md#claude-sonnet-56-migration-guide), [Docs](../../api-guides/about-claude/model-deprecations.md)
