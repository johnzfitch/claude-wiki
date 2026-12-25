---
title: "Compliance API is now self-serve"
source_url: https://claude.com/changelog/compliance-api-self-serve
description: "Admins of eligible standalone Claude API and Claude Platform on AWS organizations can now turn on the Compliance API in Claude Console."
published: 2026-08-05
---

# Compliance API is now self-serve

Admins of eligible standalone Claude API and Claude Platform on AWS organizations can now turn on the Compliance API in Claude Console.

If you're an admin of an eligible standalone Claude API or Claude Platform on AWS organization, you can now turn on the Compliance API yourself in Claude Console, with no request to your Anthropic account team. It's generally available. Turning it on takes effect right away and also turns on audit logging.

To start, turn on the Compliance API on the [**Compliance**](https://platform.claude.com/settings/security) page, then, on the Claude API, create a new Admin API key. Only keys created after the Compliance API is on can read the Activity Feed. Reading chats, files, and projects needs a Claude Enterprise organization.

- **Launch stage:** Generally available
- **Product:** Claude Platform
- **Feature:** Admin controls, Security and compliance
- **Surface:** Claude Console
- **Department:** IT and admins, Security
- **Account type:** API
- **Related links:** [Turn on Compliance API](https://platform.claude.com/settings/security), [Docs](../../api-guides/manage-claude/compliance-api-access.md), [Compliance API docs](../../api-guides/manage-claude/compliance-api.md)
