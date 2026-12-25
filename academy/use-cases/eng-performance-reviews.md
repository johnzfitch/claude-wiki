---
title: "Draft your reports' performance reviews"
source_url: https://academy.claude.com/use-cases/eng-performance-reviews
description: "A grounded review draft with linked evidence, per report."
---

# Draft your reports' performance reviews

## Set up

### Try a plugin

The Human Resources plugin ships with `/performance-review` as a starting point, already structured to gather a report's work for the period and fill in its manager review template. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Human Resources](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=human-resources):** Streamline people operations — recruiting, onboarding, performance reviews, compensation analysis, and policy guidance. Maintain compliance and keep your team running smoothly.

- **`/performance-review`:** Structure a performance review with self-assessment, manager template, and calibration prep.
- **`/people-report`:** Generate headcount, attrition, diversity, or org health reports.

*[The first 2 of 9 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[GitHub](https://claude.ai/connect-github):** Pull each report's merged PRs, reviews given, and incidents responded to over the period.
- **[Slack](https://claude.ai/desktop/directory/slack):** Surface the threads where they led, unblocked a teammate, or drove a decision.
- **[Linear](https://claude.ai/desktop/directory/linear) (optional):** List the projects and epics they shipped and the cycle outcomes they owned.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your career framework, the review template, last cycle's reviews, your team roster) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads the framework from there and writes one draft per report back to it. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your framework and your writing voice stay attached.

- Reviews
- eng-career-framework.pdf Jan 12, 2026 220 KB
- review-template.md Jan 12, 2026 2 KB
- team-roster.md Apr 1, 2026 1 KB

In Cowork’s chat bar: Reviews

## The prompt

### Copy this into Claude

> I'm writing quarterly reviews for my reports. For each engineer in my team list, draft the review in our framework with evidence linked for every claim, drawing on their work this quarter and their last review's growth areas. Flag where I need to add my own judgment; do not write the rating.

### Why this works

- *Prompt:* **Require evidence for every claim.** The draft is defensible in calibration; nothing rests on vibes.
- *Prompt:* **Include prior context to show progress.** The review tracks progress, not just a snapshot of this quarter.
- *Prompt:* **Keep judgment calls yours.** Saying the rating is yours to make tells Claude where its job ends. The draft gathers and organizes the evidence, then stops.
- *Source:* **Give it your review framework.** Every draft maps to your levels and your competencies, not a generic ladder.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as which evidence sources to use and the tone you want, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /team-review-drafts.

Review the skill, take out anything about your direct reports (names, review details), and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it at the start of every cycle

The drafts should be ready before review season opens. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/team-review-drafts` builds the drafts once you add a folder for the new quarter.

> Set up a scheduled task for every Monday at 9am: if a new quarter folder exists under Reviews and has no drafts yet, run /team-review-drafts for everyone in team-roster.md and write each draft to Reviews/\<quarter>/\<name>.md.

> **Scheduled task:** Active
>
> Quarterly review drafts
>
> When a new quarter folder appears, runs `/team-review-drafts` for each report against GitHub, Linear, and Slack and writes evidence-linked drafts to the cycle folder.
>
> Every **Monday at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/team-review-drafts` skill now carries your career framework, your evidence sources, and your tone. Share it so every manager in the org drafts against the same framework, and calibration compares apples to apples.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/team-review-drafts`, select **Share**, and pick your peer managers. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your framework baked in, so they don't have to build it again.

## What changes for review season

Each report has a review draft with evidence linked for every claim and the places that need your judgment clearly marked. Your time goes to the assessment and the conversation, not to gathering what they shipped.

You did this for one review cycle. The same approach covers promotion packets, calibration prep, and peer-feedback summaries — each one becomes a skill your team runs the same way.
