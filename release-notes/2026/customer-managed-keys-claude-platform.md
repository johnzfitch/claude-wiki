---
title: "Customer-managed encryption keys are now available on the Claude Platform"
source_url: https://claude.com/changelog/customer-managed-keys-claude-platform
description: "Customer-managed encryption keys (CMEK) are now generally available, so eligible Claude Platform organizations can encrypt certain stored data with a key they control."
published: 2026-06-01
---

# Customer-managed encryption keys are now available on the Claude Platform

Customer-managed encryption keys (CMEK) are now generally available, so eligible Claude Platform organizations can encrypt certain stored data with a key they control.

Organizations on the Claude Platform can now encrypt certain data at rest with a key they own in their cloud key management service (KMS), either AWS KMS or Google Cloud KMS.

You rotate and revoke the key in your KMS, and your KMS can log key operations. The CMEK docs explain what revoking a key covers.

CMEK covers the Claude API and the Claude Console. Ask your Anthropic account team for access, then an admin attaches a key to each workspace in the Claude Console or with the Admin API. Workspaces without a key aren't affected.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Feature:** Security and compliance
- **Surface:** Claude Console
- **Department:** Engineering, Security
- **Account type:** API
- **Related links:** [Docs](../../api-guides/manage-claude/cmek.md), [How it works](../../api-guides/manage-claude/cmek-how-it-works.md)
