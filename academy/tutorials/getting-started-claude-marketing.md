---
title: "Getting started with Claude for marketing"
source_url: https://academy.claude.com/tutorials/getting-started-with-claude-for-marketing
description: "What Claude can do for marketing teams, how to set it up with your brand and channel tools, and how to try a first task with your team."
---

# Getting started with Claude for marketing

Marketing work mixes writing, design, and data. A launch needs copy, graphics, and a readout of the results.

Claude can help with each of these. With your brand guidelines and approved wording, it can draft copy and lay out designs in your brand. With your channel tools connected, it can build the readout. With that setup in place, you can finish a launch task with your team and reuse what worked.

## What Claude can do in your marketing work

After you give Claude access to your marketing tools and work, it can help you create:

- **On-brand work in the format you need:** such as launch graphics, a campaign brief, or a results deck, made to your brand guidelines.
- **Pieces your team can review in one place:** others can edit the design directly or leave a comment asking Claude to make the change.
- **Work that follows your brand and approved wording:** a project can hold your files and instructions, such as guidelines and approved claims.
- **Recurring reports, ready on time:** such as a weekly channel readout or a monthly campaign report, saved as a skill or run on a schedule.

## 1. Get set up once

After setup, chats in your brand project include your brand guidelines and your approved lines, without you pasting anything in.

### Connect HubSpot, Amplitude, and Google Drive

A connector gives Claude access to a tool your team already uses, such as HubSpot. Claude can then look up your channel numbers, so you don’t have to export and upload them first.

- **Add connectors:** connect HubSpot and Amplitude first, then Google Drive.
- **Permissions:** in each connected tool, Claude works through your account, so it has the same access you do.
- **Approvals:** depending on your permission setting, Claude asks for your approval before an action such as saving a draft or changing a record. Scheduled tasks have their own approval mode, and a new one may be set to act without asking. After you create one, open it and check its mode.

- **[HubSpot](https://claude.ai/directory/hubspot):** Email results and campaign data for the launch readout.
- **[Amplitude](https://claude.ai/directory/amplitude):** Sign-ups and product numbers for the Monday readout.
- **[Canva](https://claude.ai/directory/canva):** Designs and templates your team keeps in Canva.
- **[Google Drive](https://claude.ai/directory/google-drive-drivemcp):** Past launch decks, published posts, and your metric definitions.

If your team uses other tools, [browse all marketing connectors](https://claude.ai/directory/department-marketing).

### Create a brand project

A project keeps the files and instructions you reuse in one place, and each chat you start there uses them. The example below is a project for your brand. You could also make one for a single launch or a long-running campaign.

1. Open [**Projects**](https://claude.ai/projects) and click **New project**.
2. Name the project. If you see a **Project coordinator** switch, make sure it’s off so you can share the project with your team. Then click **Create project**.
3. Add your own versions of the files shown below, or the closest files you have. Mark the approved quote and numbers in the customer story. Copy the instructions below into your project’s instructions, and change the details to match your team.
4. From now on, start new chats about launch work in this project.

On Team and Enterprise plans, you can [share the project](../../help/team-features/manage-project-visibility-and-sharing.md) with your team, such as the channel leads, so they write from the same files. Everyone you share it with can open those files, so leave out anything embargoed that they shouldn’t see yet.

Brand voice

- Instructions

  Treat the brand guidelines as rules and use approved lines word for word. Take quotes, figures, and customer names only from the files in this project, and tell me when they don’t have what a piece needs.

  Anything in a file marked DRAFT or EMBARGOED stays out of copy until I say it is public. Do not post or send anything.

- Files 3 files
  - approved-lines.md
  - brand-guidelines.pdf
  - q2-customer-story.docx

### Add the Marketing plugin

A brand review or a performance report follows the same steps each time. A skill is those steps written down for Claude. The Marketing plugin adds a set of marketing skills at once. Once you’ve added it, you can use these skills in any chat by typing / and the skill’s name. You can also [customize the plugin](how-to-customize-plugins-in-cowork.md) so its skills follow your team’s process.

**[Marketing](https://claude.ai/desktop/customize/plugins/new?marketplace=github.com%2Fanthropics%2Fknowledge-work-plugins&plugin=marketing):** Create content, plan campaigns, and analyze performance across marketing channels. Maintain brand voice consistency, track competitors, and report on what’s working.

- **`/brand-review`:** Review content against your brand voice, style guide, and messaging pillars.
- **`/performance-report`:** Build a marketing performance report with key metrics, trend analysis, wins and misses, and prioritized recommendations.

*[The first 2 of 7 skills]*

> **On Team and Enterprise plans**
>
> Your admin chooses which connectors and plugins members can add, and can turn off features such as skills or sharing. If something on this page is missing for you, ask your admin first. The first task needs only your project files, so you can start while you wait.

## 2. Try it on a real task

In your brand project, with your tools connected and your files added, Claude has the context it needs to work on your marketing tasks.

A good first task can draw on your project files and be something you can easily check. For instance, try sending a message like the one below. It asks for a few designs for an upcoming launch that draw on your brand guidelines, customer quotes, and messaging. Change the formats and file names to match your launch.

You can use Claude Design in any chat with Claude. The design opens beside the chat as three artboards on one canvas.

> **Name each artboard you need**
>
> Lay out the launch graphics for our fall release as one design that follows our brand guidelines, with three artboards: a LinkedIn square, a LinkedIn wide image, and a US Letter one-pager for sales. I’ll share it with the brand lead and the growth lead for comments.
>
> **Say which wording is approved**
>
> Use the quote and numbers marked approved in q2-customer-story.docx, with the customer’s name and title, and the product line from approved-lines.md word for word. In your reply, cite the paragraph or line each one came from.
>
> **Ask which words are Claude’s own**
>
> List any assumptions you made, including any wording that is yours. Where an artboard needs something those files don’t have, say so on the artboard and leave the space empty.

*[Interactive exercise: Launch graphics as a Claude design with three artboards]*

> **Design systems (beta)**
>
> A [design system](../../help/features/set-up-design-system-claude-design.md) gives Claude your brand’s colors, type, and logos to use in new designs and decks.

### Read and evaluate the design

Once Claude gives you a result, read and evaluate it before you use or share it. Ask Claude to cite its sources, so you can trace each point. Ask it to state its assumptions, so you can see where context may be missing. The message above asks for both.

Check the result in this order:

1. Compare each quote, number, and line with the file it came from, word for word.
2. Read Claude’s list of its own wording, and get those words approved or replace them.

When something is wrong, tell Claude in the same chat and ask it to correct the design. In this example the headline isn’t an approved line, and the brand lead catches it in the film below.

Anthropic’s [AI Fluency course](https://academy.claude.com/courses/ai-fluency-framework-foundations) calls this kind of evaluation discernment. A posted graphic is hard to correct, so check the design before you export. Your team decides what the company claims in public.

### Share the design with your team

Using Claude Design, you can share a design and work on it with your team directly in Claude. Other people can’t open a design until you share it.

Click **Share**, add others, such as your brand lead and growth lead, and give them edit access. To leave a comment for Claude, click **Comment**, click the part of the design you mean, and write what you want changed. Make sure **Send to Claude** is checked and post it. If Claude doesn’t respond to a comment, paste it into the chat where you made the design.

*[Interactive exercise: A brand lead, a growth lead, and Claude work on the shared design]*

The examples on this page use fictional companies, people, and figures.

## 3. Keep what worked for next time

Save the process as a skill, share it with your team, then put Monday’s channel readout on a schedule.

### Save your launch design process as a skill

Say you’ve pulled from across your sources to make a launch design you’re happy with, and you followed up with Claude to adjust, review, or improve it to your standards. You can save that process as a skill, so Claude can apply the same steps the next time you make a launch design.

1. In the same chat where you made the design, ask Claude to create a skill from the process, with a message like this one. It can turn your conversation into a repeatable skill, named something like launch-design-process.
2. Save the skill when Claude finishes. If skills are off for you, keep your first message and reuse it instead.
3. Test it once. In a new chat in the project, name the same launch, type /launch-design-process, and compare the two designs.
4. For your next launch, name it in a new chat in the project and type /launch-design-process. Claude can apply the same process to the new launch.

> Turn the process we followed for this design into a skill called launch-design-process. For any launch I name, it should lay out the artboards I ask for to our brand guidelines, and use the approved quotes, numbers, and product lines word for word. It should cite where each one came from, apply the corrections I gave you in this chat, and list any wording that is its own.

/launch-design-process

1. Lay out the requested artboards to the brand guidelines.
2. Use the approved quotes, numbers, and product lines word for word.
3. Cite where each one came from.
4. Apply the corrections from the first launch design.
5. List any wording that is Claude’s own.

### Share the skill with your team

A skill packages your process, so others can run it on their own launch work and get results in the same format. A shared skill is view-only, so your team, such as the channel leads, runs the process as you wrote it. On Team and Enterprise plans, unless skill sharing is off for your organization, you can [share the skill](../../help/features/use-skills-in-claude.md) with specific people, or publish it to the organization if your admin allows it. If the skill is off for someone you share it with, they turn it on before the first use.

### Put Monday’s channel readout on a schedule

For tasks you do on a regular schedule, such as a weekly channel readout or a monthly campaign report, you can have Claude run them as [scheduled tasks](../../help/cowork/schedule-recurring-tasks-claude-cowork.md). Check the numbers against the reports before you present them.

To set it up, describe the task and how often it should run. Review what Claude proposes, then click **Schedule**. If Claude doesn’t propose a schedule, click **Open Scheduled** below, then **New task**, then **Create with Claude**. If a connector tool needs your approval during a run, the run may wait for your answer or finish without that tool. Change the folder and file names in the example to ones Claude can open through your connectors.

Scheduled

Monday channel readout

Compare last week’s email, paid, and organic numbers in HubSpot and Amplitude with the week before, using metric-definitions.md in the Marketing folder in Drive. Make slides for the growth meeting, label each number with the report it came from, and say what the data can’t explain. Do not post or send anything.

Active · Every Monday at 8:00 AM

> **Working in PowerPoint**
>
> Add [Claude for PowerPoint](../../claude-apps/office-agents/powerpoint.md) to work on the readout in your deck.

## 4. Where to go next

- [**Making slides and presentations with Claude**](claude-design-presentations-slide-decks.md): how to make a deck with Claude Slides.
- [**Set up a weekly marketing review on a schedule**](claude-cowork-marketing-ops-review.md): the setup for a scheduled readout, shown on video.
