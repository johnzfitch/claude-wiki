---
title: "Answer requests in the IT help channel"
source_url: https://academy.claude.com/use-cases/answer-requests-in-the-it-help-channel
description: "Give Claude Tag a standing responsibility in the IT help channel: it answers each request first from your policies, asks for missing details, and files one ticket for the owner when a request needs them."
---

# Answer requests in the IT help channel

Most requests in an internal help channel first need either an answer from the team's policies or a question back to the requester about a detail they left out. With Claude Tag in an IT help channel, Claude can give every request that first response from the knowledge base. When a request needs the owner's decision, Claude files one complete ticket for them.

Connect the IT knowledge base and the ticket queue to the channel and give Claude Tag the job as a **[standing responsibility](../../claude-apps/claude-tag/users/proactivity.md#set-up-standing-work)**. With **[proactive replies](../../claude-apps/claude-tag/users/when-claude-responds.md#turn-automatic-replies-on-or-off)** on, Claude replies to each new request in its thread without being tagged. When something needs the owner, it **[files the ticket](../../claude-apps/claude-tag/users/use-cases/create-artifacts.md)** with the context and assigns it to them. The owner still makes the decision.

## Set up

- **Ask in the right spot:** [The IT help channel](../../claude-apps/claude-tag/concepts/how-it-works.md#team-channels-and-personal-dms). Usually public, so anyone can post. Post the instruction in the channel itself rather than in a thread. Claude's answers then appear in each request's thread.
- **Give Claude the right tools:**
  - **Confluence, Notion or Google Drive:** Connected to the channel with your IT policies and how-to articles, so Claude can answer from them and link the article.
  - **Jira Service Management, ServiceNow or Freshservice:** Connected with write access, so Claude can file a ticket and assign it to the owner.
- **Make sure Claude has the right settings:**
  - **[Respond automatically](../../claude-apps/claude-tag/users/when-claude-responds.md#turn-automatic-replies-on-or-off) is on:** Claude then replies to requests that don't tag it.

> **Make sure Claude is in the channel:** `/invite @Claude`.
>
> **Check what tools are connected:** `@Claude what can you access from this channel?`
>
> For help, ask your admin or visit our [troubleshooting docs](../../claude-apps/claude-tag/users/troubleshooting.md).

## What to ask Claude, and what it does

Send this once in your IT help channel. From then on, Claude answers each new request in its thread, asks for anything missing and passes what it cannot resolve to the owner. If the channel's history does not show who the owner is or where the policies are kept, add both to your message.

Ravi posted the question below a week later, without tagging Claude:

> *In #it-help*
>
> **You (sent once, last week):** @Claude remember for this channel: answer first here. Ask for missing details; escalate to the channel owner when you can't resolve.
>
> **Ravi (9:14 AM):** My VPN cert expired again, third time this month. What am I doing wrong?
>
> **Claude:**
>
> Ravi, nothing is wrong on your side. Since the March policy, VPN certificates are on a 30-day rotation. *(VPN certificate policy)* Each enrolled device has its own certificate and expiry date, so with a laptop and a phone enrolled you can see more than one expiry in a month.
>
> To renew, open Self Service on the device that shows the warning, choose Renew VPN certificate, then reconnect. The knowledge base article has the steps with screenshots, and the renewal needs no approval. *(Renew a VPN certificate)*
>
> The policy also has a 90-day profile for people who travel often. Moving to it needs Dana's approval as the owner of this channel. If you would like that, say so here. I will file the request with the policy context, so she has one decision to make.
>
> - **Renew a VPN certificate from Self Service**: IT knowledge base · linked in the reply

Claude answered from the policy and filed nothing until Ravi replied.

For the first weeks, the owner reads some of Claude's answers and opens the linked article to check each one against the policy. Where an answer does not match, the owner corrects Claude in the thread.

## Follow ups

### File the request for the owner to approve

Anyone in the thread can answer Claude without tagging it again. If the ticketing tool is connected to this channel with write access, Claude files the request under its own name and assigns it to the owner ([turn threads into tickets](../../claude-apps/claude-tag/users/use-cases/create-artifacts.md)).

> *In #it-help, in a thread*
>
> **Ravi:** 90-day, please.
>
> **Claude:**
>
> Filed IT-3391 and assigned it to @Dana with the policy context attached. *(IT-3391)* Your current certificate keeps working in the meantime, and nothing changes on your profile until she approves.
>
> - **IT-3391 · Move Ravi Mehta to the 90-day VPN certificate profile** (Created): Jira Service Management · filed under Claude's name · assigned to Dana

### Tell Claude who handles which kind of request

Claude keeps instructions for the channel in [channel memory](../../claude-apps/claude-tag/users/memory.md), which anyone in the channel can read and correct. When the same kind of request keeps coming in, the owner can add who handles it and how to treat duplicates. Claude then applies it to every later request in the channel.

> *In #it-help*
>
> **You:** @Claude remember for this channel: when a request is posted here, check whether it duplicates something already reported, answer it directly if the answer exists, and otherwise route it to the right owner with a one-line summary. Track recurring themes.

### Get a weekly summary of requests

Claude can post a summary of the week's requests as a [routine](../../claude-apps/claude-tag/users/proactivity.md#scheduled-jobs), including posts that did not tag it. Add your time zone to the time.

> *In #it-help*
>
> **You:** @Claude every Friday at 3pm Eastern, post a summary of this week's requests: how many, top themes, and anything still unrouted, including posts that didn't tag you.

### Make Claude mention-only in a channel

The channel's Respond automatically setting decides whether Claude answers messages that do not tag it, and anyone in the channel can turn it off by asking ([quiet the whole channel](../../claude-apps/claude-tag/users/when-claude-responds.md#quiet-the-whole-channel)). Requesters then include @Claude in their posts.

> *In #it-help*
>
> **You:** @Claude only respond in this channel when someone @-mentions you directly.

## Tips

### Correct Claude in the thread and ask it to remember

When Claude answers a request that should have gone to the owner, or sends the owner one it could have answered, the owner says so in that thread and asks Claude to update its memory for the channel. Claude applies the correction to later requests.

## Related resources

- Learn more in the [Introduction to Claude Tag](https://academy.claude.com/courses/introduction-to-claude-tag) course.
- [Get started with Claude Tag](../../claude-apps/claude-tag/users/getting-started.md): add @Claude to a channel and see what it can read there.
- [Triage requests](../../claude-apps/claude-tag/users/use-cases/triage-requests.md): the Claude Tag docs on triaging a request channel.
