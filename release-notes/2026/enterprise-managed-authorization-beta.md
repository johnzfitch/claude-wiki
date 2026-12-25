---
title: "Give teams access to connectors automatically through your identity provider"
source_url: https://claude.com/changelog/enterprise-managed-authorization-beta
description: "Admins authorize a connector once and teams get access on first login through their IdP groups. Okta comes first."
published: 2026-06-18
---

# Give teams access to connectors automatically through your identity provider

Admins authorize a connector once and teams get access on first login through their IdP groups. Okta comes first.

Admins can now provision [MCP connectors](https://claude.ai/admin-settings/connectors) for the whole organization through their identity provider, starting with Okta. You authorize a connector once. Teams then get access through their existing IdP groups and roles, and they find the connector in place the first time they open Claude.

You can also require that a connector only ever connects through the IdP, which keeps personal accounts out of work tools.

Enterprise-managed authorization is in beta on Team and Enterprise plans, and you need to apply for access.

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Plugins, Admin controls
- **Department:** IT and admins
- **Account type:** Team, Enterprise
- **Related links:** [Set up connectors](https://claude.ai/admin-settings/connectors), [Blog](../../blog/2026/enterprise-managed-auth.md), [Docs](../../claude-apps/connectors/building/enterprise-managed-auth.md)
