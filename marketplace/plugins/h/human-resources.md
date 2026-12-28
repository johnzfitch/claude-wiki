---
title: "Human Resources"
source_url: https://claude.com/marketplace/plugins/human-resources
description: "Streamline people operations — recruiting, onboarding, performance reviews, compensation analysis, and policy guidance. Maintain compliance and keep your team running smoothly."
updated: 2026-12-28
---

# Human Resources

Streamline people operations — recruiting, onboarding, performance reviews, compensation analysis, and policy guidance. Maintain compliance and keep your team running smoothly.

[Add to Claude](https://claude.ai/plugins/id/a9d3f105-3efb-4f01-a4c7-ec815bdd16e0%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=human-resources)
- **Categories:** HR, Contacts and leads, Finances, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/human-resources)
- **Listed:** February 2026

Streamline people operations — recruiting, onboarding, performance reviews, compensation analysis, and policy guidance.

You can use Human Resources to:

**Performance Review:**  
"Draft a performance review summary based on this quarter's goals and feedback"

**Compensation Analysis:**  
"Benchmark our senior engineer compensation against market data"

**Onboarding:**  
"Create a 30-60-90 day onboarding plan for a new product manager"

**Policy Guidance:**  
"Summarize our PTO policy and how it applies to part-time employees"

## What’s included

### Connectors

- **Atlassian** (Auto-connect): Connects to mcp.atlassian.com
  - Plugin URL: `https://mcp.atlassian.com/v2/mcp`
  - Sign-in: Required
  - Tools: `atlassianUserInfo`, `getAccessibleAtlassianResources`, `discover`, `executeRead`, `executeWrite`, `executeDestructive`, `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment`, `searchJiraIssuesUsingJql`, `getConfluenceContent`, `createConfluenceContent`, `updateConfluenceContent`, `searchConfluence`, `getTeamworkGraphContext`, `getTeamworkGraphObject`, `addTeamworkGraphContext`, `search`, `getLoomVideo`
- **Gmail**: Sends data to another service
  - Plugin URL: `https://gmailmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `create_draft`, `create_filter`, `create_label`, `delete_label`, `forward`, `get_message`, `get_thread`, `label_message`, `label_thread`, `list_drafts`, `list_filters`, `list_labels`, `mark_message_spam`, `mark_thread_spam`, `reply`, `search_threads`, `send_message`, `trash_message`, `trash_thread`, `unlabel_message`, `unlabel_thread`, `unmark_message_spam`, `unmark_thread_spam`, `untrash_message`, `untrash_thread`, `update_draft`, `update_label`
- **Google Calendar**: Sends data to another service
  - Plugin URL: `https://calendarmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `create_event`, `delete_event`, `get_event`, `list_calendars`, `list_events`, `respond_to_event`, `search_events`, `suggest_time`, `update_event`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **comp-analysis**: Analyze compensation — benchmarking, band placement, and equity modeling. Trigger with "what should we pay a [role]", "is this offer competitive", "model this equity grant", or when uploading comp dat…
- **draft-offer**: Draft an offer letter with comp details and terms. Use when a candidate is ready for an offer, assembling a total comp package (base, equity, signing bonus), writing the offer letter text itself, or p…
- **interview-prep**: Create structured interview plans with competency-based questions and scorecards. Trigger with "interview plan for", "interview questions for", "how should we interview", "scorecard for", or when the…
- **onboarding**: Generate an onboarding checklist and first-week plan for a new hire. Use when someone has a start date coming up, building the pre-start task list (accounts, equipment, buddy), scheduling Day 1 and We…
- **org-planning**: Headcount planning, org design, and team structure optimization. Trigger with "org planning", "headcount plan", "team structure", "reorg", "who should we hire next", or when the user is thinking about…
- **people-report**: Generate headcount, attrition, diversity, or org health reports. Use when pulling a headcount snapshot for leadership, analyzing turnover trends by team, preparing diversity representation metrics, or…
- **performance-review**: Structure a performance review with self-assessment, manager template, and calibration prep. Use when review season kicks off and you need a self-assessment template, writing a manager review for a di…
- **policy-lookup**: Find and explain company policies in plain language. Trigger with "what's our PTO policy", "can I work remotely from another country", "how do expenses work", or any plain-language question about bene…
- **recruiting-pipeline**: Track and manage recruiting pipeline stages. Trigger with "recruiting update", "candidate pipeline", "how many candidates", "hiring status", or when the user discusses sourcing, screening, interviewin…
