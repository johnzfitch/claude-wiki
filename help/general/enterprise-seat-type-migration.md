---
title: "Claude Enterprise: Seat type migration guide"
source_url: https://support.claude.com/en/articles/14128681-claude-enterprise-seat-type-migration-guide
description: "Standard and Premium seats → Claude Enterprise usage-based seats"
updated: 2026-12-15
---

# Claude Enterprise: Seat type migration guide

## Overview

Anthropic is retiring the Standard and Premium seat types for Claude Enterprise and replacing them with a single Claude Enterprise seat with usage billed at API sticker price. Anthropic will manually migrate you to the new seat structure.

> **Warning:** There will be a disruption at the time of transition. Your users may not be able to access Claude while Anthropic is migrating you to the new consumption model.

> **Key facts for this migration**
>
> - With single-SKU consumption, seat tiers are no longer used to control which tools users can access. Instead, admins manage access through role-based access controls (RBAC). If your organization needs to restrict specific users' access to tools like Claude Code or Cowork, we recommend **[configuring your RBAC policies](../team-admin/set-up-role-based-permissions-enterprise.md)** before migrating.
> - Seats will flip from Standard/Premium to Claude Enterprise. No admin action is required to trigger the change.
> - Same org, same account — Your company’s Claude Enterprise org (UUID) stays the same. No new org is created.
> - If your organization uses SCIM, see the **[SCIM provisioning section](#scim-provisioning)** below for important considerations prior to migrating.
> - After the migration is complete, all employees (Primary Owner + Owners + Users) should log out and log back in to refresh the experience and ensure legacy settings are not cached.
> - Admin action recommended — review spend limits before migration, and SCIM group mappings and seat counts after the flip (see sections below).

**Docs: [Billing for Enterprise plans](../plans-team/how-am-i-billed-for-my-enterprise-plan.md)**, **[Purchasing and managing seats](../team-admin/purchase-manage-seats-enterprise-plans.md)**

---

## What happens on migration date

On the day of migration, Anthropic will convert all Standard and Premium seats in your Claude Enterprise org to Claude Enterprise seats. Here is what will and will not change:

| What changes | What stays the same |
| --- | --- |
| • Seat type labels: Standard/Premium → Claude Enterprise<br>• Billing line items will use new Claude Enterprise seat name<br>• SCIM group mapping labels may need updating (see below) | ✅ Organization ID and UUID<br>✅ All user accounts and sessions<br>✅ SSO and domain verification<br>✅ Conversations, projects, memories<br>✅ Compliance API access and keys<br>✅ Admin roles and permissions<br>✅ Feature / capability toggles |

---

## Important: Review spend limits before migration

> Spend limit behavior changes after migration in a few ways that admins should be aware of:
>
> **Org-level limits carry over.** If your org had a spend limit on usage credits (e.g., $10,000), that limit stays in place after migration—but it now applies to all consumption, not just usage credits. Because of this, you may want to increase your limit before migration, especially if it was set to a low cap. When the org-level limit is hit, all users lose access. Think of this as your hard ceiling for spend controls.
>
> **A $0 org-level limit will block all access.** If an admin previously set a $0 limit on usage credits, that $0 will persist—meaning users may be blocked immediately after migration. If users lose access unexpectedly, check your org-level spend limit settings first.
>
> **Per-user limits carry over and apply to all usage.** Any spend limit set for an individual user stays in place after migration. On Standard and Premium seats, that limit only counts usage credits (called "extra usage" in your settings). On usage-based seats, it counts all of the user's usage. A user with a $0 limit will be blocked right after migration, and a user with a very low limit, such as $1, can be blocked soon after. Before migrating, go to **Organization settings → Usage**, review the limits under **Spend limits by user**, and raise any that won't cover a user's full usage. Group spend limits also stay in place and apply to all usage, so review those at the same time. If you've set a spend limit for the usage-based seat type, check that too.
>
> Manage settings in **[Organization settings → Usage](https://claude.ai/admin-settings/usage)**.

---

## Do admins need to reissue seats?

> **Short answer: No.**
>
> Seats convert in place. No invites need to be re-sent and seats do not need to be manually removed and re-added.

However, admins should verify the following after the flip:

> **1. Seat counts are correct** — Go to **[Organization settings → Billing](https://claude.ai/admin-settings/billing)** and confirm the number of Claude Enterprise seats matches your expectations.
>
> **2. User assignments are correct** — Go to **[Organization settings → Members](https://claude.ai/admin-settings/members)** and spot-check that users are assigned the Claude Enterprise seat.
>
> **3. Budget caps carried over** — Go to **[Organization settings → Usage](https://claude.ai/admin-settings/usage)** and verify org-level and individual spend caps.
>
> **4. SCIM mappings are updated** — If using SCIM with group mappings enabled, confirm group assignments reference the new seat type. (See **[SCIM section](#scim-provisioning)** below.)

**Docs: [Managing Members](../team-admin/manage-members-team-enterprise-plans.md)**, **[Purchasing and managing seats](../team-admin/purchase-manage-seats-enterprise-plans.md)**

---

## Assigning seats after the migration

Instructions below on how to purchase and manage seats.

**Docs: [Purchasing and managing seats](../team-admin/purchase-manage-seats-enterprise-plans.md)**, **[Roles and Permissions](../team-admin/roles-and-permissions.md)**

---

## SCIM provisioning

Before you migrate, confirm that all of your Claude Enterprise users are listed in your IdP. Once SCIM is enabled, the IdP is the source of truth for user accounts. Be mindful that Claude accounts are associated with user emails. If a user's email has changed in the IdP, they could lose Claude access.

Additionally, make sure every group that needs seats under the new consumption model is listed in the **Enable group mapping** table. You can find this at Organization settings → Organization and access → User provisioning → SCIM directory sync.

If you rename a group in your IdP, you must re-sync it in Organization settings → Organization and access → User provisioning → SCIM directory sync → Sync. If the group name in your IdP no longer matches what's configured in Claude.ai, members of that group will lose access to the organization until the group mappings are updated.

Detailed instructions on enabling SCIM **[here](../identity-sso/set-up-jit-or-scim-provisioning.md#step-4-configure-groups-in-your-identity-provider-and-map-groups-to-roles-and-seat-types)**.

**Docs: [Setting up JIT or SCIM provisioning](../identity-sso/set-up-jit-or-scim-provisioning.md)**, **[Important Considerations Before Enabling SSO](../identity-sso/before-enabling-sso-and-provisioning.md)**

---

## Spend limits

Claude Enterprise plans offer a hierarchical spend control system with three levels. Limits cascade — a user can never exceed the org level limits.

| Level | Scope | Who sets it |
| --- | --- | --- |
| **1. Organization** | Entire Claude Enterprise org | Primary Owner / Owner |
| **2. Group controls** | Groups with RBAC | Primary Owner / Owner |
| **3. Individual** | Specific user | Primary Owner / Owner |

Make sure to implement spend limits at the organization, group, and individual levels. However, be careful with the Organization level, given all accounts will lose access to Claude Enterprise once that limit is hit.

**Docs: [Configuring spend limits](../plans-team/how-am-i-billed-for-my-enterprise-plan.md)**, **[Manage groups and group spend limits](../team-admin/manage-groups-group-spend-limits.md)**

---

## End user experience

This migration is designed to be seamless for end users. Here is what they will and will not experience:

| What users will notice | What users will NOT experience |
| --- | --- |
| - Disruption at the time of transition. Users will not be able to access Claude while Anthropic is migrating you to the new model<br>- Login/logout required post-migration<br>- Their seat type label in their profile may say “Claude Enterprise” instead of “Standard” or “Premium”<br>- No other visible changes to their Claude.ai experience | - Loss of conversation history<br>- Change to their projects or files<br>- Change to active Claude Code sessions |

---

## Admin capabilities quick reference

Below is a breakdown of important admin features and capabilities.

| Category | Capability | Documentation |
| --- | --- | --- |
| Organization | Roles & permissions | **[Roles and Permissions](../team-admin/roles-and-permissions.md)** |
| Data & Privacy | Data retention controls | **[Custom Data Retention](../team-security/configure-custom-data-retention-controls.md)** |
| Data & Privacy | Audit logs | **[Access Audit Logs](../team-security/access-audit-logs.md)** |
| Data & Privacy | Usage analytics | **[Usage Analytics](../team-analytics/view-usage-analytics-team-enterprise.md)** |
| Data & Privacy | Analytics API | **[Analytics API](../../api-guides/manage-claude/analytics-api.md)** |
| Data & Privacy | Analytics API reference guide | **[Analytics API reference guide](../../api-reference/beta/organization/analytics.md)** |
| Compliance | Compliance API | **[Compliance API](../team-security/access-the-compliance-api.md)** |
| Identity | SSO configuration | **[Setting Up SSO](../identity-sso/set-up-single-sign-on-sso.md)** |
| Identity | SCIM provisioning | **[Setting Up SCIM](../identity-sso/set-up-jit-or-scim-provisioning.md)** |
| Roles and permissions | RBAC | **[Set up role-based permissions](../team-admin/set-up-role-based-permissions-enterprise.md)** |
| Roles and permissions | RBAC | **[Manage groups and group spend limits](../team-admin/manage-groups-group-spend-limits.md)** |
| Roles and permissions | RBAC | **[Manage custom roles](../team-admin/manage-custom-roles-on-enterprise-plans.md)** |
| Capabilities | Web search | **[Web Search](../features/enable-and-use-web-search.md)** |
| Capabilities | Code execution & file creation | **[Code Execution](../features/create-and-edit-files-with-claude.md)** |
| Capabilities | Enterprise Search | **[Enterprise Search](../team-features/use-enterprise-search.md)** |
| Capabilities | Claude in Chrome | **[Claude in Chrome](../chrome/claude-in-chrome-admin-controls.md)** |
| Capabilities | Claude for Excel | **[Claude for Excel](../../claude-apps/office-agents/excel.md)** |
| Capabilities | Claude for PowerPoint | **[Claude for PowerPoint](../../claude-apps/office-agents/powerpoint.md)** |
| Capabilities | Cowork | **[Cowork for Enterprise plans](../cowork/claude-cowork-team-enterprise-plans.md)** |
| Capabilities | Cowork plugins | **[Usage plugins in Cowork](../features/use-plugins-in-claude.md)** |
| Capabilities | Connectors | **[Connectors overview](../connectors/connectors-extend-claude-capabilities.md)** |
| Connectors | Custom connectors with Remote MCP | **[Get started with custom connectors using remote MCP](../connectors/get-started-custom-connectors-remote-mcp.md)** |

---

## Frequently asked questions

### Will users lose their conversation history or projects?

No. All data—conversations, projects, memories, and uploaded files—is preserved through the migration.

### Do users need to log out and back in?

Yes. After the migration is complete, all employees should log out and log back in to refresh the experience and ensure legacy settings are not cached.

### Will our Compliance API keys stop working?

No. Compliance API access and all existing API keys continue to function. The Compliance API does not reference seat types.

### Will our SSO or domain verification be affected?

No. SSO configuration and domain verification are org-level settings that are completely unaffected by the seat type rename.

### How does this impact billing?

Billing line items will reflect the new seat type name (Claude Enterprise).
