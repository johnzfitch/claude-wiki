---
title: "Manage Claude Enterprise members with the Admin API"
source_url: https://claude.com/changelog/admin-api-enterprise-user-management
description: "List and look up members, change roles, send invites, and manage groups by API. In beta for all Enterprise orgs."
published: 2026-07-14
---

# Manage Claude Enterprise members with the Admin API

List and look up members, change roles, send invites, and manage groups by API. In beta for all Enterprise orgs.

IT can now onboard and offboard people from its own systems with the Admin API, in beta for every Claude Enterprise organization.

- Members: list them, find one by email address, change a role, or remove someone
- Invites: send and withdraw them
- Groups: manage groups and who belongs to them
- Custom roles: read them

Requests for groups and custom roles need the `anthropic-beta: ce-user-management-2026-07-13` header. Requests for members and invites need no beta header.

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Admin controls
- **Department:** IT and admins
- **Account type:** Enterprise
- **Related links:** [Docs](../../api-guides/manage-claude/user-management.md), [Admin API reference](../../api-reference/beta/organization.md), [Release notes](../../api-guides/release-notes/overview.md#july-14-2026)
