---
title: "Call prep"
source_url: https://academy.claude.com/use-cases/call-prep-sheet
description: "Where the deal is and what to ask on this call."
---

# Call prep

## Set up

### Try a plugin

The Sales plugin ships with `/call-prep` and other deal-cycle skills as a starting point, already structured to read the opp and the transcripts and write a sheet you can scan a minute before the call. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Sales](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=sales):** Sales skills that work with the tools your team already uses, such as your CRM, email, calendar, chat, and call recorder, or with uploaded files. Prep calls, summarize and follow up, research accounts, review deals and pipeline, and write the forecast.

- **`/call-prep`:** Pre-call brief for an upcoming meeting: attendees, account history, prior call context from transcripts, open opportunity status, and suggested discovery questions.
- **`/account-research`:** Research a target company and optionally a specific contact: company overview, recent news, likely priorities, and fit against your ICP.

*[The first 2 of 9 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Salesforce](https://claude.ai/desktop/directory/salesforce-headless-360)
- **[Apollo](https://claude.ai/desktop/directory/apollo) (optional):** Surface recent intent signals and contact changes so the prep sheet is current.
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the mutual action plan, your own notes, the proposal) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the prep sheet back to it. If you prep calls regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your account context, instructions, and memory stay attached.

- Accounts / Northwind / calls
- Northwind - mutual action plan.xlsx Apr 14, 2026 22 KB
- call-notes-apr10.docx Apr 10, 2026 11 KB
- proposal-v2.pdf Apr 8, 2026 410 KB

In Cowork’s chat bar: Accounts / Northwind / calls

## The prompt

### Copy this into Claude

> I'm meeting Northwind tomorrow. From the Salesforce record, the last three Gong transcripts, and the mutual action plan, write the prep sheet: where the deal is, what they care about, the two or three asks I should make on this call, and the likely objections with our response.

### Why this works

- *Prompt:* **Ask for what to do on the call.** "Two or three asks I should make" turns the sheet from a recap into a plan, so you walk in knowing what you need to land before the call ends.
- *Prompt:* **Pair objections with responses.** "With our response" means each likely pushback comes with the line you'll use, drawn from what's already worked on the transcripts.
- *Source:* **Give enough history to spot patterns.** Naming the last three Gong calls gives Claude enough history to spot what the buyer keeps returning to, which is where "what they care about" comes from.
- *Source:* **Include the documents you maintain.** The mutual action plan and your own notes sit in the working folder, so deal status is read from the document you actually maintain, not just the CRM stage field.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your discovery framework and your objection playbook, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /call-prep-sheet.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it before every external call

Prep should be waiting before the meeting reminder fires. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/call-prep-sheet` builds a sheet for every external call on your calendar each morning.

> Set up a scheduled task for every weekday at 7:30am: run /call-prep-sheet for each external meeting on today's calendar and write each sheet to the matching account's calls folder under Accounts.

> **Scheduled task:** Active
>
> Morning call prep
>
> Runs `/call-prep-sheet` for each external meeting on today's calendar and writes the sheet to the account's calls folder.
>
> Every **weekday at 7:30 AM**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/call-prep-sheet` skill now carries your discovery framework, your objection playbook, and your sheet format. Share it so every rep walks into calls with the same prep, and managers can read any sheet the same way.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/call-prep-sheet`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your framework and playbook baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Sales plugin

**Your tools:** Salesforce Apollo Google Drive

**Your folder:** Accounts

Every call gets a one-page prep sheet built from current deal data, with the asks to make and the likely objections already answered.
