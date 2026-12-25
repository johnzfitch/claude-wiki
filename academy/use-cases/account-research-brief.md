---
title: "Account research"
source_url: https://academy.claude.com/use-cases/account-research-brief
description: "A one-page brief on what changed and where you fit."
---

# Account research

## Set up

### Try a plugin

The Sales plugin ships with `/account-research` and other prospecting skills as a starting point, already structured to pull CRM records and public signals into a research brief. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Sales](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=sales):** Sales skills that work with the tools your team already uses, such as your CRM, email, calendar, chat, and call recorder, or with uploaded files. Prep calls, summarize and follow up, research accounts, review deals and pipeline, and write the forecast.

- **`/account-research`:** Research a target company and optionally a specific contact: company overview, recent news, likely priorities, and fit against your ICP.
- **`/call-prep`:** Pre-call brief for an upcoming meeting: attendees, account history, prior call context from transcripts, open opportunity status, and suggested discovery questions.

*[The first 2 of 9 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Salesforce](https://claude.ai/desktop/directory/salesforce-headless-360)
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)
- **[Apollo](https://claude.ai/desktop/directory/apollo) (optional):** Pull firmographics, contacts, and recent signals so the brief opens with who is in the room.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your last call notes, the saved 10-K, any internal account docs) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the finished brief back to it. If you research accounts regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your notes, instructions, and memory stay attached.

- Accounts / Northwind
- last-call-notes.docx Mar 12, 2026 14 KB
- northwind-10K-FY25.pdf Feb 18, 2026 3.1 MB
- account-plan.docx Jan 9, 2026 42 KB

In Cowork’s chat bar: Accounts / Northwind

## The prompt

### Copy this into Claude

> Build a one-page account brief on Northwind. Pull from Salesforce, recent news, the 10-K, their exec LinkedIn posts, and our last call notes. Cover what they do, what's changed in the last quarter, where we fit, and three openers for the first call. Save it to the account folder.

### Why this works

- *Prompt:* **List the sections you want.** "What they do, what's changed, where we fit, three openers" gives Claude the page structure up front, so the brief reads like yours instead of a generic company profile.
- *Prompt:* **Set a time window.** "In the last quarter" forces the research toward recent filings, hires, and news, so the openers tie to a live trigger rather than evergreen facts.
- *Source:* **Combine internal and public sources.** Naming Salesforce alongside the 10-K and LinkedIn means the brief opens with where you left off, then layers public signals on top, not the other way around.
- *Source:* **Put your files in the working folder.** Your last call notes and the saved 10-K sit in the working folder, so Claude reads them in place and writes the brief back next to them.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your ICP and your opener style, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /account-brief.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it before every prospecting block

The brief should be waiting before you open the account, not built while the prospect is on hold. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/account-brief` works through your target list ahead of each prospecting block.

> Set up a scheduled task for every Monday at 7am: run /account-brief on the next five accounts in my target list in Salesforce and write each brief to the matching folder under Accounts.

> **Scheduled task:** Active
>
> Weekly account briefs
>
> Runs `/account-brief` on the next five accounts in the target list and writes each brief to its account folder.
>
> Every **Monday at 7:00 AM**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/account-brief` skill now carries your ICP, your section order, and your opener style. Share it so every rep on the team researches accounts the same way, and managers see a consistent brief no matter who built it.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/account-brief`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your format and opener style baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Sales plugin

**Your tools:** Salesforce Google Drive Apollo

**Your folder:** Accounts

You have a current one-page brief for each account that combines your own history with recent public changes and where you fit. Prep is reading a page, not assembling one.
