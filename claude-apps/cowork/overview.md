---
title: "Claude Cowork and chat in one conversation"
source_url: https://claude.com/docs/cowork/overview
description: "Use chat and Cowork in one conversation: give Claude multi-step tasks, create files, connect apps, and choose how much Claude checks with you."
updated: 2026-12-19
---

# Claude Cowork and chat in one conversation

In the unified Claude experience, chat and Claude Cowork share a single conversation, so you don't have to choose between them before beginning a task. Claude can answer a quick question, as it does in chat, or take on more complex, multi-step work such as research, reports, spreadsheets, and presentations, and return that work to you as finished files you can edit.

The unified Claude experience is available on [Pro, Max, and Ultra plans](../../product/pricing.md) on [web](https://claude.ai), [desktop](../../product/download.md), and [mobile](../../product/download.md), and on [Team](../../help/plans-team/what-is-the-team-plan.md) and [Enterprise](../../help/plans-team/what-is-the-enterprise-plan.md) plans where **Chat and Cowork unified** is turned on.

> [!NOTE]
> These cases are covered on other pages:
>
> * **Using Chat and Cowork as separate options**: see [Get started with Cowork (Legacy)](get-started-legacy.md)
> * **Enabling unified Claude for a Team organization**: see [Set up and manage the new unified Claude experience for your Team organization](../../help/team-admin/set-up-manage-unified-experience-team.md)
> * **Enabling unified Claude for an Enterprise organization**: see [Set up and manage the new unified Claude experience for your Enterprise organization](../../help/team-admin/set-up-manage-unified-experience.md)
> * **Using Claude Desktop on a third-party platform**: see [Unified Claude in Claude Desktop on 3P](../third-party/claude-desktop/unified-claude.md)

## How to tell whether you have unified Claude

After opening Claude, you can tell whether you're in the unified experience by whether the message box shows **Chat** and **Cowork** options. If both options are available, the unified experience hasn't been enabled for your account yet. Even accounts on the same plan can differ, and on Enterprise plans, access can also depend on your role. On Team and Enterprise plans, ask an [Owner](../../help/team-admin/roles-and-permissions.md) whether **Chat and Cowork unified** is turned on for you.

Until you have the unified experience, keep using chat and Cowork separately. See [Get started with Cowork (Legacy)](get-started-legacy.md) to start a Cowork session, or [Manage Cowork on Team and Enterprise plans (Legacy)](team-enterprise-legacy.md) if you manage an organization.

> [!NOTE]
> Organizations that use zero data retention (ZDR) can't have the unified experience enabled. With [customer-managed encryption keys (CMEK)](../../help/team-security/customer-managed-encryption-keys-cmek.md), it's off until an Owner or Primary Owner turns it on. On February 1, 2027, it turns on by default unless an Owner or Primary Owner selects **Keep disabled** in [**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities) before then. This date doesn't apply to organizations that also use a HIPAA-ready configuration or zero data retention (ZDR). If your organization has enabled HIPAA, see [Unified Claude coverage for HIPAA customers](../../help/team-security/unified-claude-coverage-hipaa-customers.md).

On Pro, Max, and Ultra plans, there are no settings to enable. Your chats, tasks, projects, and settings come with you when your account moves to the unified experience. On these plans, once you're in the unified experience, you can't switch back to separate **Chat** and **Cowork** options.

## Write your request

Open Claude and describe what you need in the message box. Include these details in your request:

* **Your desired outcome**: what you want to end up with, like "a one-page summary" or "a spreadsheet with a tab for each region"
* **The format**: how you want the result delivered, like a Word document, a slide deck, or a message you can paste into Slack
* **Inputs Claude will need**: the files, links, or apps Claude should work from

## Tasks you can give Claude

Describe the outcome you want in a conversation, and Claude uses the tools that the work needs.

### Give Claude a multi-step task

Give Claude a task and it works through the steps on its own, such as searching the web, reading your files, running code, and putting the results together. You don't need to break the work into steps, and you can have several tasks running at the same time.

For example, you can attach your notes and ask "Go through these five interview notes and pull out the top themes, with a quote for each." Claude reads all five and replies with a list of themes, each backed by a quote from the notes.

### Leave a task running

More involved tasks keep running in the cloud if you close your laptop or leave the page. Come back when the task is done, and the result is in the conversation. Tasks that require files or apps on your computer need [Claude Desktop](../../product/download.md) to remain open.

For example, you can ask "Research the top project management tools for small teams and write up a comparison. I'll check back later." Claude keeps researching after you leave, and the written comparison is in the conversation when you return.

### Create files to download

Claude can create documents, spreadsheets with working formulas, and presentations you can open in PowerPoint. The files appear alongside the conversation, where you can download them or ask Claude for changes. See [Create and edit files with Claude](../../help/features/create-and-edit-files-with-claude.md) for the file types Claude can create.

For example, you can ask "Turn this analysis into a 10-slide PowerPoint deck I can present on Monday." Claude builds the slides from your analysis and gives you a file to open in PowerPoint.

### Create designs, decks, and docs to share

Claude can build charts, diagrams, and [interactive visuals](../../help/features/custom-visuals-in-chat-and-cowork.md) in the conversation. You can also ask for a design, deck, or doc to share with others:

* [**Claude Design**](../../help/features/get-started-with-claude-design.md): visuals, mockups, prototypes, and one-pagers
* **Claude Slides**: presentations you can edit and present in Claude, or export to PowerPoint or PDF
* [**Claude Docs**](../../help/features/get-started-with-claude-docs.md): documents you write with Claude and your team in real time

Edit the result yourself or tell Claude what to change, then share it by link or export it. See [What are artifacts and how do I use them?](../../help/features/what-are-artifacts-and-how-do-i-use-them.md) for how to edit and export each type.

For example, you can ask "Make a one-page visual summary of this launch plan." Claude lays out the plan on a single page for you to review before you share it.

### Use the apps you've connected

Apps you've connected, such as [Google Drive](../connectors/google/drive.md), [Gmail](../connectors/google/gmail.md), [Microsoft 365](../connectors/microsoft/365.md), or [Slack](../connectors/slack.md), are available to Claude during a task, so it can look up the files and messages it needs. Connect apps in [**Customize > Connectors**](https://claude.ai/customize/connectors), or in **Plugins** or **Explore** if your sidebar shows one of those instead. See [Get started with connectors](../connectors/getting-started.md) for the steps to connect or disconnect an app.

For example, once Google Drive is connected, you can ask "Find last quarter's board deck in my Drive and summarize its main points." Claude searches your Drive for the deck and replies with the summary.

### Work on the web and on your computer

Claude can work with your files, browser, and apps in these ways:

* **Files and folders**: in Claude Desktop, give Claude access to a folder on your computer so it can read, organize, and create files there. See [Use Cowork on web, desktop, and mobile](surfaces.md) for where tasks run.
* **Browsing**: Claude can open sites, read pages, click, and fill in forms, using the browser built into Claude Desktop or your own Chrome browser through [Claude in Chrome](../../help/chrome/get-started-with-claude-in-chrome.md). See [Use the built-in browser](built-in-browser.md) for how to browse from the desktop app.
* **Computer use**: on Pro, Max, and Ultra plans, Claude can use apps on your computer directly by clicking, typing, and navigating your screen. On Team and Enterprise plans, computer use is in beta for some organizations and works once an Owner turns it on. See [Let Claude use your computer in Cowork](../../help/cowork/let-claude-use-your-computer-in-cowork.md) for the setup steps.

> [!NOTE]
> Claude reaches your local files, the built-in browser, and computer use only while Claude Desktop is open. By default, Claude asks before permanently deleting files in folders you've connected. That protection doesn't cover computer use or the files a task keeps for itself, in the cloud or on your computer.

For example, once Claude has access to the folder, you can ask "Organize my Downloads folder by file type and date." Claude sorts the files on your computer, so you see the result in the folder itself.

### Schedule recurring work

Ask Claude to run a task on a schedule. Scheduled tasks can run in the cloud, so they keep going when your computer is off. To edit one on the web or in Claude Desktop, select **Scheduled** in the left sidebar or under **Explore**, or go to [claude.ai/scheduled-task](https://claude.ai/scheduled-task). Then open the task. See [Schedule recurring tasks](scheduled-tasks.md) for how to create and manage them.

For example, once Slack is connected, you can ask "Every weekday at 8 AM, summarize new messages in my team's Slack channels." Claude runs the task each weekday morning and writes a new summary each time.

### Follow a task from your phone

A task you start on web or desktop also shows up in Claude Mobile for [iOS](../../help/mobile/install-claude-for-ios.md) and [Android](../../help/mobile/install-claude-for-android.md), so you can check its progress, answer questions from Claude, and redirect the work. You can also start a task from your phone, and Claude keeps working in the cloud.

### Add skills and plugins

* **Skills**: write down how you like a task done, and Claude follows those steps whenever the task comes up. See [Skills](../skills/overview.md) for more information about finding and using skills, and [Create custom skills](../skills/how-to.md) to write your own.
* **Plugins**: add plugins that bundle skills and connectors for your role. See [Plugins](../plugins/overview.md) for more information about installing and using plugins, and [Create a plugin with Claude](../plugins/create-with-claude.md) to build your own.

Use a skill for steps that apply to one kind of task, such as formatting a weekly report. For preferences that should apply to every conversation, such as tone, use **Instructions for Claude** instead. See [Find features and settings that moved in unified Claude](#find-features-and-settings-that-moved-in-unified-claude) for where to set them.

You manage connectors, skills, and plugins from [**Customize**](https://claude.ai/customize) in the sidebar, or from **Plugins** or **Explore** if your sidebar shows one of those instead. Cowork loads the ones enabled for your claude.ai account, synced at session start, and doesn't read the [Claude Code](../../claude-code/skills.md) CLI's `~/.claude` directory on your machine. To use a skill or plugin that exists only in `~/.claude`, add it in [**Customize**](https://claude.ai/customize), **Plugins**, or **Explore**.

## Choose how much Claude checks with you

**Permission mode** controls when Claude asks you before it acts. To change it on web or desktop, click **Manual** or **Auto** at the bottom of the message box. On iOS and Android, tap **+**, then **Permission**, which may be under **More**. Choose one of these modes:

* **Auto**: Claude keeps working without stopping to ask about each step, and automated safety checks run before it takes most actions. Connector tools set to **Needs approval** can run without asking unless a check flags the action. Auto can be the default on Pro, Max, Ultra, and Team plans, so check the setting before you start.
* **Manual**: Claude asks before using new tools or opening new sites. Connector tools you've set to **Always allow** can still run without asking. Manual is the default on Enterprise plans, except in the Cowork side panel in Chrome.

In Cowork, the mobile apps, and admin settings, these modes are named **Automatically approve** and **Manually approve**.

> [!NOTE]
> On Team and Enterprise plans, an admin can turn off Auto for your organization. When Auto is off, you can't choose it.

You can change the setting at any time, and you can stop or redirect Claude while it works. The setting applies to the whole conversation. If you last chose Manual in a browser or app, new conversations there keep starting in Manual. If you haven't chosen a mode, new conversations start in the default. For work with real consequences, like sending messages on your behalf or changing important files, watch the task and review what Claude does. Check [Use Cowork safely](safety.md) for more information about the risks and how to reduce them.

You can also set a connector tool to **Always ask** on the connector's **Permissions** tab. Once this setting is enabled, Claude is built to ask before each use of the tool. Not every account has this option, and on Team and Enterprise plans, your organization's settings come first. See [Have Claude always ask before using a connector tool](safety.md#have-claude-always-ask-before-using-a-connector-tool) for the steps and exceptions.

## Find features and settings that moved in unified Claude

Cowork's features are available from any conversation, apart from the [limits of the unified Claude experience](#limits-of-the-unified-claude-experience). If you used Cowork before, your connectors, skills, artifacts, and files also carry over. Your Cowork tasks open as they did before, so you can continue them.

> [!NOTE]
> On Enterprise plans, tasks that ran on your computer need the **Cowork** setting on for your role and your organization. If your admin turns **Cowork** off for your role or your organization, those tasks open read-only.

Look for your work and settings in these places:

* **Chats and Cowork tasks**: together in [**Recents**](https://claude.ai/chats)
* [**Projects**](../../help/features/what-are-projects.md): these work in every conversation. When a project moves from your computer to your Claude account, a copy of its memory goes too, if memory is on. See [Local projects moved to your Claude account](../../help/cowork/organize-tasks-projects-claude-cowork.md#local-projects-moved-to-your-claude-account) for what stays on your computer.
* [**Memory**](../../help/conversations/chat-search-and-memory.md): Claude uses memory from your chats in the tasks it works on for you. Memory from Cowork tasks that ran only on your computer stays with those tasks.
* **Instructions**: set preferences that apply to every conversation in **Instructions for Claude**, under **Settings > Your Claude**. Cowork's **Global instructions** are part of this setting, so check that your instructions are what you want.
* **Web search**: Claude searches the web when it helps, and there's no toggle to turn on. On Team and Enterprise plans, an Owner can turn web search off for your organization.
* [**Research**](../../help/features/use-research-on-claude.md): type `/deep-research` in the message box, or click the **+** button below the message box and choose **Research**
* **Files**: in Claude Desktop, the folder Cowork saved its work to is still there. Look for **Storage folder** in **Settings**. Folders you gave Cowork access to are listed under **Trusted folders**.
* **Model picker and Code tab**: in the same places as before

## Usage limits in unified Claude

Everything you do with Claude counts toward your plan's usage limits. Longer tasks that search the web, run code, or create files generally consume more usage than a quick question. While accounts are moving to the unified experience, usage may be measured slightly differently for accounts that have it and accounts that don't.

You can check your usage in [**Settings > Usage**](https://claude.ai/settings/usage), and see [Usage limit best practices](../../help/usage-limits/usage-limit-best-practices.md) for ways to use less of it. If you manage an organization, check [Monitoring](monitoring.md) to export Cowork activity, or [View usage analytics](../../help/team-analytics/view-usage-analytics-team-enterprise.md) for usage across your members.

## Limits of the unified Claude experience

These features work differently or aren't available in the unified experience:

* **Add from GitHub** isn't supported.
* **Branching** a conversation from an earlier point isn't available.
* [**Incognito chats**](../../help/conversations/use-incognito-chats.md) still work, but Claude can't create files or run code in them.
* **Search** doesn't include older Cowork tasks. It covers your chats and new conversations, and you can still find older tasks by name in [**Recents**](https://claude.ai/chats). If you have the new look, you can find them in **Library**.
* **Dispatch** has been retired. Learn more in [What happened to Dispatch in Claude Cowork](../../help/cowork/what-happened-to-dispatch.md).

## Next steps

* [Get started with connectors](../connectors/getting-started.md): connect your first app
* [Skills](../skills/overview.md): find and turn on skills
* [Plugins](../plugins/overview.md): install a plugin for your role
* [Use Cowork safely](safety.md): review the risks before you give Claude access to files or apps
