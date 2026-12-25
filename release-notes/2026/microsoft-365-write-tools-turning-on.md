---
title: "Microsoft 365 connector write tools turning on by default"
source_url: https://claude.com/changelog/microsoft-365-write-tools-turning-on
description: "Starting December 9, off-by-default Microsoft 365 write tools will gradually turn on with Always ask where the connector was first added before November 9."
published: 2026-12-09
---

# Microsoft 365 connector write tools turning on by default

Starting December 9, off-by-default Microsoft 365 write tools will gradually turn on with Always ask where the connector was first added before November 9.

Starting December 9, [write tools](microsoft-365-connector-write-tools.md) that are off by default, and that no admin has blocked, will gradually turn on with Always ask for eligible Team and Enterprise organizations that first added the Microsoft 365 connector before November 9.

Saved settings are kept, so a blocked tool or connector stays Blocked. If a tool is set to Always allow, Claude may use it without asking anyone first, including in “Automatically approve” mode and in some scheduled tasks.

You can review write tools in [Connectors](https://claude.ai/admin-settings/connectors) and block any you want off. Saving applies at once: unblocked tools turn on, and members' earlier Always allow choices can take effect, so Claude may stop asking. See the [Help Center](../../help/connectors/set-up-the-microsoft-365-connector.md) for more details.

- **Launch stage:** Generally available
- **Product:** Claude
- **Feature:** Plugins, Admin controls
- **Department:** IT and admins
- **Account type:** Team, Enterprise
- **Related links:** [Connector setup guide](../../help/connectors/set-up-the-microsoft-365-connector.md)
