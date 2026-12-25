---
title: "On-call handoff brief"
source_url: https://academy.claude.com/use-cases/oncall-handoff-brief
description: "Everything that happened on your shift, written before you log off."
---

# On-call handoff brief

## Set up

### Try a plugin

The Engineering plugin ships with `/standup` and other incident-and-ops skills as a starting point. Use `/standup` to summarize recent activity and blockers, and `/incident-response` to write up an incident. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Engineering](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=engineering):** Streamline engineering workflows — standups, code review, architecture decisions, incident response, and technical documentation. Works with your existing tools or standalone.

- **`/standup`:** Generate a standup update from recent activity.
- **`/incident-response`:** Run an incident response workflow — triage, communicate, and write postmortem.

*[The first 2 of 10 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[PagerDuty](https://claude.ai/desktop/directory/pagerduty):** Pull every page from your shift with ack time, resolution, and the alert that fired.
- **[Slack](https://claude.ai/desktop/directory/slack):** Read the incident channels and #support-escalations for what CS raised during the week.
- **[GitHub](https://claude.ai/connect-github) (optional):** List every production deploy that shipped during your shift, with the change summary.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your handoff template, last week's brief, the runbook index) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads the template from there and writes the brief back to it. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from your on-call folder so the template and runbook index stay attached every rotation.

- Platform / Oncall
- handoff-template.md Jan 12, 2026 2 KB
- handoff-2026-W34.md Aug 24, 2026 6 KB
- runbook-index.md Mar 30, 2026 11 KB

In Cowork’s chat bar: Platform / Oncall

## The prompt

### Copy this into Claude

> Write the on-call handoff for my shift. Cover pages and incident channels from the last 7 days, CS escalations from #support-escalations, and production deploys. For each, note status (resolved, monitoring, still open), the one-line cause if known, and what the next on-call should watch. Write it to the on-call folder and post it to #oncall.

### Why this works

- *Prompt:* **Name every source you need.** Pages, CS escalations, and deploys are the three things that wake the next person up; naming all three means nothing falls between systems.
- *Prompt:* **Specify the fields for each item.** That triplet is exactly what the next shift needs to triage at 2am; the brief comes back already shaped that way.
- *Prompt:* **Say where the output should go.** The doc is saved to the folder for the record and in #oncall so the next engineer actually sees it.
- *Source:* **Include the previous version for context.** Anything you marked "monitoring" last rotation carries forward instead of getting dropped.

### Get a better draft

- *Practice:* **Ask for the noisy alerts.** Add "list any alert that fired more than 3 times so we can tune it" and the handoff doubles as the alert-hygiene backlog.
- *Practice:* **Ask it to link runbooks.** Add "for anything still open, link the relevant runbook" so the next on-call has the fix one click away.

## Make Claude work for you

Tell Claude your own rules for this task, such as your channel list and your status labels, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /oncall-handoff.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it at rotation change

Handoff happens the same hour every week. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/oncall-handoff` writes the brief at the end of every rotation, whether you remembered or not.

> Set up a scheduled task for every Monday at 9am: run /oncall-handoff over the prior 7 days of pages, #support-escalations, and prod deploys, write the handoff to Platform/Oncall/handoff-\<week>.md, and prepare the #oncall post for me to approve.

> **Scheduled task:** Active
>
> Weekly on-call handoff
>
> Runs `/oncall-handoff` over the week's pages, CS escalations, and deploys, writes the brief to the on-call folder, and prepares the #oncall post for you to approve.
>
> Every **Mondays at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/oncall-handoff` skill now carries your channel list, your status labels, and your team's handoff template. Share it so every engineer in the rotation produces the same brief, and nobody starts a shift blind because the last person was too tired to write it up.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/oncall-handoff`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your instructions baked in, so they don't have to build it again.

## What changes for the rotation

The handoff is written and posted with each item's status, cause, and what to watch — the next engineer starts informed instead of searching channels for context.

You did this for one rotation. The same approach covers incident postmortems, release summaries, and the weekly ops review — each one a skill your team runs the same way every time.
