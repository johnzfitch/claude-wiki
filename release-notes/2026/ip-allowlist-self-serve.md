---
title: "Set up your own IP allowlist in the Claude Console"
source_url: https://claude.com/changelog/ip-allowlist-self-serve
description: "Refuse requests to covered services from addresses not on your list, which limits where a leaked API key can be used. In beta."
published: 2026-11-05
---

# Set up your own IP allowlist in the Claude Console

Refuse requests to covered services from addresses not on your list, which limits where a leaked API key can be used. In beta.

You can now limit where your organization's API keys work by setting up an IP allowlist in the [Claude Console](https://platform.claude.com/settings/identity). If a key leaks, requests to covered services from addresses outside your list are refused, which makes the key much harder to use. Add IPv4 and IPv6 addresses or CIDR ranges, up to 1,000 per organization.

An allowlist limits where a key works but not for how long, so pair it with a short key expiration or Workload Identity Federation. IP allowlists are in beta, and Claude Enterprise admins can manage their own the same way, without going through Anthropic.

- **Launch stage:** Beta
- **Product:** Claude Platform
- **Feature:** Security and compliance
- **Surface:** Claude Console
- **Department:** Security
- **Account type:** Enterprise, API
- **Related links:** [Set up an IP allowlist](https://platform.claude.com/settings/identity), [Blog](../../blog/2026/claude-enterprise-security-updates.md), [Docs](../../api-guides/manage-claude/ip-allowlist.md)
