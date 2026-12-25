---
title: "Design spec from scattered threads"
source_url: https://academy.claude.com/use-cases/design-spec-from-threads
description: "One review-ready spec from threads, notes, and screenshots."
---

# Design spec from scattered threads

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Slack](https://claude.ai/desktop/directory/slack):** Read the project channel and DM threads where the real decisions were made.
- **[Notion](https://claude.ai/desktop/directory/notion):** Pull the meeting notes and PRD draft and write the finished spec back to the project page.
- **[Figma](https://claude.ai/desktop/directory/figma) (optional):** Reference the exploration frames and pull the screenshot annotations into the spec.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (exported Slack threads, meeting notes, the screenshots people kept pasting) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from the folder and writes the assembled spec back to it. If you write specs regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your spec template, instructions, and memory stay attached.

- Design / Checkout-Redesign
- slack-export-checkout.txt Apr 25, 2026 62 KB
- kickoff-notes.docx Apr 14, 2026 24 KB
- current-flow-screens.png Apr 18, 2026 1.1 MB

In Cowork’s chat bar: Design / Checkout-Redesign

## The prompt

### Copy this into Claude

> Assemble everything in this folder into a single design spec. Structure it as problem, goals, constraints, proposed solution, open questions, and out of scope. Quote the source for any decision already made and flag anything contradictory.

### Why this works

- *Prompt:* **Name the section order.** The output matches the review template, no reshuffling.
- *Prompt:* **Ask it to cite its sources.** Nobody re-litigates what was already settled in Slack.
- *Prompt:* **Flag contradictions explicitly.** Conflicts surface before the review, not during it.
- *Source:* **Put all the context in one place.** Threads, notes, and screenshots all carry equal weight.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your section order and your decision-log format, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /design-spec.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Share it as an artifact

A spec is out of date the moment someone replies in the channel. Ask Claude to publish it as an artifact and the cross-functional team has one link — re-run the skill or schedule it to refresh.

> Publish that spec as an artifact for the squad. Keep a "decisions changed since last version" section at the top.

### Run it the morning before every review

Review is on the calendar, the spec should already reflect last night's thread. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and set `/design-spec` to run each morning, re-reading the channel and folder.

> Set up a scheduled task for weekdays at 8am: re-read #checkout-redesign and Design/Checkout-Redesign and re-run /design-spec, updating the spec file and listing any decisions that changed overnight.

> **Scheduled task:** Active
>
> Spec freshness pass
>
> Each weekday at 8am, re-reads the project channel and folder, re-runs `/design-spec`, and updates the spec with a list of decisions that changed overnight.
>
> Every **weekday at 8 am · re-reads #checkout-redesign and the project folder**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/design-spec` skill now carries your section order, your decision-log format, and your contradiction flags. Share it so every designer on the team writes specs the same way, and reviewers know exactly where to look no matter who owns the project.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/design-spec`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your template and format baked in, so they don't have to build it again.

## What changes for design review

You have one review-ready spec with each decision cited to its source and each contradiction flagged — assembled from the actual discussion instead of reconstructed by hand.

You did this for one project. The same approach covers research readouts, kickoff briefs, and engineering handoffs — each one becomes a skill your team runs the same way.

### Finish it where the file lives

**[Claude Design](https://claude.ai/artifacts):** Lay the spec out as an on-brand one-pager
