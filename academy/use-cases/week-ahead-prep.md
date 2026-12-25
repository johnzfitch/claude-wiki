---
title: "Prep call look-ahead"
source_url: https://academy.claude.com/use-cases/week-ahead-prep
description: "Agendas and context for every meeting next week."
---

# Prep call look-ahead

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Google Calendar](https://claude.ai/desktop/directory/google-calendar-calendarmcp)
- [Slack](https://claude.ai/desktop/directory/slack)
- [Gmail](https://claude.ai/desktop/directory/gmail-gmailmcp)
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Create a `Planning` folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Inside `Planning`, create a `Week-of-<date>` folder. The week-ahead doc and any prep notes you add through the week land there together. If you run this every week, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from the `Planning` folder so your agenda format and prep preferences stay attached.

- Planning / Week-of-2026-04-27
- week-ahead-2026-04-27.md Apr 26, 2026 9 KB
- week-ahead-example.md Apr 26, 2026 14 KB
- open-items-carryover.md Apr 24, 2026 2 KB

In Cowork’s chat bar: Planning / Week-of-2026-04-27

## The prompt

### Copy this into Claude

> Look at my calendar for next week. For each meeting, pull the context: the last time we met, related Slack threads, attached or mentioned docs, and open items I owe them. Draft a one-paragraph agenda for each and flag the three I most need to prep for. Write it all to a single week-ahead doc for Sunday night.

### Why this works

- *Source:* **List the sources to pull from.** Listing "last time we met, related Slack threads, attached docs, open items I owe" tells Claude exactly which sources to chase per meeting, so the brief is grounded rather than generic.
- *Prompt:* **Ask which ones matter most.** "Flag the three I most need to prep for" makes Claude commit to a priority call instead of treating every meeting as equal weight.
- *Prompt:* **Ask for one combined output.** "Write it all to a single week-ahead doc" gives you something you can read top to bottom on Sunday instead of clicking through a folder of files.
- *Source:* **Send output to a folder you'll reuse.** The Week-of folder is where the briefing, the agendas, and your own notes accumulate through the week, so Friday's retro can read straight from it.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your skip list (meetings to leave out) and your prep tiers (how much prep each kind of meeting gets). Then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /week-ahead.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it every Sunday at 5pm

The briefing should be waiting before the week starts. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/week-ahead` runs every Sunday afternoon and writes to a fresh Week-of folder.

> Set up a scheduled task: run /week-ahead every Sunday at 5:00pm, create a Week-of-\<next-monday> folder under Planning, and write the week-ahead doc there.

> **Scheduled task:** Active
>
> Week-ahead chief of staff
>
> Runs `/week-ahead` against Calendar, Slack, Gmail, and Drive and writes the week-ahead doc to a new Week-of folder.
>
> Every **Sunday at 5:00pm**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/week-ahead` skill now carries your skip list, your prep tiers, and your agenda format. Share it so your directs and your EA produce briefings in the same shape, and anyone covering for you walks into Monday with the same context you would.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/week-ahead`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your agenda format and prep tiers baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your tools:** Google Calendar Slack Gmail Google Drive

**Your folder:** Planning

Every meeting on next week's calendar has its context gathered and an agenda drafted in one document, with the ones needing real preparation flagged. Your `/week-ahead` skill produces it the same way each week.
