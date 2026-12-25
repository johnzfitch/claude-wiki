---
title: "Synthesize user interviews into findings"
source_url: https://academy.claude.com/use-cases/uxr-synthesis
description: "Themed findings and quotes from raw transcripts."
---

# Synthesize user interviews into findings

## Set up

### Try a plugin

The Design plugin ships with `/research-synthesis` and other research and spec skills as a starting point, already structured to cluster observations and pull supporting quotes. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Design](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=design):** Skills for research synthesis, handoff specs, design critique, and accessibility review

- **`/research-synthesis`:** Cluster interview transcripts into themed findings with supporting quotes
- **`/design-handoff`:** Turn a design into a developer handoff spec

*[The first 2 of 7 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[Airtable](https://claude.ai/desktop/directory/airtable):** Read the research tracker so findings, participants, and tags stay linked to the source sessions.
- **[Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp):** Read transcript docs from the study folder and write the findings doc back.
- **[Miro](https://claude.ai/desktop/directory/miro) (optional):** Drop the themes onto a board as sticky clusters for the workshop debrief.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the raw transcripts, your discussion guide, the participant roster) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the themed findings doc back to it. If you run studies regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your guide, taxonomy, and memory stay attached.

- Research / Onboarding-Study-Q2
- P01-transcript.txt Apr 21, 2026 38 KB
- P02-transcript.txt Apr 21, 2026 41 KB
- discussion-guide.pdf Apr 14, 2026 88 KB

In Cowork’s chat bar: Research / Onboarding-Study-Q2

## The prompt

### Copy this into Claude

> Synthesize the interview transcripts into a research findings doc. Cluster the observations into 5-7 themes, name each plainly, support each with 2-3 verbatim quotes attributed to participant ID, and end with the open questions the team still needs to answer.

### Why this works

- *Prompt:* **Give a number range.** Five to seven forces real clustering, not a laundry list.
- *Prompt:* **Ask for attributed evidence.** Evidence stays in the participant's words, attributed by ID.
- *Prompt:* **End on open questions.** The doc tells the team what to study next.
- *Source:* **Let the folder supply the context.** Every transcript is read; nothing depends on memory.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your taxonomy and your quote format, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /interview-findings.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Share it as an artifact

A findings doc goes stale once the next round of interviews comes in. Ask Claude to publish the themes as an artifact and the product team has one link — re-run the skill or schedule it to refresh.

> Publish those themes as an artifact for the product team. Keep a "what shifted since last round" note at the top.

### Run it after every interview day

Sessions wrap, the synthesis should already be cooking. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and set `/interview-findings` to run each evening, picking up any new transcripts in the study folder.

> Set up a scheduled task for weekdays at 6pm: check Research/Onboarding-Study-Q2 for new transcripts and re-run /interview-findings, updating the findings doc and noting which themes moved. Save a dated copy of the old doc first, and keep my edits.

> **Scheduled task:** Active
>
> Rolling research synthesis
>
> Each weekday at 6pm, checks the study folder for new transcripts, saves a dated copy of the findings doc, then re-runs `/interview-findings` and updates the doc with a note on which themes moved.
>
> Every **weekday at 6 pm · checks Research/Onboarding-Study-Q2 for new transcripts**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/interview-findings` skill now carries your taxonomy and your quote format. Share it so every researcher on the team clusters the same way, and PMs see a consistent findings doc no matter who ran the study.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/interview-findings`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your taxonomy and format baked in, so they don't have to build it again.

## What changes for the research team

Your interview transcripts are synthesized into a findings document with each theme named, evidenced, and attributed to participants — work you review and share instead of produce from scratch.

You did this for one interview study. The same approach covers usability sessions, diary studies, and survey open-ends — each one becomes a skill your team runs the same way.

### Finish it where the file lives

**[Claude Design](https://claude.ai/artifacts):** Turn the findings into the on-brand readout deck
