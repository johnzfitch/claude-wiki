---
title: "Use the VS Code extension - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/vs-code-guide"
category: "02-Claude-Code-CLI"
fetched_at: "2026-12-17T06:19:44Z"
last_modified: "Thu, 17 Dec 2026 05:36:20 GMT"
tags: ["claude-code", "mcp", "plugins"]
---

## On this page

Back to top

- [Parts of the VS Code extension](#other-ways-to-open-claude-code)
- [Chat with Claude](#use-the-chat-panel)
  - [Attach files, switch models, and run commands](#use-the-prompt-box)
  - [Add context to a prompt](#add-context-to-a-prompt)
  - [Keep your selection and open file out of your messages](#keep-your-selection-and-open-file-out-of-your-messages)
  - [Let Claude read your terminal commands and open tabs](#let-claude-read-your-terminal-commands-and-open-tabs)
  - [Have Claude ask first, or turn off terminal and tab access](#control-access-to-your-terminal-and-tabs)
  - [Queue a message while Claude works](#queue-a-message-while-claude-works)
  - [Change the model and effort level](#change-the-model-and-effort-level)
  - [Work with Claude’s responses](#work-with-responses)
  - [View diagrams in responses](#mermaid-diagrams-in-responses)
  - [Check context usage and the prompt cache](#prompt-box-indicators)
- [Control and review edits](#review-and-undo-edits)
  - [Switch permission modes](#switch-permission-modes)
  - [Review a plan before Claude starts](#review-a-plan)
  - [Review a proposed edit](#review-a-proposed-edit)
  - [Review changes after Claude edits](#review-a-sessions-changes)
  - [Rewind with checkpoints](#rewind-with-checkpoints)
  - [Commit changes and open a pull request](#commit-changes-and-open-a-pull-request)
  - [Edit Jupyter notebooks](#work-with-jupyter-notebooks)
- [Manage sessions and background tasks](#manage-sessions)
  - [Resume past conversations](#resume-past-conversations)
  - [Find a missing session](#find-a-missing-session)
  - [Resume cloud sessions from claude.ai](#resume-cloud-sessions-from-claude-ai)
  - [Run multiple conversations](#run-multiple-conversations)
  - [Check on subagents and background tasks](#monitor-background-processes)
  - [Move a running command or subagent to the background](#move-a-running-command-or-subagent-to-the-background)
  - [Rename, archive, or delete a session](#archive-or-restore-a-session)
  - [Organize sessions into groups](#organize-sessions-into-groups)
  - [Filter the sessions list](#filter-the-sessions-list)
  - [Continue conversations after a reload](#continue-conversations-after-a-reload)
- [Connect MCP servers, plugins, and Chrome](#connect-mcp-servers-plugins-and-chrome)
  - [Connect to external tools with MCP](#connect-to-external-tools-with-mcp)
  - [Manage plugins](#manage-plugins)
  - [Automate browser tasks with Chrome](#automate-browser-tasks-with-chrome)
- [Related resources](#related-resources)

Visual Studio Code

# Use the VS Code extension

Copy pageCopy page

Chat with Claude in VS Code: add files, switch models, review and undo edits, manage sessions, and connect MCP servers, plugins, and Chrome.

Copy pageCopy page

Once you [install the VS Code extension](../03-IDE-Integrations/vs-code.md#install-the-extension) and sign in, you can chat with Claude, review its edits, manage sessions, and connect other tools.

## [](#other-ways-to-open-claude-code)Parts of the VS Code extension

The VS Code extension adds a chat panel where you talk with Claude, a list of your sessions, and icons that open them.

The following table describes each numbered part:

| Number | Part | Use it to |
|:---|:---|:---|
| 1 | Claude icon in the Activity Bar | Open the sessions list (2) |
| 2 | [Sessions list](#resume-past-conversations) | See past and running conversations for the folder you have open |
| 3 | Claude icon in the editor | Open the chat panel (4) while you have a file open |
| 4 | [Chat panel](#use-the-chat-panel) | Read your conversation with Claude, in an [editor tab or a sidebar](vs-code-settings.md#choose-where-claude-lives) |
| 5 | [**Session history** button](#resume-past-conversations) | Find a past conversation |
| 6 | [Prompt box](#use-the-prompt-box) | Type prompts, attach files, and pick a model |
| 7 | **Claude Code** in the Status Bar | Open the chat panel (4), with or without a file open |

You can also open the chat panel from the Command Palette: press `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux) and run **Claude Code: Open in New Tab**.

The screenshots show the default design for first-time installs in desktop VS Code as of v2.1.339. If your chat panel looks different, turn on the [**New Look** setting](vs-code-settings.md#turn-the-new-look-on-or-off).

## [](#use-the-chat-panel)Chat with Claude

You talk with Claude in the [chat panel](#other-ways-to-open-claude-code), which shows your conversation above the prompt box. To open it, open a file and click the Claude icon at the top right of the editor.

### [](#use-the-prompt-box)Attach files, switch models, and run commands

The prompt box is where you write to Claude and control the conversation. Find it at the bottom of the chat panel. Press `Enter` to send a prompt and `Shift+Enter` to add a new line. This close-up numbers the controls in the prompt box:

The following table describes each numbered control:

| Number | Control | Click it to |
|:---|:---|:---|
| 1 | **+** | [Attach a file](#add-context-to-a-prompt) |
| 2 | **/** | Open the [command menu](vs-code-settings.md#command-menu) to run commands, change settings, or [switch accounts](../03-IDE-Integrations/vs-code.md#switch-accounts-or-sign-out) |
| 3 | Model name | [Change the model and how much it thinks](#change-the-model-and-effort-level) |
| 4 | **X** beside the selected line count | [Exclude the selected lines](#keep-your-selection-and-open-file-out-of-your-messages) from your message |
| 5 | Mode name, such as **Auto** | [Choose when Claude asks for permission](#switch-permission-modes) |
| 6 | Arrow | Send your prompt |

While Claude works and the prompt box is empty, the arrow becomes a **Stop** button that stops the response. Work that Claude started [in the background](#monitor-background-processes) can keep running after you click **Stop**.

### [](#add-context-to-a-prompt)Add context to a prompt

By default, Claude sees which file you have open and the text you select. You can add files, lines, terminal output, or attachments in these ways:

- **A file or folder**: type `@` and part of its name in the prompt box, then select a match. For example, `@auth` matches `auth.js` and `AuthService.ts`. You can also right-click a file or folder in VS Code’s Explorer and select **Claude Code: Add to Chat**.
- **Specific lines**: select them in the editor and press `Option+K` (Mac) or `Alt+K` (Windows/Linux) to insert a reference such as `@app.ts#5-10`
- **Terminal output**: type `@terminal:` and the terminal’s title in the prompt box, with underscores in place of spaces
- **An attachment**: paste an image into the prompt box, or click its **+** button and select **Attach file**

When you select text in the editor, Claude [can see it](#keep-your-selection-and-open-file-out-of-your-messages), and the prompt box shows how many lines you selected. For example, this screenshot shows two lines selected in a Python file:

#### [](#keep-your-selection-and-open-file-out-of-your-messages)Keep your selection and open file out of your messages

To stop sending your selection or the open file’s path automatically, turn off the matching VS Code setting:

- **Selected text**: turn off the [Attach Selection setting](vscode://settings/claudeCode.attachSelection). Requires Claude Code v2.1.300 or later. To drop one selection, click the **X** beside the line count in the prompt box. The count returns when you select different text.
- **Open file**: turn off the [Attach Open File setting](vscode://settings/claudeCode.attachOpenFile). Requires Claude Code v2.1.271 or later. The file stays out unless your message includes text you selected in it.

Both settings also apply when you run the [Claude Code CLI](vs-code-settings.md#run-cli-in-vs-code) in VS Code’s integrated terminal. Only the chat panel [withholds text you select in some excluded or ignored files](vs-code-settings.md#selected-text-from-excluded-or-ignored-files).

### [](#let-claude-read-your-terminal-commands-and-open-tabs)Let Claude read your terminal commands and open tabs

In the chat panel, Claude can look up what you ran in VS Code’s integrated terminal and which files you have open. For example, you can ask “why did my build fail?” without pasting the output. Requires extension version 2.1.339 or later. If this doesn’t work, see [Claude can’t see your terminal commands or open tabs](vs-code-troubleshooting.md#troubleshoot-access-to-your-terminal-and-tabs). Unless you [add a rule](#control-access-to-your-terminal-and-tabs), your [permission mode](#switch-permission-modes) controls whether Claude asks you first:

- **Manual or Accept edits**: Claude asks by default. The **Allow reading this terminal text?** prompt shows the text Claude would receive.
- **Auto, Plan, or Bypass permissions**: Claude might not ask. If you have a [`Read` deny rule](permissions.md#read-and-edit), it asks before it reads your terminal.

Terminal output can include secrets or the contents of files you keep from Claude. The VS Code extension masks likely secrets in the output Claude looks up but can miss some. `Read` rules, [hooks](../07-Hooks/hooks.md) on the `Read` tool, and the [sandbox](sandboxing.md) don’t filter terminal text. If you rely on them to hide files, [have Claude ask first](#control-access-to-your-terminal-and-tabs).

#### [](#control-access-to-your-terminal-and-tabs)Have Claude ask first, or turn off terminal and tab access

The VS Code extension picks up [permission rules](permissions.md#mcp) from the same places as the Claude Code CLI: your user, project, and local [settings files](settings.md#settings-files-and-who-they-affect) and your organization’s [managed settings](../13-Enterprise-Admin/managed-settings.md). To have Claude ask before it reads your terminal or lists your tabs, add an `ask` rule for the tool it uses. To turn a tool off, add a `deny` rule. Use these tool names in your rules:

| Tool | What Claude receives |
|----|----|
| `mcp__claude-vscode__getTerminalCommands` | Recent commands started in a workspace folder, in terminals that are still open, with their exit codes and the end of their output |
| `mcp__claude-vscode__getOpenEditors` | The paths of the workspace files in your editor tabs, the line numbers in view, and which files have unsaved changes |

To add a rule, type `/` in the [prompt box](#use-the-prompt-box) and select **Permissions**, or edit `~/.claude/settings.json`. With the following rules in that file, Claude asks before it reads your terminal and can’t list your tabs:

```python
{
  "permissions": {
    "ask": ["mcp__claude-vscode__getTerminalCommands"],
    "deny": ["mcp__claude-vscode__getOpenEditors"]
  }
}
```

Your active file and selection reach Claude separately from these tools. To stop that, [keep your selection and open file out of your messages](#keep-your-selection-and-open-file-out-of-your-messages).

### [](#queue-a-message-while-claude-works)Queue a message while Claude works

To queue your next prompt, send it while Claude is working. The [queued message](interactive-mode.md#queue-messages-while-claude-works) keeps the selection you had when you sent it.

### [](#change-the-model-and-effort-level)Change the model and effort level

To switch models, click the current model’s name at the bottom of the [prompt box](#use-the-prompt-box), or type `/model` there. The model picker that opens also has these controls when the model supports them:

- **Effort**: select an [effort level](model-config.md#adjust-effort-level). The `max` level lasts for this session, and any other level becomes your default for that model.
- **Ultracode**: turn on this switch to have Claude plan a multi-agent [workflow](workflows.md#let-claude-decide-with-ultracode) for each substantive task in this session. Requires [dynamic workflows](workflows.md).

[Extended thinking](model-config.md#extended-thinking) lets Claude spend more time reasoning through complex problems. To turn off extended thinking on models that allow it, type `/` in the prompt box and turn off the **Thinking** switch.

### [](#work-with-responses)Work with Claude’s responses

This table shows how to save, search, read, and ask about a conversation. Type commands that start with `/` in the prompt box.

| To | Do this |
|:---|:---|
| Copy a response | Hover over it and click **Copy response**, or type `/copy` for the latest one |
| Save a response to come back to | Hover over it and click **Bookmark response**. To reread this session’s bookmarks next to the conversation, type `/bookmarks` and select one |
| Copy the whole conversation as plain text or save it to a file | Type `/export` |
| Search the conversation | Click in the chat panel and press `Cmd+F` (Mac) or `Ctrl+F` (Windows/Linux). In the sidebar, search requires the [**New Look** setting](vs-code-settings.md#turn-the-new-look-on-or-off) and extension version 2.1.339 or later |
| [Ask a side question](interactive-mode.md#side-questions-with-%2Fbtw) without adding to the conversation | Type `/btw` and your question |
| Collapse tool calls, results, and thinking into expandable rows | Type `/` and select **Focus view** |

### [](#mermaid-diagrams-in-responses)View diagrams in responses

Claude can write flowcharts and other diagrams in [Mermaid](https://mermaid.js.org/), a text format for diagrams. To see them as drawings instead of code, turn on the [**New Look** setting](vs-code-settings.md#turn-the-new-look-on-or-off). Diagrams require version 2.1.334 or later of the VS Code extension.

### [](#prompt-box-indicators)Check context usage and the prompt cache

Two indicators in the prompt box tell you how full the conversation is and when a response can cost more:

- **Context indicator**: shows how much of the [context window](context-window.md) you’ve used, and appears by default once that’s more than half. The conversation [compacts](context-window.md#what-survives-compaction) automatically when it needs room. To compact sooner, type `/compact` in the prompt box.
- **Clock icon**: tracks [when the prompt cache expires](prompt-caching.md#check-the-prompt-cache-in-vs-code). After that, the next response can be slower and more expensive.

## [](#review-and-undo-edits)Control and review edits

You can check Claude’s work at three points: [approve a plan](#review-a-plan) before Claude starts, [review each edit](#review-a-proposed-edit) as Claude proposes it, or [read the changes](#review-a-sessions-changes) afterward. To undo edits, [rewind your files to an earlier message](#rewind-with-checkpoints).

### [](#switch-permission-modes)Switch permission modes

The [permission mode](permission-modes.md) controls when Claude asks for approval. To switch, click the current mode’s name at the bottom of the [prompt box](#use-the-prompt-box) and select a permission mode:

- **Auto**: a second model reviews most actions instead of asking you. See [auto mode](permission-modes.md#eliminate-prompts-with-auto-mode) for what it reviews and blocks.
- **Manual**: Claude asks permission before file edits and most shell commands.
- **Plan**: Claude describes what it intends to do and waits for your approval before making changes.
- **Accept edits**: Claude edits [most files](permission-modes.md#protected-paths) in your workspace without asking.

To change the permission mode new conversations start in, see [how the VS Code extension chooses the starting permission mode](permission-modes.md#switch-permission-modes).

### [](#review-a-plan)Review a plan before Claude starts

To agree on an approach before Claude makes changes, [switch the permission mode](#switch-permission-modes) to **Plan** and send your task. To switch to **Plan** and send your task in one step, type `/plan` and the task in the prompt box. This example plans a bug fix. Replace the text after `/plan` with your task:

```python
/plan fix the auth bug
```

The finished plan opens in the editor as a Markdown document. To give feedback before Claude starts, add inline comments to the plan. Then accept the plan or send your feedback from the approval prompt in the chat panel. To reopen the plan while you’re in plan mode, type `/plan` in the prompt box.

### [](#review-a-proposed-edit)Review a proposed edit

When Claude asks permission to edit a text file, as it does in [Manual mode](#switch-permission-modes), a diff opens in the editor. Leave the diff open and unsaved until you click **Yes** or **No** in the chat panel. If you save the diff, you can accept the edit by accident. If you close it, you might lose your adjustments or reject the edit. For example, this screenshot shows a proposed edit to a Python file and the permission prompt:

You can adjust the edit in these ways:

- **Keep some of the changes**: use the **Accept this change** and **Reject this change** buttons under a change, in diffs with up to 100 changes. With the [**New Look** setting](vs-code-settings.md#turn-the-new-look-on-or-off) on, you see the buttons on one change at first, and they move to the next as you decide.
- **Rewrite a change**: type in the diff.

To finish, click **Yes** in the chat panel to apply the edit with your adjustments, or **No** to reject it.

### [](#review-a-sessions-changes)Review changes after Claude edits

To see the files Claude edited in this session, run **Claude Code: Review Session Changes** from the Command Palette. A read-only diff tab opens. The tab can omit some files, such as those changed only by shell commands.

### [](#rewind-with-checkpoints)Rewind with checkpoints

To undo Claude’s file edits, go to the chat panel, hover over the message you sent before them, click its curved arrow button, and select **Rewind code to here**. See the [other rewind options](checkpointing.md#rewind-in-vs-code) and [what rewinding can’t undo or can overwrite](checkpointing.md#limitations).

### [](#commit-changes-and-open-a-pull-request)Commit changes and open a pull request

When you’re done reviewing, ask Claude to commit the edits or [open a pull request](common-workflows.md#create-pull-requests).

### [](#work-with-jupyter-notebooks)Edit Jupyter notebooks

To have Claude work from your latest cells, save the notebook before you ask for an edit. After Claude replaces a code cell, [rerun it to restore its output](tools-reference.md#replacing-a-cell-clears-its-saved-outputs-in-the-file).

## [](#manage-sessions)Manage sessions and background tasks

Each conversation with Claude is saved as a session, so you can come back to a task or work on several side by side.

### [](#resume-past-conversations)Resume past conversations

Click the **Session history** button at the top of the chat panel to access your past conversations, then click one to resume it. If you don’t see the button, click the Claude icon in the [Activity Bar](#other-ways-to-open-claude-code) to open the sessions list. For example, this screenshot shows the **Session history** button and four past sessions:

### [](#find-a-missing-session)Find a missing session

If a conversation isn’t in [Session history or the sessions list](#resume-past-conversations), check these places:

- **Archived sessions**: turn off any [filters](#filter-the-sessions-list), then expand **Archived sessions** at the bottom of either list. By default, sessions [move there](#archive-or-restore-a-session) after 14 days without activity.
- **Another folder**: the lists show sessions for the folder you have open. Open the folder where you started the conversation.
- **The Cloud tab**: look there for [sessions you started on claude.ai](#resume-cloud-sessions-from-claude-ai).

An older conversation may be gone, because Claude Code [deletes sessions after 30 days by default](claude-directory.md#cleaned-up-automatically), including archived ones. If you use the [`claudeProcessWrapper` setting](vs-code-settings.md#extension-settings), update the VS Code extension to 2.1.304 or later to see missing conversations.

### [](#resume-cloud-sessions-from-claude-ai)Resume cloud sessions from claude.ai

If you signed in with a claude.ai subscription, you can continue a [cloud session](claude-code-on-the-web.md) on your computer. When you resume a cloud session, the VS Code extension downloads a copy of the conversation history; changes don’t sync back to claude.ai. To resume a cloud session, open [Session history or the sessions list](#resume-past-conversations), click the **Cloud** tab, and select the session. Before v2.1.333, click the **Web** tab. When the folder you have open is a GitHub repository, the tab shows only that repository’s sessions.

### [](#run-multiple-conversations)Run multiple conversations

To work on another task in parallel, run **Claude Code: Open in New Tab** or **Claude Code: Open in New Window** from the Command Palette. To try a second approach with the same history, type `/fork` in the prompt box after Claude finishes responding. To know when to go back to a conversation’s tab, check the color of the dot on its icon:

- **Blue**: Claude is waiting for your permission
- **Orange**: Claude finished while the tab was hidden

### [](#monitor-background-processes)Check on subagents and background tasks

To see a session’s [subagents](../09-Agents-Patterns/sub-agents.md) and [background tasks](tools-reference.md#background-commands), such as a dev server, type `/tasks` in the prompt box to open the agent map, which lists them. To read a subagent’s or task’s activity or stop it, click its row to open its card. With Claude Code v2.1.286 or later, background subagents keep running when you stop Claude’s turn.

### [](#move-a-running-command-or-subagent-to-the-background)Move a running command or subagent to the background

If a command or subagent keeps Claude waiting, click **Run in background** below its entry in the chat panel. Claude continues its turn and is notified when the work finishes. If you don’t see the **Run in background** action, check [when it appears](vs-code-troubleshooting.md#the-run-in-background-action-is-missing-under-a-subagent).

### [](#archive-or-restore-a-session)Rename, archive, or delete a session

You can rename, archive, or delete a session from the [sessions list](#resume-past-conversations):

- **Rename**: hover over the session and click the rename icon.
- **Archive**: hover over the session and click the archive icon. To restore it, turn off any [filters](#filter-the-sessions-list), expand **Archived sessions**, hover over the session, and click **Unarchive session**.
- **Delete**: requires the [**New Look** setting](vs-code-settings.md#turn-the-new-look-on-or-off) and Claude Code v2.1.339 or later. You can’t undo a delete, and files that Claude changed stay as they are. Right-click a session that isn’t open in a chat and select **Delete…**.

Sessions are archived automatically after 14 days without activity unless they’re open, unread, or in a [group](#organize-sessions-into-groups). To change the number of days or turn off automatic archiving, use the [`archiveInactiveSessions` setting](vs-code-settings.md#extension-settings). [Automatic cleanup](claude-directory.md#cleaned-up-automatically) still deletes archived sessions.

### [](#organize-sessions-into-groups)Organize sessions into groups

To add a session to a new or existing group, or remove it from one, right-click it in the [sessions list](#resume-past-conversations) and select from the menu. The [menu’s labels](vs-code-settings.md#differences-with-new-look-off) depend on the **New Look** setting. To move several sessions, `Cmd`-click (Mac) or `Ctrl`-click (Windows/Linux) each one, then right-click the selection. To rename or delete a group, right-click its header in the sessions list. When you delete a group, its sessions return to the ungrouped list.

### [](#filter-the-sessions-list)Filter the sessions list

To narrow a long sessions list in the Activity Bar, use the filters at the top of the list. Requires Claude Code v2.1.271 or later. Archived sessions don’t appear while a filter is on.

- **Filter by status**: click the funnel icon, then check the states you want to see, such as **Needs input**, **Working**, or **Completed**.
- **Active**: turn on this toggle to show only sessions that need your input, are working, or are unread, plus the session in the Claude tab you last focused. If you don’t see the toggle, check **Active** in the **Filter by status** menu instead.

When the **Active** filter is on and you check other entries in the **Filter by status** menu, you also see every session that matches your checks.

### [](#continue-conversations-after-a-reload)Continue conversations after a reload

After you reload the window or restart VS Code, whether a conversation reopens depends on where you had it:

- **In an editor tab**: the conversation comes back with its tab
- **In the sidebar**: the conversation comes back if you sent a message or Claude finished responding within the last 10 minutes. To reopen it yourself, [resume it](#resume-past-conversations)

If the reload interrupted Claude within the last hour, Claude continues the interrupted step by default. Claude waits for you in some cases, such as when another Claude Code process has the session open. To have Claude wait for you after a reload, uncheck the [`continueAfterReload` setting](vs-code-settings.md#extension-settings). If you see a notice that [plan mode](#review-a-plan) is now off, Claude didn’t continue. To keep planning, [switch the permission mode](#switch-permission-modes) to **Plan** before you send your next message.

[Variables](env-vars.md#variables) that start with `CLAUDE_CODE_RESUME_` have no effect in the chat panel when you set them in VS Code’s environment or the [`environmentVariables` setting](vs-code-settings.md#startup-settings).

## [](#connect-mcp-servers-plugins-and-chrome)Connect MCP servers, plugins, and Chrome

You can connect Claude to other services with [Model Context Protocol (MCP)](../06-MCP-Tools/General/mcp.md) servers, add features with [plugins](../08-Plugins-Skills/plugins.md), and let Claude use your Chrome browser.

### [](#connect-to-external-tools-with-mcp)Connect to external tools with MCP

To give Claude access to external tools, databases, and APIs, add an [MCP server](../06-MCP-Tools/General/mcp.md) with these steps:

1

Open the MCP dialog

Type `/mcp` in the [prompt box](#use-the-prompt-box).

2

Add the server

In the dialog, click **Add server**, enter a name, and select the transport: stdio for a local command, or HTTP for a URL. Enter the command or URL, select a [scope](../06-MCP-Tools/General/mcp.md#mcp-installation-scopes), and click **Add server** at the bottom of the form.

3

Check the connection

Start a new conversation, type `/mcp` again, and check that the server shows **Connected**. A server that can’t connect shows **Failed**.

From the `/mcp` dialog, you can sign in to a server, reconnect it, or turn it off. You can also remove a server saved at local, user, or project scope. To use servers from `.vscode/mcp.json` or your VS Code profile’s `mcp.json` file with Claude, add them in the `/mcp` dialog too.

### [](#manage-plugins)Manage plugins

[Plugins](../08-Plugins-Skills/plugins.md) add [skills](../08-Plugins-Skills/skills.md), [hooks](../07-Hooks/hooks-guide.md), and MCP servers to Claude Code. To install a plugin, type `/plugins` in the [prompt box](#use-the-prompt-box) to open the plugins dialog. Click **Install** on the plugin’s row and select a [scope](../08-Plugins-Skills/discover-plugins.md#choose-an-install-scope). From the plugins dialog, you can also [configure or uninstall plugins and manage marketplaces](../08-Plugins-Skills/discover-plugins.md#manage-plugins-in-vs-code).

### [](#automate-browser-tasks-with-chrome)Automate browser tasks with Chrome

To have Claude test a web app or read console logs, check the [Claude in Chrome prerequisites](../03-IDE-Integrations/chrome.md#prerequisites), then type `@browser` and the task in the prompt box. Claude opens new tabs for browser tasks and shares your browser’s login state, so it can access any site you’re already signed into. This example has Claude check a local dev server for console errors. Replace the address with your app’s:

```python
@browser go to localhost:3000 and check the console for errors
```

To check or manage the connection to Chrome, type `/chrome` in the prompt box. See [when Claude asks before a browser action](../03-IDE-Integrations/chrome.md#permission-prompts-in-vs-code-sessions).

## [](#related-resources)Related resources

- [Settings and shortcuts](vs-code-settings.md): move the chat panel or find a shortcut
- [Troubleshoot the VS Code extension](vs-code-troubleshooting.md): look up an error or symptom


Get started in VS Code


Settings and shortcuts
