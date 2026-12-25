---
title: "Centralized management is now available in beta"
source_url: https://claude.com/changelog/centralized-management
description: "Centralized management at admin.claude.com runs single sign-on, SCIM, domains, and groups from the parent organization, in beta."
published: 2026-11-05
---

# Centralized management is now available in beta

Centralized management at admin.claude.com runs single sign-on, SCIM, domains, and groups from the parent organization, in beta.

Centralized management is now available in beta, giving your parent organization, which represents your company across its Claude Enterprise and Claude Platform organizations, its own [admin console](https://admin.claude.com).

You manage single sign-on, directory sync (SCIM), domain verification, and groups there once, instead of in each organization. If your parent organization includes at least one Claude Enterprise organization, you can also create Compliance API keys that can read data across organizations.

The console adds two roles, parent organization owner and parent organization admin, and a company can connect more than one identity provider. Each organization keeps its own members, roles, settings, and organization-level security controls.

To start, an eligible admin of any organization under your parent goes to admin.claude.com and proposes the parent organization admins. Eligible admins of any remaining organizations approve.

Not every parent organization or organization is eligible yet, so check the [setup guide](../../help/team-admin/get-started-with-centralized-management.md) before you start.

**Important**

Setup can't be undone. Decide who your parent organization admins are first.

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Admin controls
- **Department:** IT and admins
- **Account type:** Enterprise, API
- **Related links:** [Blog](../../blog/2026/claude-enterprise-security-updates.md), [Help Center](../../help/team-admin/get-started-with-centralized-management.md)
