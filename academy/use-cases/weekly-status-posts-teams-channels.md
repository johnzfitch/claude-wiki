---
title: "Post weekly status updates from the team's channels and tracker"
source_url: https://academy.claude.com/use-cases/weekly-status-posts-from-the-teams-channels-and-tracker
description: "Set up a routine in the team's channel and Claude Tag posts the weekly status every Friday from the channel's threads and the connected tracker, for the team to correct and the lead to forward."
---

# Post weekly status updates from the team's channels and tracker

When you need to assemble a weekly status, most of it is already written down somewhere. The decisions are in the week's threads, and the open items are in the tracker. The work is collecting them and checking the threads against the tracker.

With Claude Tag in the team's channel and the tracker connected, set up a **[routine](../../claude-apps/claude-tag/users/proactivity.md#scheduled-jobs)**. Claude does that gathering on a schedule and posts the draft in the channel. There, **[anyone on the team can reply to correct it](../../claude-apps/claude-tag/concepts/how-it-works.md#reply-in-the-thread-to-steer)** before the project lead forwards it on.

## Set up

- **Ask in the right spot:** [The team's channel](../../claude-apps/claude-tag/concepts/how-it-works.md#team-channels-and-personal-dms). Send the message that sets up the routine as a new message in the channel, so the digest appears where the team already works.
- **Give Claude the right tools:**
  - **Linear or Jira:** Connected to the channel, so Claude can check the tickets linked in the channel's threads and the team's plan.
  - **GitHub:** If connected, Claude can list the week's merged pull requests.

> **Make sure Claude is in the channel:** `/invite @Claude`.
>
> **Check what tools are connected:** `@Claude what can you access from this channel?`
>
> For help, ask your admin or visit our [troubleshooting docs](../../claude-apps/claude-tag/users/troubleshooting.md).

## What to ask Claude, and what it does

Send this once in your team's channel. Every week after that, Claude posts a digest built from the channel's threads and the tickets and pull requests linked in them. Set the day, time zone and sections your team wants. You can add more sources later with another message, such as another channel or the week's merged pull requests.

> *In #eng-payments*
>
> **You:** @Claude every Friday at 3pm Eastern, post a digest of this week in this channel: what got decided, what's still open, and anything waiting on someone.
>
> **Claude (Friday 3:02 PM):**
>
> Digest for the week ending Friday, July 17, from this channel's threads and the tickets and pull requests linked in them.
>
> **Decided**
>
> - The saved-card flow goes to 10% of checkouts on Monday behind its flag, as agreed in Tuesday's rollout thread. *(the rollout thread, Tue)* Its pull request merged on Thursday. *(#418)*
> - The EU tax line fix is done. PR #412 merged and PAY-231 is closed. *(PAY-231)*
> - Dunning emails switch to the new template only after legal review, per Wednesday's thread. *(Anika, Wed)*
>
> **Still open**
>
> - Retry-storm alerting, open 6 days. It needs a maintenance window, and none is scheduled yet. Owner: Maya. *(PAY-244)*
> - Dunning email copy, open 4 days. Legal review has not started. Owner: Anika. *(PAY-248)*
>
> **Waiting on someone**
>
> - The load test is waiting on Deven to confirm Tuesday's slot with the infra team. *(the load-test thread)*
> - The pricing page changes are waiting on Leo's review, requested on Thursday. *(the pricing page thread)*
>
> Ticket states are as of 2:55 this afternoon.

Claude posts the digest every Friday until someone in the channel changes or pauses the routine.

Before you forward the post, open the ticket behind anything listed as still open and confirm its state.

## Follow ups

### Tailor Claude's response in any specific way you need

Anyone in the channel can reply under the post to correct it or to ask Claude to watch one item, and Claude includes that in the next digest ([reply in the thread to steer](../../claude-apps/claude-tag/concepts/how-it-works.md#reply-in-the-thread-to-steer)). To learn more on effectively applying and managing agents like Claude Tag with your team, visit our [Introduction to Claude Tag](https://academy.claude.com/courses/introduction-to-claude-tag) course.

> *In #eng-payments, in a thread*
>
> **Marta:** Forwarding to Monday's all-hands. Infra gave us Wednesday night for the alerting work and it's on the tracker; @Claude flag it if it slips again.
>
> **Claude (Friday 3:10 PM):**
>
> Added the alerting work to the Friday digest, and set a Thursday check to post here if it hasn't moved by then.

### Add another channel or tool to what the digest reads

Anyone in the channel can change what a routine covers by describing the change, and Claude applies it from the next run ([manage standing work](../../claude-apps/claude-tag/users/proactivity.md#manage-standing-work)).

> *In #eng-payments, in a thread*
>
> **You:** @Claude for the Friday digest, also read #team-billing, this week's merged PRs in fernwood/payments and the launch tracker, and list what's stuck against the plan with how many days and the owner.

### See the channel's routines

Claude lists a channel's routines when asked, with the day and time it scheduled for each. Check those times to confirm the time zone.

> *In #eng-payments*
>
> **You:** @Claude what routines do you have set up in this channel?

### Stop the weekly digest

Anyone in the channel can stop a routine by naming it, and one message sets it up again later.

> *In #eng-payments*
>
> **You:** @Claude disable the Friday digest.

## Related resources

- Learn more in the [Introduction to Claude Tag](https://academy.claude.com/courses/introduction-to-claude-tag) course.
- [Get started with Claude Tag](../../claude-apps/claude-tag/users/getting-started.md): add @Claude to a channel and see what it can read there.
- [Set up routines](../../claude-apps/claude-tag/users/proactivity.md#routine-recipes): the Claude Tag docs page this use case is based on.
