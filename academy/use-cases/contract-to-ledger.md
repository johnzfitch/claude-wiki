---
title: "Contract to ledger extraction"
source_url: https://academy.claude.com/use-cases/contract-to-ledger
description: "ASC 606 fields pulled from the contract, exceptions flagged before they hit the GL."
---

# Contract to ledger extraction

## Set up

### Try a plugin

The Finance plugin ships with `/journal-entry` and other accounting skills. `/journal-entry` prepares a journal entry with debits, credits, and supporting detail, which helps once a contract on your intake sheet is ready to book. If your admin manages plugins and the Finance plugin isn't available yet, skip this step. The prompt below works without it.

**[Finance](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=finance):** Streamline finance and accounting workflows, from journal entries and reconciliation to financial statements and variance analysis. Speed up audit prep, month-end close, and keeping your books clean.

- **`/journal-entry`:** Prepare journal entries with proper debits, credits, and supporting documentation for month-end close.

*[The first 1 of 5 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Ironclad](https://claude.ai/desktop/directory/ironclad):** Read executed contracts straight from the CLM, including amendments and order forms.
- **[NetSuite](https://claude.ai/desktop/directory/netsuite):** Populate the rev-rec schedule and check what's already been booked for the customer.
- **[Salesforce](https://claude.ai/desktop/directory/salesforce-headless-360) (optional):** Cross-check deal terms against what the opportunity record says was sold.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the executed PDFs, your rev-rec intake template, your accounting policy memo) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads each contract and writes the populated intake sheet and the exception list back to the folder. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from this folder so the policy, the field list, and the standard-deal patterns stay attached.

- Revenue / Intake
- Northwind-MSA-executed.pdf Aug 28, 2026 1.1 MB
- Helio-order-form-3.pdf Aug 29, 2026 340 KB
- revrec-intake-template.xlsx Jan 6, 2026 22 KB
- asc606-policy.md Nov 4, 2025 18 KB

In Cowork’s chat bar: Revenue / Intake

## The prompt

### Copy this into Claude

> Extract the ASC 606 fields (performance obligations, standalone selling price, contract term, billing schedule, variable consideration) from every executed contract into the rev-rec intake sheet, and flag any that don't match a standard pattern for my review before booking.

### Why this works

- *Prompt:* **List the exact fields you need.** Listing the exact ASC 606 inputs means the intake sheet comes back with the columns your policy uses, not generic contract metadata.
- *Prompt:* **Ask it to flag the exceptions.** Asking for exceptions keeps the accounting judgment with you; standard deals flow, the weird ones stop at your desk.
- *Prompt:* **Process the whole batch at once.** Claude works the whole batch in one pass, so the intake sheet covers the week, not one PDF at a time.
- *Source:* **Put your definitions in the folder.** "Standard pattern" means whatever your asc606-policy memo says it means.

### Get a better draft

- *Practice:* **Ask for the clause reference.** Add "cite the section number for each extracted field" so the audit trail is one click from the value.
- *Practice:* **Add a filled example sheet.** Drop a filled example in the folder and Claude matches your column order, naming, and dropdown values exactly.

## Make Claude work for you

Tell Claude your own rules for this task, such as your field list and your definition of a standard deal, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /contract-to-ledger.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it when contracts close

Signed contracts come in all week. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/contract-to-ledger` runs each weekday on the contracts you add to your Revenue / Intake folder.

> Set up a scheduled task for every weekday at 5pm: run /contract-to-ledger on any executed contract added to Revenue / Intake since the last run, append to the intake sheet, and draft the exception list for me to post to #revenue-ops.

> **Scheduled task:** Active
>
> Contract intake to rev-rec
>
> Each weekday at 5pm, runs `/contract-to-ledger` on any new executed contracts, appends to the intake sheet, and drafts the exception list for you to post to #revenue-ops.
>
> Every **Weekdays at 5:00pm**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/contract-to-ledger` skill now carries your field list, your policy memo, and your definition of a standard deal. Share it so every revenue accountant runs the same extraction and the exception queue is one list, not five inboxes.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/contract-to-ledger`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your instructions baked in, so they don't have to build it again.

## What changes for revenue accounting

Every contract's revenue-recognition fields are extracted into the intake sheet with non-standard terms flagged for review — you spend time on accounting judgment, not on reading and re-keying.

You did this for revenue recognition. The same approach covers lease abstraction, fixed-asset additions, and invoice coding — each one becomes a skill your team runs the same way.

### Finish it where the file lives

**[Claude for Excel](../../product/claude-for-microsoft-365.md):** Review and adjust the intake sheet in place
