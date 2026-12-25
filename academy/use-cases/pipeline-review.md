---
title: "Pipeline reviews"
source_url: https://academy.claude.com/use-cases/pipeline-review
description: "At-risk deals flagged, with the why."
---

# Pipeline reviews

## 1. Set up

### Try a plugin

The Sales plugin ships with `/pipeline-review` and other forecast-hygiene skills as a starting point, already structured to check your pipeline stage by stage and call out at-risk deals. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Sales](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=sales):** Sales skills that work with the tools your team already uses, such as your CRM, email, calendar, chat, and call recorder, or with uploaded files. Prep calls, summarize and follow up, research accounts, review deals and pipeline, and write the forecast.

- **`/pipeline-review`:** Stage-by-stage pipeline health check: coverage, aging, conversion, and at-risk deals, from CRM opportunity data.
- **`/call-prep`:** Pre-call brief for an upcoming meeting: attendees, account history, prior call context from transcripts, open opportunity status, and suggested discovery questions.

*[The first 2 of 9 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Salesforce](https://claude.ai/desktop/directory/salesforce-headless-360)
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (this week's pipeline export, last week's review doc, your stage definitions) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the scored sheet and review doc back to it. If you run pipeline weekly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your stage criteria, instructions, and memory stay attached.

- Pipeline
- pipeline-export-W36.xlsx Aug 28, 2026 88 KB
- review-doc-W35.docx Aug 21, 2026 31 KB
- stage-exit-criteria.pdf Jan 6, 2026 52 KB

In Cowork’s chat bar: Pipeline

## 2. The prompt

### Copy this into Claude

> Score each open opp in this week's pipeline on stage hygiene, whether there's a real next step, and how long it's sat in stage. Flag the at-risk deals and say why in one line each, then write the manager-ready review doc for our Monday pipeline meeting.

### Why this works

- *Prompt:* **Spell out your scoring criteria.** "Hygiene, real next step, age in stage" gives Claude the rubric your manager uses, so the score means something in the meeting instead of being a generic health number.
- *Prompt:* **Set a length limit per item.** "Say why in one line each" keeps the at-risk section scannable, so the meeting time goes to the deals that need it rather than reading paragraphs.
- *Prompt:* **Ask for the write-up alongside the data.** "Manager-ready review doc" tells Claude to write the narrative around the scores, the part you'd otherwise type up Sunday night.
- *Source:* **Put your reference docs in the folder.** Your stage exit criteria and last week's review doc sit in the working folder, so hygiene is scored against your definitions and the doc follows the format your manager already expects.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## 3. Make Claude work for you

Tell Claude your own rules for this task, such as your at-risk thresholds and your review doc format, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /pipeline-score.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## 4. Make it repeatable

### Run it before the Monday meeting

The review should be waiting before the meeting, not built during it. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/pipeline-score` scores the pipeline and writes the doc every Monday morning.

> Set up a scheduled task for every Monday at 8am: run /pipeline-score against the current Salesforce pipeline and write the scored sheet and review doc to a new folder under Pipeline named for the week.

> **Scheduled task:** Active
>
> Monday pipeline review
>
> Runs `/pipeline-score` against the current Salesforce pipeline and writes the scored sheet and review doc to a weekly folder.
>
> Every **Monday at 8:00 AM**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## 5. Share with your teammates

Your `/pipeline-score` skill now carries your stage criteria, your at-risk thresholds, and your review doc format. Share it so every rep scores their own pipeline the same way, and the team meeting reads from one consistent doc per rep.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/pipeline-score`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your criteria and format baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Sales plugin

**Your tools:** Salesforce Google Drive

**Your folder:** Pipeline

Every deal is scored against your own criteria with the at-risk ones explained, so review time goes to decisions instead of preparation.

You did this for pipeline review. The same approach covers forecast roll-ups, renewal-risk checks, and account health — each one becomes a skill your team runs the same way.
