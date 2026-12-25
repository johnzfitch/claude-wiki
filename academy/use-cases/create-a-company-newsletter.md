---
title: "Create a company newsletter"
source_url: https://academy.claude.com/use-cases/create-a-company-newsletter
description: "Stay informed with a publication-style digest that synthesizes company news from all your channels."
---

# Create a company newsletter

[Open the artifact](https://claude.ai/public/artifacts/5c2b5a3f-69ac-4b56-b54e-9cf60dca5bc7)

## 1. Describe the task

Claude can read across your company channels, identify what matters to you, and package it into a publication-style digest. You get curated company intelligence delivered in a format you'll actually want to read.

Tell Claude which week to summarize and point to the channels or topics that matter most. Ask for an interactive publication with data visualizations showing data and trends.

> Create a weekly digest for Oct 14-20 for my company.
>
> Pull information from relevant channels in my Slack, such as #company-announcements, #product-updates, #leadership, and any other channels where major decisions happened.
>
> Include data visualizations where useful. Use a dense but readable layout. Pack information efficiently and use sophisticated typography and spacing.
>
> Go for a British newspaper aesthetic: no gradients, shadows, rounded corners, or bright colors. Print-like typography with tight leading. Include institutional publishing elements—standfirsts, pull quotes with left borders, desk attributions, sourced charts using Chart.js. This should look hand-crafted by an editorial designer. Include substantive developments formatted like a real publication I'd read on Sunday evening.

## 2. Give Claude context

To create your digest, Claude needs access to your workspaces. Claude can read across all your channels to identify which updates are important to include.

For a more complete view, add additional sources where company information that you want to include lives.

### Required context

In Settings > Connectors, find and enable your [Slack](https://claude.ai/directory/slack) connector and [Google Drive](../../help/connectors/use-google-workspace-connectors.md) and [Gmail](../../help/connectors/use-google-workspace-connectors.md) integrations.

Google Drive documents, coupled with Gmail and Slack discussions, offer both informal and formal information for complete coverage.

- [Google Drive](https://claude.ai/directory/google-drive-drivemcp)
- [Gmail](https://claude.ai/directory/gmail-gmailmcp)
- [Slack](https://claude.ai/directory/slack)

## 3. What Claude creates

Claude reads across all your channels, filters for important discussions, and organizes updates into topic-based sections. You'll receive a clear summary of events, without needing to piece together information from various messages.

> Here's your digest for October 14-20:
>
> [**View your Interactive HTML artifact**](https://claude.ai/public/artifacts/5c2b5a3f-69ac-4b56-b54e-9cf60dca5bc7)
>
> The publication includes:
>
> - Lead story at top with three-tier headline structure and key metrics
> - Section navigation (Briefing, Product, Customers, Company, Outlook)
> - Feature request trends chart comparing Q3 to Q4 (interactive Chart.js bar chart)
> - Customer feedback volume over time (line chart showing requests, positive feedback, issues)
> - Article summaries with desk attribution and read times
> - Metric cards showing revenue closed, pipeline status, key numbers
> - Deal activity cards organized by outcome (closed, pipeline, lost)
>
> You can share the artifact link, convert to PDF for printing, or ask me to post a condensed version to Slack.

## 4. Follow up prompts

Continue the conversation with Claude to refine, expand, or explore further.

### Expand coverage and depth

Add more pages and mimic a full publication. Tell Claude to include more channels in its search and create corresponding sections for each.

> Turn this artifact into a complete online publication with clickable sections and full articles. Give each department its own section with more in-depth analysis, charts, pull quotes, and context.

### Add visualizations

Include charts, tables, or other visual elements to make new data and trends immediately visible.

> Add Chart.js visualizations: customer sentiment (positive vs issues, 4-week trend), engineering velocity (features shipped per week), pipeline breakdown by stage with values. Use line charts for trends, bar charts for comparisons.

## 5. Tricks, tips, and troubleshooting

### Use prompting techniques to trigger specific designs

The prompt includes phrases like "Print-like typography" or "Institutional publishing elements". These descriptions help inspire Claude to design and format your information in a way that mimics digital publications and online news sites. Without them, Claude may default to more basic formatting.

### Share the artifact

After Claude creates an artifact, [share it](../../help/features/share-artifacts.md) with a link. People you invite need a Claude account. If someone requests changes, you can ask Claude to update the artifact.

### Tune preferences over time and create skills

As you discover how you like your content formatted and which channels for sourcing information work best, give Claude feedback and ask to create a [Skill](../../help/features/what-are-skills.md). Learn more about how to [create a custom skill using Claude.](../tutorials/create-skill-claude-through-conversation.md)

## 6. Ready to try for yourself?

Connect your company tools and get a readable digest, so you spend minutes on curated reading instead of hours catching up across channels and platforms.
