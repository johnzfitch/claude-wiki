---
title: "Answer deal and account questions from the CRM"
source_url: https://academy.claude.com/use-cases/pull-deal-and-account-state
description: "Ask where a deal stands and Claude Tag answers in the thread from the CRM record and from what the team has said in the channel."
---

# Answer deal and account questions from the CRM

A team working on a deal can ask for its status in their own channel and get an answer built from the CRM record and from what the team has said about the account there.

With the CRM connected to the channel, Claude Tag answers in the thread, so **[everyone on the account reads the same answer](../../claude-apps/claude-tag/concepts/how-it-works.md#reply-in-the-thread-to-steer)**. The answer says which part came from the record and which from the conversation. With the same connection, Claude can brief you before a call, or post a pipeline review every Monday as a **[routine](../../claude-apps/claude-tag/users/proactivity.md#scheduled-jobs)**.

## Set up

- **Ask in the right spot:** [The account or deal channel](../../claude-apps/claude-tag/concepts/how-it-works.md#team-channels-and-personal-dms). Public or private, with the CRM connection. Ask as a new message, or in the thread where the deal is being discussed.
- **Give Claude the right tools:**
  - **Salesforce or HubSpot:** Connected to the channel, read-only, so Claude can answer from the current record.

> **Make sure Claude is in the channel:** `/invite @Claude`.
>
> **Check what tools are connected:** `@Claude what can you access from this channel?`
>
> For help, ask your admin or visit our [troubleshooting docs](../../claude-apps/claude-tag/users/troubleshooting.md).

## What to ask Claude, and what it does

Ask in the account's channel, each time you have a question about that account or one of its deals. Name the information you want, such as recent activity, open items or where the deal stands.

> *In #acme-account*
>
> **Priya (Wed 11:02):** Dana, can you approve the Acme discount? Once it is approved I will send Jordan the revised contract for final review.
>
> **You:** @Claude what's the state of the Acme renewal? Last activity, open items, and who owns the next step.
>
> **Claude:**
>
> Acme renewal *(Acme Corp FY27 renewal)*:
>
> **Last activity:**
>
> Priya met with Jordan, Acme's procurement lead, on Tuesday to go over the renewal timeline. *(Salesforce note, Tue)* Acme wants to sign by the end of the month, but its legal team is still reviewing the contract. *(same note)*
>
> **Open items:**
>
> - Acme's legal sign-off is pending. *(Salesforce)*
> - Priya has asked Dana to approve the discount and has not heard back. *(Priya's message)*
> - The team also owes Acme confirmation of the service levels for the add-on features they requested. *(Salesforce open task)*
>
> **Next step:**
>
> Dana needs to approve the discount this week. After she does, Priya will send the revised contract to Jordan for final review. *(Priya's message)*
>
> Nothing is logged in Salesforce after Tuesday. A call or email since then is in this answer only if someone mentioned it in this channel.

A call from yesterday may not be logged yet, so check the last activity in the record before you pass the answer on.

## Follow ups

Send the last three follow-ups below in your team's sales channel, which has the same CRM connection.

### Correct a detail in the answer, and have Claude remember it for the channel

Claude revises its answer when someone corrects a detail in the thread, such as Jordan's role. If the same mistake could happen again, ask it to remember the correction for the channel ([channel memory](../../claude-apps/claude-tag/users/memory.md)):

> *In #acme-account, in a thread*
>
> **You:** @Claude update your memory for this channel so this doesn't happen again.

### Get a pipeline digest on a schedule

Claude can post a digest from the CRM every week ([routine](../../claude-apps/claude-tag/users/proactivity.md)). Anyone in the channel can later list or disable it by name.

> *In #sales-team*
>
> **You:** @Claude every Monday at 9am Eastern, post a pipeline digest: deals that moved stage last week, deals stalled more than two weeks, and renewals due in the next 30 days.

### Ask which deals are stuck

Claude can query the CRM for deals at a stage and how long each has been there.

> *In #sales-team*
>
> **You:** @Claude which deals are stuck in stage 3, and how long has each been there?

### Get a brief before a call

Claude can combine the CRM record with what the team has said in the channel into one brief, posted in a thread where you can ask follow-up questions.

> *In #sales-team*
>
> **You:** @Claude brief me on Initech before my 2pm: account history, recent activity, and anything discussed in this channel lately.

## Tips

### Use the same names your tools use

Claude matches the stage and field names your CRM uses. If yours calls stage 3 "Proposal", write "Proposal".

### If Claude can't find a record, check if the tool is correctly connected to the channel

Claude sees only the CRM data that the login your admin connected can see. If a customer you expect is missing, ask `@Claude what can you access from this channel?`, then ask your admin to check that [connection](../../claude-apps/claude-tag/admins/add-connections.md).

## Related resources

- Learn more in the [Introduction to Claude Tag](https://academy.claude.com/courses/introduction-to-claude-tag) course.
- [Get started with Claude Tag](../../claude-apps/claude-tag/users/getting-started.md): add @Claude to a channel and see what it can read there.
- [Pull deal and account state](../../claude-apps/claude-tag/users/use-cases/pull-deal-state.md): the Claude Tag docs page this use case is based on.
