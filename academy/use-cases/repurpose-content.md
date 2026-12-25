---
title: "Repurpose content across channels"
source_url: https://academy.claude.com/use-cases/repurpose-content
description: "A blog post, a LinkedIn thread, and short social posts from one webinar, each in your voice."
---

# Repurpose content across channels

## Set up

### Try a plugin

The Marketing plugin holds skills for content and campaign work. Describe the task and the relevant one runs. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Marketing](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=marketing):** Create content, plan campaigns, and analyze performance across marketing channels. Maintain brand voice consistency, track competitors, and report on what’s working.

- **`/draft-content`:** Draft blog posts, social media, email newsletters, landing pages, press releases, and case studies with channel-specific formatting and SEO recommendations.
- **`/brand-review`:** Review content against your brand voice, style guide, and messaging pillars.
- **`/campaign-plan`:** Generate a full campaign brief with objectives, audience, messaging, channel strategy, content calendar, and success metrics.

*[The first 3 of 7 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- **[HubSpot](https://claude.ai/desktop/directory/hubspot):** Read your published blog posts so the new draft matches your live voice and structure.
- **[Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional):** Write the long-form drafts to Docs for review and pull brand assets from Drive.
- **[Notion](https://claude.ai/desktop/directory/notion) (optional):** Read the content calendar so the angles don't duplicate what's already scheduled.

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (transcript, slides, attendee questions, your brand-voice guide) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes the drafts back to it. If you'll do this after every webinar, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from the parent Webinars folder so instructions, memory, and scheduled runs stay attached.

- Webinars / apr-platform-overview
- platform-overview-transcript.txt Apr 10, 2026 62 KB
- platform-overview-slides.pdf Apr 9, 2026 3.1 MB
- attendee-questions.txt (optional) Apr 10, 2026 8 KB
- brand-voice-guide.pdf (optional) Jan 14, 2026 412 KB

In Cowork’s chat bar: Webinars / apr-platform-overview

## The prompt

### Copy this into Claude

> Draft a blog post, a LinkedIn thread, and three short social posts from this webinar. Match the voice of our recent HubSpot posts, and lead each piece with the strongest point from the talk rather than a recap of the agenda.

### Why this works

- *Prompt:* **Name each output format.** "Blog post, LinkedIn thread, three social posts" tells the skill which channels to write for, the same insight becomes a 1,000-word article with H2s for the blog and a seven-part hook-first sequence for the thread.
- *Source:* **Point to real examples for voice.** The skill already knows generic marketing register; naming where your published posts live sends Claude to read them through the connector and mirror their sentence length and structure.
- *Cowork:* **Drafts save back to the same folder.** Claude reads the transcript and slides where they sit and writes each draft back as its own file alongside them, review locally, then publish from wherever you normally do.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask for options.** Add "draft three versions with different angles" and pick the one that works best, or mix the best lines.

## Make Claude work for you

Tell Claude your own rules for this task, such as your brand's word counts and voice references, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /repurpose-webinar.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on a schedule

Webinars run on a calendar, so schedule the repurposed drafts for the morning after your webinar. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar, and `/repurpose-webinar` runs against the newest transcript automatically.

> Set up a scheduled task: run /repurpose-webinar every Friday at 9am against the newest transcript in the Webinars folder, and write the blog, thread, and social drafts to that webinar's folder. If that folder already has drafts, skip the run and tell me.

> **Scheduled task:** Active
>
> Webinar repurpose drafts
>
> Runs `/repurpose-webinar` against the newest transcript in Webinars and writes the blog, thread, and social drafts to that webinar's folder. If the drafts are already there, skips the run and tells you.
>
> Every **Friday at 9:00am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/repurpose-webinar` skill now carries your brand's word counts, structure, and voice references. Share it so every content writer starts from the same baseline and no one re-derives the house style.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/repurpose-webinar`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. They get the skill with your formats and voice rules baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Marketing plugin

**Your tools:** HubSpot Google Drive Notion

**Your folder:** Webinars

After every webinar, `/repurpose-webinar` writes a set of channel-specific drafts in your voice to that webinar's folder — ready to review and publish instead of write from scratch.
