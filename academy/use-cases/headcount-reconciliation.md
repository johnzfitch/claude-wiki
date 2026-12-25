---
title: "Reconcile headcount"
source_url: https://academy.claude.com/use-cases/headcount-reconciliation
description: "HRIS, the budget, and the GL agreeing on who's on the books."
---

# Reconcile headcount

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Gusto](https://claude.ai/desktop/directory/gusto):** Pull the active roster by cost center, employment type, and start date.
- **[NetSuite](https://claude.ai/desktop/directory/netsuite):** Read payroll postings to the GL by cost center for the period.
- **[Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional):** Read the approved headcount plan from the FP&A planning folder.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the Workday export, the headcount plan, the payroll register) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the reconciliation back to it. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from your headcount folder so the cost-center map and FTE-vs-contractor rules stay attached every month.

- FY26-Close / Headcount / March
- workday-roster-2026-03-31.xlsx Apr 1, 2026 410 KB
- FY26-headcount-plan-v4.xlsx Feb 11, 2026 88 KB
- payroll-register-mar.xlsx Apr 2, 2026 620 KB
- cost-center-map.csv Jan 5, 2026 6 KB

In Cowork’s chat bar: FY26-Close / Headcount / March

## The prompt

### Copy this into Claude

> Reconcile March headcount across the Workday roster, the FY26 plan, and payroll in the GL. Match by cost center and employee ID, list every difference (unplanned hires, budgeted heads still open, roster entries with no payroll, contractors miscoded as FTE), and write the reconciliation by cost center to the close folder.

### Why this works

- *Prompt:* **Say how to match the records.** Naming HRIS, plan, and GL with "by cost center and employee ID" tells Claude exactly how the three tables join.
- *Prompt:* **List the categories you want.** Hired-not-planned, open reqs, ghost roster, miscoded contractors are the four answers your business partners need; the recon comes back already tagged.
- *Prompt:* **Organize output for the reader.** The output rolls up the way budget owners are accountable, so it's ready to forward.
- *Source:* **Put reference files in the folder.** Your cost-center crosswalk handles the cases where HRIS and the GL use different codes.

### Get a better draft

- *Practice:* **Ask for cost impact.** "Show the loaded-cost impact of each break" turns a count into a number leadership reacts to.
- *Practice:* **Ask what changed.** Add "compare to last month's recon and highlight new breaks" so you're chasing only what moved.

## Make Claude work for you

Tell Claude your own rules for this task, such as your break categories and your loaded-cost assumptions, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /headcount-recon.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on a schedule

Headcount ties on the same day every close. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/headcount-recon` runs against the newest roster and payroll automatically.

> Set up a scheduled task for every Monday at 9am: if a new Workday export is in FY26-Close/Headcount, run /headcount-recon on that export, the FY26 plan, and the payroll register, and write the by-cost-center recon there.

> **Scheduled task:** Active
>
> Headcount reconciliation
>
> Runs `/headcount-recon` to tie the Workday roster, the FY26 plan, and the payroll register by cost center and writes the categorized break list to the close folder.
>
> Every **Monday at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/headcount-recon` skill now carries your cost-center map, your break categories, and your loaded-cost assumptions. Share it so HR, FP&A, and Accounting all reconcile from the same definition of a head.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/headcount-recon`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your instructions baked in, so they don't have to build it again.

## What changes for the headcount review

Headcount reconciles across systems with each difference categorized, costed, and assigned an owner — ready to resolve instead of investigate.

You did this for one period. The same approach covers payroll-to-GL, contractor counts, and the budget-vs-actual headcount view — each one becomes a skill your team runs the same way.

### Finish it where the file lives

**[Claude for Excel](../../product/claude-for-microsoft-365.md):** Pivot the differences by department in place
