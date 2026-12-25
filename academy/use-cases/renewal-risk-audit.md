---
title: "Renewal risk audit"
source_url: https://academy.claude.com/use-cases/renewal-risk-audit
description: "Every account renewing this quarter, scored on usage, sentiment, and open commitments."
---

# Renewal risk audit

## 1. Set up

### Try a plugin

The Sales plugin ships with `/pipeline-review` and other account-health skills as a starting point, already structured to check your open pipeline stage by stage and flag at-risk deals. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Sales](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=sales):** Sales skills that work with the tools your team already uses, such as your CRM, email, calendar, chat, and call recorder, or with uploaded files. Prep calls, summarize and follow up, research accounts, review deals and pipeline, and write the forecast.

- **`/pipeline-review`:** Stage-by-stage pipeline health check: coverage, aging, conversion, and at-risk deals, from CRM opportunity data.
- **`/call-prep`:** Pre-call brief for an upcoming meeting: attendees, account history, prior call context from transcripts, open opportunity status, and suggested discovery questions.

*[The first 2 of 9 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Salesforce](https://claude.ai/desktop/directory/salesforce-headless-360):** Pull the renewal book, ARR, owner, and any logged exec commitments straight from CRM.

- **[Gong](https://claude.ai/desktop/directory/gong):** Read the last QBR and recent call sentiment for each account.

- **Zendesk (optional):** Factor open and recently escalated support tickets into the risk score.

  Custom connector

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (a CRM export of the renewal book, a product-usage CSV, last quarter's QBR notes) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the risk audit and the artifact link back to it. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from your renewal folder so your scoring rubric and the exec-commitment tracker stay attached.

- Renewals / FY26-Q3
- q3-renewal-book.csv Apr 27, 2026 48 KB
- usage-90d-by-account.csv Apr 27, 2026 112 KB
- exec-commitments-open.md Apr 20, 2026 4 KB

In Cowork’s chat bar: Renewals / FY26-Q3

## 2. The prompt

### Copy this into Claude

> Audit my Q3 renewal book. For every account renewing in the next 90 days, score renewal risk red/yellow/green based on product-usage trend, recent sentiment, and open exec commitments. Explain the signal that drove each score, and publish it as an artifact I can share with leadership.

### Why this works

- *Prompt:* **Name the inputs to weigh.** Usage trend, last sentiment, open commitments are the inputs that actually predict churn; saying so keeps the score explainable.
- *Prompt:* **Ask for the reason behind each score.** Asking for the reason behind each score so each red includes why it's at risk — something you can act on.
- *Prompt:* **Say how you'll share the output.** An artifact means leadership opens one link, not last Tuesday's spreadsheet.
- *Source:* **Pull from the authoritative source.** The renewal date, ARR, and owner come from Salesforce, so the audit and the forecast agree.

### Get a better draft

- *Practice:* **Add your scoring rubric.** Drop your team's red/yellow/green definitions in the project and the scores match how your forecast call already talks.
- *Practice:* **Ask for next actions.** Add "for every red, suggest the next action and who runs it" so the audit is also the save plan.

## 3. Make Claude work for you

Tell Claude your own rules for this task, such as your usage thresholds and your save plays, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /renewal-risk.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## 4. Make it repeatable

### Share it as an artifact

A spreadsheet is a snapshot. With the audit published as an artifact, leadership opens one link. Ask Claude to add filters for segment, owner, and risk.

> Add filters for segment, owner, and risk to that renewal-risk artifact for sales leadership.

### Run it on a schedule

Risk moves week to week. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/renewal-risk` rescores the book and refreshes the artifact before your Monday forecast call.

> Set up a scheduled task for every Monday at 7am: rerun /renewal-risk on the current 90-day book, refresh the artifact, and mark any account that moved to red since last week.

> **Scheduled task:** Active
>
> Weekly renewal risk audit
>
> Runs `/renewal-risk` to rescore the 90-day renewal book on usage, sentiment, and open commitments, refreshes the artifact, and marks new reds.
>
> Every **Mondays at 7:00 AM**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## 5. Share with your teammates

Your `/renewal-risk` skill now carries your usage thresholds and your save plays. Share it so every CSM and AE in the segment runs the same audit and the forecast call argues about action, not definitions.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/renewal-risk`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your instructions baked in, so they don't have to build it again.

## What changes for the renewal motion

Every account in your renewal window has a risk score, the signal behind it, and an owner, in one shared view. You work the at-risk list instead of building it.

You did this for one renewal cycle. The same approach covers expansion reviews, forecast risk, and QBR prep — each one a skill your team runs the same way every time.
