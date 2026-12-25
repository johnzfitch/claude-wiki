---
title: "Enterprise Admin Console adds Claude Code and Claude for Excel, PowerPoint, Word, and Outlook"
source_url: https://claude.com/changelog/enterprise-admin-console-adds-products
description: "Admins who manage Claude Desktop from the Enterprise Admin Console can now manage Claude Code and Claude for Excel, PowerPoint, Word, and Outlook there, in beta."
published: 2026-11-20
---

# Enterprise Admin Console adds Claude Code and Claude for Excel, PowerPoint, Word, and Outlook

Admins who manage Claude Desktop from the Enterprise Admin Console can now manage Claude Code and Claude for Excel, PowerPoint, Word, and Outlook there, in beta.

Admins can now turn on sign-in for Claude Code and for the Claude for Microsoft 365 add-ins in the same console they use for Claude Desktop.

Developers sign in to the organization from Claude Code in the terminal or VS Code, and Claude Code applies the console settings as managed settings. While developers are signed in, Remote Control, cloud sessions, voice mode, and connectors from their claude.ai account aren't available.

Admins also manage the add-in's settings in the console. Signing in to the organization from Claude Code or the add-in is off until an admin turns it on. Console setup for these products is in beta for organizations that Anthropic has set up on the Enterprise Admin Console.

The console can't require developers to sign in from Claude Code. If a computer already has any Claude Code managed setting, Claude Code there ignores the console unless those settings name your organization.

You can require sign-in with a settings file on a developer's computer, but that settings file stops Claude Desktop on the same computer.

Add-in settings apply only to members who sign in to this organization. Members can change the add-in's connection or log in with another paid account. If a member logs in with a personal plan, for example, prompts and document content go to Anthropic. The add-in doesn't support Bedrock Mantle or custom Bedrock base URLs.

- **Launch stage:** Beta
- **Product:** Claude, Claude Code
- **Feature:** Admin controls
- **Surface:** Desktop
- **Department:** IT and admins
- **Account type:** API
- **Related links:** [Claude Code docs](../../claude-apps/third-party/claude-desktop/admin-console-claude-code.md), [Add-in docs](../../claude-apps/office-agents/admin-console.md)
