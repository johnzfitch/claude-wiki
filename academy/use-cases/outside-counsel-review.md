---
title: "Outside counsel management"
source_url: https://academy.claude.com/use-cases/outside-counsel-review
description: "Off-pattern entries and budget drift surfaced before the partner call."
---

# Outside counsel management

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[iManage](https://claude.ai/desktop/directory/imanage):** Matter files, budgets, and invoice history so the variance check runs against the system of record.
- **[NetDocuments](https://claude.ai/desktop/directory/netdocuments):** Matter workspaces and billing detail so off-pattern entries are checked against your guidelines, not a sample.
- **[Microsoft 365](https://claude.ai/desktop/directory/microsoft-365):** The variance table lands as Excel and the talking points as Word, ready for the partner conversation.

### Set the working folder

Put your outside counsel billing guidelines and the matter budget tracker in one folder on your machine, then in the Claude desktop app choose [**Add folder**](../tutorials/navigating-the-claude-desktop-app.md#folders) and select it. [Save it as a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) so your guidelines, instructions, and memory stay attached for the next firm review — Claude reads from the folder and writes the variance table and talking points back to it.

> **Just want to try it once first?** Skip the project — choose **Add folder** for a one-off folder and jump to the prompt below.

- Legal-Ops / OC-Review-Q2
- outside-counsel-billing-guidelines.pdf Jan 6, 2026 312 KB
- matter-budgets-FY26.xlsx Apr 30, 2026 88 KB

In Cowork’s chat bar: Legal-Ops / OC-Review-Q2

## The prompt

### Copy this into Claude

> Pull the billing and matter data for this firm from the connected matter system. Flag entries that are off-pattern against our billing guidelines, list every matter drifting against its budget with the variance and driver, and draft the talking points for the relationship-partner conversation.

### Why this works

- *Prompt:* **Check against your guidelines, not a generic rule.** "Off-pattern against our billing guidelines" means the flag is your block-billing or staffing rule, not a textbook one.
- *Prompt:* **Ask for the variance and the driver.** A matter over budget is a number; why it's over is the conversation, so each row names the activity that pushed it.
- *Prompt:* **End with the deliverable.** "Draft the talking points" turns the analysis into the prep you'd write anyway, so the partner conversation starts from substance.
- *Source:* **Pull from the matter system directly.** The iManage or NetDocuments connector means the review covers every matter and invoice, not the ones that made it into a spreadsheet.

### Get a better draft

- *Practice:* **Add an example to match.** Drop a prior partner-review memo into the folder and Claude matches your structure and tone.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know which entries to verify against the invoice before you raise them.

## Make Claude work for you

Once the prompt is producing the review the way you want, tell Claude your variance thresholds and your talking-point format, then turn what you've done into your own skill. A few minutes of conversation and it runs with your guidelines and format from then on.

> Make what we've done in this task so far into a skill called /counsel-spend-review.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it before every partner review

The variance table and talking points should be waiting before the partner review, not built the night before. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/counsel-spend-review` runs monthly across every panel firm.

> Set up a scheduled task for the 1st of each month at 8am: run /counsel-spend-review for every firm on the panel and write the variance table and talking points to a subfolder named for the firm.

> **Scheduled task:** Active
>
> Outside counsel spend review
>
> Runs `/counsel-spend-review` for every panel firm and writes the variance table and talking points to a per-firm subfolder.
>
> Every **1st of each month at 8am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/counsel-spend-review` skill now carries your billing guidelines, your variance thresholds, and your talking-point format. Share it so legal ops and the in-house owners run every firm the same way, and the partner conversation starts from the same prep.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/counsel-spend-review`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your guidelines and thresholds baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your tools:** iManage NetDocuments Microsoft 365

**Your folder:** Legal-Ops / OC-Review-Q2

Off-pattern entries and matters drifting against budget surface monthly with the driver named, so the relationship-partner conversation runs on substance instead of a spreadsheet hunt.
