---
title: "Account tracking"
source_url: https://academy.claude.com/use-cases/account-tracking
description: "Account health in green/yellow/red with this week's two moves."
---

# Account tracking

## 1. Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Salesforce](https://claude.ai/desktop/directory/salesforce-headless-360)

- **Zendesk:** Read open and recently solved tickets so the health call reflects what support is actually seeing.

  Custom connector

- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the usage export, the success plan, the latest NPS responses) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the health summary back to it. If you track this account ongoing, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your health criteria, instructions, and memory stay attached.

- Accounts / Northwind / health
- usage-export-aug.csv Aug 25, 2026 64 KB
- success-plan.docx Feb 3, 2026 38 KB
- nps-responses-q3.csv Aug 3, 2026 12 KB

In Cowork’s chat bar: Accounts / Northwind / health

## 2. The prompt

### Copy this into Claude

> From the usage data, open Zendesk tickets, NPS responses, and success plan for Northwind, write the account health summary to the account folder: call it red, yellow, or green with the reason in one or two sentences, then the two actions to take this week.

### Why this works

- *Prompt:* **Give a fixed set of answers.** "Red, yellow, or green" makes Claude commit to one status instead of hedging, and "with the reason" means the call is defensible when leadership asks.
- *Prompt:* **Say how many items you want.** "Two actions I should take this week" keeps the output to what you'll actually do before Friday, not a backlog of everything that could help.
- *Source:* **Name the sources to weigh together.** Naming usage, tickets, NPS, and the success plan together means health is weighed across product, support, sentiment, and goals, not just whichever dashboard you checked last.
- *Source:* **Include the goals to measure against.** The success plan and usage export sit in the working folder, so the health call is measured against the goals you actually agreed with the customer.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## 3. Make Claude work for you

Tell Claude your own rules for this task, such as your usage thresholds and your risk rules, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /account-health.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## 4. Make it repeatable

### Run it across your book every week

Health should be tracked, not checked when something breaks. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/account-health` writes a fresh summary for every account in your book each week.

> Set up a scheduled task for every Monday at 7am: run /account-health for each account in my book and write the summary to the matching health folder under Accounts. Put the red accounts first in one digest.

> **Scheduled task:** Active
>
> Weekly account health
>
> Runs `/account-health` for every account in your book and writes the summary to its health folder, with red accounts first in one digest for you to confirm.
>
> Every **Monday at 7:00 AM**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## 5. Share with your teammates

Your `/account-health` skill now carries your usage thresholds, your risk rules, and your summary format. Share it so every CSM scores health the same way, and the red/yellow/green means the same thing across the whole book.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/account-health`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your thresholds and format baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your tools:** Salesforce Zendesk Google Drive

**Your folder:** Accounts

Every account in your book has a current health summary — scored the same way, written to its folder, with the next actions already named.
