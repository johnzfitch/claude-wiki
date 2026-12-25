---
title: "Daily bookends"
source_url: https://academy.claude.com/use-cases/morning-evening
description: "A briefing to start the day and a wrap to close it."
---

# Daily bookends

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Google Calendar](https://claude.ai/desktop/directory/google-calendar-calendarmcp)
- [Slack](https://claude.ai/desktop/directory/slack)
- [Gmail](https://claude.ai/desktop/directory/gmail-gmailmcp)
- [Microsoft 365](https://claude.ai/desktop/directory/microsoft-365)
- [Linear](https://claude.ai/desktop/directory/linear)
- [Notion](https://claude.ai/desktop/directory/notion)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Create a `Daily` folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Each morning briefing and evening wrap writes there as `YYYY-MM-DD.md`, so the evening run reads what the morning run set out to do, and Monday's briefing can look back over last week. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so the priorities, mute list, and tone you give Claude stay attached.

- Daily
- 2026-04-28.md Apr 28, 2026 3 KB
- 2026-04-27.md Apr 27, 2026 4 KB
- priorities.md Apr 20, 2026 1 KB

In Cowork’s chat bar: Daily

## The prompt

### Copy this into Claude

> Run my morning briefing. Tell me what's on fire, what's due, who's waiting on me, and the three things I should do first. Keep it under a page. Tonight I'll come back and you'll write the wrap: what got done, what slipped, and what tomorrow opens with.

### Why this works

- *Prompt:* **Name the sections you want.** On fire, due, waiting on me, top three: a fixed shape you can scan in thirty seconds.
- *Prompt:* **Set a length limit.** A briefing you'll actually read, not another inbox.
- *Prompt:* **Connect each run to the next.** The wrap feeds tomorrow's briefing, so carry-over never drops.
- *Source:* **Let prior runs supply the context.** Each run reads yesterday's file, so context compounds without you re-explaining.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Once you've come back to the same task for the evening wrap, tell Claude your own rules for both runs, such as your channel list and your mute list. Then save what you've done as two skills of your own. A few minutes of conversation and they run with your standards from then on.

> Make what we've done in this task so far into two skills called /morning-briefing and /evening-wrap.

Review each skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skills for you.

## Make it repeatable

### Run it at 8am and 6pm

The briefing should be waiting when you sit down. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/morning-briefing` and `/evening-wrap` run on their own at the start and end of every workday.

> Set up a scheduled task: run /morning-briefing every weekday at 8:00am and /evening-wrap every weekday at 6:00pm, both writing to Daily/\<today>.md.

> **Scheduled task:** Active
>
> Daily bookends
>
> Runs `/morning-briefing` at 8am and `/evening-wrap` at 6pm against your connected tools and appends both to today's file in Daily.
>
> Every **weekday at 8:00am and 6:00pm**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/morning-briefing` and `/evening-wrap` skills now carry your channel list, your priority rules, and your tone. Share them so anyone on your team starts and ends the day with the same one-page rhythm, and nobody's asking "what did I miss" in standup.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/morning-briefing`, select **Share**, and pick your teammates. Do the same for `/evening-wrap`. For your whole organization, open each skill and select **Publish to org**, if your admin allows. They get the skills with your channel list and mute list baked in, so they don't have to build them again.

## What changes for your day

You have a one-page briefing ready each morning and an end-of-day record of what got done and what carries over. Open items continue from one day's file to the next without you tracking them.

You did this for the daily briefing. The same approach covers a weekly look-ahead, pre-meeting briefs, and project status checks — each one becomes a skill in your team's shared set.
