---
title: "Write in my voice"
source_url: https://academy.claude.com/use-cases/my-voice
description: "A profile of how you write, saved as a skill."
---

# Write in my voice

## Set up

### Connect your tools

Claude is more powerful when it works directly with your systems. You control permissions and access. [Learn about tool access](../../help/connectors/manage-claude-tool-access.md).

[Add a connector](https://claude.ai/desktop/customize/connectors) for each tool you want Claude to use.

- [Gmail](https://claude.ai/desktop/directory/gmail-gmailmcp)
- [Slack](https://claude.ai/desktop/directory/slack)
- [Microsoft 365](https://claude.ai/desktop/directory/microsoft-365)
- [Notion](https://claude.ai/desktop/directory/notion)
- [Google Drive](https://claude.ai/desktop/directory/google-drive-drivemcp) (optional)

> **Want to try this task before setting anything up?** Drag in your files, or give Claude access to a folder in the Claude desktop app. Then start with the prompt.

### Set your working folder

This one runs almost entirely through connectors, so the working folder is optional. If you'd rather not connect mail, export a folder of writing samples (sent emails, docs you wrote) and [give Claude access to it](../tutorials/navigating-the-claude-desktop-app.md#folders) in the Claude desktop app instead.

- Personal / Writing-Samples
- all-hands-update-feb.docx Feb 12, 2026 22 KB

In Cowork’s chat bar: Personal / Writing-Samples

## The prompt

### Copy this into Claude

> Read my sent messages and tell me about my tone and writing style.

### Why this works

- *Prompt:* **Start simple.** A short, open ask gets you a first read on your voice fast. You can sharpen it from there.
- *Source:* **Your real writing is the corpus.** Reading what you actually sent, not a curated best-of, means the profile catches your real habits.

### Get a better draft

- *Practice:* **Add an example to match.** Drop an example you like into the folder and Claude matches your structure and voice.
- *Practice:* **Ask it to flag uncertainty.** Add "flag anything you're not confident about" so you know where to look first when you review the draft.

## Make Claude work for you

Tell Claude what the profile got wrong, then save it as a skill of your own.

> Make what we've done in this task so far into a skill called /my-voice.

Review the skill, and save it if Claude hasn't already.

The first profile is a snapshot; your voice keeps moving. Every time you edit a draft Claude wrote and think "I wouldn't say it like that," feed the correction back. Tell Claude to add the rule to `/my-voice`. Over a few weeks the profile tightens until the drafts barely need editing.

> Update **/my-voice** with what I just changed in that draft: I never open with "Hope you're well," I use "folks" not "team," I lead with the ask before the context, and I sign off with just my first initial on internal mail. Save those as rules in the skill and add this edited draft to the examples so future drafts match it.

> **Save tweaks as you go.** Any time you rewrite a draft from Claude, end with "add that to /my-voice." The skill accumulates your corrections as rules and your edited drafts as reference examples, so the gap closes every time you use it.

## Make it repeatable

### Refresh the profile monthly

Your writing shifts as your role does. Ask Claude to schedule the refresh, or open **Scheduled** in the sidebar. Each month, Claude re-reads the last 90 days and drafts an update to `/my-voice` with what's new, without losing the rules you've added by hand.

> Set up a scheduled task for the 1st of every month at 6pm: re-read my sent mail and Slack from the last 90 days, update the /my-voice profile with anything new, and keep every rule I've added manually intact.

> **Scheduled task:** Active
>
> Refresh /my-voice
>
> Re-reads the last 90 days of sent mail and Slack and drafts an update to `/my-voice` with anything new, preserving your hand-added rules.
>
> Every **1st of the month at 6:00pm**

## Share with your teammates

`/my-voice` is personal by design, but the pattern is worth spreading. Teammates can build their own the same way, or you can share your version with an EA or comms partner who drafts on your behalf.

> **Share the skill**
>
> You can share a skill you created. In [your skills](https://claude.ai/customize/skills/yours), open the **...** menu next to `/my-voice`, select **Share**, and pick your teammates. They get everything saved in the skill, including your profile and examples. Before you share, ask Claude to take out anything from real messages that they shouldn't see.

## Going forward

### Now set up in Claude

**Your tools:** Gmail Slack Google Drive

**Your folder:** Writing-Samples

When you ask for a draft, Claude can load `/my-voice`, or you can ask for it by name, so the draft matches how you actually write. You spend your review on the content, not on making it sound like you.
