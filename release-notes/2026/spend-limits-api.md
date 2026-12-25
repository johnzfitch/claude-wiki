---
title: "Manage spend limits through the Claude Enterprise Admin API"
source_url: https://claude.com/changelog/spend-limits-api
description: "Spend limits in the Claude Enterprise Admin API are now generally available, so admins can set member limits and approve or deny requests for more."
published: 2026-06-18
---

# Manage spend limits through the Claude Enterprise Admin API

Spend limits in the Claude Enterprise Admin API are now generally available, so admins can set member limits and approve or deny requests for more.

Claude Enterprise admins can manage member spend limits and approve or deny requests for higher limits through the Admin API, so they can connect their own approval tools. These features were previously in public beta and are now generally available.

For each member, admins can read the effective limit, where that limit comes from, and spend so far this month. They can also set or clear a per-user override and approve or deny increase requests.

The API is available to Claude Enterprise organizations. The Primary Owner creates an Admin API key with the spend limits scopes.

- **Launch stage:** Generally available
- **Product:** Claude
- **Feature:** Admin controls, Usage and billing
- **Department:** IT and admins, Finance
- **Account type:** Enterprise
- **Related links:** [Docs](../../api-guides/manage-claude/spend-limits-api.md), [Blog](../../blog/2026/admin-usage-and-spend-controls.md)
