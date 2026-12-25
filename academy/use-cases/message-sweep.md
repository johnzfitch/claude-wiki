---
title: "Slack and Teams message sweep"
source_url: https://academy.claude.com/use-cases/message-sweep
description: "A topic-grouped sweep of your important channels."
---

# Slack and Teams message sweep

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Slack](https://claude.ai/desktop/directory/slack)
- **[Microsoft 365](https://claude.ai/desktop/directory/microsoft-365):** Sweep Teams chats and Outlook threads so the daily roundup covers the Microsoft side too.
- [Gmail](https://claude.ai/desktop/directory/gmail-gmailmcp)

### Set your working folder

This one runs almost entirely through connectors, so the working folder is light. [Give Claude access to a notes folder](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app if you want each day's sweep saved as a file you can search later; otherwise the sweep stays in the chat. Claude can save drafts in Slack and Gmail. It can't save drafts in Teams, so those replies stay in the chat too. If you run the sweep daily, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) so your channel list and reply preferences stay attached.

- Notes / Inbox-Sweeps
- sweep-2026-04-24.md Apr 24, 2026 3 KB
- sweep-2026-04-23.md Apr 23, 2026 2 KB

In Cowork’s chat bar: Notes / Inbox-Sweeps

## The prompt

### Copy this into Claude

> Sweep my unread Slack DMs and mentions, Teams activity feed, and Gmail inbox from the last 24 hours. Group everything by topic, not by app. For each topic, tell me whether it needs a reply from me, needs reading, or is just FYI. Draft a reply for everything in the first bucket and keep each to three sentences or fewer.

### Why this works

- *Prompt:* **Say how to group the results.** The same conversation often spans a Slack thread, a Teams ping, and an email; "by topic, not by app" collapses them into one item so you reply once instead of three times.
- *Prompt:* **Sort by the action needed.** Separating "needs a reply" from "needs me to read it" from "FYI" means the drafts only land where you'd actually type, and the rest is skimmable.
- *Prompt:* **Set a length limit.** "Three sentences or fewer" keeps the replies in your voice for a quick edit-and-send rather than a paragraph you'd never write yourself.
- *Source:* **Let the connected tools supply context.** Slack, Teams, and Gmail are read live through the connectors, so the sweep reflects what's actually sitting unread right now, not a stale export.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as which channels to include and which messages to skip, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /message-sweep.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it every morning at 8am

The sweep should be waiting before you open Slack. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/message-sweep` runs every weekday morning against your live connectors.

> Set up a scheduled task: run /message-sweep every weekday at 8:00am against Slack, Teams, and Gmail, and post the topic-grouped sweep with drafts to me as a Slack DM.

> **Scheduled task:** Active
>
> Morning message sweep
>
> Runs `/message-sweep` across Slack, Teams, and Gmail and DMs you the topic-grouped list with reply drafts.
>
> Every **weekday at 8:00am**

## Share with your teammates

Your `/message-sweep` skill now carries your channel list and your skip rules. Share it so teammates with the same channels get the same sorted morning, and new joiners inherit the watch-list on day one.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/message-sweep`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your channel list and skip rules baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your tools:** Slack Microsoft Teams Gmail

**Your folder:** Notes / Inbox-Sweeps

`/message-sweep` groups your unreads across Slack, Teams, and email by topic, with drafts ready for the messages that need a reply — one list to act on instead of three apps to check.
