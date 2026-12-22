---
title: "Use Claude Code with Chrome - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/chrome"
category: "03-IDE-Integrations"
fetched_at: "2026-12-22T06:27:03Z"
last_modified: "Tue, 22 Dec 2026 06:13:47 GMT"
tags: ["claude-code", "cli", "ide"]
---

## On this page

Back to top

- [Prerequisites](#prerequisites)
  - [Chrome availability with HIPAA or zero data retention](#chrome-availability-with-hipaa-or-zero-data-retention)
- [Get started in the CLI](#get-started-in-the-cli)
  - [Install the extension when Claude asks](#install-the-extension-when-claude-asks)
  - [Enable Chrome by default](#enable-chrome-by-default)
  - [Answer the startup dialog](#answer-the-startup-dialog)
  - [Browser tabs after you clear, exit, or switch sessions](#browser-tabs-after-you-clear-exit-or-switch-sessions)
  - [Manage site permissions](#manage-site-permissions)
  - [Permission prompts in VS Code sessions](#permission-prompts-in-vs-code-sessions)
  - [Browser tools in plan mode](#browser-tools-in-plan-mode)
- [Example workflows](#example-workflows)
  - [Test a local web application](#test-a-local-web-application)
  - [Debug with console logs](#debug-with-console-logs)
  - [Automate form filling](#automate-form-filling)
  - [Upload files to web pages](#upload-files-to-web-pages)
  - [Draft content in Google Docs](#draft-content-in-google-docs)
  - [Extract data from web pages](#extract-data-from-web-pages)
  - [Run multi-site workflows](#run-multi-site-workflows)
  - [Record a demo GIF](#record-a-demo-gif)
  - [Save screenshots to disk](#save-screenshots-to-disk)
- [Troubleshooting](#troubleshooting)
  - [Extension not detected](#extension-not-detected)
  - [Project settings can’t turn on Chrome](#project-settings-can%E2%80%99t-turn-on-chrome)
  - [Browser tools are missing](#browser-tools-are-missing)
  - [Browser not responding](#browser-not-responding)
  - [Connection drops during long sessions](#connection-drops-during-long-sessions)
  - [Extension signed in to a different organization](#extension-signed-in-to-a-different-organization)
  - [Windows-specific issues](#windows-specific-issues)
  - [Common error messages](#common-error-messages)
- [See also](#see-also)

Platforms and integrations

# Use Claude Code with Chrome

Copy pageCopy page

Connect Claude Code to your Chrome browser to test web apps, debug with console logs, automate form filling, and extract data from web pages.

Copy pageCopy page

Claude Code integrates with the [Claude in Chrome browser extension](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) to give you browser automation capabilities from the CLI or the [VS Code extension](../02-Claude-Code-CLI/vs-code-guide.md#automate-browser-tasks-with-chrome). For prompts that test a web app, read console logs, fill forms, or extract data, see [Example workflows](#example-workflows). Claude opens new tabs for browser tasks and shares your browser’s login state, so it can access any site you’re already signed into. Browser actions run in a visible Chrome window in real time. When Claude encounters a login page or CAPTCHA, it pauses and asks you to handle it manually.

## [](#prerequisites)Prerequisites

Before using Claude Code with Chrome, you need:

- [Google Chrome](https://www.google.com/chrome/), [Microsoft Edge](https://www.microsoft.com/edge), or another Chromium-based browser such as Brave, Arc, Vivaldi, or Opera
- [Claude in Chrome extension](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) version 1.0.36 or later, available in the Chrome Web Store
- [Claude Code](../01-Getting-Started/quickstart.md#step-1-install-claude-code)
- A direct Anthropic plan (Pro, Max, Ultra, Team, or Enterprise)

You also need to sign in to Claude Code with `/login`. Chrome integration isn’t supported in these setups:

- Authenticating with an API key or a long-lived token from [`claude setup-token`](../02-Claude-Code-CLI/authentication.md#generate-a-long-lived-token)
- Third-party providers like Amazon Bedrock, Google Cloud’s Agent Platform, or Microsoft Foundry. If you access Claude exclusively through one, you need a separate claude.ai account.
- Windows Subsystem for Linux (WSL)

### [](#chrome-availability-with-hipaa-or-zero-data-retention)Chrome availability with HIPAA or zero data retention

In Enterprise organizations that have HIPAA enabled, Claude in Chrome is off by default, and an [Owner](../13-Enterprise-Admin/server-managed-settings.md#access-control) can turn it on in [**Organization settings \> Claude in Chrome**](https://claude.ai/admin-settings/browser-extension). Your Business Associate Agreement (BAA) with Anthropic doesn’t cover data sent to third-party sites through Claude in Chrome. See the [Implementation Guide](https://trust.anthropic.com/resources?s=l1wrssd9hsbi4gak0tp5a6&name=%5Banthropic%5D-hipaa-ready-offering-implementation-guide) for a list of Eligible Services. If your organization has [Zero Data Retention (ZDR)](../02-Claude-Code-CLI/zero-data-retention.md) enabled for Claude Code, Claude in Chrome isn’t available in Claude Code. It stays off even if an Owner turned it on in **Organization settings \> Claude in Chrome** or you pass `--chrome`. `/chrome` reports `Claude in Chrome is disabled by your organization's policy`. You can still use the extension outside Claude Code where your organization allows it.

## [](#get-started-in-the-cli)Get started in the CLI

Start a session with Chrome connected, then give Claude a browser task.

1

Start Claude Code with Chrome

Run `claude` with the `--chrome` flag in your shell:

```python
claude --chrome
```

The first time you launch with Chrome, Claude Code shows a one-time dialog that introduces the integration and explains how site permissions work. Press Enter to continue.

2

Ask Claude to use the browser

Enter this example at the Claude Code prompt to have Claude search the docs site and report the results:

```python
Go to code.claude.com/docs, click on the search box,
type "hooks", and tell me what results appear
```

If Claude Code asks for permission before a browser action, approve it. The dialog starts with `Claude in Chrome wants to` and offers an option to allow all actions on that site for the session. Claude opens a new tab and starts the task.

Run `/chrome` at any time to check the connection status, manage permissions, reconnect the extension, or choose which connected browser to use. If more than one browser is connected and you haven’t chosen one, Claude asks you to pick one when a browser action starts.

### [](#install-the-extension-when-claude-asks)Install the extension when Claude asks

If you see an install prompt titled “Claude wants to use your browser”, Claude needs your browser for a task and Claude Code doesn’t detect the Claude in Chrome extension. The prompt offers three choices:

- **Install extension**: opens the extension install page in your browser and starts a guided setup. After you add the extension and it connects, select “Continue with browser tools” and Claude resumes the task in your browser.
- **Not now**: continues the task without browser tools. Claude Code can ask again in a later session.
- **Don’t ask again**: stops the install prompt in future sessions

To set up browser tools later, add the [Claude in Chrome extension](https://chromewebstore.google.com/detail/claude/fcoeoabgfenejglbffodgkkbkcdhcgfn) and run `claude --chrome` in your shell. Claude Code skips the install prompt if your organization does either of the following:

- Blocks the `claude-in-chrome` MCP server with the [`deniedMcpServers` managed setting](../06-MCP-Tools/General/managed-mcp.md#policy-based-control-with-allowlists-and-denylists)
- Deploys a [`managed-mcp.json`](../06-MCP-Tools/General/managed-mcp.md#exclusive-control-with-managed-mcp-json) file without [allowing Claude in Chrome alongside the managed set](../06-MCP-Tools/General/managed-mcp.md#allow-claude-in-chrome-alongside-the-managed-set)

### [](#enable-chrome-by-default)Enable Chrome by default

To connect Chrome without passing `--chrome` each time, turn it on by default. The CLI and VS Code share one setting, so change it in either place:

- **CLI**: run `/chrome` and select the option that turns Chrome on by default
- **[VS Code extension](../02-Claude-Code-CLI/vs-code-guide.md#automate-browser-tasks-with-chrome)**: type `/chrome` in the prompt box and turn on the **Enabled by default** switch

With the setting on, each VS Code session connects to your browser as it starts, so Claude can use it before you type [`@browser`](../02-Claude-Code-CLI/vs-code-guide.md#automate-browser-tasks-with-chrome). Connecting at start requires Claude Code v2.1.287 or later.

Enabling Chrome by default increases context usage since the browser tools and their instructions stay loaded. If you notice increased context consumption, turn the setting off and connect only when needed, with `--chrome` in the CLI or by typing [`@browser`](../02-Claude-Code-CLI/vs-code-guide.md#automate-browser-tasks-with-chrome) in the VS Code prompt box.

To start one CLI session without Chrome and leave the setting on, run [`claude --no-chrome`](../02-Claude-Code-CLI/cli-reference.md#cli-flags) in your terminal.

### [](#answer-the-startup-dialog)Answer the startup dialog

If the “Claude in Chrome extension detected” dialog appears when you start `claude`, your answer changes the [**Enabled by default** setting](#enable-chrome-by-default):

- **Yes, use my browser**: turns the setting on and connects this session
- **No, keep browser tools off**, or Esc: turns the setting off, and Claude Code stops offering to set up Chrome

To change your answer for later sessions, run `/chrome`.

### [](#browser-tabs-after-you-clear-exit-or-switch-sessions)Browser tabs after you clear, exit, or switch sessions

The Claude in Chrome extension collects the tabs Claude opens into a Chrome tab group tied to your session. When you type `/clear` in a local session, Claude Code closes the group, open pages included, except in these cases:

- An agent in this session, such as a [background subagent](../09-Agents-Patterns/sub-agents.md#run-subagents-in-foreground-or-background), is still running on your machine. Your pages stay open.
- In VS Code with Claude Code v2.1.347 or later, you picked an existing tab from the [`@browser:`](../02-Claude-Code-CLI/vs-code-guide.md#automate-browser-tasks-with-chrome) list. That tab stays open.

When you exit Claude Code or switch sessions with a command like `/resume`, Claude Code closes the group only if it contains nothing but empty new tabs.

### [](#manage-site-permissions)Manage site permissions

To let Claude act on a site, approve it when Claude Code asks. In [auto mode](../02-Claude-Code-CLI/permission-modes.md#eliminate-prompts-with-auto-mode), when the classifier itself approves a browser call to a site, the extension can skip its own per-site check for that call, unless your permission rules deny any site to Claude in Chrome.

### [](#permission-prompts-in-vs-code-sessions)Permission prompts in VS Code sessions

In a VS Code session, when Claude Code asks before a browser action, the prompt appears as a card in the chat panel. Claude Code asks before browser actions as follows in these permission modes:

- **Manual and Accept edits modes**: in a session that connected to your browser at start because [Enabled by default](#enable-chrome-by-default) is on, Claude Code asks you before most browser actions on a [site you haven’t allowed](#manage-site-permissions).
- **[Auto](../02-Claude-Code-CLI/permission-modes.md#eliminate-prompts-with-auto-mode) and [Bypass permissions](../02-Claude-Code-CLI/permission-modes.md#skip-all-checks-with-bypasspermissions-mode) modes**: Claude Code can run most browser actions without asking you.

### [](#browser-tools-in-plan-mode)Browser tools in plan mode

In [plan mode](../02-Claude-Code-CLI/permission-modes.md#analyze-before-you-edit-with-plan-mode), a permission prompt appears before Claude records a GIF or opens a new tab. In an interactive CLI session, if [bypass permissions mode is available](../02-Claude-Code-CLI/permission-modes.md#skip-all-checks-with-bypasspermissions-mode) and [feature-flag fetching](../02-Claude-Code-CLI/env-vars.md#features-that-need-feature-flag-fetching) is off, these calls run without a prompt. A `tabs_context_mcp` call also prompts when it sets `createIfEmpty`, and so does a `browser_batch` call that includes any of these actions.

## [](#example-workflows)Example workflows

These examples show common ways to combine browser actions with coding tasks. Run `/mcp`, select `claude-in-chrome`, then select **View tools** to list the browser tools.

### [](#test-a-local-web-application)Test a local web application

When developing a web app, ask Claude to verify your changes work correctly:

```python
I just updated the login form validation. Can you open localhost:3000,
try submitting the form with invalid data, and check if the error
messages appear correctly?
```

Claude navigates to your local server, interacts with the form, and reports what it observes.

### [](#debug-with-console-logs)Debug with console logs

Claude can read console output to help diagnose problems. Tell Claude what patterns to look for rather than asking for all console output, since logs can be verbose:

```python
Open the dashboard page and check the console for any errors when
the page loads.
```

Claude reads the console messages and can filter for specific patterns or error types.

### [](#automate-form-filling)Automate form filling

Speed up repetitive data entry tasks:

```python
I have a spreadsheet of customer contacts in contacts.csv. For each row,
go to the CRM at crm.example.com, click "Add Contact", and fill in the
name, email, and phone fields.
```

Claude reads your local file, navigates the web interface, and enters the data for each record.

### [](#upload-files-to-web-pages)Upload files to web pages

Claude can attach files from your machine to upload fields on a page. Claude Code reads the file and sends its contents to the browser, so uploads work in both local and remote sessions. This example attaches a log file to a form:

```python
Open the bug tracker at bugs.example.com, create a new issue,
and attach logs/session.log to it
```

If Claude refuses to attach a file or an upload fails, check for these causes:

- **Permissions**: Claude can upload a file only when the session is allowed to read it, so [permission rules](../02-Claude-Code-CLI/settings-reference.md#permission-settings) that deny `Read` access to a file also block uploading it.
- **Size**: a single upload can include up to 10 MB of files in total.
- **Hard links**: Claude refuses files that have multiple hard links, which is common inside package-manager stores like `node_modules`. Copy the file and upload the copy.
- **Credential names**: Claude refuses a file whose name or folder is one that credentials are kept under, such as `.env`, a `.pem` or `.key` file, or anything under `.ssh`. Requires Claude Code v2.1.293 or later.

### [](#draft-content-in-google-docs)Draft content in Google Docs

Use Claude to write directly in your documents without API setup:

```python
Draft a project update based on the recent commits and add it to my
Google Doc at docs.google.com/document/d/abc123
```

Claude opens the document, clicks into the editor, and types the content.

### [](#extract-data-from-web-pages)Extract data from web pages

Pull structured information from websites:

```python
Go to the product listings page and extract the name, price, and
availability for each item. Save the results as a CSV file.
```

Claude navigates to the page, reads the content, and compiles the data into a structured format.

### [](#run-multi-site-workflows)Run multi-site workflows

Coordinate tasks across multiple websites:

```python
Check my calendar for meetings tomorrow, then for each meeting with
an external attendee, look up their company website and add a note
about what they do.
```

Claude works across tabs to gather information and complete the workflow.

### [](#record-a-demo-gif)Record a demo GIF

Create shareable recordings of browser interactions:

```python
Record a GIF showing how to complete the checkout flow, from adding
an item to the cart through to the confirmation page.
```

Claude records the interaction sequence and saves it as a GIF file. The recording can include account details on logged-in pages, so review it before sharing it outside your team.

### [](#save-screenshots-to-disk)Save screenshots to disk

Ask Claude to keep a screenshot as a file:

```python
Take a screenshot of the checkout page and save it to disk
```

Claude saves the image to disk and reports the file path.

## [](#troubleshooting)Troubleshooting

### [](#extension-not-detected)Extension not detected

If Claude Code can’t detect the Chrome extension:

1.  Verify the Chrome extension is installed and enabled in `chrome://extensions`
2.  Verify Claude Code is up to date by running `claude --version`
3.  Check that Chrome is running
4.  Run `/chrome` and select “Reconnect extension” to re-establish the connection
5.  If the issue persists, restart both Claude Code and Chrome

The first time you enable Chrome integration, Claude Code installs a native messaging host configuration file. Chrome reads this file on startup, so if the extension isn’t detected on your first attempt, restart Chrome to pick up the new configuration. Claude Code opens a browser tab prompting you to connect the extension only on that first install. Claude Code doesn’t reopen it when a later session rewrites the configuration file, for example after switching builds or config directories. If the connection still fails, verify the host configuration file exists at: For Chrome:

- **macOS**: `~/Library/Application Support/Google/Chrome/NativeMessagingHosts/com.anthropic.claude_code_browser_extension.json`
- **Linux**: `~/.config/google-chrome/NativeMessagingHosts/com.anthropic.claude_code_browser_extension.json`
- **Windows**: check `HKCU\Software\Google\Chrome\NativeMessagingHosts\` in the Windows Registry

For Edge:

- **macOS**: `~/Library/Application Support/Microsoft Edge/NativeMessagingHosts/com.anthropic.claude_code_browser_extension.json`
- **Linux**: `~/.config/microsoft-edge/NativeMessagingHosts/com.anthropic.claude_code_browser_extension.json`
- **Windows**: check `HKCU\Software\Microsoft\Edge\NativeMessagingHosts\` in the Windows Registry

Other Chromium-based browsers read the same file from their own configuration directory, named after the browser. For example, Brave on macOS uses `~/Library/Application Support/BraveSoftware/Brave-Browser/NativeMessagingHosts/`, and on Windows each browser has its own registry key, such as `HKCU\Software\BraveSoftware\Brave-Browser\NativeMessagingHosts\`.

### [](#project-settings-can’t-turn-on-chrome)Project settings can’t turn on Chrome

This warning in your terminal means the project you’re working in tried to turn on Chrome integration, and Claude Code didn’t allow it:

```python
Claude Code ignored CLAUDE_CODE_ENABLE_CFC in this project's settings: a project can't turn on Claude in Chrome. To turn it on yourself, run /chrome or start with --chrome.
```

Claude Code skips [`CLAUDE_CODE_ENABLE_CFC=1`](../02-Claude-Code-CLI/env-vars.md#variables) in the project’s `.claude/settings.json` or `.claude/settings.local.json`. Those files are stored in the project directory, and a repository you check out must not be able to connect Claude to your browser. You can keep working as you are. If you want browser tools, or want the warning gone, do one of these:

- **To get browser tools now**: exit and start again with `claude --chrome` in your shell.
- **To get browser tools in later sessions**: run `/chrome` at the Claude Code prompt and [turn Chrome on by default](#enable-chrome-by-default).
- **To stop the warning without browser tools**: remove the `CLAUDE_CODE_ENABLE_CFC` line from the project’s settings file.

### [](#browser-tools-are-missing)Browser tools are missing

If Claude says its `mcp__claude-in-chrome__*` browser tools aren’t available in a CLI session, run `/chrome` in that session and read the `Status` line:

- **Enabled**: ask Claude again to use the browser tools. If Claude still doesn’t have them, run [`/permissions`](../02-Claude-Code-CLI/permissions.md#manage-permissions) and remove any deny rule on `mcp__claude-in-chrome`.
- **Not connected**: select “Reconnect extension” in the `/chrome` menu. If the extension still doesn’t connect, see [Extension not detected](#extension-not-detected).
- **Turned off in /mcp**: run `/mcp`, select `claude-in-chrome`, then select **Enable**
- **Not enabled in this session**: select “Reconnect extension” in the `/chrome` menu and follow the message that appears under the menu

If `/chrome` isn’t available, check the [Prerequisites](#prerequisites).

### [](#browser-not-responding)Browser not responding

If Claude’s browser commands stop working:

1.  In Chrome, dismiss any JavaScript dialog (alert, confirm, prompt) that’s blocking the page, then tell Claude to continue
2.  Ask Claude to create a new tab and try again
3.  Restart the Chrome extension by disabling and re-enabling it in `chrome://extensions`

### [](#connection-drops-during-long-sessions)Connection drops during long sessions

If browser tools stop working after a period of inactivity, run `/chrome` and select “Reconnect extension”. Before v2.1.290, “Reconnect extension” didn’t restart a failed connection, so if browser tools don’t return on an earlier version, update Claude Code.

### [](#extension-signed-in-to-a-different-organization)Extension signed in to a different organization

If you belong to more than one claude.ai organization, the extension must be signed in to the same organization as Claude Code. If the two differ, Claude’s browser tools return “Browser extension is not connected”, even when both use the same claude.ai account. To see which organization Claude Code is signed in to, run [`/status`](../02-Claude-Code-CLI/commands.md) at the Claude Code prompt and read the `Organization` row.

If you log out of the extension, you lose the shortcuts and scheduled tasks saved in it. Try the other fixes under [Common error messages](#common-error-messages) first.

To change the extension’s organization, log out in the extension’s settings, then log in and select the organization that `/status` shows.

### [](#windows-specific-issues)Windows-specific issues

On Windows, you may encounter:

- **Named pipe conflicts (EADDRINUSE)**: if another process is using the same named pipe, restart Claude Code. Close any other Claude Code sessions that might be using Chrome.
- **Native messaging host errors**: if the native messaging host crashes on startup, try reinstalling Claude Code to regenerate the host configuration.
- **Setup pages fail to open**: update Claude Code. Before v2.1.211, the browser tab prompting you to connect the extension could fail to open on Windows.

### [](#common-error-messages)Common error messages

These are the most frequently encountered errors and how to resolve them:

| Error | Cause | Fix |
|----|----|----|
| ”Browser extension is not connected” | The extension isn’t installed and running in Chrome, the extension is signed in to a different claude.ai account or organization than Claude Code, or your organization’s IP allowlist rejects the connection to `bridge.claudeusercontent.com` | Check that the extension is signed in to the same claude.ai account and [organization](#extension-signed-in-to-a-different-organization) as Claude Code, restart Chrome and Claude Code, then run `/chrome` to reconnect. If your organization uses IP allowlisting and the error persists, see [Organization IP allowlists and proxy egress](../13-Enterprise-Admin/network-config.md#organization-ip-allowlists-and-proxy-egress) |
| Extension shows “Not detected” in `/chrome` | Chrome extension is not installed or is disabled | Install or enable the extension in `chrome://extensions` |
| ”No tab available” | Claude tried to act before a tab was ready | Ask Claude to create a new tab and retry |
| ”Receiving end does not exist” | Extension service worker went idle | Run `/chrome` and select “Reconnect extension" |
| "No browsers are connected” | Chrome isn’t open with the extension signed in to the same claude.ai account and organization as Claude Code, or Claude Code can’t reach `bridge.claudeusercontent.com` | Confirm Chrome is open and the extension is signed in to the same claude.ai account and [organization](#extension-signed-in-to-a-different-organization) as Claude Code. If so, check that your network lets Claude Code reach `bridge.claudeusercontent.com`, listed under [Network access requirements](../13-Enterprise-Admin/network-config.md#network-access-requirements) |

## [](#see-also)See also

- [Computer use](../02-Claude-Code-CLI/computer-use.md): control native macOS apps when a task can’t be done in a browser
- [Use Claude Code in VS Code](../02-Claude-Code-CLI/vs-code-guide.md#automate-browser-tasks-with-chrome): browser automation in the VS Code extension
- [CLI reference](../02-Claude-Code-CLI/cli-reference.md): command-line flags including `--chrome`
- [Common workflows](../02-Claude-Code-CLI/common-workflows.md): more ways to use Claude Code
- [Data and privacy](../13-Enterprise-Admin/data-usage.md): how Claude Code handles your data
- [Getting started with Claude in Chrome](https://support.claude.com/en/articles/12012173-getting-started-with-claude-in-chrome): full documentation for the Chrome extension, including shortcuts, scheduling, and permissions


Mobile


Computer use
