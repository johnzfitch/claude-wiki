---
title: "Create meeting notes and tasks from a call transcript"
source_url: https://academy.claude.com/use-cases/meeting-notes-and-filed-tasks-from-a-call-transcript
description: "With proactive replies on in the project channel, Claude Tag reads each transcript the call recorder posts, replies with the decisions and action items, files the tickets and publishes the notes as a page."
---

# Create meeting notes and tasks from a call transcript

After a project or customer call, someone usually writes up the decisions and action items and copies them into the tracker.

With Claude Tag, connect the tracker to the project channel where your call recorder posts transcripts. Then give Claude Tag the job as a **[standing responsibility](../../claude-apps/claude-tag/users/proactivity.md#set-up-standing-work)**. With **[proactive replies](../../claude-apps/claude-tag/users/when-claude-responds.md#turn-automatic-replies-on-or-off)** on for the channel, Claude picks up each transcript post that tags it, so no one on the team has to tag it, and posts the decisions and action items in its thread. It files the tickets and publishes **[the notes as a page](../../claude-apps/claude-tag/users/use-cases/create-artifacts.md#ask-for-a-hosted-page)** there. From there, anyone in the thread can follow up to adjust Claude's output, like to correct an owner or date.

## Set up

- **Ask in the right spot:** [The project channel](../../claude-apps/claude-tag/concepts/how-it-works.md#team-channels-and-personal-dms). The channel your call recorder posts transcripts into. Post the instruction in the channel itself rather than in a thread.
- **Give Claude the right tools:**
  - **Zoom, Gong or Fathom:** Posting each call's transcript to the channel. For Claude to open the transcript, your admin connects the recorder, or the document tool it saves to, to this channel. Include `@Claude` in the recorder's message template so each transcript post reaches Claude without anyone tagging it.
  - **Linear, Jira or Asana:** Connected with write access, so Claude can file and reassign the tickets.
- **Make sure Claude has the right settings:**
  - **[Respond automatically](../../claude-apps/claude-tag/users/when-claude-responds.md#turn-automatic-replies-on-or-off) is on:** Claude then acts on transcript posts without an @-mention from a person.

> **Make sure Claude is in the channel:** `/invite @Claude`.
>
> **Check what tools are connected:** `@Claude what can you access from this channel?`
>
> For help, ask your admin or visit our [troubleshooting docs](../../claude-apps/claude-tag/users/troubleshooting.md).

## What to ask Claude, and what it does

Send this once in your project channel. From then on, each time the recorder posts a transcript, Claude reads it and replies in that post's thread. Ask Claude to file tickets only if its tracker connection in this channel can create them, and name the board if there is more than one.

The recorder posted the transcript below the following Wednesday, and nobody tagged Claude:

> *In #alder-rollout*
>
> **You (sent once, last week):** @Claude remember for this channel: when a transcript lands, post notes and action items, and file the tickets.
>
> **Callnote (2:43 PM):** Transcript · Alder rollout sync · Wed 2:00–2:40 PM · 40 min · Nora, Sam, Priya + Ines Duarte (Alder) · @Claude
>
> **Claude (2:46 PM):**
>
> Here are the notes from the Alder sync, with the decisions and the action items, each with an owner and a date. *(the transcript)* The tickets are filed on the rollout board, and the notes are published as a page for the team.
>
> **Decided**
>
> - SSO at launch is SAML only.
> - The export cap goes up to 50,000 rows.
> - Go-live is Tuesday, October 6.
>
> **Action items**
>
> - Send the SSO setup guide to Ines. Sam, by Friday. *(FER-2231)*
> - Raise the export cap in staging and test it. Sam, by Friday. *(FER-2232)*
> - Send the seat-count quote for the expansion. Nora, by Thursday. *(FER-2233)*
> - Draft the go-live note for Alder's finance team. Priya, by Monday. *(FER-2234)*
>
> The notes list one open question, because nobody on the call said who signs off the go-live note.
>
> Owners and dates are as stated on the call, and nothing has been sent to Ines. If an owner or a date is wrong, say so here and I'll fix the ticket and the notes.
>
> - **Alder rollout sync · notes and actions**: hosted on claude.ai · anyone in this channel can open it · updated when you ask in this thread; Decided (3); Action items (4); Open questions (1)
> - **4 tickets filed · Alder rollout board** (Created): Linear · created under Claude's name · write granted for this channel

The recorder includes @Claude in each transcript post. With Respond automatically on, Claude replied without a person tagging it. The tickets are under Claude's name, and nothing was sent to the customer.

Before anyone starts on a ticket, read the action items against the transcript, and correct an owner or a date in the thread.

## Follow ups

### Correct an owner in the thread

Anyone in the thread can correct Claude with a plain reply, and Claude updates the ticket and the page to match ([reply in the thread to steer](../../claude-apps/claude-tag/concepts/how-it-works.md#reply-in-the-thread-to-steer)). Sam, who was on the call, replies under the notes:

> *In #alder-rollout, in a thread*
>
> **Sam:** One fix: the staging export test is Priya's, she owns that environment. The guide is mine.
>
> **Claude (2:53 PM):**
>
> Reassigned FER-2232 to Priya, due Friday still, and updated the notes to match.
>
> - **FER-2232 reassigned to Priya**: in Linear · the notes page updated to match

### Ask for a decision doc instead

Claude writes whichever document you name from the same thread, so when a call settled one question, ask for a decision doc instead of notes ([turn threads into docs](../../claude-apps/claude-tag/users/use-cases/create-artifacts.md)).

> *In #alder-rollout, in a thread*
>
> **You:** Turn this thread into a one-page decision doc: what we decided, the options we rejected, and why.

### File one more ticket from the thread

When someone in the thread raises a new task and names an owner, ask Claude to file it. Claude posts the ticket link in the thread.

> *In #alder-rollout, in a thread*
>
> **You:** File this thread as a ticket, assign it to the owner we discussed above, and post the link here.

### Have Claude reply only when tagged

With Respond automatically off, Claude replies only when a person tags it, and posts from the recorder are ignored until someone in the channel turns it back on ([quiet the whole channel](../../claude-apps/claude-tag/users/when-claude-responds.md#quiet-the-whole-channel)).

> *In #alder-rollout*
>
> **You:** @Claude only respond in this channel when someone @-mentions you directly.

## Related resources

- Learn more in the [Introduction to Claude Tag](https://academy.claude.com/courses/introduction-to-claude-tag) course.
- [Get started with Claude Tag](../../claude-apps/claude-tag/users/getting-started.md): add @Claude to a channel and see what it can read there.
- [Turn threads into docs and tickets](../../claude-apps/claude-tag/users/use-cases/create-artifacts.md): the Claude Tag docs on documents, tickets and hosted pages from a thread.
