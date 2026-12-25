---
title: "Create on-brand content"
source_url: https://academy.claude.com/use-cases/on-brand-content
description: "Blog, landing page, email, and ad copy in your voice."
---

# Create on-brand content

## Set up

### Try a plugin

The Marketing plugin ships with `/draft-content`, which drafts one piece at a time in your brand voice, and other content-production skills as a starting point. If your admin manages plugins and it's not available yet, skip this step. The prompt below works without it.

**[Marketing](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=marketing):** Create content, plan campaigns, and analyze performance across marketing channels. Maintain brand voice consistency, track competitors, and report on what’s working.

- **`/draft-content`:** Draft blog posts, social media, email newsletters, landing pages, press releases, and case studies with channel-specific formatting and SEO recommendations.
- **`/brand-review`:** Review content against your brand voice, style guide, and messaging pillars.

*[The first 2 of 7 skills]*

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [HubSpot](https://claude.ai/desktop/directory/hubspot)
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp)
- [Notion](https://claude.ai/desktop/directory/notion)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

Drag the files you'll use (the campaign brief, the brand guidelines, two or three best-performing past pieces) into one folder on your machine, then [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app. Claude reads from it and writes every asset back to it as separate files. If you'll produce content across multiple campaigns, [create a project](../../help/cowork/organize-tasks-projects-claude-cowork.md) from the parent Content folder so the brand guide and voice rules stay attached.

- Content / Spring-Launch
- campaign-brief.docx Apr 24, 2026 34 KB
- brand-guidelines-2026.pdf Jan 8, 2026 2.1 MB
- top-performing-examples.docx Mar 18, 2026 52 KB

In Cowork’s chat bar: Content / Spring-Launch

## The prompt

### Copy this into Claude

> Draft the content set for this campaign: a blog post, landing page copy, a three-email sequence, and ad copy in three lengths. Hold our voice and the approved messaging exactly, and note anywhere the brief was thin so I know what to fill.

### Why this works

- *Prompt:* **Ask for every piece in one prompt.** Listing every asset in one prompt means each piece pulls from the same brief and the message stays consistent.
- *Prompt:* **Tell it the guidelines are non-negotiable.** "Hold our voice and the approved messaging exactly" treats the brand guide as a constraint, not inspiration, so review is about fit, not rewriting tone.
- *Prompt:* **Ask it to flag what's missing.** "Note anywhere the brief was thin" turns missing inputs into an explicit list instead of invented copy you'd have to hunt down later.
- *Source:* **Put your references in the working folder.** The brief, guidelines, and best-performing examples sit in the working folder, so every asset is written against your real references and saved back next to them.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask for options.** Add "draft three versions with different angles" and pick the one that works best.

## Make Claude work for you

Tell Claude your own rules for this task, such as your CTA library and your standard asset list, then save what you've done as a skill of your own. A few minutes of conversation and it runs with your standards from then on.

> Make what we've done in this task so far into a skill called /brand-content-set.

Review the skill, and save it if Claude hasn't already.

> **Tip:** tell Claude to edit the skill for you.

## Make it repeatable

### Run it on every approved brief

Schedule `/brand-content-set` to run every weekday at 9am, checking the Content folder for new briefs and drafting the full content set for each. Ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar.

> Set up a scheduled task for every weekday at 9am: check Content for new briefs and run /brand-content-set on each, writing the full content set to a campaign subfolder.

> **Scheduled task:** Active
>
> On-brand content set
>
> Every weekday at 9am, checks Content for new briefs and runs `/brand-content-set` on each, writing the blog, landing page, emails, and ad copy to a campaign subfolder.
>
> Every **weekday at 9am**

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Share with your teammates

Your `/brand-content-set` skill now carries your voice rules, your CTA library, and your standard asset list. Share it so every writer and campaign owner produces from the same brand baseline, and review becomes about the idea, not the tone.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/brand-content-set`, select **Share**, and pick your teammates. For your whole organization, open the skill and select **Publish to org**, if your admin allows. Your teammates get the skill with your brand voice and asset list baked in, so they don't have to build it again.

## Going forward

### Now set up in Claude

**Your plugins:** Marketing plugin

**Your tools:** HubSpot Google Drive Notion

**Your folder:** Content

A complete on-brand content set for every brief — so you start at review, not at zero.
