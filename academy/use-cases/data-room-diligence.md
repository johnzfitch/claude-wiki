---
title: "M&A diligence"
source_url: https://academy.claude.com/use-cases/data-room-diligence
description: "Material issues flagged and the diligence summary drafted, every line cited to the source document."
---

# M&A diligence

## Set up

### Try a plugin

The Corporate Legal plugin ships with `/diligence-issue-extraction`, `/tabular-review`, and other M&A skills as a starting point, already structured to walk a data room, pull the provisions that matter on a change of control, and cite every finding back to its source document. It's one of twelve practice-area plugins for legal teams. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Corporate Legal](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fclaude-for-legal&plugin=corporate-legal):** Runs M&A diligence at scale with cited tabular review, builds disclosure schedules and closing checklists, drafts board consents and minutes in house format, and tracks entity compliance deadlines across jurisdictions.

- **`/diligence-issue-extraction`:** Read VDR documents and extract issues per house categories and materiality thresholds, producing findings in house memo format.
- **`/tabular-review`:** Tabular review — one row per document, one column per data point, every cell cited to source.
- **`/material-contract-schedule`:** Build the material contracts disclosure schedule from diligence findings, applying the purchase agreement’s Material Contract definition and formatting per the agreement’s schedule format.
- **`/cold-start-interview`:** House cold-start interview (request list and prior memo), with a per-deal pass for deal-specific context.

*[The first 4 of 13 skills]*

> **First run**
>
> Corporate Legal comes from Anthropic's Legal marketplace, which has to be added once under **Browse Anthropic sources**. On a Team or Enterprise plan an admin does that from the organization's plugin settings (it then shows up for everyone); on an individual plan you can do it yourself. If **Add** doesn't take you straight to the plugin, that's usually the missing step. Once you've added Corporate Legal, run `/cold-start-interview` (a two-minute quick start on sensible defaults, or ten-plus minutes with your real documents) so the plugin learns your request list and materiality thresholds; every other skill reads from that.

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Box](https://claude.ai/desktop/directory/box):** Read the data room directly so diligence runs against the indexed document set, not a downloaded zip.
- **[Datasite](https://claude.ai/desktop/directory/datasite):** Read the deal room itself so every contract, consent, and schedule in the index is in scope.
- **[iManage](https://claude.ai/desktop/directory/imanage):** Write the document index, issues list, and diligence summary back to the matter workspace.
- **[Microsoft 365](https://claude.ai/desktop/directory/microsoft-365):** The document index lands as Excel and the diligence summary as Word, ready for the deal team.

### Set the working folder

Put the diligence request list and your summary template in one folder on your machine, then in the Claude desktop app choose [**Add folder**](../tutorials/navigating-the-claude-desktop-app.md#folders) and select it. [Save it as a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) so your request list, instructions, and memory stay attached as new documents land in the data room — Claude reads from the connected room and writes the index and summary back to the folder.

> **Just want to try it once first?** Skip the project — choose **Add folder** for a one-off folder and jump to the prompt below.

- Deals / Project-Silvern
- diligence-request-list.docx May 9, 2026 46 KB
- diligence-summary-template.docx Feb 3, 2026 52 KB

In Cowork’s chat bar: Deals / Project-Silvern

## The prompt

### Copy this into Claude

> Read every document in the connected data room. Categorize each by type, then for the material contracts extract counterparty, term, change-of-control, assignment, and consent provisions. Flag the material issues and draft the diligence summary with a citation back to the source document and section for every entry.

### Why this works

- *Prompt:* **Categorize first, then extract.** Sorting the room by document type means the extraction step runs only on the material contracts, so the issues list isn't buried in noise.
- *Prompt:* **Name the provisions that matter.** Change-of-control, assignment, and consent are the deal-triggering terms, so the index is actionable instead of exhaustive.
- *Prompt:* **Require a citation for every entry.** The deal team can click through to the source document and section to verify each finding before it goes into the summary.
- *Source:* **Read the room directly.** The Box or Datasite connector means the review is run against the live index, so late uploads aren't missed.

### Get a better draft

- *Practice:* **Add an example to match.** Drop a prior diligence summary you like into the folder and Claude matches your structure and headings.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know which entries to verify first.

## Make Claude work for you

Tell Claude your own rules for this task, such as your summary format and the provisions you flag on every deal, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /data-room-review.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Share it as an artifact

A diligence summary is stale the moment the seller uploads another folder. Ask Claude to publish the document index and issues list as an artifact and the deal team has one link.

> Publish the document index and material-issues list as an artifact for the deal team. Re-run it against the connected data room and keep a short "what's new since the last run" note at the top.

### Re-run it as the room fills

New documents land in the data room every day during diligence. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/data-room-review` re-runs each morning so the index and issues list stay current.

> Set up a scheduled task that runs daily at 7am during the diligence window: re-run /data-room-review against the connected data room, update the document index and issues list, and note what's new since yesterday at the top.

> **Scheduled task:** Active
>
> Data-room diligence refresh
>
> Runs `/data-room-review` against the connected data room, updates the document index and issues list, and notes what's new since the last run.
>
> Every **day at 7am during the diligence window**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/data-room-review` skill now carries your request list, your summary format, and the provisions you flag on every deal. Share it so the corporate team runs the room the same way, and the issues list reads consistently no matter who picks up a folder.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/data-room-review`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your request list and summary format baked in, so they don't have to build it again; each teammate who uses the plugin still runs `/cold-start-interview` the first time, pointed at the same request list and thresholds, because the plugin keeps its setup per person.

## Going forward

### Now set up in Claude

**Your plugins:** Corporate Legal plugin

**Your tools:** Box Datasite iManage

**Your folder:** Deals / Project-Silvern

The whole data room is read, categorized, and summarized with a citation on every line. Associate hours go to judgment on the material issues instead of page-turning, and the deal team works from one index they can refresh as the room fills.
