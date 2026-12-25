---
title: "Variance to exec slides"
source_url: https://academy.claude.com/use-cases/variance-exec-slides
description: "Three board-ready slides built from the variance workbook."
---

# Variance to exec slides

## Set up

### Try a plugin

The Finance plugin ships with `/financial-statements` and other close-week skills as a starting point. `/financial-statements` compares actuals to budget and flags material variances, which helps you pick the top movers for the drivers page. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Finance](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=finance):** Streamline finance and accounting workflows, from journal entries and reconciliation to financial statements and variance analysis. Speed up audit prep, month-end close, and keeping your books clean.

- **`/financial-statements`:** Generate financial statements (income statement, balance sheet, cash flow) with period-over-period comparison and variance analysis.
- **`/variance-analysis`:** Decompose financial variances into drivers with narrative explanations and waterfall analysis.

*[The first 2 of 5 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Microsoft 365](https://claude.ai/desktop/directory/microsoft-365):** Read the variance workbook from SharePoint or OneDrive.
- **[Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp):** Pull last quarter's deck and the brand template from the shared FP&A folder.
- **[NetSuite](https://claude.ai/desktop/directory/netsuite) (optional):** Pull the actuals straight from the GL when there's no workbook yet.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the variance workbook, last quarter's deck, the list of known one-timers) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the .pptx back to it. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from your board-prep folder so the materiality threshold, the slide template, and the CFO's preferred phrasing stay attached.

- FY26-Close / Board-prep / March
- variance-mar-2026.xlsx Apr 4, 2026 96 KB
- Q4-board-finance.pptx Jan 14, 2026 2.1 MB
- known-one-timers.md Apr 3, 2026 2 KB

In Cowork’s chat bar: FY26-Close / Board-prep / March

## The prompt

### Copy this into Claude

> Build the three exec slides from the March variance workbook: a headline page with result vs plan, a drivers page with top movers above our materiality threshold and the known one-timers called out, and an outlook page with what carries into Q2. Match last quarter's deck layout and write the .pptx to the close folder.

### Why this works

- *Prompt:* **Name each part of the output.** Headline / drivers / outlook is the structure the CFO expects; saying it out loud means no fourth slide of filler.
- *Prompt:* **Anticipate the audience's first question.** Separating non-recurring items on the drivers page is the question leadership always asks first.
- *Prompt:* **Point to last quarter's deck as the example.** The template is the example, not a description of one.
- *Source:* **Store recurring values in project instructions.** Materiality lives in the project instructions, so "above our threshold" means your number, every month.

### Get a better draft

- *Practice:* **Specify the chart type.** "Use a waterfall on the drivers page" gets you the chart type that survived last board review.
- *Practice:* **Ask for the speaker notes.** Add "put the supporting detail in the notes pane, not on the slide" so the page stays clean and the backup is one click away.

## Make Claude work for you

Tell Claude your own rules for this task, such as your materiality threshold and your CFO's preferred framing, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /variance-slides.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on a schedule

A new variance workbook arrives after every month-end close. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/variance-slides` builds the three pages from whatever variance workbook is newest.

> Set up a scheduled task for every Monday at 9am: if a new variance workbook is in FY26-Close/Board-prep, run /variance-slides on it and write the .pptx to that folder.

> **Scheduled task:** Active
>
> Exec variance slides
>
> Runs `/variance-slides` to build the headline / drivers / outlook .pptx from the newest variance workbook and writes it to the board-prep folder.
>
> Every **Monday at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/variance-slides` skill now carries your three-slide structure, your materiality line, and your CFO's preferred framing. Share it so every business unit's pages arrive looking like one deck, not five.

> **Share the skill**
>
> In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/variance-slides`, select **Share**, and pick your teammates or a group. They get the skill with your instructions baked in, so they don't have to build it again.
>
> Sharing with teammates requires a Team or Enterprise plan, where it's on by default, except in HIPAA-ready organizations, where it starts off. Sharing with a group is Enterprise only, and an organization Owner turns it on.

## What changes for board prep

The exec slides are generated from your variance workbook in your own template, with the numbers charted and the commentary written — ready to review instead of build.

You did this for one variance period. The same approach covers the cash bridge, the forecast update, and the monthly operating review — each one becomes a skill your team runs the same way.

### Finish it where the file lives

**[Claude for PowerPoint](../../product/claude-for-microsoft-365.md):** Polish the three pages in place

**[Claude for Excel](../../product/claude-for-microsoft-365.md):** Edit the underlying workbook
