---
title: "Authenticate to the Claude API without static keys"
source_url: https://claude.com/changelog/workload-identity-federation
description: "Workload Identity Federation swaps long-lived API keys for short-lived tokens from your own identity provider."
published: 2026-05-04
---

# Authenticate to the Claude API without static keys

Workload Identity Federation swaps long-lived API keys for short-lived tokens from your own identity provider.

You can now authenticate workloads to the Claude API with short-lived OIDC tokens from the identity provider you already run, so there's no long-lived API key to store, rotate, or leak. AWS IAM, Google Cloud, GitHub Actions, Kubernetes, Microsoft Entra ID, Okta, and SPIFFE all work.

WIF covers all Claude API endpoints, including accessing endpoints through SDKs and Claude Code.

Set up issuers and federation rules in the [Claude Console](https://platform.claude.com/settings/workload-identity-federation), and the SDKs handle token exchange and refresh for you.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Feature:** Security and compliance
- **Department:** Engineering, Security
- **Account type:** API
- **Related links:** [Set up federation](https://platform.claude.com/settings/workload-identity-federation), [Docs](../../api-guides/manage-claude/workload-identity-federation.md), [Blog](../../blog/2026/workload-identity-federation.md)
