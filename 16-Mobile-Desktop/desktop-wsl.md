---
title: "Claude Code Desktop in WSL - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/desktop-wsl"
category: "16-Mobile-Desktop"
fetched_at: "2026-12-17T06:20:23Z"
last_modified: "Thu, 17 Dec 2026 05:36:47 GMT"
tags: ["claude-code", "desktop"]
---

## On this page

Back to top

- [Requirements](#requirements)
- [Start a WSL session](#start-a-wsl-session)
- [What works in a WSL session](#what-works-in-a-wsl-session)
  - [If the terminal or connectors are unavailable](#if-the-terminal-or-connectors-are-unavailable)
- [Managed devices](#managed-devices)

Claude Code on desktop

# Claude Code Desktop in WSL

Copy pageCopy page

Run Code sessions inside a WSL 2 distribution on Windows

Copy pageCopy page

On Windows, the Code tab can run a session inside a WSL 2 distribution instead of on Windows itself. The session’s Claude Code process, its tools, and git all execute inside the distribution, using its Linux toolchain and native Linux paths, the same environment your project targets. Use a WSL session when your repository lives inside the distribution’s filesystem. Working on those files from Windows goes through a network filesystem, which is slow and breaks file watching; running the session inside the distribution avoids both.

## [](#requirements)Requirements

- Windows 10 or 11 with [WSL 2](https://learn.microsoft.com/windows/wsl/install). WSL 1 isn’t supported.
- At least one installed distribution (for example, Ubuntu).
- `git` installed inside the distribution.

## [](#start-a-wsl-session)Start a WSL session

1

Pick a distribution

Start a new session in the Code tab, then pick one of your installed WSL 2 distributions. Where you find them depends on where the prompt box is on your screen:

- **In the middle of the window**: open the **Runs on** menu, the second control under the box, then the **Other machines** submenu
- **Anywhere else**: open the [environment selector](desktop.md#start-a-session) under the prompt box, or above it in the [earlier layout](desktop.md#check-which-layout-you-have), and look under **WSL**

2

Choose a folder

The session starts in the distribution’s home directory. Use the folder picker to choose a project folder. Browsing happens inside the distribution, with Linux paths like `/home/you/project`.

3

Trust the folder

The first session in a folder shows the workspace trust dialog. You grant trust per distribution and folder. A folder you trust in one distribution isn’t trusted in another distribution or at the same path on Windows.

The first session in a distribution takes a little longer while Claude sets up inside it. You can also open a `\\wsl.localhost\...` folder from the normal folder picker, and it reopens inside that distribution.

## [](#what-works-in-a-wsl-session)What works in a WSL session

Parallel sessions, side chats, visual diff review, branch and pull request status, and worktrees all work, backed by the git and toolchain inside the distribution. “Open in editor” opens VS Code connected to the distribution through [Remote - WSL](https://code.visualstudio.com/docs/remote/wsl). If a Desktop feature is unavailable or limited in a WSL session, check whether it’s one of these:

- **Terminal and connectors**: your session may lack the [integrated terminal](desktop.md#run-commands-in-the-terminal), [connectors](desktop.md#connect-external-tools), or both. See [If the terminal or connectors are unavailable](#check-for-the-terminal-and-connectors).
- **[Plugins](desktop.md#install-plugins)**: not available in WSL sessions
- **File editing**: you can view files in the [file pane](desktop.md#open-and-edit-files) but can’t edit them there, so ask Claude to make the changes
- **Attachments**: if the **+** menu shows **Add image** in place of **Add files or photos**, you can attach only images. See [Add files and context to prompts](desktop.md#add-files-and-context-to-prompts).

### [](#if-the-terminal-or-connectors-are-unavailable)If the terminal or connectors are unavailable

You can’t turn on the integrated terminal or connectors for a WSL session in settings:

- **Claude account**: [update Desktop](desktop.md#check-your-version). The terminal is still rolling out, so it can be missing after you update.
- **[Third-party provider](../02-Claude-Code-CLI/third-party-integrations.md)**: before Claude Desktop v7.37095.0, the **Connectors** entry in the **+** menu is grayed out in WSL sessions, and from that version on you can use it. If [your version](desktop.md#check-your-version) is earlier, select **Help \> Check for Updates…**, or ask your administrator to update Desktop if you don’t see that item. For a Microsoft Store install, update in the Store.

## [](#managed-devices)Managed devices

On devices managed by an organization, WSL sessions may be unavailable. If session start fails with a message that the device is managed, that’s controlled by your administrator. Administrators: see [how settings reach devices](../13-Enterprise-Admin/admin-setup.md#decide-how-settings-reach-devices) in the deployment guide.


Linux (beta)


Scheduled tasks
