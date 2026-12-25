---
title: "Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6"
source_url: https://claude.com/changelog/structured-outputs-v2
description: "Structured outputs no longer guarantee a schema match on Claude Opus 5.6 and Claude Sonnet 5.6, so update your app before you switch models."
published: 2026-12-21
---

# Structured outputs change on Claude Opus 5.6 and Claude Sonnet 5.6

Structured outputs no longer guarantee a schema match on Claude Opus 5.6 and Claude Sonnet 5.6, so update your app before you switch models.

Claude Opus 5.6 and Claude Sonnet 5.6 use [Structured Outputs v2](../../api-guides/build-with-claude/structured-outputs.md), a breaking change: the API no longer guarantees that a response matches your schema. This applies to JSON outputs and strict tool use.

If a response can't match, it ends with a new stop reason, `schema_enforcement_failed`. On Amazon Bedrock, you get a 400 error instead for now, so apps need to handle both.

- **Product:** Claude Platform
- **Model:** Claude Opus, Claude Sonnet
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/structured-outputs/troubleshooting.md)
