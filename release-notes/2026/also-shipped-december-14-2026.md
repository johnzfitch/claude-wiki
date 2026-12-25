---
title: "Also shipped this week: December 14–18"
source_url: https://claude.com/changelog/also-shipped-december-14-2026
description: "Developers can now use the keyboard to select text and open links in Claude Code's fullscreen mode and bring back older messages in VS Code, and admins can set up company sign-in for Claude Code through their LLM gateway."
published: 2026-12-19
---

# Also shipped this week: December 14–18

Developers can now use the keyboard to select text and open links in Claude Code's fullscreen mode and bring back older messages in VS Code, and admins can set up company sign-in for Claude Code through their LLM gateway.

**For developers**

- **Select text and open links in fullscreen mode.** In Claude Code's fullscreen mode, press `Shift+Left` at an empty prompt to get a cursor you can select text from, and press `Ctrl+]` to open the link under it.
- **Add a note to a permission prompt.** In Claude Code's screen reader mode, you can now add a note when you answer a permission prompt: select an option, then press `Tab`.
- **Copy your session to Claude Desktop.** If you sign in to Claude Code with an API key or a Console account, you can now type `/desktop` to copy your session to Claude Desktop, and it asks before it copies anything.
- **Bring back older messages in VS Code.** In Claude Code for VS Code, you can now bring back earlier messages with **Show older messages** when you reopen a compacted session or work in a very long one.
- **Find missing sessions in Claude Desktop.** In Claude Desktop, you can now use **Find missing sessions** on the page that lists all your Code sessions to bring back sessions on this computer that disappeared from the list.
- **Move an SSH or WSL session to another folder.** In Claude Desktop, you can now move an SSH or WSL (Windows Subsystem for Linux) session that has no worktree to another folder with **Change folder…** or `/cd`.
- **Review a branch and its stack in one run.** In Claude Code, you can now run `/code-review --stack` to review a branch and the branches it's stacked on in one run, with findings grouped by branch, and with `--comment`, each finding goes to its own branch's pull request.
- **See each repository in its own tab.** In Claude Code, `/diff` now has a tab for each of your session's repositories, such as one added with `/add-dir`, and works in sessions started in a folder that holds several repositories.
- **Set effort in a Slack thread.** With Claude Tag in Slack, you can now mention Claude with `!effort` and a level, such as `!effort xhigh`, to set how hard Claude works in that thread.

**For admins**

- **Let people sign in through your identity provider.** If your organization runs Claude Code through its own LLM gateway, you can now set up company sign-in through device management, and people sign in through your identity provider with no `apiKeyHelper` script.
- **Keep new sessions in shared cloud environments.** On Team and Enterprise plans, Owners can now turn off personal cloud environments in Claude Code on the web, so members can start new sessions only in environments shared with the organization.
- **Move people to a vetted copy of a plugin.** With the `pluginRedirects` managed setting in Claude Code, you can now move people from a plugin to a vetted copy in a marketplace your organization manages, keeping its enabled state and non-secret options.

If your organization uses [Claude Desktop on third-party (3P)](../../claude-apps/third-party/claude-desktop/overview.md), where Claude runs through a provider you choose, like Amazon Bedrock, you can also:

- **Let sign-in continue in the browser.** When people sign in with Microsoft Entra ID through their operating system's account broker, to your LLM gateway or your proxy for Amazon Bedrock, you can now have sign-in continue in the browser if that broker is missing or fails.

- **Product:** Claude
- **Related links:** [Claude Code release notes](../../claude-code/changelog.md), [Claude Desktop release notes](../../claude-apps/cowork/changelog.md)
