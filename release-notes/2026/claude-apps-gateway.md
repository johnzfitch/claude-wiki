---
title: "Manage Claude Code deployments on your cloud provider with the Claude apps gateway"
source_url: https://claude.com/changelog/claude-apps-gateway
description: "The self-hosted Claude apps gateway adds SSO login, central policy, role-based access, and per-user cost tracking."
published: 2026-06-29
---

# Manage Claude Code deployments on your cloud provider with the Claude apps gateway

The self-hosted Claude apps gateway adds SSO login, central policy, role-based access, and per-user cost tracking.

The Claude apps gateway is now available as a self-hosted control plane for running Claude Code on Amazon Bedrock, Google Cloud, or Microsoft Foundry, with corporate SSO login, centrally enforced policy, role-based access, and per-user cost attribution.

The gateway replaces a cloud credential for every developer, settings pushed to every laptop, and separate tooling to see who spent what. It runs as a single stateless container on Linux, backed by a PostgreSQL database. Onboarding a developer means adding them to your identity provider, and offboarding means removing them.

- **Launch stage:** Generally available
- **Product:** Claude Code
- **Feature:** Admin controls
- **Department:** IT and admins
- **Account type:** API
- **Related links:** [Blog](../../blog/2026/introducing-the-claude-apps-gateway.md), [Docs](../../claude-code/claude-apps-gateway.md)
