---
title: "Refusal responses now say why"
source_url: https://claude.com/changelog/refusal-stop-details
description: "A refusal response returns a category and an explanation, so your app can route each kind."
published: 2026-05-28
---

# Refusal responses now say why

A refusal response returns a category and an explanation, so your app can route each kind.

When Claude declines a request, the `stop_details` field on the response gives you a `category` (`cyber`, `bio`, or `null`) and a human-readable `explanation`, so your application can now send different kinds of refusal to the right next step instead of showing every user the same dead end.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Feature:** Safeguards
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Docs](../../api-guides/build-with-claude/refusals-and-fallback.md#what-youll-see), [Handle streaming refusals](../../api-guides/test-and-evaluate/strengthen-guardrails/handle-streaming-refusals.md), [Release notes](../../api-guides/release-notes/overview.md#may-28-2026)
