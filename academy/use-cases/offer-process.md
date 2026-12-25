---
title: "Offer process"
source_url: https://academy.claude.com/use-cases/offer-process
description: "Candidate email, offer fields, and a screenshare-ready deck."
---

# Offer process

## 1. Set up

### Try a plugin

The Human Resources plugin ships with `/draft-offer` and other recruiting skills as a starting point, already structured to draft the offer letter and negotiation guidance for the hiring manager. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Human Resources](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=human-resources):** 9 skills for recruiting, onboarding, performance reviews, comp analysis, and org health reporting

- **`/draft-offer`:** Draft the offer letter with comp details and terms
- **`/comp-analysis`:** Benchmark a proposed offer against your comp bands

*[The first 2 of 9 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)
- [Slack](https://claude.ai/desktop/directory/slack)
- [Microsoft 365](https://claude.ai/desktop/directory/microsoft-365)
- [Docusign](https://claude.ai/desktop/directory/docusign) (optional)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the candidate summary, your offer letter template, the comp approval, the benefits one-pager) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the filled offer, the email draft, and the HTML deck back to it. If you run offers regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from the role's offers folder so your templates and tone stay attached.

- Hiring / Senior-PM-Growth / offers
- offer-letter-template.docx Jan 12, 2026 54 KB
- candidate-summary-ARivera.pdf Apr 22, 2026 88 KB
- comp-approval.xlsx Apr 23, 2026 22 KB
- benefits-overview-2026.pdf Feb 3, 2026 410 KB

In Cowork’s chat bar: Hiring / Senior-PM-Growth / offers

## 2. The prompt

### Copy this into Claude

> Put together the offer package for our finalist. Fill out the offer fields for my review, draft a warm email to the candidate that sets up the call, and build a short HTML presentation I can screenshare on the offer call covering the role, the numbers, and why we're excited about them.

### Why this works

- *Prompt:* **Ask for related outputs together.** Naming the email, the filled offer, and the deck in one prompt means the three artifacts agree on title, numbers, and start date because they were written together.
- *Prompt:* **Say the output is for review.** "Fill out the offer fields for my review" makes the output a draft you approve, so nothing goes to the candidate or to signature until a person has checked the numbers.
- *Prompt:* **Ask for personalized content.** "Why we're excited about them" pulls specifics from the candidate summary into the screenshare, so the call opens on what they bring rather than a generic pitch.
- *Source:* **Put your source files in the folder.** The offer template, the approved numbers, and the benefits one-pager sit in the working folder, so the filled offer and the deck quote your real terms and land back next to them.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## 3. Make Claude work for you

Tell Claude your own rules for this task, such as your email tone and your branded deck layout, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /offer-package.

Review the skill, take out anything about this candidate (name, pay, interview notes), and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## 4. Make it repeatable

### Run it on a schedule

Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/offer-package` runs every weekday morning. It checks the hiring folder for candidates who moved to Offer overnight so the package is ready before you open the folder.

> Set up a scheduled task for weekdays at 9am: check the hiring folder for candidates who moved to Offer overnight, run /offer-package for each, and write the email draft, filled offer, and HTML deck to Hiring/\<role>/offers.

> **Scheduled task:** Active
>
> Offer package on stage change
>
> Runs `/offer-package` each weekday morning for any candidate who moved to Offer overnight and writes the email, filled offer, and deck to the role's offers folder.
>
> Every **Weekdays at 9am · checks the hiring folder for new Offer-stage candidates**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## 5. Share with your teammates

Your `/offer-package` skill now carries your offer template, your email tone, and your branded deck layout. Share it so every recruiter and hiring manager produces the same quality of offer artifact, and candidates get a consistent experience no matter which team is closing them.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/offer-package`, select **Share**, and pick your recruiting team. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your templates and tone baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Human Resources plugin

**Your tools:** Google Drive Docusign

**Your folder:** Hiring / Senior-PM-Growth / offers

You have a complete, consistent offer package for each finalist — drafted from your approved terms and templates, ready for your review before anything goes to the candidate.
