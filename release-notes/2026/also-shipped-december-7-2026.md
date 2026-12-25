---
title: "Also shipped this week: December 7–11"
source_url: https://claude.com/changelog/also-shipped-december-7-2026
description: "Developers can now pick up where they left off in Claude Code, and admins get new controls for Claude Code and Claude Desktop on third-party (3P)."
published: 2026-12-12
---

# Also shipped this week: December 7–11

Developers can now pick up where they left off in Claude Code, and admins get new controls for Claude Code and Claude Desktop on third-party (3P).

**For developers**

- **Get back a conversation you cleared.** If you clear a coding conversation in the Claude desktop app by mistake, you can now undo it, even after restarting the app.
- **Resume a stopped workflow.** Workflows let Claude Code split a big job across many agents. If one fails or you stop it, you can now press `p` in `/workflows` to pick it back up instead of starting over.

**For admins**

- **Decide what runs outside the sandbox.** Claude Code's sandbox limits which files and websites Claude's commands can reach. You can now keep people from adding to the list of commands that run outside the sandbox.

If your organization uses [Claude Desktop on third-party (3P)](../../claude-apps/third-party/claude-desktop/overview.md), where Claude runs through a provider you choose, like Amazon Bedrock, you can also:

- **Turn off "Always allow" for changes in other apps.** Connectors let Claude work in other apps, and "Always allow" lets it act there without asking. In chats and Cowork, you can stop people from choosing it for actions that could change something.
- **Let Microsoft 365 files through your firewall.** The firewall allowlist in the Setup window now includes the hosts the Microsoft 365 connector gets file content from. Export the allowlist again and add the new entries to your firewall or proxy rules.
- **Keep connector sign-in working.** Since December 4, the headers you set for managed connectors go only to each connector's own address. If a connector's sign-in page sits at another address and needs those headers, move it to the connector's address or exempt it at your gateway.
- **Turn off live artifacts.** These are interactive pages Claude saves on people's computers. If your organization doesn't want them there, you can stop Claude from making them.

- **Product:** Claude
- **Account type:** Individual, Team, Enterprise
- **Related links:** [Claude Code release notes](../../claude-code/changelog.md), [Claude Desktop release notes](../../claude-apps/cowork/changelog.md)
