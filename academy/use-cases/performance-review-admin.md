---
title: "Performance review administrator"
source_url: https://academy.claude.com/use-cases/performance-review-admin
description: "Your perf framework published as a skill every manager runs."
---

# Performance review administrator

## Set up

### Try a plugin

The Human Resources plugin ships with `/performance-review` and other people-ops skills as a starting point, with templates for a self-assessment, a manager review, and calibration prep. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Human Resources](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=human-resources):** Streamline people operations — recruiting, onboarding, performance reviews, compensation analysis, and policy guidance. Maintain compliance and keep your team running smoothly.

- **`/performance-review`:** Structure a performance review with self-assessment, manager template, and calibration prep.
- **`/org-planning`:** Headcount planning, org design, and team structure optimization.

*[The first 2 of 9 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Gusto](https://claude.ai/desktop/directory/gusto):** Pull the roster, reporting lines, and review-cycle dates so the packet is built for the right people.
- **[Asana](https://claude.ai/desktop/directory/asana) (optional):** Read the review-cycle tasks and deadlines so nothing slips between self-review and calibration.
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your performance framework, the rating definitions, the review template, the cycle instructions you send managers) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it to build the skill and writes the skill file back to it. If you administer the cycle each half, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so the framework, instructions, and memory stay attached.

- People / perf-cycle
- performance-framework-2026.pdf Jan 5, 2026 512 KB
- rating-definitions.docx Jan 5, 2026 38 KB
- review-template.docx Jan 5, 2026 44 KB
- manager-cycle-instructions.pdf Mar 30, 2026 126 KB

In Cowork’s chat bar: People / perf-cycle

## The prompt

### Copy this into Claude

> Help me build a /manager-review skill for our managers. The skill should walk a manager through gathering input, scoring against our competencies, and drafting the review in our template. It should quote our rating definitions verbatim and never invent criteria that aren't in the framework.

### Why this works

- *Prompt:* **Ask for a reusable process.** "Help me build a /manager-review skill" makes the output the reusable process, so you author it once and every manager inherits the same steps.
- *Prompt:* **Say what it must not make up.** "Quote our rating definitions verbatim and never invent criteria" keeps the skill anchored to the document in the folder, so calibration is comparing like with like.
- *Prompt:* **List the steps in order.** Listing gather input, score, then draft tells Claude the order your cycle instructions expect, so the skill matches the process you already trained managers on.
- *Source:* **Let the working folder supply context.** The framework, rating definitions, and template sit in the working folder, so the skill is built from your current cycle documents. When you replace them, ask Claude to update the skill.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

The first version of the skill is a starting point. Tell Claude what to change, such as how it quotes your rating language or fills in your template, then save the updated skill. A few minutes of conversation and it runs with your standards from then on.

> Edit the /manager-review skill with my feedback.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it when the cycle opens

Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar. Claude drafts an update to `/manager-review` from the latest framework in the folder, along with the kickoff note asking every manager to run the skill.

> Set up a scheduled task for every Monday at 9am: if new cycle files are in People/perf-cycle, refresh /manager-review from those files and draft the kickoff note with instructions for managers.

> **Scheduled task:** Active
>
> Perf cycle kickoff
>
> Drafts an update to `/manager-review` from People/perf-cycle and the manager kickoff note when new cycle files are in the folder.
>
> Every **Monday at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/manager-review` skill now carries your framework, your rating language, and your template. Share it so every people manager runs the same process, and calibration compares reviews that were written against the same bar.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/manager-review`, select **Share**, and pick all people managers. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your framework and instructions baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Human Resources plugin

**Your tools:** Gusto Google Drive

**Your folder:** People / perf-cycle

Every manager writes reviews against your framework, in your template, through one shared `/manager-review` skill — so the drafts that go to calibration are comparable.

You did this for performance reviews. The same approach works for promotion cases, onboarding plans, and improvement plans — each one becomes a skill that managers run the same way.
