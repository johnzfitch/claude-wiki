---
title: "Recap your ad performance"
source_url: https://academy.claude.com/use-cases/ad-performance-recap
description: "A performance summary, recommendation on what to improve, and a deck shared in Slack."
---

# Recap your ad performance

## Set up

### Try a plugin

The Marketing plugin ships with `/performance-report` as a starting point, already structured to report key metrics, trends, wins and misses, and prioritized recommendations. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Marketing](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=marketing):** Create content, plan campaigns, and analyze performance across marketing channels. Maintain brand voice consistency, track competitors, and report on what’s working.

- **`/performance-report`:** Build a marketing performance report with key metrics, trend analysis, wins and misses, and prioritized recommendations.
- **`/campaign-plan`:** Generate a full campaign brief with objectives, audience, messaging, channel strategy, content calendar, and success metrics.

*[The first 2 of 7 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[HubSpot](https://claude.ai/desktop/directory/hubspot):** Pull campaign performance and attribution so the recap ties spend to pipeline.
- **[BigQuery](https://claude.ai/desktop/directory/bigquery) (optional):** Query ad-platform and GA4 data from your warehouse instead of pulling exports.
- [Slack](https://claude.ai/desktop/directory/slack)
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the platform exports and last period's recap deck) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the analysis, recap deck, and artifact link back to it. If you'll report on this campaign every week, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so the data sources, instructions, and scheduled runs stay attached.

- Campaigns / Spring-Launch / performance
- google-ads-export.csv Apr 26, 2026 412 KB
- meta-ads-export.csv Apr 26, 2026 288 KB
- ga4-conversions.csv Apr 26, 2026 96 KB
- recap-deck-wk16.pptx Apr 19, 2026 1.4 MB

In Cowork’s chat bar: Campaigns / Spring-Launch / performance

## The prompt

### Copy this into Claude

> Analyze this campaign's ad performance and build the recap deck: what worked, what didn't, and what we change next time. Post a digest to the team Slack with the top three movers, and create a shared artifact I can refresh from the underlying data.

### Why this works

- *Prompt:* **Ask for what to do next, with the data behind it.** "What worked, what didn't, and what we change" means the analysis ends in a recommendation, not a table.
- *Prompt:* **Set a length limit.** "Top three movers" keeps the Slack post short enough that the team actually reads it.
- *Prompt:* **Ask for an output you can refresh.** A shared artifact gives stakeholders one link — no re-sending decks when data updates.
- *Source:* **Put the sources in one place.** Google, Meta, and GA4 exports sit in one working folder, so the analysis joins spend to conversion across platforms without you stitching CSVs.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask for options.** Add "draft three versions with different angles" and pick the one that works best.

## Make Claude work for you

Tell Claude your own rules for this task, such as your KPI definitions and your deck template, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /ad-recap.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on a schedule

The performance recap is due the same morning every week. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/ad-recap` reads the newest exports you've added to the folder, refreshes the artifact, rebuilds the deck, and drafts the digest for you to post.

> Set up a scheduled task for every Monday at 8am: run /ad-recap against the connected tools and the latest exports for this campaign, refresh the artifact, write the recap deck to the performance folder, and draft the top-three digest for #paid-media for me to post.

> **Scheduled task:** Active
>
> Weekly ad performance recap
>
> Runs `/ad-recap` against the connected tools and the latest exports, refreshes the artifact, writes the recap deck to the performance folder, and drafts the top-three digest for #paid-media for you to post.
>
> Every **Monday at 8am, weekly**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/ad-recap` skill now carries your KPI definitions and your deck template. Share it so every campaign owner reports the same way, and leadership reads one consistent recap no matter which program it came from.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/ad-recap`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your KPIs and templates baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Marketing plugin

**Your tools:** HubSpot Google Cloud BigQuery Slack Google Drive

**Your folder:** Campaigns / Spring-Launch / performance

`/ad-recap` gives you a consistent recap each period: ad performance across platforms, measured against your KPI definitions, with what worked and what to change ready to share.

You did this for one campaign. The same approach covers email performance, organic social, and landing-page conversion — each one becomes a skill your team runs the same way.
