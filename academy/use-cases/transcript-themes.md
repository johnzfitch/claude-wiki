---
title: "Transcript theme extractor"
source_url: https://academy.claude.com/use-cases/transcript-themes
description: "The themes across your calls, counted and quoted."
---

# Transcript theme extractor

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Salesforce](https://claude.ai/desktop/directory/salesforce-headless-360):** Read call notes logged to the opportunity so the themes tie back to accounts.
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the transcript exports, any prior themes brief, your theme taxonomy if you have one) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads every transcript in place and writes the themes brief back to the same folder. If you run this every quarter, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your taxonomy, instructions, and memory stay attached.

- Calls / 2026-Q1
- northwind-2026-01-14.txt Jan 14, 2026 42 KB
- acme-2026-02-03.txt Feb 3, 2026 38 KB
- globex-2026-03-11.txt Mar 11, 2026 51 KB
- themes-taxonomy.docx Jan 6, 2026 18 KB

In Cowork’s chat bar: Calls / 2026-Q1

## The prompt

### Copy this into Claude

> Read every transcript in this folder and cluster what customers are saying into themes. For each theme give me the count, the best one-line quote, and which accounts said it. Write the one-page themes brief to the folder for product and marketing.

### Why this works

- *Prompt:* **Ask for the evidence behind each finding.** "Count, best one-line quote, which accounts" turns each theme into evidence, so product and marketing can size it and hear it in the customer's words.
- *Prompt:* **Name the audience.** "Share with product and marketing" tells Claude to write a brief, not a spreadsheet, and to lead with what those teams act on rather than a raw cluster dump.
- *Prompt:* **Set a length limit.** Asking for a one-page brief forces ranking by frequency, so the long tail of one-off mentions doesn't bury the three themes that matter.
- *Source:* **Keep source and output in one folder.** Every transcript sits in the working folder, so Claude reads the full quarter in one pass and writes the brief back next to the source files for traceability.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your segment splits and your brief format, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /call-themes.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it as the quarter closes

Themes are most useful when they land before planning, not after. Give Claude access to the Calls folder that holds your quarter folders. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/call-themes` reads the quarter's folder and writes the brief once the new quarter folder appears.

> Set up a scheduled task for every Monday at 9am: if a new quarter folder exists under Calls and the previous quarter has no themes brief yet, run /call-themes on the previous quarter's folder and write the themes brief there. Include a section on what's new versus last quarter.

> **Scheduled task:** Active
>
> Quarterly call themes
>
> Runs `/call-themes` on the previous quarter's transcript folder and writes the one-page brief, with a section on what's new versus last quarter.
>
> Every **Monday at 9:00 AM**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/call-themes` skill now carries your taxonomy, your segment splits, and your brief format. Share it so anyone on the CS or sales team can run it on their own calls, and product hears the same theme names from every region.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/call-themes`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your taxonomy and format baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your tools:** Salesforce Google Drive

**Your folder:** Calls

What customers are saying across your calls is organized into themes, each counted, quoted, and attributed to accounts — a one-page brief ready to share instead of assemble by hand.
