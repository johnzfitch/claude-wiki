---
title: "SharePoint lists and OneNote now in Claude Desktop on third-party (3P)"
source_url: https://claude.com/changelog/desktop-sharepoint-onenote
description: "For organizations that route Claude Desktop through their own inference provider, the built-in Microsoft 365 connector now works with SharePoint lists and HTML pages, OneNote, and sharing links, as its permission settings allow."
published: 2026-12-10
---

# SharePoint lists and OneNote now in Claude Desktop on third-party (3P)

For organizations that route Claude Desktop through their own inference provider, the built-in Microsoft 365 connector now works with SharePoint lists and HTML pages, OneNote, and sharing links, as its permission settings allow.

You can now work with SharePoint lists and HTML pages, OneNote, and sharing links through the built-in Microsoft 365 connector, and find a coworker's contact details in people search. These additions are available in [Claude Desktop on third-party (3P)](../../claude-apps/third-party/claude-desktop/overview.md), which sends model inference through a provider your organization configures.

Your admin chooses which of these you can use through the connector's `scope` setting, and by default you're asked to confirm before a SharePoint list or page is changed or published.

To turn on OneNote, admins add its new permissions to `scope`, after every computer in the organization has version 19.9903.0 of the Claude desktop app. See the [docs](../../claude-apps/third-party/claude-desktop/connectors-m365.md) for more details.

- **Product:** Claude
- **Feature:** Plugins
- **Surface:** Desktop
- **Department:** IT and admins
- **Related links:** [Docs](../../claude-apps/third-party/claude-desktop/connectors-m365.md#local-connector), [Release notes docs](../../claude-apps/cowork/changelog.md)
