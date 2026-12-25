---
title: "Write the sprint retro and on-call handoff"
source_url: https://academy.claude.com/use-cases/sprint-retro-handoff
description: "What shipped, what slipped, and what the next on-call needs to know."
---

# Write the sprint retro and on-call handoff

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Linear](https://claude.ai/desktop/directory/linear):** Read the closed cycle: what was planned, what shipped, what carried over and why.
- **[Slack](https://claude.ai/desktop/directory/slack):** Pull the team and on-call channels for the context the tickets don't capture: the why-it-slipped and the 2am page.
- **[PagerDuty](https://claude.ai/desktop/directory/pagerduty) (optional):** List every page in the rotation so toil is counted, not estimated.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Keep your retro template, the running action-items list, and last sprint's retro in one folder, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads the format from there and writes both docs back so the retro and the handoff live next to their predecessors. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from the folder so your team's definition of "shipped" and the discussion-prompt style carry over every cycle.

- Platform / retros / 2026-sprint-08
- retro-template.md Jan 6, 2026 2 KB
- sprint-07-retro.md Apr 13, 2026 6 KB
- retro-action-items.md Apr 13, 2026 3 KB

In Cowork’s chat bar: Platform / retros / 2026-sprint-08

## The prompt

### Copy this into Claude

> Read the just-closed Linear cycle and two weeks of #team-platform and #oncall-platform. Write the sprint retro (shipped, slipped with reasons, themes worth discussing) and a separate on-call handoff (open alerts, toil, what the next rotation should watch). Pull quotes where they help. Keep each section to what's discussable in a 30-minute meeting.

### Why this works

- *Prompt:* **Ask for the reason behind each item.** The retro is about why, not the list. Asking forces the synthesis.
- *Prompt:* **Split outputs that serve different purposes.** One is a conversation, one is operational. Mixing them buries both.
- *Prompt:* **Set a length limit.** A length budget kills the exhaustive list and surfaces what's worth talking about.
- *Source:* **Combine complementary sources.** Tickets say what moved; Slack says why. The pair is the whole story.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your retro template and what counts as a theme versus a status update, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /sprint-retro.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it when the cycle closes

Retro prep shouldn't be your Friday afternoon. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/sprint-retro` drafts both docs the week the cycle closes.

> Set up a scheduled task for every Friday at 3pm: if a cycle closed this week, run /sprint-retro on it and the last two weeks of channel history, write the retro and the handoff to Platform/retros/\<sprint>/, and draft the handoff post to #oncall-platform for me to approve.

> **Scheduled task:** Active
>
> Sprint retro + on-call handoff
>
> If a cycle closed this week, runs `/sprint-retro`, writes the retro and the handoff to the dated retro folder, and drafts the handoff post to the on-call channel for you to approve.
>
> Every **Friday at 3:00pm**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/sprint-retro` skill now knows your tracker, your channels, your template, and what counts as a theme versus a status update. Share it so every squad runs the same retro prep and on-call handoffs read the same way org-wide.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/sprint-retro`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your template and channel defaults baked in, so they don't have to build it again.

## What changes for retro day

The sprint retro and on-call handoff are drafted from the closed cycle and channel history — ready to review and edit instead of write from scratch.

You did this for one sprint. The same approach covers incident postmortems, release notes, and the weekly status summary — each one becomes a skill your team runs the same way.
