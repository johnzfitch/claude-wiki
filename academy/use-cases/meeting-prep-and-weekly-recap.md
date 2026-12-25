---
title: "Meeting prep and a weekly recap in your DM with Claude"
source_url: https://academy.claude.com/use-cases/meeting-prep-and-a-weekly-recap-in-your-dm-with-claude
description: "In a direct message, set up a routine and Claude Tag posts a prep note before each of your meetings from your own calendar, email and documents, and drafts a Friday recap you can forward."
---

# Meeting prep and a weekly recap in your DM with Claude

In a DM with Claude Tag, Claude reads your own calendar, email and documents, so it can brief you before each meeting and draft your recap on Friday.

Set up a **[routine](../../claude-apps/claude-tag/users/proactivity.md#scheduled-jobs)** in the DM by telling Claude once when to post and what to include. Claude then posts a prep note each morning for that day's meetings. Each Friday, it drafts **[the week's recap as a note](../../claude-apps/claude-tag/users/use-cases/create-artifacts.md)** you can forward. Your teammates can't see the DM. These routines send nothing for you, and Claude changes your calendar only when you ask.

## Set up

- **Ask in the right spot:** [Your DM with Claude](../../claude-apps/claude-tag/concepts/how-it-works.md#team-channels-and-personal-dms). The DM uses your own Claude account. Your teammates can't see it, and any routine you set up there is yours.
- **Add your own connectors:**
  - **Google Calendar, Gmail and Google Drive, or Microsoft 365:** Added to your own Claude account, so Claude can use them in the DM. If you can't add one, ask an Owner of your Claude organization to enable it.
  - **Your Slack threads:** Nothing to connect. Claude finds your threads with an attendee by searching the workspace's public channels.

> **Nothing to invite:** in a direct message every message reaches Claude.
>
> **Check what Claude can reach:** `what can you access here?` Add any missing connector to your own Claude account ([connectors](../../claude-apps/connectors/getting-started.md)).

## What to ask Claude, and what it does

Send this once in your DM with Claude. Each morning, Claude posts a prep note in the DM for each meeting on your calendar that day, built from the event, your email and Slack threads with the attendees, and your documents. Ask for whatever you want to know before a meeting.

> *In a direct message*
>
> **You:** @Claude every weekday at 8am Pacific, post prep for each of today's meetings: who, open items, docs, one question.
>
> **Claude (Thursday 8:00 AM):**
>
> Prep for your 10:00, the Alder & Co quarterly review. *(your calendar)*
>
> **Attending:** Ines (Alder, finance) and Sam, 10:00 to 10:45.
>
> **Last exchange with Ines:** the export fix, closed on Wednesday after she confirmed by email that the re-run worked. *(Ines's email, Wed)*
>
> **Open items:** you owe Ines the SSO timeline you promised on Monday *(your email to Ines, Mon)*, and her email about the seat count for the expansion is still unanswered. *(Ines, seat count)*
>
> **Docs:** renewal brief v3, the pricing doc and the Q2 usage summary. *(renewal brief v3)* *(pricing doc)* *(Q2 usage summary)*
>
> **One question to ask:** whether Alder wants the expansion seats in this renewal or quoted separately. *(renewal brief v3)*

Claude posts the prep notes each morning until you change or stop the routine.

Before you raise an open item in the meeting, open the thread or email the note cites, since the other person may have answered after it posted.

## Follow ups

Send these in the same DM. The @-mention is optional there.

### Get a Monday list of deadlines and threads at risk

With a second routine, Claude reads your calendar, deadlines and open threads on Monday morning and says which items are at risk and why.

> *In a direct message*
>
> **You:** @Claude every Monday at 8am Pacific, post my week: meetings, deadlines, and the two things most likely to slip, with why.

### Have Claude block time on your calendar

With your calendar connector on your Claude account, Claude creates an event when you ask, and only then. Here you reply under Monday's post, which listed a security summary due on Wednesday:

> *In a direct message*
>
> **You:** Block me an hour Wednesday morning for the summary.
>
> **Claude (Monday 8:03 AM):**
>
> Blocked 9:00 to 10:00 on Wednesday for the security summary.

### Get a Friday recap you can forward

Claude drafts the recap in the DM as a note ([artifacts](../../claude-apps/claude-tag/users/use-cases/create-artifacts.md)) and does not send it, so you decide whether to forward it and to whom.

> *In a direct message*
>
> **You:** @Claude every Friday at 4:30pm Pacific, draft a recap of my week I can forward: what shipped, what slipped and why, threads still waiting on my reply, and next week's first deadlines.
>
> **Claude (Friday 4:30 PM):**
>
> Draft below. I have not sent it to anyone. Forward it, or tell me what to change.
>
> - **Recap · week of September 14** (Not sent): in this DM

### See or stop the routines in your DM

Claude lists the routines you set up in the DM when asked. To change one, describe the change. To stop one, name it ([manage standing work](../../claude-apps/claude-tag/users/proactivity.md#manage-standing-work)).

> *In a direct message*
>
> **You:** @Claude what routines do you have set up here?

## Tips

### Direct messages need your own Claude account

Direct messages with Claude use a Claude account of your own in the organization, and an Owner can turn them off for everyone. If Claude does not answer in a DM, ask your admin.

### Keep routines that use your own connectors in the DM

Routines can also run in a channel with only you and Claude in it, so people you invite can read the posts ([work from your own channel](../../claude-apps/claude-tag/users/use-cases/your-own-channel.md)). There they use the channel's connections, so keep routines that need your own calendar, email or documents in the DM. For a request you post there yourself, Claude can use your connectors once you allow it.

## Related resources

- Learn more in the [Introduction to Claude Tag](https://academy.claude.com/courses/introduction-to-claude-tag) course.
- [Get started with Claude Tag](../../claude-apps/claude-tag/users/getting-started.md): add @Claude to a channel and see what it can read there.
- [How DMs differ](../../claude-apps/claude-tag/concepts/agent-identity.md#direct-message-channels): the Claude Tag docs on direct messages with Claude.
