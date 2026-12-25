---
title: "Launch readiness sweep"
source_url: https://academy.claude.com/use-cases/launch-readiness
description: "Red/yellow/green with the blockers named."
---

# Launch readiness sweep

## Set up

### Try a plugin

The Product Management plugin ships with `/stakeholder-update` as a starting point, already structured to pull at-risk and blocked items from your tools and report green, yellow, or red. If your admin manages plugins and it's not available yet, skip this step. The prompt below works with the skill or without it.

**[Product Management](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=product-management):** Skills to write specs, synthesize research, run competitive analysis, and keep the roadmap honest

- **`/stakeholder-update`:** Write a status update for your audience, with blockers pulled from your tracker and chat
- **`/metrics-review`:** Investigate a sudden spike or drop in a metric and compare it against targets

*[The first 2 of 8 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Linear](https://claude.ai/desktop/directory/linear)
- [Slack](https://claude.ai/desktop/directory/slack)
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)
- [Notion](https://claude.ai/desktop/directory/notion) (optional)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the PRD, the GTM brief, the launch checklist template, the retros from your last two launches) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the readiness checklist back to it. If you run launches regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from that folder so your checklist template, prior retros, and memory stay attached.

- Launches / saved-views
- PRD-saved-views-v1.3.docx Aug 12, 2026 62 KB
- gtm-brief-saved-views.docx Aug 26, 2026 28 KB
- launch-checklist-template.md Feb 2, 2026 8 KB
- retro-bulk-export-launch.md (optional) Mar 30, 2026 11 KB
- retro-shared-dashboards-launch.md (optional) Jun 29, 2026 9 KB

In Cowork’s chat bar: Launches / saved-views

## The prompt

### Copy this into Claude

> Sweep launch readiness for the saved-views launch. Produce the launch checklist with status and owner per item, give a red/yellow/green readiness call overall, name the blockers, and note anything that matches what went well or wrong in our last two launches.

### Why this works

- *Source:* **Give it every source at once.** PRD, epic, Slack, and GTM brief each hold a different slice of the truth; sweeping them at once is what catches the item that's "done" in Linear but still being argued in the channel.
- *Prompt:* **Ask for an owner on every line.** A checklist with a name on every line is actionable in launch standup; a checklist without owners is a wish list.
- *Prompt:* **Ask for a verdict with reasons.** Asking for an overall red/yellow/green forces a judgment, and "name the specific blockers" means yellow comes with the two things that have to clear, not a vibe.
- *Source:* **Compare against your own history.** Pointing Claude at your past retros lets it check this launch against what's gone wrong before. Otherwise it's evaluating in isolation.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude your own rules for this task, such as your checklist owners and your color criteria, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /launch-sweep.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it daily during launch week

Readiness changes by the hour in the final stretch. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/launch-sweep` writes a fresh checklist every morning of launch week so standup opens with the current picture.

> Set up a scheduled task for every weekday at 8am through Sep 3: run /launch-sweep for the saved-views launch and write the checklist to Launches/saved-views as readiness-\<date>.md, with a one-line color change vs yesterday.

> **Scheduled task:** Active
>
> Daily launch readiness sweep
>
> Runs `/launch-sweep` against the PRD, Linear epic, Slack channel, and GTM brief and writes the dated checklist with the overall color to the launch folder.
>
> Every **weekday at 8:00am through Sep 3**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/launch-sweep` skill now carries your checklist template, your owners, and your color criteria. Share it so every launch lead runs the same sweep, and the go/no-go meeting reads one consistent format no matter which feature is shipping.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/launch-sweep`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your checklist and criteria baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Product Management plugin

**Your tools:** Linear Slack Google Drive Notion

**Your folder:** Launches / saved-views

Launch readiness is one current checklist with each item owned, blockers named, and a red/yellow/green call — ready to review instead of compile across systems.
