---
title: "HubSpot Sales"
source_url: https://claude.com/marketplace/plugins/hubspot-sales
description: "HubSpot sales workflows: contact import, call prep, daily brief, follow-up drafting, call logging, contact lookup, and pipeline overview"
updated: 2026-12-28
---

# HubSpot Sales

HubSpot sales workflows: contact import, call prep, daily brief, follow-up drafting, call logging, contact lookup, and pipeline overview

[Add to Claude](https://claude.ai/plugins/id/7584b919-775a-44f4-9752-9a336c117d55%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install hubspot-sales@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Sales, Contacts and leads, Email and messages, Tickets and tasks
- **Source:** [GitHub](https://github.com/hubspot/hubspot-mcp-plugins/tree/HEAD/HubSpot-Sales)
- **Listed:** August 2026

Run your HubSpot sales workflow directly from Claude. Adds skills that cover the full sales day: import contacts and deals into HubSpot, get a prioritised morning brief, prep for any call with full CRM context, draft personalised follow-ups grounded in deal history, log calls and update records by describing what happened, and review your pipeline to surface stalling deals. Everything writes back to HubSpot.

## What’s included

### Connectors

- **HubSpot** (Auto-connect): Connects to mcp.hubspot.com
  - Plugin URL: `https://mcp.hubspot.com/anthropic`
  - Sign-in: Required
  - Tools: `get_crm_objects`, `manage_crm_objects`, `search_crm_objects`, `query_crm_data`, `search_owners`, `discover_hubspot_schema`, `get_properties`, `search_properties`, `manage_custom_properties`, `manage_custom_pipelines`, `manage_custom_object_types`, `manage_segment`, `query_segments`, `search_communications`, `search_conversations`, `get_conversation_channel_metadata`, `get_social_channels`, `read_social_posts`, `manage_social_posts`, `get_social_post_analytics`, `manage_marketing_email`, `get_marketing_email_analytics`, `manage_website_page`, `manage_landing_page`, `manage_blog_post`, `get_content_analytics_report`, `import-claude-design-from-url`, `manage_campaign_objects`, `read_campaign_data`, `get_campaign_attribution_reports`, `get_aeo_metrics`, `manage_aeo_prompts`, `manage_aeo_recommendations`, `manage_saved_reports`, `search_intent_signals`, `get_task`, `update_task`, `get_organization_details`, `get_user_details`, `manage_onboarding`, `tool_guidance`, `render_asset`, `render_hubspot_home`, `show_feedback_form`

### Skills

- **call-prep**: Prepares a focused brief before a sales call or meeting. Pulls CRM history, open deals, recent notes, email threads, and company news. Falls back to calendar and email if the contact isn't in HubSpot…
- **contact-lookup**: Pulls a full view of a contact from HubSpot — deal status, lifecycle stage, last interaction, notes, tasks, and associated company. Returns a clean summary in chat. ALWAYS use this skill when the user…
- **daily-brief**: Generates a prioritised daily brief from HubSpot data plus any connected apps (calendar, email, Slack, meeting notes). Shows today's meetings, surfaces GTM tasks with effort-aware scheduling, deduplic…
- **follow-up**: Drafts a personalised follow-up or outreach email for a named contact, grounded in HubSpot deal context, recent notes, and email history. Opens HubSpot with the email pre-populated so the rep can revi…
- **hubspot**: Main HubSpot assistant and entry point for all CRM tasks. Handles direct lookups, stats, quick field updates, and how-to questions — and routes to specialized skills (call-prep, daily-brief, follow-up…
- **import-contacts**: Imports contacts into HubSpot from any source — a CSV file, a pasted list, or data from connected apps like Gmail. Handles field mapping, duplicate detection, batch import, and company association. AL…
- **log-call**: Logs a call, meeting, or conversation against a HubSpot contact. Writes a note, updates deal stage, next step, close date, and priority, updates contact lead status and lifecycle stage, and creates a…
- **onboarding**: Guided setup for a new or empty HubSpot portal. Captures sales goals and imports initial contacts to get the user started quickly. ALWAYS use this skill when the user is setting up HubSpot for the fir…
- **pipeline-pulse**: Quick pipeline snapshot — deals by stage, activity age, next step status, and closing timeline. Surfaces deals with no next step, highlights stalled deals, and proactively generates follow-up tasks yo…

### Agents

- **account-research**: Performs parallel research on a HubSpot contact and their company. Pulls CRM data, deals, notes, tasks, email history, and company context simultaneously, then returns a structured summary ready for u…
- **brief-fetcher**: Runs 4–6 parallel data fetches to power the Daily Brief skill. Queries HubSpot for cold contacts, overdue tasks, and stalling deals, plus any available connectors (email, calendar, Slack). Returns a s…
