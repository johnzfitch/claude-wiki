---
title: "Feedback synthesis to prioritized themes"
source_url: https://academy.claude.com/use-cases/feedback-synthesis
description: "The five themes that matter, quantified and quoted."
---

# Feedback synthesis to prioritized themes

## Set up

### Try a plugin

The Product Management plugin ships with `/synthesize-research` and other discovery skills as a starting point, already structured to cluster raw signal into themes and rank them. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Product Management](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=product-management):** Write feature specs, plan roadmaps, and synthesize user research faster. Keep stakeholders updated and stay ahead of the competitive landscape.

- **`/synthesize-research`:** Synthesize user research from interviews, surveys, and feedback into structured insights.
- **`/roadmap-update`:** Update, create, or reprioritize your product roadmap.

*[The first 2 of 8 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Slack](https://claude.ai/desktop/directory/slack)

- [Linear](https://claude.ai/desktop/directory/linear)

- **Zendesk:** Read support tickets and their tags so product hears what customers are actually saying, verbatim.

  Custom connector

- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the NPS verbatim export, the support ticket CSV, the sales call snippets, the six interview transcripts) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the Voice of Customer brief back to it. If you run this every quarter, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your sources, instructions, and memory stay attached.

- Product / voc-q2
- nps-verbatims-q2.csv Apr 22, 2026 412 KB
- zendesk-export-feedback.csv Apr 22, 2026 1.1 MB
- sales-call-snippets.md Apr 20, 2026 38 KB
- interview-01-ops-lead.docx Apr 9, 2026 52 KB
- interview-02 through 06.docx (optional) Apr 2026 5 files

In Cowork’s chat bar: Product / voc-q2

## The prompt

### Copy this into Claude

> Read this folder plus the #product-feedback Slack channel and the open Zendesk tickets tagged feedback. Cluster everything into 5 to 7 themes, count how often each shows up and how severe it is, pull the best verbatim for each, flag which map to a Linear roadmap item versus net-new, and write a one-page Voice of Customer brief for roadmap review.

### Why this works

- *Prompt:* **Give a number range.** "5 to 7 themes" forces real clustering instead of a forty-row tag list, so the brief fits on one page and the roadmap conversation stays on the top signals.
- *Prompt:* **Ask for frequency and severity.** Naming both gives Claude your ranking criteria, so the themes come back ordered by what matters to planning rather than just by how often they came up.
- *Prompt:* **Ask for the single best example.** The single best quote does more in roadmap review than a wall of evidence; Claude picks the strongest line and links the rest underneath.
- *Source:* **Compare against your existing plan.** "Map to a Linear roadmap item versus net-new" means the brief arrives already split into validate-what-we-planned and here-is-what-we-missed.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your severity scale and your brief format, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /voc-brief.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it ahead of every roadmap review

Feedback piles up between planning cycles whether or not anyone is reading it. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/voc-brief` produces a fresh brief every Friday, so one is ready before each roadmap review.

> Set up a scheduled task for every Friday at 4pm: run /voc-brief against Product/voc-q2 plus the live Slack and Zendesk sources, and write the brief to that folder as voc-brief-\<date>.md.

> **Scheduled task:** Active
>
> Voice of Customer brief
>
> Runs `/voc-brief` against the quarter's VoC folder plus live Slack and Zendesk and writes the one-page brief back to the folder.
>
> Every **Friday at 4:00pm**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/voc-brief` skill now carries your severity scale, your standing sources, and your brief format. Share it so every PM on the team clusters feedback the same way, and roadmap review reads one consistent VoC page no matter whose area it covers.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/voc-brief`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your sources and severity scale baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Product Management plugin

**Your tools:** Slack Linear Zendesk Google Drive

**Your folder:** Product / voc-q2

Feedback from all your sources is organized into a ranked one-page brief, each theme counted, quoted, and checked against the roadmap — ready to act on instead of sort through.
