---
title: "Block files and email from Claude by sensitivity label"
source_url: https://claude.com/changelog/block-files-and-email-by-sensitivity-label
description: "In a public beta rolling out on Enterprise plans, your organization can now pick Microsoft Purview sensitivity labels, and Claude won't read the content of Microsoft 365 files and email that carry them, on a best-effort basis."
published: 2026-11-18
---

# Block files and email from Claude by sensitivity label

In a public beta rolling out on Enterprise plans, your organization can now pick Microsoft Purview sensitivity labels, and Claude won't read the content of Microsoft 365 files and email that carry them, on a best-effort basis.

Your organization can now pick Microsoft Purview sensitivity labels, and Claude won't read the content of Microsoft 365 files and email that carry them, on a best-effort basis. Each sublabel must be picked on its own, because blocking a parent label doesn't block its sublabels.

The public beta is rolling out gradually on Enterprise plans, so some organizations will get it later, and some, including those with HIPAA-ready configurations, can't use it.

Label blocking relies on the labels that Microsoft and the document report, so content that is unlabeled or mislabeled may not be blocked. It supplements, and does not replace, your organization's own data protection controls.

The block works in the Microsoft 365 connector, and in Claude for Word, Excel, PowerPoint, and Outlook when members sign in with an account in your Claude organization. Third-party platform setups have their own settings. If an add-in can't load your organization's list, Claude may read blocked content until it loads.

The block doesn't cover Teams messages, calendar events, transcripts, or SharePoint pages, and file listings and search can still show a blocked file's name, or a blocked email's subject, sender, and date.

The connector checks only Word, Excel, PowerPoint, PDF, and MP4 files. Blocked labels apply to everyone who uses the connector with an account from your Microsoft tenant, including people outside your Claude organization.

Claude for Outlook can't check labels on messages in shared and delegated mailboxes. Files uploaded to Claude and files read locally in Claude Cowork aren't checked for labels.

An Owner turns it on in claude.ai under [**Organization settings > Data and privacy > Blocked sensitivity labels**](https://claude.ai/admin-settings/sensitivity-labels), by connecting a Microsoft tenant and adding labels. The person connecting needs one of the Microsoft admin roles in the [Help Center article](../../help/connectors/block-files-email-sensitivity-label.md). Blocking in the add-ins starts after people close and reopen them. [Microsoft's label guide](https://learn.microsoft.com/en-us/purview/sensitivity-labels) covers how labels work.

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Plugins, Security and compliance, Admin controls
- **Surface:** Claude for Microsoft 365
- **Department:** IT and admins, Security
- **Account type:** Enterprise
- **Related links:** [Block labeled content](https://claude.ai/admin-settings/sensitivity-labels), [Help Center](../../help/connectors/block-files-email-sensitivity-label.md)
