---
title: "Set an expiration date on API keys"
source_url: https://claude.com/changelog/api-key-expiration
description: "When you create an API key or Admin API key in the Claude Console, pick a preset expiration, a custom duration, or Never."
published: 2026-07-08
---

# Set an expiration date on API keys

When you create an API key or Admin API key in the Claude Console, pick a preset expiration, a custom duration, or Never.

You can now give an API key or an [Admin API key](https://platform.claude.com/settings/admin-keys) an end date, which limits the damage if it leaks.

When you create an API key in the [Claude Console](https://platform.claude.com/settings/keys), choose an expiration: a preset (3 hours, 1 day, 7 days, or 30 days), a custom duration, or **Never**.

If your organization has a maximum expiration policy, the Console limits presets and custom durations to the policy maximum, and **Never** is unavailable. Anthropic emails the key's creator as the expiration approaches. Keys with a lifetime shorter than 7 days expire without a warning email.

Keys you already have don't change. To check a key's expiration by API, read `expires_at` in the Admin API.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Feature:** Security and compliance
- **Surface:** Claude Console
- **Department:** Engineering, Security
- **Account type:** API
- **Related links:** [Create an API key](https://platform.claude.com/settings/keys), [Docs](../../api-guides/manage-claude/api-keys.md#key-expiration), [Release notes](../../api-guides/release-notes/overview.md#july-8-2026)
