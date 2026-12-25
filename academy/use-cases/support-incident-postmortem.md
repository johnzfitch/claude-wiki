---
title: "Support incident postmortem"
source_url: https://academy.claude.com/use-cases/support-incident-postmortem
description: "The customer-facing postmortem, drafted from the war room before anyone forgets."
---

# Support incident postmortem

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Slack](https://claude.ai/desktop/directory/slack):** Read the war-room channel end to end and pull every status update, decision, and timestamp.

- **Zendesk:** Pull every ticket opened during the impact window, with the customer's own words.

  Custom connector

- **[GitHub](https://claude.ai/connect-github) (optional):** List the deploys and merged changes in the 24 hours before the incident started.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your customer-postmortem template, an export of the war room, the ticket CSV) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads the template from there and writes the draft back to it. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so the template stays attached.

- Support / Incidents / INC-4417
- customer-postmortem-template.md Feb 3, 2026 3 KB
- tickets-2026-04-24.csv Apr 25, 2026 62 KB
- war-room-export.txt Apr 25, 2026 340 KB

In Cowork’s chat bar: Support / Incidents / INC-4417

## The prompt

### Copy this into Claude

> Draft the customer-facing incident review for INC-4417. Pull the war-room thread, tickets from the impact window, deploys from the prior 24 hours, and direct customer quotes. Reconstruct the timeline, quantify how many customers were impacted and for how long, and write the first cut in our template with recommended remediation owners. Put the customer quotes and the suspect deploys in an internal appendix that I'll delete before sending.

### Why this works

- *Prompt:* **Name the audience up front.** The register changes; this is the doc your CSMs forward, not the engineering retro.
- *Prompt:* **Quantify the impact.** "How many, for how long" forces a number you can put in the SLA-credit conversation.
- *Prompt:* **Ask for direct quotes.** The affected-customer voice is the part leadership pays attention to; ask for it explicitly.
- *Prompt:* **Set a time range.** Tickets and deploys are bounded by the incident timestamps, so the suspect list is short and relevant.

### Get a better draft

- *Practice:* **Delete the appendix before you send.** The customer quotes and suspect deploys are for your team only.
- *Practice:* **Add an example to match.** Drop a past review you were proud of in the folder and Claude matches the structure and the apology tone your brand uses.

## Make Claude work for you

Tell Claude your own rules for this task, such as your tone guide and your SLA-credit language, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /incident-review.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it when the war room closes

The customer doc should exist before the first CSM asks for it. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/incident-review` runs each weekday on newly closed war rooms and writes the first cut.

> Set up a scheduled task for every weekday at 9am: check for any #inc- channel marked resolved in the last 24 hours, run /incident-review on it, and write the draft to Support/Incidents/\<incident-id>/customer-review.md. If that file already exists, leave it alone and tell me.

> **Scheduled task:** Active
>
> Customer incident-review draft
>
> Each weekday at 9am, finds war rooms resolved in the last 24h, runs `/incident-review` on each, and writes the customer-facing draft to the incident folder, unless one is already there.
>
> Every **weekdays at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/incident-review` skill now carries your template, your tone guide, and your SLA-credit language. Share it so every incident gets the same customer doc, whichever support lead was on shift.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/incident-review`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your instructions baked in, so they don't have to build it again.

## What changes after an incident

The customer-facing incident review is drafted from the source record with impact quantified and remediation assigned — ready to edit and send rather than write from scratch.

You did this for one incident. The same approach covers internal retros, status-page updates, and SLA-credit summaries — each one becomes a skill your team runs the same way.

[Next: Turn the thread into a decision doc](thread-to-decision.md)
