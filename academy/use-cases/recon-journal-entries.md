---
title: "Reconcile and draft the journal entries"
source_url: https://academy.claude.com/use-cases/recon-journal-entries
description: "Intercompany breaks sorted, JEs drafted with memo and support."
---

# Reconcile and draft the journal entries

## Set up

### Try a plugin

The Finance plugin ships with `/journal-entry`, `/reconciliation`, and other close-week skills as a starting point. It already knows how to reconcile accounts and structure a JE. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Finance](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=finance):** Streamline finance and accounting workflows, from journal entries and reconciliation to financial statements and variance analysis. Speed up audit prep, month-end close, and keeping your books clean.

- **`/journal-entry`:** Prepare journal entries with proper debits, credits, and supporting documentation for month-end close.
- **`/reconciliation`:** Reconcile accounts by comparing GL balances to subledgers, bank statements, or third-party data.

*[The first 2 of 5 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[NetSuite](https://claude.ai/desktop/directory/netsuite):** Pull GL detail and intercompany subledgers directly from the system of record.
- **[Microsoft 365](https://claude.ai/desktop/directory/microsoft-365):** Read workbooks from SharePoint or OneDrive.
- **[Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional):** Read the FX rate sheet and prior-period recon from the shared close folder.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (both entity exports, the FX rate sheet, and your JE template) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the recon workbook and JE draft back to it. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from your intercompany folder so the FX policy, materiality threshold, and JE template stay attached every close.

- FY26-Close / Intercompany / March
- subledger-US-mar.xlsx Apr 2, 2026 312 KB
- subledger-EMEA-mar.xlsx Apr 2, 2026 288 KB
- fx-rates-mar-2026.xlsx Mar 31, 2026 9 KB
- JE-template.xlsx Jan 8, 2026 14 KB

In Cowork’s chat bar: FY26-Close / Intercompany / March

## The prompt

### Copy this into Claude

> Reconcile the March intercompany balances across both subledgers. Normalize FX to USD at the month-end rate, fuzzy-match by amount and reference, and sort the differences into timing, rounding, and true breaks. For every true break, draft the journal entry with Dr/Cr, memo, and support reference, and write the recon workbook to this folder.

### Why this works

- *Prompt:* **Give it your own categories.** "Timing, rounding, true breaks" is your classification, stated once, so the workbook comes back already sorted your way.
- *Prompt:* **Specify the matching method.** References never line up perfectly across entities; asking for fuzzy match catches the near-misses a VLOOKUP drops.
- *Prompt:* **Name every part of the output.** Dr/Cr, memo, and support reference means the output is one review away from posting.
- *Source:* **Supply the reference data yourself.** Claude reads the month-end rate from the file you trust, not a number it looked up.

### Get a better draft

- *Practice:* **Add last month's recon.** Drop the prior workbook in the folder and Claude matches your tab structure, column names, and tie-out cells.
- *Practice:* **Set the rounding threshold.** Add "treat anything under $25 as rounding" so you're not clearing pennies by hand.

## Make Claude work for you

Tell Claude your own rules for this task, such as your match logic and your FX policy, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /intercompany-recon.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on a schedule

Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/intercompany-recon` runs against the newest exports automatically.

> Set up a scheduled task for every Monday at 9am: if new subledger exports are in FY26-Close/Intercompany, run /intercompany-recon against them and write the recon workbook and JE draft to that folder.

> **Scheduled task:** Active
>
> Intercompany recon and JE draft
>
> Runs `/intercompany-recon` against the newest subledger exports, sorts breaks, and writes the JE draft to the close folder.
>
> Every **Monday at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/intercompany-recon` skill now carries your match logic and your FX policy. Share it so every entity controller runs the same recon, same buckets, same memo format.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/intercompany-recon`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your instructions baked in, so they don't have to build it again.

## What changes for close week

Intercompany reconciles across both ledgers with each difference classified and a journal entry drafted for each true break — ready to review and post instead of match line by line.

You did this for intercompany. The same approach covers bank reconciliations, accrual entries, and prepaid schedules — each one a skill your team runs the same way every close.

### Finish it where the file lives

**[Claude for Excel](../../product/claude-for-microsoft-365.md):** Review the breaks and reconcile in the workbook
