---
title: "Block files and email by sensitivity label, now generally available"
source_url: https://claude.com/changelog/sensitivity-label-blocking-generally-available
description: "Sensitivity label blocking is now generally available, so Claude won't read content with the Microsoft Purview labels your organization blocks in the Microsoft 365 connector or Claude for Word, Excel, PowerPoint, and Outlook, on a best-effort basis."
published: 2026-12-02
---

# Block files and email by sensitivity label, now generally available

Sensitivity label blocking is now generally available, so Claude won't read content with the Microsoft Purview labels your organization blocks in the Microsoft 365 connector or Claude for Word, Excel, PowerPoint, and Outlook, on a best-effort basis.

Sensitivity label blocking is now generally available on the Enterprise plan. Your organization picks the Microsoft Purview sensitivity labels to block, and Claude won't read files and email with those labels in the Microsoft 365 connector, or in Claude for Word, Excel, PowerPoint, and Outlook when members sign in with an account in your Claude organization.

Label blocking is a best-effort filter that depends on the labels Microsoft reports. Not all files or surfaces are covered, so this setting shouldn't replace your organization's own access controls.

It's off by default. An Owner turns it on under [**Organization settings > Data and privacy > Blocked sensitivity labels**](https://claude.ai/admin-settings/sensitivity-labels), and it applies to everyone who uses the connector with an account from your Microsoft tenant, including people outside your Claude organization. It isn't available to some organizations, including those that have enabled HIPAA. The [Help Center article](../../help/connectors/block-files-email-sensitivity-label.md) covers setup, what isn't checked, and who can't use it.

- **Launch stage:** Generally available
- **Product:** Claude
- **Feature:** Plugins, Security and compliance, Admin controls
- **Surface:** Claude for Microsoft 365
- **Department:** IT and admins, Security
- **Account type:** Enterprise
- **Related links:** [Help Center](../../help/connectors/block-files-email-sensitivity-label.md), [Docs](../../claude-apps/office-agents/sensitivity-labels.md)
