---
title: "Plugins auto-connect at Claude login"
source_url: https://claude.com/changelog/plugins-auto-connect-at-login
description: "In beta, plugins an admin sets up now connect automatically on eligible plans when members with a matching email log in to Claude, if the plugin's MCP server accepts Claude as a trusted issuer, with no sign-in page or re-authorizing."
published: 2026-11-03
---

# Plugins auto-connect at Claude login

In beta, plugins an admin sets up now connect automatically on eligible plans when members with a matching email log in to Claude, if the plugin's MCP server accepts Claude as a trusted issuer, with no sign-in page or re-authorizing.

Admins on eligible Team and Enterprise plans can now set up a plugin once, even without an identity provider, and members with a matching email connect automatically when they log in to Claude. Auto-connect is in beta and works with connectors whose provider supports it.

When Claude connects a member, it checks organization membership, not SSO, MFA, or the app's own sign-in rules, and matches members by email. When someone leaves, Claude stops signing them in, but access a service already granted lasts until it expires, so remove them from that service too, before their email address is reused.

To start, open a connector in [**Organization settings > Connectors**](https://claude.ai/admin-settings/connectors), choose **Set up** next to **Managed authorization**, and pick **Claude-issued**, then have someone who runs the connected app add your issuer URL as a trusted issuer. If you're building plugins, you can [add support](../../claude-apps/connectors/building/enterprise-managed-auth.md).

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Plugins, Admin controls
- **Department:** IT and admins
- **Account type:** Team, Enterprise
- **Related links:** [Set up auto-connect](https://claude.ai/admin-settings/connectors), [Help Center](../../help/connectors/auto-connect-organization-apps-claude.md), [Docs](../../claude-apps/connectors/building/enterprise-managed-auth.md)
