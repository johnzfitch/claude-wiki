---
title: "Find the cloud cost anomaly"
source_url: https://academy.claude.com/use-cases/cloud-cost-anomalies
description: "Where the bill jumped, why, and who owns the fix."
---

# Find the cloud cost anomaly

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Snowflake](https://claude.ai/desktop/directory/snowflake):** Query the cost-and-usage tables in the warehouse so the anomaly report runs against the same data Finance sees.
- **[Datadog](https://claude.ai/desktop/directory/datadog):** Correlate a cost spike with the traffic, deploy, or job that ran in the same window.
- **[GitHub](https://claude.ai/connect-github) (optional):** Check what merged into the owning service around the date the spend changed.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drop the billing CSV, your tag-to-team mapping, and last month's report into one folder, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. With these files, Claude has the baseline and the ownership map. The anomaly report gets written back here. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from the folder so your thresholds and known-okay exceptions persist month to month.

- Infra / cloud-cost / 2026-04
- aws-cur-2026-04.csv Apr 28, 2026 22 MB
- tag-team-map.csv Feb 3, 2026 4 KB
- 2026-03-anomaly-report.md Mar 31, 2026 9 KB

In Cowork’s chat bar: Infra / cloud-cost / 2026-04

## The prompt

### Copy this into Claude

> Compare this month's AWS costs to the trailing three-month average by service and tag:team. Flag any line more than 20% over trend, trace each to the workload or change behind it, and write the cost-anomaly report with an owner and recommended action for every item. Put a one-line summary for the infra channel at the top.

### Why this works

- *Prompt:* **Set the comparison baseline.** One month is noise; three months is a baseline.
- *Prompt:* **Set the threshold.** "More than 20% over" turns a wall of numbers into a short list worth reading.
- *Prompt:* **Ask for what caused each anomaly.** "Likely cause and owning team" is what makes a finding useful — so each anomaly includes where it came from and who to talk to about it.
- *Source:* **Include who owns what.** Every anomaly has an owner, so the report is a to-do list, not an FYI.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

### Finish it where the file lives

**[Claude for Excel](../../product/claude-for-microsoft-365.md):** Check a flagged line against the billing export

## Make Claude work for you

Tell Claude your own rules for this task, such as your tag scheme and the spikes you've already accepted, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /cost-anomalies.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it when the bill closes

The report should be waiting before anyone opens the console. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/cost-anomalies` runs against the new export on the first Monday after it's in the folder.

> Set up a scheduled task for every Monday at 7am: if a new month's billing export is in Infra/cloud-cost, run /cost-anomalies against it, write the anomaly report to that month's folder, and put the one-line summary for the infra channel at the top.

> **Scheduled task:** Active
>
> Monthly cloud-cost anomaly report
>
> Runs `/cost-anomalies` on the closed month, writes the ranked anomaly report to the dated folder, and puts the one-line summary for the infra channel at the top.
>
> Every **Monday at 7:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/cost-anomalies` skill now knows your tag scheme, your threshold, and the spikes you've already accepted. Share it so any infra engineer can run the same analysis mid-month when something looks off.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/cost-anomalies`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your thresholds and exceptions baked in, so they don't have to build it again.

## What changes for the bill review

Cloud spend is checked against trend with each anomaly traced to a cause, costed, and assigned an owner — ready to act on instead of investigate.

You did this for one cloud account. The same approach covers other providers, SaaS tool spend, and per-team budget checks — each one becomes a skill your team runs the same way.
