---
title: "Explain a variance"
source_url: https://academy.claude.com/use-cases/explain-a-variance
description: "The variance narrative, written from the actuals."
---

# Explain a variance

## Set up

### Try a plugin

The Finance plugin ships with `/variance-analysis` and other finance skills as a starting point. `/variance-analysis` already knows how to compare periods and structure commentary. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Finance](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=finance):** Streamline finance and accounting workflows, from journal entries and reconciliation to financial statements and variance analysis. Speed up audit prep, month-end close, and keeping your books clean.

- **`/variance-analysis`:** Decompose financial variances into drivers with narrative explanations and waterfall analysis.
- **`/financial-statements`:** Generate financial statements (income statement, balance sheet, cash flow) with period-over-period comparison and variance analysis.

*[The first 2 of 5 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[NetSuite](https://claude.ai/desktop/directory/netsuite):** Pull GL detail, AP aging, and trial balances directly from the system of record.
- **[Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp):** Read and write spreadsheets, generate slides, and pull supporting docs from Drive.
- **[Microsoft 365](https://claude.ai/desktop/directory/microsoft-365):** Read workbooks from SharePoint or OneDrive.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (actuals, prior period, budget, chart of accounts) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the narrative back to it. If you'll run this every close, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so instructions, memory, and scheduled runs stay attached to it.

- FY26-Close
- actuals-mar-2026.xlsx Apr 2, 2026 84 KB
- actuals-feb-2026.xlsx Mar 3, 2026 81 KB
- budget-FY26.xlsx Jan 8, 2026 42 KB
- chart-of-accounts.pdf Dec 12, 2025 118 KB

In Cowork’s chat bar: FY26-Close

## The prompt

### Copy this into Claude

> Draft this month's variance commentary for the monthly review. Compare actuals to last month and to budget, and for every line that moved more than 10% or $50K explain what moved and why, in plain English for a leadership audience. Write it to the close folder.

### Why this works

- *Prompt:* **Set the threshold.** "10% or $50K" is your materiality line, so the narrative covers what matters and skips the rest.
- *Prompt:* **Name the audience.** "For leadership" tells Claude who's reading, so the same numbers are written with less line-level detail and more interpretation than the audit version would.
- *Source:* **Say where the output goes.** Name a specific file and Claude edits it; otherwise it creates the draft in your working folder for you to audit.

### Get a better draft

- *Practice:* **Add an example to match.** Drop last quarter's commentary in the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag any line where the driver isn't clear from the data" so you know exactly where to dig before the review.

## Make Claude work for you

Tell Claude your own rules for this task, such as your materiality threshold and your commentary format, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /variance-narrative.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Share it as an artifact

A document is a snapshot. Ask Claude to publish the same view as an artifact that reads the actuals through a connector, and it becomes a link the CFO can open any time to see the latest numbers. Everyone who opens it connects their own account.

> Publish that variance analysis as an artifact for leadership. Have it read the actuals through a connector so it shows the latest numbers each time it opens.

### Run it on a schedule

Variance commentary is due every close. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/variance-narrative` runs against the latest actuals automatically.

> Set up a scheduled task for every Monday at 9am: if a new actuals file is in FY26-Close, run /variance-narrative against it and write the draft to that folder.

> **Scheduled task:** Active
>
> Monthly variance commentary
>
> Runs `/variance-narrative` against the latest actuals in FY26-Close and writes the draft commentary to the same folder.
>
> Every **Monday at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/variance-narrative` skill now carries your team's standards. Share it so everyone on the close runs the same version, same threshold, same format, same voice.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/variance-narrative`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your instructions baked in, so they don't have to build it again.

## What changes for close week

Variance commentary is drafted from your actuals with every material line explained and consistently formatted — ready to review instead of write.

You did this for variance commentary. The same approach covers account reconciliations, accruals review, and cash flow commentary — each one becomes a skill your team runs the same way.

### Finish it where the file lives

**[Claude for Excel](../../product/claude-for-microsoft-365.md):** Edit the model in place

**[Claude for PowerPoint](../../product/claude-for-microsoft-365.md):** Polish the board pages
