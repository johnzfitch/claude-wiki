---
title: "Generate project status reports"
source_url: https://academy.claude.com/use-cases/generate-project-status-reports
description: "Pull status updates from your emails, Slack channels, meeting notes, and project tools to create a tracker that shows who's working on what, what's blocked, and where things stand—all in one place."
---

# Generate project status reports

## 1. Describe the task

Status reporting often means sifting through your various tools and messages to find updates and decisions. Claude simplifies this by querying multiple data sources at once, extracting information from different formats, and creating organized reports. This turns hours of manual work into minutes.

Ask Claude to pull information from your connected tools and create a tracker that consolidates everything. The key is being specific about what you need tracked and where to look.

> I need to consolidate project status from multiple sources into a task tracker.
>
> Pull information from:
>
> - Gmail (past 2 weeks, search "Project Hermes")
> - Slack #hermes-sprint channel
> - Google Drive "Project Hermes" folder
> - Recent calendar meetings
>
> For each task, I need to see:
>
> - Who owns it and what they're working on
> - Current status (not started, in progress, blocked, done)
> - Any blockers and how long they've been stuck
> - Notes from their updates about plans and challenges
>
> Create an Excel tracker and include these features: visual status indicators, cell comments with context from sources (so I can hover and see the details), dropdown menus for status and priority (to make updates easy), and data bars showing progress visually.
>
> The tracker should make it obvious at a glance where the problems are and who needs help.

## 2. Give Claude context

Enable [connectors](../../blog/2025/connectors-directory.md) and [integrations](../../help/connectors/connectors-extend-claude-capabilities.md) to give Claude direct access to your tools as live data sources, not just pasted snippets.

### Required context

Once you’ve connected your [Google Drive](../../help/connectors/use-google-workspace-connectors.md), [Gmail, Google Calendar](../../help/connectors/use-google-workspace-connectors.md), and [Slack](https://claude.ai/directory/slack) tools, make sure they are toggled on in the chat bar settings.

Claude can then access your email threads, Drive file updates, calendar events, and Slack conversations to piece together what's actually happening with your project.

- [Google Drive](https://claude.ai/directory/google-drive-drivemcp)
- [Gmail](https://claude.ai/directory/gmail-gmailmcp)

## 3. What Claude creates

Claude searches your connected tools, finds status updates from different sources, reconciles them into a single view, and creates an Excel tracker with visual indicators and context in cell comments.

> I've searched your connected tools for Project Hermes updates and created a consolidated tracker.
>
> Found across your tools:
>
> - 147 Gmail messages mentioning Project Hermes
> - 312 Slack messages in #hermes-sprint
> - 23 documents in Google Drive /Project Hermes folder
> - 18 calendar meetings with "Hermes" in the title
>
> Key insights from consolidation:
>
> - Sarah said "80% done" in Slack but mentioned complexity in her 1-on-1 notes, so I adjusted to 45% in the tracker
> - Mike's been blocked on API spec for 4 days (mentioned in Slack Nov 1, still blocked Nov 4)
> - Lisa's approval escalated to VP Engineering (email thread shows 3 escalation attempts)
> - Team consensus from standup: data migration is highest risk item
> - I’ve created a spreadsheet file with 25 tasks, visual indicators, and cell comments with context from all sources.

## 4. Follow up prompts

Continue the conversation with Claude to refine, expand, or explore further.

### Deep dive blockers

Pull all related conversations about a blocker to understand the full context.

> The tracker shows Lisa's been blocked on approval for 4 days. Find every mention of this blocker across Slack, email, and meeting notes. I need to see the complete escalation history and current status.

### Create weekly status report

Generate an executive summary from the tracker data.

> Using the task tracker data, create a one-page status report for leadership. Include: overall progress percentage, number of blockers, which workstreams are at risk, and top 3 items that need executive attention.

## 5. Tricks, tips, and troubleshooting

### Create a Skill for recurring reports

Create a custom [skill](../../help/features/what-are-skills.md) for generating status reports to embed all the steps involved in the process. Once created, you can use the skill anywhere in Claude by referencing its name or description. This triggers Claude to run the workflow automatically.

### Specify how to handle missing information

If Claude can't find certain information—maybe there's no Slack discussion or Drive files haven't been updated—it's better to say "no progress documented" than to have gaps silently smoothed over. In your prompt, you can specify: "If you don't find information for a work stream, note that explicitly rather than omitting it."

### Add visual polish

Claude can opt for certain default fonts, colors, and styles. For differentiated outputs, you can request changes: "Choose a color scheme that's unique and aesthetically beautiful—avoid standard blues and grays," or "Select typography that feels modern and confident, not generic corporate." Specificity drives better design.

## 6. Ready to try for yourself?

Work with Claude to consolidate information between your project tools so you can focus on making decisions instead of copy and pasting into documents.
