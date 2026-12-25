---
title: "Using Claude for legal: answer fast questions on past decisions"
source_url: https://academy.claude.com/tutorials/using-claude-cowork-for-legal-question-briefing
description: "When a question comes up about a past decision, Claude answers it from your own history of reviews, with a citation for every claim. You get the answer in minutes, and you can check the source yourself before you reply."
---

# Using Claude for legal: answer fast questions on past decisions

*[Video]*

*This video shows Claude in Cowork. If you don’t see Cowork, start a new conversation in Claude and follow the same steps.*

**Watch the full workflow in the video, then follow the steps below to set it up yourself.**

**In the video** — Mark, a product lawyer, gets a Slack message from a product manager: does a feature change reopen a review he wrote in January? He has a few minutes and none of the context he had when he wrote the memo. A scheduled task had already sorted his morning; a skill pulls the prior decision; he verifies the source line before he replies.

> If you haven’t set up Claude yet, start with [Getting started with Claude](getting-started-with-claude.md), then [Customize Claude](customize-claude-cowork.md) for connectors and skills.
>
> To dive deeper, take the full [Introduction to Claude Cowork course](https://academy.claude.com/courses/introduction-to-claude-cowork).

## Step 1: Set up the brief skill

Set up once

Everything in this workflow runs on one skill — `/brief`. It knows where your past decisions live, how your reviews are structured, and writes back what was concluded with a citation for every claim.

You’ll use it two ways: a **daily** mode that sorts your morning in step 2, and a **topic** mode that answers a specific question in step 3. The [Legal plugin](https://claude.ai/desktop/customize/plugins/new?marketplace=https%3A%2F%2Fgithub.com%2Fanthropics%2Fknowledge-work-plugins&plugin=legal) ships with `/brief` already built. You add the plugin, point it at your sources, and tell Claude to tailor it to your team.

**Add the plugin and set it up:**

1. **Open the [Legal plugin](https://claude.ai/desktop/customize/plugins/new?marketplace=https%3A%2F%2Fgithub.com%2Fanthropics%2Fknowledge-work-plugins&plugin=legal)** and add it. The plugin comes with the `/brief` skill, built on how a working legal team uses it.
2. **[Connect the tools](https://claude.ai/desktop/customize/connectors)** the skill draws on: your inbox, calendar, task tracker, chat, and wherever your reviews and decisions are stored. The skill reads across all of them.
3. **In the chat bar**, pick a place Claude can read, edit, and save to (a working folder in the desktop app, or a project), so every brief lands somewhere you can find it later.

With the plugin added and your sources connected, tell Claude to tailor `/brief` to your team — where your decisions live, how your reviews are structured, and the format you read fastest:

> Customize the /brief skill from the Legal plugin for my team. Our reviews and past decisions live in [where our reviews are stored] — set up the daily memo and the topic brief around how my reviews are structured and the format I read fastest.

Claude walks you through your document store and templates, then rewrites the skill to match. Claude shows the result as a file card. Select **Save plugin** to add it to your account. Run it on a question you already know the answer to, check the citations, and tell Claude to fix anything it got wrong.

## Step 2: Schedule the morning brief

Set up once

Put the `/brief` skill from step 1 on a morning schedule, so it runs on its own and you don’t type the same prompt every day. At the time you set in the scheduled task, it reads your inbox, tracker, and chat and leaves one short memo: what’s due today, what’s new, what’s urgent. You open Claude to a sorted list instead of a full inbox to triage.

There are two ways to create it: ask Claude to set up a scheduled task, or open **Scheduled** in the sidebar and add a new one.

Here’s the prompt to set it up — replace the blanks with your own:

> Set up a scheduled task for every [weekday at 8am]: read my [Gmail, issue tracker, and Slack] and run /brief in daily mode to write a memo with what's due today, what's new, and what's urgent.

To use a folder on your computer during a scheduled task, keep your computer on and awake with the Claude desktop app open so Claude can access it.

## Step 3: Run a brief on a question

Per question

In step 2 you put `/brief` on a schedule for the daily memo. The other way to use it is on demand: when a specific question lands, you run `/brief` on that one question and get a cited answer back in minutes. In the video, the question is whether a feature change reopens a review from January.

It’s the same skill, so it already knows where your reviews live — your prompt only has to carry the question:

> /brief does [the new request] change our conclusion on [the prior review]?

The brief comes back short and organized: what you’d decided before, what’s different now, and where the two don’t line up. Every point links to the exact source it came from, so you can check it yourself — which is the next step.

## Step 4: Verify before you sign

Per question

Step 3 gave you the brief: the question answered quickly, with every claim cited back to its source. Before you act on it, read the source behind the finding you’ll rely on. You’re the one signing the reply.

**To check the part that matters:**

1. **Find what the question reopens** — the brief lists the parts of your prior review it affects.
2. **Click the citation on the claim you’re relying on** — every claim links back to its source section.
3. **Read the line in the source** — check that the brief quoted it correctly.
4. **Make your call** — the answer is yours to sign once you’ve read the source yourself.

> **Where your judgment applies**
>
> Claude did the prep, but the call is yours. Reading the source line yourself is how you apply your judgment before your name goes on the answer. That habit is what the AI Fluency framework calls **discernment**.
>
> More on the habit: [The 4 Ds of AI Fluency](the-4-ds-behavioral-indicators.md) · [the Framework and Foundations course](https://academy.claude.com/courses/ai-fluency-framework-foundations)

## Step 5: Reply and close the loop

Per question

Once you’ve verified the answer, finish the rest of the work — the part that happens in your other tools. Through connectors to your messaging and project-management tools, Claude can:

- **Reply to your teammate** — with a messaging connector (Gmail, Slack), Claude drafts the response right in the tool you’d send it from.
- **Close out the request** — with a task-tracker connector (Jira, Linear, Asana), Claude posts your decision, links the source, and marks the ticket done.

In Manual mode, Claude asks before it sends or changes anything, unless the tool is set to Always allow. You can do both in one prompt:

> Draft a reply to [the product manager] in [your messaging tool] — my view: [your call on the question]. Then close the ticket in [your task tracker]: post my decision and the brief's list of what the question reopens, link the source review, and mark it done.

## Make it yours

This setup isn’t legal-specific and can work for any role that fields fast questions about past decisions:

- **Support and escalations** — what did we tell this customer last time, and what’s changed since?
- **Compliance and risk** — which assessments does this change reopen?
- **Finance** — what assumptions did we approve in the last forecast, and does the new request hold to them?
- **Engineering on-call** — what did we decide about this system’s failure modes, and does the new alert fit a known one?

**The setup is the same every time:**

1. Get a skill that knows where your decisions are recorded and how you read them — from a plugin you tailor, or one you describe to Claude.
2. Schedule it so the day is sorted before you start it.
3. Run a brief on the question; verify the source line before you sign.
4. Close the loop with a connector so the decision lands where your team can find it.

## Learn more

- [**Introduction to Claude Cowork**](https://academy.claude.com/courses/introduction-to-claude-cowork). Take the full course to dive deeper into the product.
- [**Customize Claude**](customize-claude-cowork.md). Learn how to set up connectors, skills, and instructions.
- [**AI Fluency: Framework and Foundations**](https://academy.claude.com/courses/ai-fluency-framework-foundations). Take the full AI fluency course to work towards effective, efficient, and ethical AI use.
- [**The 4 Ds of AI Fluency**](the-4-ds-behavioral-indicators.md). Learn practical skills and mental models behind building AI fluency.
- [**Use Claude Cowork safely**](../../help/cowork/use-claude-cowork-safely.md). Understand access, approvals, and what Claude can see.
