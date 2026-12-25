---
title: "Metrics deep-dive to narrative"
source_url: https://academy.claude.com/use-cases/metrics-narrative
description: "What moved, why, and which ship caused it."
---

# Metrics deep-dive to narrative

## Set up

### Try a plugin

The Product Management plugin ships with `/metrics-review` and other analysis skills as a starting point, already structured to find the anomaly and write up why it likely happened. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Product Management](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=product-management):** Write feature specs, plan roadmaps, and synthesize user research faster. Keep stakeholders updated and stay ahead of the competitive landscape.

- **`/metrics-review`:** Review and analyze product metrics with trend analysis and actionable insights.
- **`/stakeholder-update`:** Generate a stakeholder update tailored to audience and cadence.

*[The first 2 of 8 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Amplitude](https://claude.ai/desktop/directory/amplitude)
- **[Databricks](https://claude.ai/desktop/directory/databricks):** Query the metrics tables directly so the narrative cites the same numbers as the dashboards.
- [Linear](https://claude.ai/desktop/directory/linear)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the Amplitude or Mixpanel CSV export, last week's narrative for comparison, the changelog if it's a flat file) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the narrative and chart images back to it. If you write this every week, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your metric definitions, instructions, and memory stay attached.

- Product / metrics / wk17
- amplitude-activation-funnel-wk17.csv Apr 24, 2026 2.4 MB
- looker-retention-by-plan.csv Apr 24, 2026 880 KB
- changelog-apr.md Apr 23, 2026 9 KB
- narrative-wk16.md (optional) Apr 17, 2026 6 KB

In Cowork’s chat bar: Product / metrics / wk17

## The prompt

### Copy this into Claude

> Find the anomaly in this week's activation funnel. Segment by plan, platform, and signup source until you've isolated the driver, check it against what shipped in the same window, and write the "what happened and why" narrative with the two charts that prove it.

### Why this works

- *Prompt:* **Ask for the evidence behind each claim.** Starting with "find the anomaly" lets Claude scan the whole funnel for the step that actually moved instead of anchoring on the metric you happened to notice first.
- *Prompt:* **Name the segments to try.** "Plan, platform, and signup source" gives the isolation a search order, so the narrative points to the one segment that explains most of the move rather than a grid of every cut.
- *Source:* **Check it against what changed.** Checking the changelog and Linear over the same window turns correlation into a causal hypothesis the team can act on, not just a chart that went down.
- *Prompt:* **Set a chart limit.** "Two charts that prove it" keeps the output to the before/after and the segment split that carry the argument, instead of a dashboard dump.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your metric definitions and your narrative format, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /metrics-narrative.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it every Monday morning

The "why did the number move" question comes every week whether or not you've had time to dig. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/metrics-narrative` writes the narrative before your review.

> Set up a scheduled task for every Monday at 7am: run /metrics-narrative for the prior week, write the narrative and charts to Product/metrics/\<week>, and flag anything that moved more than 10% week over week.

> **Scheduled task:** Active
>
> Weekly metrics narrative
>
> Runs `/metrics-narrative` against the prior week's data, isolates the driver, and writes the what-happened-and-why with charts to the week's folder.
>
> Every **Monday at 7:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/metrics-narrative` skill now carries your metric definitions, your segment order, and your narrative format. Share it so any PM can answer "why did this move" in your structure, and the weekly readout stays consistent no matter whose number it is.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/metrics-narrative`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your definitions and format baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Product Management plugin

**Your tools:** Amplitude Databricks Linear

**Your folder:** Product / metrics

The metric move is explained in writing with its driver and likely cause identified, plus the charts that support it — ready to act on rather than investigate.
