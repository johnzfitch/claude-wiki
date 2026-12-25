---
title: "Core concepts in Claude Science in Claude"
source_url: https://claude.com/docs/claude-science-in-claude/core-concepts
description: "Understand how plugins, files, code, and permissions work together in Claude Science in Claude."
updated: 2026-12-17
---

# Core concepts in Claude Science in Claude

Claude Science in Claude adds plugins and [interactive viewers](interactive-viewers.md) to Claude. In a chat, Claude writes and runs code to analyze your data, and you explore the results in the viewers.

> [!NOTE]
> These cases are covered on other pages:
>
> * **You use the Claude Science desktop app**: see its [core concepts](../claude-science/core-concepts.md)
> * **You're moving from the Claude Science desktop app**: see the [Claude Science migration FAQ](../claude-science/migration-faq.md) for dates and how to add your app work to Claude

## How plugins work

A [plugin](../plugins/overview.md) packages skills, connectors, and commands so that you add them to Claude as one unit. On a Pro, Max, or Ultra plan, you choose which sets of Claude Science plugins to add. On Team and Enterprise plans, an Owner turns on Claude Science in Claude.

[Connectors and skills](connectors-and-skills.md) lists each Claude Science plugin and what it covers, and [Get started](get-started.md) shows how to add them.

## How your files are stored

Attach the files you want Claude to use, and Claude sends you the figures, tables, and other files it makes. Anthropic stores these files on its servers with your chat.

* **Encryption**: Anthropic [encrypts your files in transit and at rest](https://trust.anthropic.com/faq).
* **Who can see them**: your files aren't shared with other members unless you [share them](../../help/conversations/share-and-unshare-chats.md).
* **Team and Enterprise plans**: your files are stored in your organization's account and kept under its [retention policy](../../help/privacy-center/how-long-we-store-data-commercial.md). Your organization may be able to access them through [data exports](../../help/team-security/export-your-organization-data.md).
* **Your own compute**: if you [connect a server, lab machine, or cluster](your-own-compute.md#on-a-server-lab-machine-or-cluster), code can use files where they are. Your chat saves what Claude reads or copies from that machine, along with what the code prints and figures and previews of new files.

## How Claude runs code

Claude runs code in the cloud by default, or on [your own compute](your-own-compute.md): your computer, or a server, lab machine, or cluster that you connect. To see how a number or figure was made, ask Claude. After code runs, use the Reviewer in the chat's activity panel to check Claude's claims and figures against the code and its output. Claude can make mistakes. Check any result yourself before you rely on it.

For the languages and packages Claude can use, and how long your data stays loaded between steps, see [Tools and environments](tools-and-environments.md).

## Auto-review

Auto-review has Claude check its work when it finishes an analysis in which it ran code. It's off by default. To use it, go to [claude.ai/science](https://claude.ai/science) and turn on **Auto-review**. You can also turn it on or off from **Reviewer settings**, the icon beside **Review** in the chat's activity panel. On Team and Enterprise plans, an Owner needs to allow it first. If auto-review is off, you can still [run the Reviewer on demand](overview.md#check-claudes-work).

> [!WARNING]
> Auto-review draws down your usage faster, including usage credits. Each review, and any fix that follows, counts toward your usage.

* **What it does**: the review checks Claude's answer, figures, and files against the code and output behind them. Claude then tries to fix serious mistakes, which can mean running code again.
* **Results**: a line under Claude's answer shows the review's progress and how it ended. If you send a message while a review is running, Claude doesn't fix what it finds. To have Claude fix what the latest review found, select **Fix all** on that review's line.
* **Limits**: the review can miss things, doesn't check outside sources, can't always open files on your own compute, and may cover only part of a very long analysis. It runs at most once per message you send, and up to 20 times per chat in 24 hours.
* **Usage credits**: auto-review keeps running when your chat uses usage credits instead of your plan's included usage. You then see a notice above the message box, where you can select **Turn off auto-review** to turn it off for all your chats. That also stops an automatic review that's running in the chat you have open.
* **Where it works**: on a computer, at claude.ai or in the Claude desktop app. It doesn't run in Cowork or scheduled tasks, and some chats don't support it. If a review doesn't start, select **Review** in the chat's activity panel, or ask Claude to check its work.

### Auto-review on Team and Enterprise plans

Auto-review is off by default for your organization. If you're an Owner, go to [**Organization settings > Claude Science**](https://claude.ai/admin-settings/claude-science) and turn on **Auto-review for Claude Science sessions**. Each member can then turn on auto-review for themselves. Members without access can still [run the Reviewer on demand](overview.md#check-claudes-work).

> [!WARNING]
> Auto-review draws down usage faster for members who turn it on, and can increase your organization's spend.

If your Enterprise organization uses [custom roles](https://claude.ai/admin-settings/roles), also turn on **Auto-review** under **Claude Science in Claude** for the roles that need it. Auto-review isn't available to every Enterprise organization yet.

## When Claude shows a plan

Before long work, or when a choice is yours to make, Claude may show you a plan. You can ask for a plan first, or to skip it. Approve the plan to let Claude start, tell Claude what to change, or edit the plan yourself.

## Permission settings

A permission setting in the message box controls how independently Claude works:

* **Auto**: Claude keeps working without stopping to ask about each step, and [automated safety checks](../../help/cowork/get-started-with-claude-cowork.md#choose-how-claude-checks-with-you) run before it takes most actions.
* **Manual**: Claude asks before using new tools or opening new sites.

The setting applies to the whole conversation, and you can change it at any time. For more, see [Claude Cowork and chat are one Claude](../../help/cowork/claude-cowork-and-chat-are-one-claude.md).
