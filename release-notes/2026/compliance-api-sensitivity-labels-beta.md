---
title: "Compliance API now shows Microsoft Purview sensitivity labels in beta"
source_url: https://claude.com/changelog/compliance-api-sensitivity-labels-beta
description: "In beta, eligible Claude Enterprise organizations can now get the Microsoft Purview sensitivity labels of uploaded files through the Compliance API."
published: 2026-12-09
---

# Compliance API now shows Microsoft Purview sensitivity labels in beta

In beta, eligible Claude Enterprise organizations can now get the Microsoft Purview sensitivity labels of uploaded files through the Compliance API.

The Compliance API now shows the Microsoft Purview sensitivity labels of Word, Excel, PowerPoint, and PDF files that members upload to a chat or project. There's nothing to turn on, and because labels come from each uploaded file itself, there's nothing to set up in Purview.

For example, when someone adds a spreadsheet labeled Confidential to a project, the upload event for that spreadsheet in the [Activity Feed](../../api-guides/manage-claude/compliance-activity-feed.md) can include that label's ID. The file metadata and chat messages endpoints can also return labels for files in chats.

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Security and compliance
- **Department:** Security, IT and admins
- **Account type:** Enterprise
- **Related links:** [Read the labels docs](../../api-guides/manage-claude/compliance-content-data.md#microsoft-purview-sensitivity-labels-mip-labels), [Blog](../../blog/2026/microsoft-purview-sensitivity-labels.md)
