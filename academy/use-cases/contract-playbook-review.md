---
title: "Contract redlining"
source_url: https://academy.claude.com/use-cases/contract-playbook-review
description: "Clause-by-clause G/Y/R with redlines you can send back."
---

# Contract redlining

## Set up

### Try a plugin

The Commercial Legal plugin ships with `/review` and other commercial-contracting skills as a starting point, already structured to walk an agreement against your playbook, flag the deviations, and draft the redlines. It's one of twelve practice-area plugins for legal teams. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Commercial Legal](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fclaude-for-legal&plugin=commercial-legal):** Reviews vendor agreements, NDAs, and SaaS subscriptions against your sales-side or purchasing-side playbook, tracks renewals and cancel-by deadlines before they’re missed, routes escalations to the right approver, and translates reviews into summaries business stakeholders will actually read.

- **`/review`:** Review a vendor agreement, NDA, or SaaS subscription against your playbook.
- **`/escalation-flagger`:** Route a contract issue to the right approver per the escalation matrix in your practice profile, and draft the ask.
- **`/cold-start-interview`:** Run the cold-start interview to learn your commercial contracts practice and write your team practice profile.

*[The first 3 of 9 skills]*

> **First run**
>
> Commercial Legal comes from Anthropic's Legal marketplace, which has to be added once under **Browse Anthropic sources**. On a Team or Enterprise plan an admin does that from the organization's plugin settings (it then shows up for everyone); on an individual plan you can do it yourself. If **Add** doesn't take you straight to the plugin, that's usually the missing step. Once you've added Commercial Legal, run `/cold-start-interview` (a two-minute quick start on sensible defaults, or ten-plus minutes with your real documents) so the plugin learns your playbook; every other skill reads from that.

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Ironclad](https://claude.ai/desktop/directory/ironclad):** Pull the counterparty draft and your playbook from the Ironclad workflow; the clause table and redline write to your working folder.
- **[Microsoft 365](https://claude.ai/desktop/directory/microsoft-365):** Draft redlines as tracked changes in the Word file and save to SharePoint.
- **[iManage](https://claude.ai/desktop/directory/imanage):** Read the incoming draft, prior redlines, and your precedent library from the matter workspace.
- **[NetDocuments](https://claude.ai/desktop/directory/netdocuments):** Read the incoming draft and your playbook from the matter workspace; the clause table writes to your working folder.

### Set the working folder

Put the incoming MSA and your contract playbook in one folder on your machine, then in the Claude desktop app choose [**Add folder**](../tutorials/navigating-the-claude-desktop-app.md#folders) and select it. [Save it as a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) so your playbook, instructions, and memory stay attached and you don't re-upload them for the next contract — Claude reads from the folder and writes the clause table and redlined draft back to it.

> **Just want to try it once first?** Skip the project — choose **Add folder** for a one-off folder and jump to the prompt below.

- Contracts / Halyard-MSA
- Halyard-MSA-v3-counterparty.docx Apr 24, 2026 182 KB
- contract-playbook-2026.pdf Jan 6, 2026 412 KB

In Cowork’s chat bar: Contracts / Halyard-MSA

## The prompt

### Copy this into Claude

> Review this MSA clause by clause against our contract playbook. For each clause, mark it green, yellow, or red against our standard, explain why in one or two sentences, and where it's yellow or red draft the redline and the rationale for opposing counsel.

### Why this works

- *Prompt:* **Compare against your own baseline.** G/Y/R means deviation from your playbook, not a textbook.
- *Prompt:* **Ask for the fix and the reasoning.** Paste-ready language plus rationale that holds up with counsel.
- *Prompt:* **Save the detail for the problems.** One line for standard clauses; detail goes where the risk is.
- *Source:* **Write results back to the same folder.** Review and redline write back next to the original.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your red-flag list and your fallback positions, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /playbook-review.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Share it as an artifact

A review memo is stale the moment opposing counsel sends v4. Ask Claude to publish the clause table as an artifact and the deal team has one link — re-run the skill or schedule it to refresh.

> Publish that clause table as an artifact for the deal team. Re-run it against whatever the latest counterparty draft is in this folder, and keep a short "what changed since last turn" note at the top.

### Run it on every new contract

Paper arrives, the first-pass review should already be waiting. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and set `/playbook-review` to run every weekday morning, checking an intake folder where you put new contracts.

> Set up a scheduled task for weekdays at 9am: check Contracts/Intake for new files and run /playbook-review on each one, writing the clause table and redlined draft to a subfolder named for the counterparty.

> **Scheduled task:** Active
>
> First-pass contract review
>
> Each weekday at 9am, checks Contracts/Intake for new files, runs `/playbook-review` on each one, and writes the clause table and redlined draft to a counterparty subfolder.
>
> Every **weekday at 9 am — checks Contracts/Intake for new files**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/playbook-review` skill now carries your playbook, your red-flag list, and your fallback positions. Share it so every reviewer on the team scores paper the same way, and the business sees a consistent first pass no matter who picks it up.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/playbook-review`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your playbook and positions baked in, so they don't have to build it again; each teammate who uses the plugin still runs `/cold-start-interview` the first time, pointed at the same playbook, because the plugin keeps its setup per person.

## What changes for the contracts queue

Each contract is checked against your playbook with a redline and rationale on every clause that departs from your standard. Your review starts at the flagged terms instead of page one.

You did this for one MSA. The same approach works for NDAs, DPAs, and vendor agreements — each one becomes a skill your team runs the same way.

### Finish it where the file lives

**[Claude for Word](../../product/claude-for-microsoft-365.md):** Draft the redline as tracked changes
