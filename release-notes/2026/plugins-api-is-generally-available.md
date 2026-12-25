---
title: "Plugins API is now generally available"
source_url: https://claude.com/changelog/plugins-api-is-generally-available
description: "Claude Enterprise admins can now manage their organization's plugins from their own tools and release pipelines with the generally available Plugins API."
published: 2026-12-14
---

# Plugins API is now generally available

Claude Enterprise admins can now manage their organization's plugins from their own tools and release pipelines with the generally available Plugins API.

The [Plugins API](../../api-guides/manage-claude/plugins-api.md) is now generally available, so you can manage your organization's plugins from your own tools. You can list the plugins in your organization, publish new plugins and versions, choose which version members get, and set who can use each plugin.

You can also download a version's files to review them, and check a Git marketplace's contents before you connect it.

To get started, have your primary owner create an Enterprise Admin API key in [**Organization settings > API**](https://claude.ai/admin-settings/api-access), with `read:plugins` to view plugins and `write:plugins` to publish, set versions, or change access.

For example, your release pipeline can upload a new version of a plugin and, if something breaks, switch members back to the version they had before.

The Plugins API is available to eligible Claude Enterprise organizations.

- **Launch stage:** Generally available
- **Product:** Claude
- **Feature:** Admin controls, Plugins
- **Department:** IT and admins
- **Account type:** Enterprise
- **Related links:** [Create an API key](https://claude.ai/admin-settings/api-access), [Docs](../../api-guides/manage-claude/plugins-api.md)
