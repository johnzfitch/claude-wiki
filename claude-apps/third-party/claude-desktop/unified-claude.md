---
title: "Unified Claude in Claude Desktop on 3P"
source_url: https://claude.com/docs/third-party/claude-desktop/unified-claude
description: "Unified Claude brings quick chats and longer agentic tasks together in the Claude tab of Claude Desktop on third-party platforms."
updated: 2026-12-22
---

# Unified Claude in Claude Desktop on 3P

With Unified Claude, users of Claude Desktop on third-party (3P) get a single **Claude** tab for both quick chats and longer agentic tasks. [Code](code.md) stays separate. Unified Claude is [on by default](#enabling-unified-claude) in current versions of Claude Desktop.

## What users see with Unified Claude

With Unified Claude on, users type into the message box on the home screen without first choosing between a chat and a task. On a device that can run Claude's virtual machine, each message sent from the home screen starts a task. On a device that can't run the virtual machine, the message starts a [chat](chat.md) instead.

A task is a conversation in the Claude tab in which Claude has more tools than in a chat. For example, Claude can create and change files in folders the user attaches, and create scheduled tasks.

Users keep their earlier chats and tasks, and the sidebar lists them together.

## Enabling Unified Claude

When a current version of Claude Desktop starts, it reads an unset [`desktopHome`](configuration.md#desktophome) as `standard`, the value that turns on Unified Claude. The [configuration changelog](configuration-changelog.md) lists the releases that changed this default.

> [!WARNING]
> The default turns on chats and tasks even if [`chatTabEnabled`](configuration.md#chattabenabled), `chatAdvancedFileAnalysisEnabled`, or [`coworkTabEnabled`](configuration.md#coworktabenabled) is `false`. Since December 17, 2026, this includes a configuration that used those keys to leave only Code on.
>
> To keep only Code, set `desktopHome` to `off`.
>
> * **Enterprise Admin Console**: If your settings left only Code on, the [console](admin-console.md#unified-claude-in-the-admin-console) does this for you.
> * **A bootstrap server**: Set `desktopHome` in your [bootstrap response](bootstrap.md). Once Claude Desktop gets a bootstrap response, it ignores `desktopHome` in your [MDM profile](mdm.md), even if the response leaves the key out.

If you use [`chatSessionRetentionDays`](configuration.md#chatsessionretentiondays), set [`taskSessionRetentionDays`](configuration.md#tasksessionretentiondays) as well. On a [Claude apps gateway](../../../claude-code/claude-apps-gateway.md), and before Claude Desktop 19.28495.0, use that key's [earlier name](configuration.md#earlier-names-of-six-keys), `coworkSessionRetentionDays`. `taskSessionRetentionDays` covers every task, including new conversations that start as tasks, as described under [Automatic deletion of idle sessions](data-storage.md#automatic-deletion-of-idle-sessions).

With Unified Claude on, a device that can run Claude's virtual machine needs the VM workspace bundle. A device that doesn't have the bundle downloads it (more than 1 GB) from `downloads.claude.ai` when the user starts their first new conversation. If a proxy or firewall limits downloads on your network, make the changes under [Workspace or Claude CLI fails to download](installation-troubleshooting.md#workspace-or-claude-cli-fails-to-download).

To control Unified Claude, use the setting for your deployment:

* **Enterprise Admin Console**: In **Organization settings**, go to the **Capabilities** page under **Desktop 3P** and find the **Unified Claude** switch under **Allowed surfaces**, as described under [Unified Claude in the admin console](admin-console.md#unified-claude-in-the-admin-console).
* **MDM or a bootstrap server**: Set [`desktopHome`](configuration.md#desktophome):
  * **`standard`**: Unified Claude is on. Use this value to turn on Unified Claude in earlier versions of Claude Desktop.
  * **`off`**: the Claude tab is off.
  * **A value that Claude Desktop doesn't recognize**, such as `Standard`: Claude Desktop reads it as `off`.

## How Unified Claude interacts with other settings

Claude Desktop ignores [`chatTabEnabled`](configuration.md#chattabenabled), `chatAdvancedFileAnalysisEnabled`, and [`coworkTabEnabled`](configuration.md#coworktabenabled) when your configuration sets `desktopHome`, whether to `standard` or to `off`. It also ignores them while Unified Claude is on by default.

Your other settings still apply, including [`isClaudeCodeForDesktopEnabled`](configuration.md#isclaudecodefordesktopenabled), which controls Code.

To limit what Claude can do in a task, use settings such as [`disabledBuiltinTools`](configuration.md#disabledbuiltintools), [`builtinToolPolicy`](configuration.md#builtintoolpolicy), [`allowedWorkspaceFolders`](configuration.md#allowedworkspacefolders), and [`scheduledTasksEnabled`](configuration.md#scheduledtasksenabled). For example, to stop Claude from running shell commands, add `"Bash"` to `disabledBuiltinTools`. That entry applies in Code sessions too, as described under [Sandbox network access](chat.md#sandbox-network-access).
