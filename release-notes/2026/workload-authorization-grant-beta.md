---
title: "Workload Authorization Grant is now available in beta"
source_url: https://claude.com/changelog/workload-authorization-grant-beta
description: "Give each agent in Claude Tag its own short-lived credential for your systems, in place of a shared API key."
published: 2026-12-08
---

# Workload Authorization Grant is now available in beta

Give each agent in Claude Tag its own short-lived credential for your systems, in place of a shared API key.

You can now give each agent its own short-lived credential through [Workload Authorization Grant](../../blog/2026/workload-authorization-grant.md) (WAG), an open standard built on OAuth, so you can trace each agent across your systems and cut off a single agent without replacing a shared key.

Connect your OAuth authorization server in Claude Tag under [**Admin settings > Claude Tag > Federated agent access**](https://claude.ai/admin-settings/claude-tag/federated-cloud-access) to start.

WAG is in public beta for Claude Tag and in private beta for Claude Managed Agents, where you can [request access](https://claude.com/form/workload-authorization-grants).

- **Launch stage:** Beta
- **Product:** Claude, Claude Tag, Claude Managed Agents, Claude Platform
- **Account type:** Team, Enterprise
- **Related links:** [Connect a server](https://claude.ai/admin-settings/claude-tag/federated-cloud-access), [Blog](../../blog/2026/workload-authorization-grant.md), [Docs](../../claude-apps/claude-tag/admins/federated-access/authorization-server.md)
