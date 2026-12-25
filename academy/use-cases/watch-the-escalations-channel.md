---
title: "Triage escalations automatically and alert a person only for a P1"
source_url: https://academy.claude.com/use-cases/watch-the-escalations-channel-and-page-only-for-p1
description: "Set up Claude Tag to triage escalations in your channel. It can set a severity, match it to earlier tickets, route it, draft a first response, and alert a person only for a P1."
---

# Triage escalations automatically and alert a person only for a P1

A support team can spend less time watching the escalations channel for the urgent one. Claude Tag can assess and route a message when it arrives, and @-mention a person only for a P1.

With your ticketing tool connected, give Claude Tag that job as a **[standing responsibility](../../claude-apps/claude-tag/users/proactivity.md#set-up-standing-work)**. With **[proactive replies](../../claude-apps/claude-tag/users/when-claude-responds.md#turn-automatic-replies-on-or-off)** on for the channel, Claude triages each escalation without being tagged. It matches the escalation to earlier tickets and tags the team that owns it. It also drafts a first response for an agent to send. Anyone in the channel can correct a severity or an owner, or change when Claude alerts a person.

## Set up

- **Ask in the right spot:** [The escalations channel](../../claude-apps/claude-tag/concepts/how-it-works.md#team-channels-and-personal-dms). Public or private. Post the instruction in the channel itself rather than in a thread, so it applies to every escalation from then on.
- **Give Claude the right tools:**
  - **Zendesk, Intercom or Jira Service Management:** Connected to the channel, so Claude can match new escalations to earlier tickets and flag likely duplicates. To link tickets, as in the P1 example below, Claude needs write access. Your admin grants it per channel. Include `@Claude` in the escalation integration's message template so each post reaches Claude without anyone tagging it. If it can't, a person tags Claude in the escalation's thread.
  - **PagerDuty:** If connected, Claude can check a suspected P1 against open incidents.
- **Make sure Claude has the right settings:**
  - **[Respond automatically](../../claude-apps/claude-tag/users/when-claude-responds.md#turn-automatic-replies-on-or-off) is on:** Claude then replies to escalations that don't tag it.

> **Make sure Claude is in the channel:** `/invite @Claude`.
>
> **Check what tools are connected:** `@Claude what can you access from this channel?`
>
> For help, ask your admin or visit our [troubleshooting docs](../../claude-apps/claude-tag/users/troubleshooting.md).

## What to ask Claude, and what it does

Send this once in your escalations channel. From then on, Claude sets a severity and an owner on each new escalation, in its thread, whether or not anyone tags it. Say that only a P1 should mention a person, and add your severity levels, owners and P1 contact if the channel's history does not already show them.

Here are Claude's replies to four escalations posted one Tuesday, shown together. Each went in its own escalation's thread:

> *In #support-escalations*
>
> **You (sent once, last week):** @Claude remember for this channel: classify each escalation by severity, match it against prior tickets, flag likely duplicates and leave the merge to an agent, tag the owning team, and page a person only if it is a P1.
>
> **Zendesk (10:12):** ESC-4471 · Ridgeway Partners · order exports arriving empty · @Claude
>
> **Zendesk (11:30):** ESC-4472 · Calder Foods · cannot add users · @Claude
>
> **Zendesk (13:15):** ESC-4473 · Whitlock Group · SSO group sync failing · @Claude
>
> **Zendesk (14:02):** ESC-4474 · Harlow Retail · order submission failing (ESC-4475 and ESC-4476, two more customers, followed at 14:08 and 14:13) · @Claude
>
> **Claude:**
>
> **ESC-4471, Ridgeway Partners, "order exports arriving empty".**
>
> P3. This matches ESC-4102 from March. Their export filter is set to a date range that has already closed. *(ESC-4102)* The ticket stays open until the customer confirms. A draft reply for an agent is in that escalation's thread, and I have not sent it.
>
> **ESC-4472, Calder Foods, "cannot add users".**
>
> P3. The account is at its seat limit, so nothing is broken. *(ESC-4472)* @account-team, this one is yours rather than engineering's, because the next step is a conversation about seats.
>
> **ESC-4473, Whitlock Group, "SSO group sync failing".**
>
> P2. This looks like the same problem as ESC-4388, open for 19 days, so I'm flagging ESC-4473 as a likely duplicate and leaving the merge to an agent. *(ESC-4473)* *(ESC-4388)* The latest note on ESC-4388 is that engineering has a fix in review, expected this week. I drafted a customer update below and have not sent it.
>
> **ESC-4474, ESC-4475 and ESC-4476: P1. @Zoe, this is a P1, so I'm mentioning you as the on-call lead.**
>
> Three different customers reported failed order submission within eleven minutes of each other, and all three accounts are on shard 3. That pattern looks like one incident. The only change I can find near the first report is the 13:51 deploy announced in #deploys. *(#deploys, 13:51)*
>
> I've linked the three tickets to each other and to this thread.
>
> Declaring an incident and replying to these customers is your call.
>
> - **Customer update, Whitlock Group (ESC-4473)** (Not sent): posted in the escalation's thread · an agent sends it from your support tool
> - **Flagged ESC-4473 as a likely duplicate of ESC-4388**: in the escalation's thread · an agent decides whether to merge
> - **Linked ESC-4474, ESC-4475 and ESC-4476 to each other and to this thread**: in the connected ticketing tool

Claude mentioned Zoe because three related reports made this a P1. It tagged the account team because the instruction says to tag the team that owns it. It flagged the likely duplicate and left the merge to an agent. The drafted replies are for an agent to send.

Before merging tickets or sending a reply, open the ticket Claude matched and read the draft.

## Follow ups

### Correct a severity or owner, and have Claude remember it for the channel

Claude fixes a severity or owner from a reply in the thread, such as a reply that ESC-4472 is a P2 because the customer cannot onboard a new team. It remembers the correction for the channel when asked ([channel memory](../../claude-apps/claude-tag/users/memory.md)):

> *In #support-escalations, in a thread*
>
> **You:** @Claude update your memory for this channel so this doesn't happen again.

### Tell Claude when to mention you

Claude mentions people only when your instructions say to. Whoever receives the P1 pages can reply under any of Claude's posts and ask to be mentioned only when a decision is needed ([decisions that come back to you](../../claude-apps/claude-tag/users/good-habits.md#say-which-decisions-come-back-to-you)). Zoe receives the P1 pages here, so she replies under one of Claude's posts:

> *In #support-escalations, in a thread*
>
> **Zoe:** @Claude remember for this channel: mention me only when a P1 needs a decision from me.

### Ask for the queue at any time

Claude can summarize what was posted over any period and which escalations still need a person. Replace "host-side" with the kind of escalation your team takes first.

> *In #support-escalations*
>
> **You:** @Claude what's in the escalation queue from overnight? Need the host-side ones flagged before standup.

### Have Claude reply only when tagged

With Respond automatically off, escalations reach Claude only when someone tags Claude in their thread, until anyone in the channel turns it back on ([quiet the whole channel](../../claude-apps/claude-tag/users/when-claude-responds.md#quiet-the-whole-channel)).

> *In #support-escalations*
>
> **You:** @Claude only respond in this channel when someone @-mentions you directly.

## Tips

### Let Claude draft, and have a person send

Claude can write a customer reply but does not send it. Each draft waits in the escalation's thread until an agent reviews it and sends it from your support tool.

## Related resources

- Learn more in the [Introduction to Claude Tag](https://academy.claude.com/courses/introduction-to-claude-tag) course.
- [Get started with Claude Tag](../../claude-apps/claude-tag/users/getting-started.md): add @Claude to a channel and see what it can read there.
- [Triage requests](../../claude-apps/claude-tag/users/use-cases/triage-requests.md): the Claude Tag docs page this use case is based on.
