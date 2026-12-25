---
title: "Give a custom role an Owner's admin permissions"
source_url: https://claude.com/changelog/custom-roles-owner-access
description: "Owner access gives full admin permissions while the role still governs models, connectors, and features. In beta."
published: 2026-10-20
---

# Give a custom role an Owner's admin permissions

Owner access gives full admin permissions while the role still governs models, connectors, and features. In beta.

You can now give someone an Owner's admin permissions and still govern which models, connectors, and features they use. Owners skip custom roles, so until now it was one or the other.

Turn on **Owner access** on a role's **Permissions** tab in [**Organization settings > Roles**](https://claude.ai/admin-settings/roles), and people in its groups get full admin access under the rest of that role's limits.

Owner access is in beta on Claude Enterprise and doesn't cover what only the Primary Owner can do. It applies to members whose role is set to **Custom**, so add an Owner to the group before you change their role.

Anyone who manages **Identity & Access** can turn on Owner access, for their own role too, so keep that permission to people you trust with it.

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Admin controls
- **Department:** IT and admins
- **Account type:** Enterprise
- **Related links:** [Edit a custom role](https://claude.ai/admin-settings/roles), [Help Center](../../help/team-admin/manage-custom-roles-on-enterprise-plans.md), [Set up permissions](../../help/team-admin/set-up-role-based-permissions-enterprise.md)
