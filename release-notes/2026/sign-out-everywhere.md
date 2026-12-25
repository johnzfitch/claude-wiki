---
title: "Sign a member out of Claude by API"
source_url: https://claude.com/changelog/sign-out-everywhere
description: "A new Admin API endpoint ends a member's sessions and trusted devices without removing them from your organization. In beta."
published: 2026-11-05
---

# Sign a member out of Claude by API

A new Admin API endpoint ends a member's sessions and trusted devices without removing them from your organization. In beta.

You can now sign a member of your Claude Enterprise organization out of Claude with one Admin API call.

If a laptop goes missing or an account looks wrong, `POST /v1/organizations/users/{user_id}/sign_out` ends their sign-in sessions and trusted devices on every browser and device, along with their OAuth tokens for your organization.

The member stays in the organization and can sign in again right away. The call doesn't end API keys, cloud sessions already running, or scheduled routines, so check those separately. The endpoint is in beta and needs the `admin-user-sign-out-2026-10-08` header.

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Admin controls, Security and compliance
- **Department:** IT and admins, Security
- **Account type:** Enterprise
- **Related links:** [Blog](../../blog/2026/claude-enterprise-security-updates.md), [Docs](../../api-guides/manage-claude/user-management.md#sign-a-member-out-everywhere), [Release notes](../../api-guides/release-notes/overview.md#november-5-2026)
