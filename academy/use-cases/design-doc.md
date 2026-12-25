---
title: "Write the design doc or RFC"
source_url: https://academy.claude.com/use-cases/design-doc
description: "A structured proposal with prior art and trade-offs filled in."
---

# Write the design doc or RFC

## Set up

### Try a plugin

The Engineering plugin ships with `/system-design` as a starting point, already structured to work through requirements and trade-offs, then write a design document with diagrams. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Engineering](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=engineering):** Streamline engineering workflows — standups, code review, architecture decisions, incident response, and technical documentation. Works with your existing tools or standalone.

- **`/system-design`:** Design systems, services, and architectures.
- **`/architecture`:** Create or evaluate an architecture decision record (ADR).

*[The first 2 of 10 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Confluence](https://claude.ai/desktop/directory/atlassian):** Look up prior RFCs and architecture pages and write the new doc straight into your engineering space. Confluence access comes through the Atlassian connector (Jira and Confluence).
- **[GitHub](https://claude.ai/connect-github):** Read the relevant code and past ADRs so the proposal references the system as it actually is.
- **[Notion](https://claude.ai/desktop/directory/notion) (optional):** Pull the RFC template and publish the draft into your design-review database.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (your RFC template, the one-pager or notes you've already written, related past RFCs, the service's architecture diagram) into one folder and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from there and writes the draft back to it. [Create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from your RFCs folder so your template and past RFCs stay attached.

- RFCs / 0087-streaming-events
- rfc-template.md Jan 4, 2026 2 KB
- notes-streaming-migration.md Apr 24, 2026 5 KB
- current-pipeline-diagram.png Mar 11, 2026 142 KB

In Cowork’s chat bar: RFCs / 0087-streaming-events

## The prompt

### Copy this into Claude

> Write a design doc for moving our event pipeline from batch to streaming. Look up prior art and architecture constraints, then draft the proposal in our RFC template: problem, goals and non-goals, two or three approaches with trade-offs, the recommendation, and open questions. I'll fill in the parts only I know.

### Why this works

- *Prompt:* **Ask for prior art explicitly.** Claude searches your wiki and past RFCs so the doc cites what's been tried before.
- *Prompt:* **Force two or three approaches.** You get a real trade-off table, not a sales pitch for the first idea.
- *Prompt:* **Say which parts you'll fill in.** Claude handles structure and lookup; you spend time on the actual judgment call.
- *Source:* **Give it your template to follow.** Output follows your sections and headings, so reviewers see the structure they expect.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your prior-art sources and your reviewers' standing questions, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /rfc-draft.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it from any one-pager

Design docs start as a paragraph in a Slack thread or a notes file. Make an inbox folder inside your RFCs folder and save each new one-pager there. Ask Claude to set up a scheduled task or open **Scheduled** in the sidebar, and `/rfc-draft` turns any new one-pager in your RFCs/inbox folder into a structured first draft.

> Set up a scheduled task for weekdays at 9am: check RFCs/inbox for new one-pagers, run /rfc-draft on each one, and write the structured draft to a numbered folder under RFCs/.

> **Scheduled task:** Active
>
> RFC inbox drafts
>
> Weekdays at 9am, picks up new one-pagers from RFCs/inbox, runs `/rfc-draft` with prior-art lookup, and writes a structured draft to a numbered RFC folder.
>
> Every **weekday at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/rfc-draft` skill now carries your template, your prior-art sources, and your reviewers' standing questions. Share it so every tech lead's RFC arrives in the same shape, and architecture review spends time on the decision instead of the formatting.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/rfc-draft`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your template and your reviewers' standing questions baked in, so they don't have to build it again.

## What changes for design review

You have a complete RFC draft in your template, with prior art and trade-offs filled in from your own sources — ready to edit and review instead of write from a blank page.

You did this for one proposal. The same approach covers API changes, schema migrations, and architecture decisions — each one becomes a skill your team runs the same way.
