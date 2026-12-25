---
title: "Build a campaign brief"
source_url: https://academy.claude.com/use-cases/campaign-brief
description: "A formatted campaign brief from rough notes."
---

# Build a campaign brief

## Set up

### Try a plugin

The Marketing plugin ships with `/campaign-plan` as a starting point, already structured around objective, audience, message, and metrics. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Marketing](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=marketing):** Create content, plan campaigns, and analyze performance across marketing channels. Maintain brand voice consistency, track competitors, and report on what’s working.

- **`/campaign-plan`:** Generate a full campaign brief with objectives, audience, messaging, channel strategy, content calendar, and success metrics.
- **`/draft-content`:** Draft blog posts, social media, email newsletters, landing pages, press releases, and case studies with channel-specific formatting and SEO recommendations.

*[The first 2 of 7 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)
- [Notion](https://claude.ai/desktop/directory/notion)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the strategy notes, your brief template, the brand guidelines) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the formatted brief and deck back to it. If you'll spin up campaigns regularly, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from the parent Campaigns folder so the template and brand voice stay attached.

- Campaigns / Spring-Launch
- strategy-notes.docx Apr 24, 2026 22 KB
- brand-guidelines-2026.pdf Jan 8, 2026 2.1 MB
- brief-template.docx Feb 3, 2026 18 KB

In Cowork’s chat bar: Campaigns / Spring-Launch

## The prompt

### Copy this into Claude

> Turn the strategy notes into a formatted campaign brief: objective, audience, key message, channel plan, timeline, and success metrics. Then build a short deck from the brief to walk the team through at kickoff. Keep the voice consistent with our brand guidelines.

### Why this works

- *Prompt:* **Name the sections.** Listing objective, audience, message, channels, timeline, and metrics up front means the brief follows your template, not a generic outline reviewers have to remap.
- *Prompt:* **Ask for both deliverables at once.** "Build a short deck from the brief" gets you the kickoff artifact in the same pass, so the brief and the slides tell exactly the same story.
- *Source:* **Point to your style guide.** "Consistent with our brand guidelines" points at the file in the folder, so headlines and copy come back sounding like you, not like a template.
- *Source:* **Let the working folder supply context.** Strategy notes, template, and brand guide sit in the working folder, so the brief and deck are written back next to the source and the campaign folder is complete from day one.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask for options.** Add "draft three versions with different angles" and pick the one that works best, or mix the best lines.

## Make Claude work for you

Tell Claude your own rules for this task, such as your brand voice and your metrics framework, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /campaign-brief.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on every new campaign

Strategy notes get dropped, the brief should already be drafting. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/campaign-brief` runs every weekday morning against any new strategy-notes files in Campaigns.

> Set up a scheduled task for weekdays at 9 am: check Campaigns for new strategy-notes files and run /campaign-brief on each one, writing the brief and kickoff deck to a subfolder named for the campaign.

> **Scheduled task:** Active
>
> Campaign brief from strategy notes
>
> Checks Campaigns each weekday morning for new strategy-notes files, runs `/campaign-brief` on each, and writes the brief and deck to a campaign subfolder.
>
> Every **weekday at 9 am — Campaigns folder**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/campaign-brief` skill now carries your template, your brand voice, and your metrics framework. Share it so every campaign owner starts from the same structure, and stakeholders see one consistent brief format no matter who runs the program.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/campaign-brief`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your template and voice baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Marketing plugin

**Your tools:** Google Drive Notion

**Your folder:** Campaigns

You start each campaign with a brief and kickoff deck already drafted in your template and voice — ready to review instead of write.
