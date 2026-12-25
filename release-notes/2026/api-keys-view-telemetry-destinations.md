---
title: "Console API keys can now only view and test telemetry destinations"
source_url: https://claude.com/changelog/api-keys-view-telemetry-destinations
description: "To add, change, or delete a telemetry destination, you now use the Console, an admin sign-in to the ant CLI, or a service account's admin token instead of a Console API key."
published: 2026-12-16
---

# Console API keys can now only view and test telemetry destinations

To add, change, or delete a telemetry destination, you now use the Console, an admin sign-in to the ant CLI, or a service account's admin token instead of a Console API key.

API keys, including Admin API keys, can view and test [telemetry destinations](../../api-guides/manage-claude/opentelemetry/api.md#admin-api-and-cli) but can’t change them. To add, change or delete one, use [**OpenTelemetry settings**](https://platform.claude.com/settings/opentelemetry) in the Console, run `ant auth login --admin --profile otel-setup` as an admin, or use a service account’s `org:admin` token.

- **Product:** Claude Platform
- **Department:** IT and admins
- **Account type:** API
- **Related links:** [Docs](../../api-guides/manage-claude/opentelemetry/api.md), [Release notes docs](../../api-guides/release-notes/overview.md)
