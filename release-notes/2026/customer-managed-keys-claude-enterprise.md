---
title: "Customer-managed encryption keys for Claude Enterprise"
source_url: https://claude.com/changelog/customer-managed-keys-claude-enterprise
description: "Eligible Claude Enterprise organizations can now encrypt certain new Claude data at rest with a key they hold in their own cloud account."
published: 2026-06-15
---

# Customer-managed encryption keys for Claude Enterprise

Eligible Claude Enterprise organizations can now encrypt certain new Claude data at rest with a key they hold in their own cloud account.

Eligible Claude Enterprise organizations can now encrypt certain new Claude data at rest, such as chats, projects, and files, with a key in their own cloud account, instead of a key Anthropic manages. You can revoke the key, and the CMEK docs explain what that covers.

Customer-managed encryption keys (CMEK) are generally available on claude.ai and in Claude Code in the terminal. Ask your Anthropic account team for access. Once Anthropic enables CMEK, your Owner or Primary Owner connects a key. Only content stored after that is encrypted with the key.

**Important**

Connecting a key can't be undone, and data can't be recovered if the key is lost or deleted.

- **Launch stage:** Generally available
- **Product:** Claude, Claude Code
- **Feature:** Security and compliance
- **Department:** IT and admins, Security
- **Account type:** Enterprise
- **Related links:** [Docs](../../api-guides/manage-claude/cmek.md), [Help Center](../../help/team-security/customer-managed-encryption-keys-cmek.md)
