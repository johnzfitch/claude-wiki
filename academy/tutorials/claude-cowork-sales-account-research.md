---
title: "Using Claude for sales: research any account before the first call"
source_url: https://academy.claude.com/tutorials/using-claude-cowork-for-sales-account-research
description: "Before a first call, Claude pulls everything you’d want to know about an account into one brief. You go into the call already knowing the account, and the recap is written for you afterward."
---

# Using Claude for sales: research any account before the first call

*[Video]*

*This video shows Claude in Cowork. If you don’t see Cowork, start a new conversation in Claude and follow the same steps.*

**Watch the full workflow in the video, then follow the steps below to set it up yourself.**

**In the video** — Brittney, an account executive, preps for a first call: who the customer is, what they’re building, their spend, the risks. A skill she built pulls it together in minutes; after the call, a second skill turns the transcript into the follow-up work.

> If you haven’t set up Claude yet, start with [Getting started with Claude](getting-started-with-claude.md), then [Customize Claude](customize-claude-cowork.md) for connectors and skills.
>
> To dive deeper, take the full [Introduction to Claude Cowork course](https://academy.claude.com/courses/introduction-to-claude-cowork).

## Step 1: Set up the account-research skill

Set up once

The skill is what turns a one-line prompt into a full account brief — it tells Claude what you’d want to know walking into a first call, which tools have it, and how to lay the brief out. The [Sales plugin](https://claude.ai/desktop/customize/plugins/new?marketplace=https%3A%2F%2Fgithub.com%2Fanthropics%2Fknowledge-work-plugins&plugin=sales) ships with an `account-research` skill already built. You add the plugin, point it at your tools, and tell Claude to tailor it to your company.

**Add the plugin and set it up:**

1. **Open the [Sales plugin](https://claude.ai/desktop/customize/plugins/new?marketplace=https%3A%2F%2Fgithub.com%2Fanthropics%2Fknowledge-work-plugins&plugin=sales)** and add it. The plugin comes with the `account-research` skill, built on how a working sales team uses it.
2. **[Connect the tools](https://claude.ai/desktop/customize/connectors)** you use. Out of the box, the skill reads your CRM (like [HubSpot](https://claude.ai/desktop/directory/hubspot) or [Salesforce](https://claude.ai/desktop/directory/salesforce-headless-360)), data enrichment tools, and the web. The debrief in Step 3 reads the call transcript (connect your call recorder, or paste it in) and your CRM, and uses email and chat for the follow-up drafts. For anything else you want in the brief, like a data warehouse, connect it and name it when you tailor the skill below.
3. **In the chat bar**, pick a place Claude can read, edit, and save to: a working folder if you're in the desktop app, or a project. The brief lands there before the call and the debrief goes next to it after, so over time it becomes the account’s history.

With the plugin added and your tools connected, tell Claude to tailor the skill to your company — your systems, the signals that matter, and the brief format you read fastest:

> Customize the account-research skill from the Sales plugin for my company. My accounts are [the kind of customers I sell to] — ask me about my CRM and data sources, the signals that matter for my deals, and the brief format I read fastest.

Claude walks you through what information to pull, which connected tools to look through, and how you want the brief laid out, then rewrites the skill to match. Claude shows the result as a file card. Select **Save plugin** to add it to your account. Once the skill is built, try running it on an account you already know, compare what comes back to how you’d write it on your own, and tell Claude to fix anything it missed.

## Step 2: Run the account brief before the call

Before each call

The skill is set up and your tools are connected. Now, the morning of a first call, open Claude, type `/`, pick the `account-research` skill, and name the account:

> /account-research [the account name]

Claude reads the sources you built into the skill and writes one brief to the folder or project you picked: spend trajectory, the stakeholder map, what they’ve adopted, open deals, and the risk signals worth knowing before you’re in the room. You walk in with real context, so the first conversation is about strategy instead of getting oriented.

## Step 3: Run the debrief after the call

After each call

After the meeting you prepped for, come back to the same conversation, where your account context is still loaded. The Sales plugin’s `call-summary` skill reads the call transcript and turns it into your follow-up work.

Set it up the way you set up account research in step 1: customize it to the follow-up you actually send — your action items, an internal message for the team, a customer follow-up. Once it’s tailored, type `/` and run it:

> /call-summary [the account name]

From the transcript, Claude drafts three pieces:

- **Action items** — a checklist, saved straight to your working folder
- **Team message** — key takeaways, next steps, and owners for your account channel
- **Customer follow-up** — a recap and next steps, drafted in your voice

## Make it yours

This setup fits any role that walks into a meeting needing more context than they have:

- **Customer success** before a renewal or escalation — usage history, support tickets, the account’s chat channel
- **Partnerships** before a first meeting — deal history, public news, what’s been discussed internally
- **Recruiting** before a panel — the candidate’s portfolio, prior interview notes, the role’s requirements
- **Corporate development** before a diligence call — public filings, prior internal analysis, market signals

**The setup is the same every time:**

1. Start a task in Claude and describe what you’d want to know walking in — the sources, the signals, the format.
2. Ask Claude to write it as a skill; run it on something you already know and refine.
3. Connect the tools it names and pick a working folder or a project.
4. Run it with one line before each meeting; run the debrief skill after.

Claude does the gathering. The judgment about what to do with it is yours.

## Learn more

- [**Introduction to Claude Cowork**](https://academy.claude.com/courses/introduction-to-claude-cowork). Take the full course to dive deeper into the product.
- [**Customize Claude**](customize-claude-cowork.md). Learn how to set up connectors, skills, and instructions.
- [**AI Fluency: Framework and Foundations**](https://academy.claude.com/courses/ai-fluency-framework-foundations). Take the full AI fluency course to work towards effective, efficient, and ethical AI use.
- [**The 4 Ds of AI Fluency**](the-4-ds-behavioral-indicators.md). Learn practical skills and mental models behind building AI fluency.
- [**Use Claude Cowork safely**](../../help/cowork/use-claude-cowork-safely.md). Understand access, approvals, and what Claude can see.
