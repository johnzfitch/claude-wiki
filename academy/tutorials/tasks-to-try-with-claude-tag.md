---
title: "Tasks to try with Claude Tag in your workspace"
source_url: https://academy.claude.com/tutorials/tasks-to-try-with-claude-tag-in-your-workspace
description: "A catalog of tasks to try handing to Claude Tag once it's in your workspace, each with the prompt that starts it and what comes back."
---

# Tasks to try with Claude Tag in your workspace

Tag [Claude](../../blog/2026/agent-identity-access-model.md) in a thread and tell it what you want. It reads what it needs (the messages and files in that channel, plus any tools your team has connected), does the task, and posts the result in the same thread. You stay in the conversation: read what it sent, reply with a change, or hand the thread to a teammate. Tagging is how most tasks start, though once Claude is active in a channel it can also [pitch in on its own](../../claude-apps/claude-tag/users/when-claude-responds.md) when it sees a way to help.

Most questions are answered in a few seconds. Bigger tasks, like drafting a doc or fixing a bug, take longer; Claude lets you know it's on it right away, often with a quick reaction, then works in the background and shows you its progress, so you're not sitting and waiting on it.

> New to Claude Tag? [Best practices for working with Claude Tag](best-practices-using-claude-tag.md) covers how tagging works, what Claude can reach, and how to write tasks that come back right.

## What to expect from Claude Tag

### What you can ask for

Claude replies in whatever form fits the task. You'll see these in the examples below:

- **A reply** — A message in the thread, the same as any teammate's.
- **A file or chart** — Attached to the thread, with a note on the sources behind it.
- **An interactive page** — A page anyone with access to the channel can open; reply with a change and the same link updates.
- **Something Claude keeps current** — Any of these, updated in place over time so it stays current without anyone asking; good for a digest, an index, or a standing report.
- **Work done in a connected tool** — A pull request opened, a ticket filed, or a record updated, with the result posted back in the thread.

### Where you work with Claude

In a channel, you're working in the open: whatever Claude posts, everyone in the channel reads. In your DM, you're working privately: only you see what Claude sends, and there it can also use the tools you've connected to your own account, like your calendar, email, or docs. [Learn more about what Claude can access in each place](../../blog/2026/agent-identity-access-model.md).

### How you steer it

You or anyone on the team can shape how Claude works, just by asking. Put a task on a [schedule](../../claude-apps/claude-tag/users/proactivity.md) so it runs on its own, like a recap every Monday morning. On a bigger task, Claude shows you its plan first, so you can adjust the approach up front and redirect it as it works. Tell it to do something differently and ask it to [remember that for next time](../../claude-apps/claude-tag/users/memory.md), so it fits your channel better the longer you work with it. And how proactive Claude is, from only replying when tagged to acting on its own, is a per-channel setting you can [change by asking Claude in the channel](../../claude-apps/claude-tag/users/when-claude-responds.md), unless an admin has locked it.

## What works with no setup

These work the moment Claude is in your workspace, before you connect a single tool. Claude reads and uses what's already in the channel (the messages, the files, the discussion) to complete your task. Start here to see what Claude already understands about your work.

### Keep up with busy channels

Claude reads through a thread or channels and tells you what matters, or finds the specific thing you need and shows where it came from.

**Catch up on a thread you missed**

> @Claude catch me up on this thread: what got decided, who owns each decision, and what's still open?

Claude reads the thread and lists each decision with who owns it, then what's still open. You get a short list you can act on without rereading the discussion. The reply posts in the thread, so the team sees it too.

**Keep up with channels you can't follow**

> Catch me up on #gtm-team and #billing-support. What needs me, and what can wait?

In your DM, Claude searches the public channels you name, or reads them in full if it's a member, and sorts what needs a reply from you from what can wait. You get a short section per channel, with the items that need you at the top. This one's in your DM, so it's just for you.

**Recap the week for your team**

> @Claude every Monday at 9, post what got decided here last week, what's still open, and anything waiting on someone.

Every Monday at the time you set, Claude posts a recap of last week to the whole channel, so the team starts the week knowing what got decided and what's still open.

**Find what never got a reply**

> @Claude go through the last two weeks here and list any requests that never got a reply, and who each one is waiting on.

Claude reads back through the channel and lists open requests that never got a reply, with who each one is probably waiting on. Each item links to the original message, so you can answer it or tag the right person.

### Turn a discussion into real work

Claude turns the discussion you're having in the channel into something concrete to work from. Take it from there yourself, or keep working on it with Claude in the thread.

**Write up a first draft from the thread**

> @Claude write the spec for the feature we've been discussing here. Include a mockup of the main screen and list the open questions at the end.

Claude reads the thread and writes a first draft from what the team already worked out: the problem, the approach, a mockup, the open questions. The draft opens at a link the team can read; reply with changes and the same link updates.

**See the trend in numbers people post**

> @Claude chart signups by week from the numbers reported here, and say which messages you used.

Claude gathers numbers reported in the channel's messages, charts them, and says which messages each point came from. The chart posts in the thread with its source messages, so anyone can check the inputs.

### Hand off the ongoing work

You set these up once and Claude [runs them on its own](../../claude-apps/claude-tag/users/proactivity.md).

**Get urgent messages to the right owner**

> @Claude watch this channel. Answer questions you can answer from the docs, tag the right owner on anything urgent, and stay quiet otherwise.

You tell Claude which questions it can answer from your docs and what counts as urgent. It reads new messages, answers the ones it can, tags the owner you named on the urgent ones, and leaves the rest alone. It replies only where you've said it helps. Claude pauses on its own in a channel where it hasn't been used in a while. Tag it to start it reading again.

**Keep a pinned overview of the channel**

> @Claude post and pin an overview of this channel: what it's for, where things stand, and links to the key docs. Keep it up to date as the channel changes.

Claude keeps one message pinned to the channel as its overview: what the channel is for, where things stand at a high level, and links to its key docs. Claude maintains it on its own, updating the pinned message as the channel evolves and noting when it last changed, so anyone landing in the channel can get oriented without asking.

## Connect the tools you already work in

So far Claude has worked from what's in the channel. When your admin [connects a tool to a channel](../../claude-apps/claude-tag/admins/add-connections.md) (your codebase, your CRM, your data warehouse, your tracker) Claude can read from that tool and act in it, from the same thread.

With both your channel's past work and your connected tools, Claude does the work with an [understanding of your channel](../../claude-apps/claude-tag/users/memory.md), not as a generic assistant. To see what it can reach at any time, just ask: *@Claude what tools can you use in this channel?*

### In an engineering channel

With your codebase connected, Claude reads code, writes fixes, and opens pull requests under its own account, reporting each step back into the thread where the bug came up.

**Fix a bug and open a pull request**

> @Claude fix the bug described above and open a draft PR. Watch CI and review comments, and tag me when it's ready to merge.

Claude reads the bug report in the thread, writes the fix, opens a draft PR under its own account, and follows CI and review until it's ready. Each step posts as a reply in the same thread: acknowledged, PR opened, CI passed, ready for your review.

**Map how the system fits together**

> @Claude draw a diagram of how our services connect, with each box showing what it does, who owns it, and its channel.

Claude builds a diagram of your services from the codebase, each box linked to its repo, owner, and channel. The link opens a diagram of what's actually deployed, which helps when the codebase and the architecture doc have drifted apart.

**Build a new hire's first-week page**

> @Claude build a week-one page for our new hire: the system map, who owns what, who she should meet and why, and her first PR.

Claude builds an onboarding page from the codebase and the team's channels: the system map, who owns each service, who to meet first, a tagged first PR. It keeps the page current as ownership changes, so it stays accurate without anyone editing it. Reuse it for the next hire.

### In a customer or feedback channel

With your CRM and support tools connected, Claude pulls from account notes, support tickets, and feedback channels at once, and shows the messages and accounts behind every claim.

**Rank what customers are asking for**

> @Claude rank the top product requests from our customer channels and CRM over the last quarter, with the messages and accounts behind each.

Claude reads across your feedback channels, CRM notes, and support tickets and ranks the requests. The link opens a ranked list, each item showing the messages and accounts behind it.

**Get briefed on an account before a call**

> @Claude brief me on the Northwind account before my 3pm: spend, who I'll be talking to, what's open, and anything that changed this month.

In your DM, Claude uses your own connectors, so [connect your CRM](https://claude.ai/customize/connectors) to your Claude account first. It reads the CRM, the account's channel, and recent threads, and writes the brief: spend, the people you'll talk to, what's open, what changed recently. Each line names where it came from, and if the CRM and the channel disagree, Claude flags it. This one's in your DM, so it stays yours.

### In a data or metrics channel

With your warehouse connected, Claude writes the query, runs it, and posts the chart with the SQL right there in the thread.

**Get an answer straight from the data**

> @Claude chart weekly active users for the last 8 weeks, split by plan. Show me the query.

Ask the data question in the thread. Claude writes the query, runs it against your warehouse, and posts the chart with the SQL underneath, so anyone can check it or rerun it.

**Build a dashboard for one decision**

> @Claude build one page with the numbers we need for the pricing decision: revenue by plan, churn by plan, and what changes under each option.

Claude builds one page with the numbers a specific decision needs, written so anyone in the meeting can read it. The link opens a single page: a few charts, each with one plain-language line under it.

**See where users drop off**

> @Claude map our signup funnel from the warehouse: how many people reach each step, and where's the biggest drop-off?

Claude maps a multi-step flow from your warehouse, shows how many people make it through each step, and marks the biggest drop, so the team can focus on the step that's losing the most people. The chart posts in the thread, with the query right there to check or rerun.

### In a docs or policy channel

With your document store connected, Claude reads the current version and answers from it, quoting the section and linking to it.

**Answer from the current version of a doc**

> @Claude what does our current refund policy say about annual plans cancelled in month two? Quote the section.

Claude reads the live document and answers from what it says today, quoting the section and linking to it, so anyone can click through to confirm.

**Prepare for a meeting**

> I have the pricing review at 2. Read #q3-pricing-review and the proposal in my drive, and give me the three points I should push on.

In your DM, where Claude can also reach your own connected tools, it reads the related channel, the doc in your drive, and your calendar, and writes the brief: the points to push on, each naming its source. This one's in your DM, so the prep stays private.

### In your team's working channel

With your ticket or project tracker connected, Claude reads the tracker and the channel discussion together and tells you who's blocked, on what, and for how long.

**List who is blocked and on what**

> @Claude who on the team is blocked right now, on what, and for how long? Pull from our tickets and this channel.

Claude lists who's blocked, what they're waiting on, who they're waiting for, and how long. The link opens a short table, each row linked to the ticket and the thread. Useful before standup, or on a schedule so it runs before the week starts.

## Learn more

- [Best practices for working with Claude Tag](best-practices-using-claude-tag.md): The how-to: tagging, reviewing results, and habits for the first weeks.
- [How Claude Tag works](../../claude-apps/claude-tag/concepts/how-it-works.md): The product docs, including memory, identity, and what Claude can access in each place.
- [Admin setup guide](../../claude-apps/claude-tag/admins/setup-overview.md): Connecting tools, scoping access per channel, spend controls.
- [Security and data handling](../../claude-apps/claude-tag/concepts/security-and-data.md): How Claude's access is scoped and what stays in your workspace.
- [Help center](https://support.claude.com): Troubleshooting and account questions.
