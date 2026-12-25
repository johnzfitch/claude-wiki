---
title: "Getting started with Claude for sales"
source_url: https://academy.claude.com/tutorials/getting-started-with-claude-for-sales
description: "What Claude can do for sales teams, how to set it up with your CRM, email, and calendar, and how to try a first task with your team."
---

# Getting started with Claude for sales

In a sales week, time with customers is limited. Preparation, follow-up, and reporting take up much of the rest, and the information for them is spread across your calendar, email, and CRM.

Claude can connect to all three, so it can prepare that work for you and name the thread or record each point came from. It can also turn the same facts into decks and documents you finish with your team. With your tools connected, you can try it on a real task, then put the routine work on a schedule.

## What Claude can do in your sales work

After you give Claude access to your sales tools and work, it can help you create:

- **Decks and documents built from your CRM:** such as a territory review, an account plan, or a customer one-pager.
- **Work you can finish with your team:** your manager or sales engineer can edit a slide or leave a comment asking Claude to make a change.
- **Work that uses your account history:** a project can hold your files and instructions, such as stage definitions and past decks.
- **Prep that’s ready before your day starts:** such as a brief for each call or a weekly pipeline summary, saved as a skill or run on a schedule.

## 1. Get set up once

Setup takes a few minutes. Afterward, chats in your territory project start from your past decks.

### Connect your calendar, email, and CRM

A connector gives Claude access to a tool your team already uses, such as your calendar, email, or CRM. Claude can then search those apps and take actions in them for you, so you don’t have to copy details from one to another.

- **Add connectors:** connect your calendar and email first, then your CRM.
- **Permissions:** in each connected tool, Claude works through [your account](../../help/connectors/connectors-extend-claude-capabilities.md), so it has the same access you do.
- **Approvals:** depending on your permission setting, Claude asks for your approval before an action such as saving a draft or changing a record. Scheduled tasks have their own approval mode, and a new one may be set to act without asking. After you create one, open it and check its mode.

- **[Google Calendar](https://claude.ai/directory/google-calendar-calendarmcp):** The day’s meetings and who is attending.
- **[Gmail](https://claude.ai/directory/gmail-gmailmcp):** Recent threads with the attendees, and follow-up drafts.
- **[Salesforce](https://claude.ai/directory/salesforce-headless-360):** Pipeline reports and opportunities. In beta.
- **[HubSpot](https://claude.ai/directory/hubspot):** Deals and contacts, if HubSpot is your CRM.

If your team uses Outlook, connect Microsoft 365 for email and calendar. You can also [browse all sales connectors](https://claude.ai/directory/department-sales).

### Add the Sales plugin

The Sales plugin adds ready-made skills for call prep, call summaries, pipeline reviews, and forecasts. A skill is a saved set of instructions for one task. Once you’ve added it, you can use these skills in any chat by typing / and the skill’s name. You can also [customize the plugin](how-to-customize-plugins-in-cowork.md) so its skills follow your team’s process.

**[Sales](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=sales):** Sales skills that work with the tools your team already uses, such as your CRM, email, calendar, chat, and call recorder, or with uploaded files. Prep calls, summarize and follow up, research accounts, review deals and pipeline, and write the forecast.

- **`/call-prep`:** Pre-call brief for an upcoming meeting: attendees, account history, prior call context from transcripts, open opportunity status, and suggested discovery questions.
- **`/call-summary`:** Turn a call transcript or call notes into a customer follow-up email draft, an internal chat summary, and proposed CRM updates.

*[The first 2 of 9 skills]*

> **On Team and Enterprise plans**
>
> Your admin chooses which connectors and plugins members can add, and can turn off features such as skills or sharing. If something on this page is missing for you, ask your admin first. Until your CRM is connected, you can attach the pipeline reports as CSV exports.

### Create a project

A project brings together the files you use repeatedly and the instructions you want Claude to follow each time. Each chat you start in the project uses them, so you don’t have to attach or explain them again.

Set up a project for any sales work that relies on the same files and instructions. The example below is a territory project, and the same steps work for a key account, a product line, or renewals.

1. Open [**Projects**](https://claude.ai/projects) and click **New project**.
2. Name the project. If you see a **Project coordinator** switch, make sure it’s off so you can share the project with your team. Then click **Create project**.
3. Add your own versions of the files shown below, or the closest files you have. Copy the instructions below into your project’s instructions, and change the details to match your team.
4. From now on, start new chats about your territory in this project.

On Team and Enterprise plans, you can share [the territory project](../../help/team-features/manage-project-visibility-and-sharing.md) with your team. Everyone works from the same stage definitions, so a stage means the same thing in each deck your manager reviews. Sharing the project doesn’t share your chats in it. Your team can open its files, so leave out any customer file they shouldn’t see.

Enterprise West FY27

- Instructions

  State a fact or figure about an account only if it is in a project file, my email, or the CRM, and put the source and its date beside it. Mark anything else as unconfirmed.

  Keep internal numbers such as pipeline coverage, deal size, forecast category, and discount limits out of anything a customer could read. Don’t send or update anything without asking me first.

- Files 3 files
  - stage-definitions-fy27.pdf
  - q2-fy27-territory-review.pptx
  - northfell-pilot-report.pdf

## 2. Try it on a real task

A good first task can be one you’ve done several times before, so you know what a good result looks like. For instance, at the end of a quarter, you may need to gather the facts and complete the analysis for a territory review. Try asking for:

- **A review deck:** others, such as your manager, can comment on each slide before the meeting.
- **A customer one-pager:** the customer gets a designed page made from the same account facts, with the internal numbers left out.

In your territory project, send a message like this one. Change the quarter, CRM, report names, and customer details to match yours.

**Review deck**

> **The meeting and the form**
>
> Prepare my Q3 territory review for Wednesday’s meeting with my manager and sales leadership. Make it a nine-slide deck my manager can edit, with no more than one chart per slide and a title that states the slide’s point.
>
> **Reports to build from**
>
> Build it from the open-pipeline, closed-won, and closed-lost reports in Salesforce, and from last quarter’s deck and the stage definitions in this project. Take the Q4 plan from last quarter’s deck. Cite the report and its pull date in every footer.
>
> **What leadership looks for**
>
> On the Q4 coverage slide, show open pipeline against plan, and list the largest deals with stage, amount, next step, and a risk flag.
>
> **Assumptions and changes**
>
> Put your assumptions on the last slide. Where a figure is missing or a deal has changed forecast category since last quarter, say so on the slide.

*[Interactive exercise: The Q4 coverage slide of a territory review deck]*

**Customer one-pager**

> **The reader and the form**
>
> Northfell’s controller is taking our pilot to their CFO before the results review on October 13. Make a one-page design the controller can forward as a PDF, written for a CFO who has not been in our meetings.
>
> **The structure of the page**
>
> Put the outcome in the headline. Then show three results with their numbers, the plan with dates and owners, the next step, and my contact details.
>
> **Sources to use and cite**
>
> Take the results from the Northfell pilot report in this project, and the dates from my latest email thread with the controller. Name both at the foot of the page.
>
> **What a customer can’t see**
>
> Leave out pipeline coverage, deal size, forecast category, discount limits, and other customers’ names. Leave out price as well. In your reply, tell me what I should confirm before I send it.

*[Interactive exercise: A one-page summary of pilot results for a customer’s CFO]*

> **Working in PowerPoint**
>
> Add [Claude for PowerPoint](../../claude-apps/office-agents/powerpoint.md) to keep editing the exported deck there.

### Read and evaluate the deck

Once Claude gives you a result, read and evaluate it before you use or share it. Ask Claude to cite its sources, so you can trace each point. Ask it to state its assumptions, so you can see where context may be missing. The message above asks for both.

Check the result in this order:

1. Pipeline numbers change from day to day, so start with the pull date in each footer. Ask Claude to pull the report again if deals have changed since that date.
2. Compare the totals, stages, and risk flags with your CRM and your own view of each deal.
3. Before anything reaches a customer, read it for internal numbers such as pipeline coverage or deal size, and remove any you find.

When something is wrong, tell Claude in the same chat and ask it to correct the deck.

Anthropic’s [AI Fluency course](https://academy.claude.com/courses/ai-fluency-framework-foundations) calls this kind of evaluation discernment. Any price or commitment you give a customer is your decision.

### Share the deck with your team

Using Claude Slides, you can share and edit a deck with your team directly in Claude. Other people [can’t open a new deck](../../help/features/share-artifacts.md) until you share it.

Click **Share**, add others, such as your manager and your sales engineer, and give them edit access. Each of them can change a slide themselves or leave a comment asking Claude to make a change. If Claude doesn’t respond to a comment, paste it into the chat where you built the deck.

*[Interactive exercise: A manager, Claude, and a sales engineer finish a review slide]*

### Send the one-pager to the customer

A PDF works for any customer. Export the one-pager as a PDF and attach the file to your email. Your organization’s settings decide whether decks and designs can be [shared with people outside it](../../help/team-features/artifacts-admin-team-enterprise-plans.md). Anyone you invite by email also needs a Claude account.

The examples on this page use fictional companies, people, and figures.

## 3. Keep what worked for next time

Save the review request as a skill, then put call briefs on a schedule.

### Save the review request as a skill

Saved as a skill, the request that built this deck can build next quarter’s deck too.

1. In the chat where you built the deck, send a message like this one. It turns your conversation into a repeatable skill called territory-review.
2. Save the skill when Claude finishes. If skills are off for you, keep your first message and reuse it instead.
3. Test it once. In a new chat in the project, type /territory-review, name the same quarter, and compare the two decks.
4. Next quarter, type /territory-review in the project and name the quarter.

> Save the way we built this deck as a skill named territory-review. It should ask which quarter to cover, use the same Salesforce reports and stage definitions, cite the report and its pull date in every footer, and end with a slide of assumptions.

**/territory-review:** Build the quarterly territory review deck.

1. Ask which quarter to cover.
2. Use the same Salesforce reports and stage definitions.
3. Cite the report and its pull date in every footer.
4. End with a slide of assumptions.

### Share the skill with your team

A skill packages your process, so others can run it on their own territories and get decks in the same format. On Team and Enterprise plans, unless skill sharing is off for your organization, [share the skill](../../help/features/use-skills-in-claude.md) with your team. If the skill is off for a teammate, they turn it on before the first use.

### Put call briefs on a schedule

For tasks you do on a regular schedule, such as call briefs each morning or a weekly pipeline summary, you can have Claude run them as [scheduled tasks](../../help/cowork/schedule-recurring-tasks-claude-cowork.md). Ask for the day’s briefs in a chat first. When they read the way you want, set the same request up as a task like this one. Check a point against its source before you use it on a call.

To set it up, describe the task and how often it should run. Review what Claude proposes, then click **Schedule**. If Claude doesn’t propose a schedule, click **Open Scheduled** below, then **New task**, then **Create with Claude**. If a connector tool needs your approval during a run, the run may wait for your answer or finish without that tool.

Scheduled

Weekday call briefs

Write a brief for each meeting on my calendar today with anyone outside my company. Say who is attending, how our last email thread ended, and which opportunities are open in Salesforce, and name the source of each point. Put the briefs in one doc. Don’t send or schedule anything.

Active · Weekdays at 7:30 AM

## 4. Where to go next

- [**Prepare for sales deals**](../use-cases/prepare-for-sales-deals.md): details on comparable opportunities from your CRM, ready before a sales conversation.
- [**Create a sales proposal presentation**](../use-cases/create-a-sales-proposal-presentation.md): a client proposal deck that you refine with Claude.
- [**Research any account before the first call**](claude-cowork-sales-account-research.md): a video walkthrough of one sales task, from the account brief to the write-up after the call.
