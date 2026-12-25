---
title: "Draft the incident postmortem"
source_url: https://academy.claude.com/use-cases/incident-postmortem
description: "Timeline, root cause, and action items from the incident channel."
---

# Draft the incident postmortem

## Set up

### Try a plugin

The Engineering plugin ships with `/incident-response` and other incident-and-ops skills as a starting point, already structured to write a blameless postmortem with a timestamped timeline. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Engineering](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=engineering):** Streamline engineering workflows — standups, code review, architecture decisions, incident response, and technical documentation. Works with your existing tools or standalone.

- **`/incident-response`:** Run an incident response workflow — triage, communicate, and write postmortem.
- **`/standup`:** Generate a standup update from recent activity.

*[The first 2 of 10 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Slack](https://claude.ai/desktop/directory/slack):** Read the incident channel end to end and pull every timestamp, decision, and status update.
- **[PagerDuty](https://claude.ai/desktop/directory/pagerduty):** Pull the alert timeline, who was paged, and when the incident was acknowledged and resolved.
- **[Datadog](https://claude.ai/desktop/directory/datadog) (optional):** Attach the error-rate and latency graphs for the impact window.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your postmortem template, the runbook, any log exports or graph screenshots) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads the template from there and writes the draft back to it. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from your incidents folder so your template, severity definitions, and blameless-language guide stay attached.

- Incidents / 2026-04-22-checkout-5xx
- postmortem-template.md Jan 9, 2026 3 KB
- checkout-service-logs.txt Apr 22, 2026 1.4 MB
- error-rate-graph.png Apr 22, 2026 88 KB

In Cowork’s chat bar: Incidents / 2026-04-22-checkout-5xx

## The prompt

### Copy this into Claude

> From #inc-2026-04-22-checkout-5xx, reconstruct the sequence of events with timestamps, write the customer impact summary, identify the root cause and contributing factors, and draft the postmortem in our template with owners on every action item. Be blameless: describe what the system did, not who made a mistake.

### Why this works

- *Prompt:* **Reconstruct, don't summarize.** Asking for the timestamped sequence means the timeline is built from evidence, not memory.
- *Prompt:* **Separate root cause from contributing factors.** Forces a real causal chain instead of a single scapegoat line.
- *Prompt:* **State the tone you want.** Language stays on system behavior; the doc survives review.
- *Source:* **Provide your template as context.** Output drops straight into your sections, your severity scale, your action-item format.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your team's standards for postmortems, such as your severity definitions and your blameless-language rules, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /postmortem-draft.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it when the incident closes

The draft should exist before the review meeting is scheduled. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/postmortem-draft` runs on each resolved incident and writes the first draft into the matching folder.

> Set up a scheduled task for every weekday at 6pm: check PagerDuty for incidents resolved since the last run, run /postmortem-draft on each one, and write the draft to Incidents/\<incident-folder>/postmortem-draft.md.

> **Scheduled task:** Active
>
> Postmortem first draft
>
> Every weekday at 6pm, finds incidents resolved since the last run, runs `/postmortem-draft` against the channel and timeline, and writes the draft to the incident folder.
>
> Every **weekdays at 6:00pm**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/postmortem-draft` skill now carries your template, your severity definitions, and your blameless-language rules. Share it so every on-call engineer writes the doc the same way, and the review meeting starts at "is this right" instead of "who's writing this up."

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/postmortem-draft`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your template and tone baked in, so they don't have to build it again.

## What changes for incident review

You have a postmortem drafted from the incident record, with an owner on every action item — ready to review instead of write.

You did this for one incident. The same approach covers on-call handoffs, runbook updates, and sprint retros — each one a skill your team runs the same way.
