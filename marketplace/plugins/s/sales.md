---
title: "Sales"
source_url: https://claude.com/marketplace/plugins/sales
description: "Prep calls, summarize and follow up, research accounts, review deals and pipeline, and write the forecast, using the CRM, email, calendar and chat tools your team already uses, or uploaded files. Updates records, drafts or sends email, posts to chat and books meetings when you ask."
updated: 2026-12-28
---

# Sales

Prep calls, summarize and follow up, research accounts, review deals and pipeline, and write the forecast, using the CRM, email, calendar and chat tools your team already uses, or uploaded files. Updates records, drafts or sends email, posts to chat and books meetings when you ask.

[Add to Claude](https://claude.ai/plugins/id/000c6780-fb60-4cfc-8009-e37a7d8578b9%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=sales)
- **Categories:** Sales, APIs, Contacts and leads, Email and messages, Files and documents, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/sales)
- **Listed:** January 2026

Sales helps with prospecting, outreach, pipeline management, call preparation, and deal strategy. Every command works standalone with web search and your input, and gets supercharged when you connect your CRM, email, and other tools.

Use `/call-summary` to process call notes or transcripts into structured summaries with action items and draft follow-ups. Use `/forecast` to generate weighted sales forecasts with best/likely/worst scenarios from a CSV or pipeline description, and `/pipeline-review` to analyze pipeline health, flag risks like stale deals, and get a weekly action plan.

The plugin's skills activate automatically when relevant: account research for company intel and key contacts, call prep with suggested agendas and discovery questions, daily briefings with pipeline alerts, research-first outreach drafting, and competitive intelligence with differentiation matrices and sales talk tracks.

Connect your CRM, call transcription platform, enrichment tools, and chat via MCP for richer context — or work standalone by pasting notes, uploading CSVs, and describing your situation.

## What’s included

### Connectors

- **Apollo** (Auto-connect): Connects to mcp.apollo.io
  - Plugin URL: `https://mcp.apollo.io/mcp`
  - Sign-in: Required
  - Tools: `apollo_enrich_organization`, `apollo_enrich_person`, `apollo_bulk_enrich_people`, `apollo_search_people`, `apollo_search_organizations`, `apollo_search_contacts`, `apollo_get_job_postings`, `apollo_create_contacts`, `apollo_update_contacts`, `apollo_search_sequences`, `apollo_add_contacts_to_sequence`, `apollo_remove_contacts_from_sequence`, `apollo_list_email_accounts`
- **Atlassian** (Auto-connect): Connects to mcp.atlassian.com
  - Plugin URL: `https://mcp.atlassian.com/v2/mcp`
  - Sign-in: Required
  - Tools: `atlassianUserInfo`, `getAccessibleAtlassianResources`, `discover`, `executeRead`, `executeWrite`, `executeDestructive`, `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment`, `searchJiraIssuesUsingJql`, `getConfluenceContent`, `createConfluenceContent`, `updateConfluenceContent`, `searchConfluence`, `getTeamworkGraphContext`, `getTeamworkGraphObject`, `addTeamworkGraphContext`, `search`, `getLoomVideo`
- **Calendly**: Connects to mcp.calendly.com
  - Plugin URL: `https://mcp.calendly.com/`
  - Sign-in: Required
  - Tools: `event_types-create_event_type`, `event_types-update_event_type`, `event_types-list_event_types`, `event_types-get_event_type`, `event_types-list_event_type_available_times`, `event_types-list_event_type_availability_schedule`, `event_types-update_event_type_availability_schedule`, `locations-list_user_meeting_locations`, `meetings-list_events`, `meetings-get_event`, `meetings-cancel_event`, `meetings-create_invitee`, `meetings-list_event_invitees`, `meetings-get_event_invitee`, `scheduling_links-create_single_use_scheduling_link`, `shares-create_share`, `availability-list_user_availability_schedules`, `availability-get_user_availability_schedule`, `availability-list_user_busy_times`, `meetings-create_invitee_no_show`, `meetings-get_invitee_no_show`, `meetings-delete_invitee_no_show`, `routing_forms-list_routing_forms`, `routing_forms-get_routing_form`, `routing_forms-list_routing_form_submissions`, `routing_forms-get_routing_form_submission`, `users-get_current_user`, `users-get_user`, `organizations-get_organization`, `organizations-list_organization_memberships`, `organizations-get_organization_membership`, `organizations-list_organization_invitations`, `organizations-create_organization_invitation`, `organizations-revoke_organization_invitation`, `notetaker-list_recaps`, `notetaker-get_recap`, `notetaker-get_recap_transcript`, `list_calendly_skills`, `load_calendly_skill`, `contacts-list_contacts`, `contacts-get_contact`, `contacts-list_custom_fields`, `contacts-create_custom_field`, `contacts-create_contact`, `contacts-update_contact`, `contacts-delete_contact`, `contact_lists-get_contact_lists`, `contact_lists-create_contact_list`, `contact_lists-update_contact_list`, `contact_lists-add_contacts_to_list`, `contact_lists-remove_contacts_from_list`, `notes-get_notes`, `notes-create_note`
- **Clay**: Connects to api.clay.com
  - Plugin URL: `https://api.clay.com/v3/mcp`
  - Sign-in: Required
  - Tools: `find-and-enrich-contacts-at-company`, `find-and-enrich-list-of-contacts`, `find-and-enrich-company`, `add-contact-data-points`, `add-company-data-points`, `get-credits-available`, `get-existing-search`
- **Close**: Connects to mcp.close.com
  - Plugin URL: `https://mcp.close.com/mcp`
  - Sign-in: Required
  - Tools: `mcp.read`, `activity_search`, `fetch_contact`, `fetch_email_template`, `fetch_lead_smart_view`, `fetch_lead_status`, `fetch_lead`, `fetch_opportunity_status`, `fetch_opportunity`, `fetch_pipeline_and_opportunity_statuses`, `fetch_sms_template`, `find_email_templates`, `find_lead_smart_views`, `find_lead_statuses`, `find_opportunities`, `find_pipelines_and_opportunity_statuses`, `find_scheduling_links`, `find_sms_templates`, `find_workflows`, `lead_search`, `org_info`, `org_users`, `paginate_search`, `perform_search`, `mcp.write_safe`, `create_address`, `create_contact`, `create_email_template`, `create_lead_status`, `create_lead`, `create_opportunity_status_tool`, `create_opportunity`, `create_pipeline`, `create_sms_template`, `create_workflow`, `mcp.write_destructive`, `delete_address`, `delete_contact`, `delete_email_template`, `delete_lead_smart_view`, `delete_lead_status`, `delete_lead`, `delete_opportunity_status_tool`, `delete_opportunity`, `delete_pipeline`, `delete_sms_template`, `update_contact`, `update_email_template`, `update_lead_smart_view`, `update_lead_status`, `update_lead`, `update_opportunity_status_tool`, `update_opportunity`, `update_pipeline`, `update_sms_template`
- **Crunchbase**: Connects to mcp.crunchbase.com
  - Plugin URL: `https://mcp.crunchbase.com/`
  - Sign-in: Required
  - Tools: `cb_entity_autocomplete`, `cb_entity_get`, `cb_expert_build_search`, `cb_expert_query_answer`, `cb_expert_query_domain`, `cb_expert_resolve_entity`, `cb_expert_submit_feedback`, `cb_expert_submit_search_feedback`, `cb_knowledge_center`, `cb_list_add_entities`, `cb_list_create`, `cb_list_get`, `cb_list_query`, `cb_metering_get_state`, `cb_reference`, `cb_search_query`
- **Fireflies**: Connects to api.fireflies.ai
  - Plugin URL: `https://api.fireflies.ai/mcp`
  - Sign-in: Required
  - Tools: `fireflies_get_transcript`, `fireflies_get_summary`, `fireflies_get_transcripts`, `fireflies_get_active_meetings`, `fireflies_get_user`, `fireflies_get_usergroups`, `fireflies_get_user_contacts`, `fireflies_share_meeting`, `fireflies_revoke_meeting_access`, `fireflies_move_meeting`, `fireflies_update_meeting_privacy`, `fireflies_list_channels`, `fireflies_get_channel`, `fireflies_get_analytics`, `fireflies_get_rule_executions`, `fireflies_create_soundbite`, `fireflies_update_meeting_title`, `fireflies_get_soundbites`, `fireflies_search`, `fireflies_fetch`, `fireflies_create_meeting_from_transcript`, `fireflies_add_transcript_part`, `fireflies_get_transcript_parts`, `fred_session_create`, `fred_session_interact`, `fred_session_search`, `fred_session_events`, `fred_session_gather`, `fred_session_attachments`, `fred_session_nest`
- **Gmail**: Sends data to another service
  - Plugin URL: `https://gmailmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `create_draft`, `create_filter`, `create_label`, `delete_label`, `forward`, `get_message`, `get_thread`, `label_message`, `label_thread`, `list_drafts`, `list_filters`, `list_labels`, `mark_message_spam`, `mark_thread_spam`, `reply`, `search_threads`, `send_message`, `trash_message`, `trash_thread`, `unlabel_message`, `unlabel_thread`, `unmark_message_spam`, `unmark_thread_spam`, `untrash_message`, `untrash_thread`, `update_draft`, `update_label`
- **Gong**: Connects to mcp.gong.io
  - Plugin URL: `https://mcp.gong.io/mcp`
  - Sign-in: Required
  - Tools: `ask_account`, `ask_deal`, `generate_brief`
- **Google Calendar**: Sends data to another service
  - Plugin URL: `https://calendarmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `create_event`, `delete_event`, `get_event`, `list_calendars`, `list_events`, `respond_to_event`, `search_events`, `suggest_time`, `update_event`
- **Google Drive**: Sends data to another service
  - Plugin URL: `https://drivemcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `copy_file`, `create_file`, `download_file_content`, `get_file_metadata`, `get_file_permissions`, `list_recent_files`, `read_file_content`, `search_files`, `share_file`, `trash_file`, `update_file`
- **HubSpot** (Auto-connect): Connects to mcp.hubspot.com
  - Plugin URL: `https://mcp.hubspot.com/anthropic`
  - Sign-in: Required
  - Tools: `get_crm_objects`, `manage_crm_objects`, `search_crm_objects`, `query_crm_data`, `search_owners`, `discover_hubspot_schema`, `get_properties`, `search_properties`, `manage_custom_properties`, `manage_custom_pipelines`, `manage_custom_object_types`, `manage_segment`, `query_segments`, `search_communications`, `search_conversations`, `get_conversation_channel_metadata`, `get_social_channels`, `read_social_posts`, `manage_social_posts`, `get_social_post_analytics`, `manage_marketing_email`, `get_marketing_email_analytics`, `manage_website_page`, `manage_landing_page`, `manage_blog_post`, `get_content_analytics_report`, `import-claude-design-from-url`, `manage_campaign_objects`, `read_campaign_data`, `get_campaign_attribution_reports`, `get_aeo_metrics`, `manage_aeo_prompts`, `manage_aeo_recommendations`, `manage_saved_reports`, `search_intent_signals`, `get_task`, `update_task`, `get_organization_details`, `get_user_details`, `manage_onboarding`, `tool_guidance`, `render_asset`, `render_hubspot_home`, `show_feedback_form`
- **Lusha**: Connects to mcp.lusha.com
  - Plugin URL: `https://mcp.lusha.com/mcp/claude`
  - Sign-in: Required
  - Tools: `contacts_search`, `companies_search`, `prospecting_contact_search`, `prospecting_contact_enrich`, `prospecting_company_search`, `prospecting_company_enrich`, `prospecting_contact_filters`, `prospecting_company_filters`, `account_usage`, `lookalike_companies`, `lookalike_contacts`, `signals_contacts_get`, `signals_contacts_search`, `signals_contact_filters`, `signals_companies_get`, `signals_companies_search`, `signals_company_filters`, `decision_makers_search`, `purchase_options`, `recommendations_companies`, `recommendations_companies_filters`, `recommendations_contacts`, `recommendations_contacts_filters`, `website_visits_search`
- **Microsoft 365**: Connects to microsoft365.mcp.claude.com
  - Plugin URL: `https://microsoft365.mcp.claude.com/mcp`
  - Sign-in: Required
  - Tools: `sharepoint_search`, `sharepoint_folder_search`, `outlook_email_search`, `outlook_calendar_search`, `find_meeting_availability`, `chat_message_search`, `read_resource`
- **Monday** (Auto-connect): Connects to mcp.monday.com
  - Plugin URL: `https://mcp.monday.com/mcp`
  - Sign-in: Required
  - Tools: `create_items_and_tasks`, `create_workflows_and_approvals`, `create_dashboards_and_portfolios`, `create_notifications_and_updates`, `create_forms_and_intake`, `get_board_and_project_status_insights`, `update_items_owners_and_status`, `create_boards_and_projects`, `get_board_items`, `list_users_and_teams`, `get_updates`, `create_update`, `list_automations`, `move_object`, `create_workspace`, `create_folder`, `list_workspaces`, `get_user_context`, `search`, `create-sequence`, `get-timeline-items`, `create-timeline-item`, `manage_agent`, `get_monday_knowledge`, `get_assets`, `create_doc`, `update_doc`, `read_docs`, `all_api_read`, `all_api_write`, `search_meetings_content`, `send_feedback`, `vibe_create`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`
- **Otter AI**: Connects to mcp.otter.ai
  - Plugin URL: `https://mcp.otter.ai/mcp`
  - Sign-in: Required
  - Tools: `get_user_info`, `search`, `fetch`
- **Outreach**: Connects to api.outreach.io
  - Plugin URL: `https://api.outreach.io/mcp/`
  - Sign-in: Required
  - Tools: `fetch_kaia_meetings`, `emails_search`, `sequence_search_by_name`, `prospect_get_by_id`, `prospect_search_by_name`, `prospect_search_by_ext_id`, `account_get_by_id`, `account_search_by_name`, `account_search_by_ext_id`, `opportunity_get_by_id`, `opportunity_search_by_name`, `opportunity_search_by_ext_id`, `user_get_by_id`, `user_search_by_nam`, `user_search_by_ext_id`
- **Salesforce**: Connects to api.salesforce.com
  - Sign-in: Required
  - Tools: `describe`, `discover`, `dispatch`, `dispatch_readonly`, `display_widget`
- **Similarweb**: Connects to mcp.similarweb.com
  - Plugin URL: `https://mcp.similarweb.com/`
  - Sign-in: Required
  - Tools: `get-websites-traffic-and-engagement`, `get-websites-traffic-sources`, `get-websites-website-rank`, `get-website-content-subdomains-agg`, `get-websites-similar-sites-agg`, `get-websites-referrals-agg`, `get-websites-audience-interests-agg`, `get-websites-audience-overlap-agg`, `get-websites-deduplicated-audience`, `get-pages-leading-folders-agg`, `get-pages-popular-pages-agg`, `get-websites-ppc-spend`, `get-segments-traffic-and-engagement`, `get-segments-traffic-sources`, `get-website-analysis-ad-networks-agg`, `get-websites-geography-agg`, `get-website-content-technologies-agg`, `get-websites-demographics-agg`, `get-websites-traffic-by-demographics-agg`, `get-websites-top-sites-by-category-agg`, `get-app-engagement-installs-penetration`, `get-app-app-store-rank`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`
- **Zoom**: Connects to mcp.zoom.us
- **ZoomInfo**: Connects to mcp.zoominfo.com
  - Plugin URL: `https://mcp.zoominfo.com/mcp`
  - Sign-in: Required
  - Tools: `search_contacts`, `enrich_contact`, `search_companies`, `enrich_company`, `enrich_company_signals`, `account_research`, `contact_research`, `conversation_intelligence`, `get_recommended_contacts`, `find_similar_contacts`, `find_similar_companies`, `browse_audiences`, `get_audience`, `browse_engagements`, `get_gtm_context`, `update_gtm_context`, `search_scoops`, `search_news`, `search_intent_signals`, `lookup`, `submit_feedback`

### Skills

- **account-context**: 360-degree view of an account - CRM data, recent email threads, docs, transcripts, and internal chat chatter, synthesized into one brief. Use when the user asks "tell me about [account]" (an existing…
- **account-plan**: Build or refresh a strategic account plan - current state, goals, stakeholder coverage, opportunity map, risks, and the action plan - written to a doc and key fields synced to the CRM. Use when the us…
- **account-research**: Research a target company and optionally a specific contact - company overview, recent news, likely priorities, and fit against your ICP. Cross-references existing CRM records. Use when the user asks…
- **account-tiering**: Score and tier a list of accounts (or your full book) against ICP fit and engagement signals to prioritize where to spend time. Use when the user asks to "tier my accounts", "prioritize my book", "whi…
- **call-prep**: Pre-call brief for an upcoming meeting - attendees, account history, prior call context from transcripts, open opportunity status, and suggested discovery questions. Use when the user asks "prep me fo…
- **call-summary**: Turn a call transcript or call notes into a customer follow-up email draft, an internal chat summary, and proposed CRM updates. Use when the user says "call summary", "follow up on my [company] call",…
- **close-plan**: Build the business case and mutual action plan for a deal - the why-buy/why-now story, the ROI framing, and the dated step-by-step path to signature shared with the customer. Use when the user says "b…
- **competitive-intelligence**: Competitive analysis two ways - the in-deal play against a named competitor, and win/loss patterns, competitor mentions, and battlecards across the book. Use when the user asks "competitive intel", "r…
- **create-an-asset**: Build a customer deck, one-pager or leave-behind from your account data, call notes and approved materials, with no made-up numbers. Use when the user asks for a sales asset, one-pager, deck, leave-be…
- **crm-hygiene-check**: Read-only audit of your CRM opportunities for missing fields, stale dates, and stage mismatches - outputs a fix checklist to apply by hand or through update-opportunity. Use when the user asks "check…
- **customer-health**: Health check on a customer account and QBR-ready prep - relationship strength, engagement trend, risk signals, value delivered, and the agenda that makes the review worth their time. Use when the user…
- **customer-voice**: Surface what customers are actually saying - direct attributed quotes on a topic across call transcripts and email, across your accounts. Use when the user asks "what are customers saying about [topic…
- **daily-briefing**: Morning rundown - today's meetings with account context, opps closing soon with stale flags, waiting customer emails, and the day's top actions. Use when the user says "daily briefing", "daily brief",…
- **deal-advance-gap**: Forward-looking gap check on one opportunity - exactly what is missing to advance it to the next stage and to close, with who does what by when. Use when the user asks "what's missing to advance [deal…
- **deal-review**: Deep-dive on a single opportunity - signal-adjusted health score, risks, gaps in qualification, and recommended next actions. Use when the user asks "review the [account] deal", "deal review on [opp]"…
- **deal-signals**: Proactive watch over your book - deals gone quiet, close dates slipping into view, champion changes, renewal windows opening, competitor mentions - surfaced as a short alert digest you can act on. Use…
- **deal-slip-scenario**: Model what happens to your number if a deal slips, shrinks, or dies - quota impact, coverage ratio change, and the substitute pipeline needed to stay on plan. Use when the user asks "what if [deal] sl…
- **draft-outreach**: Draft a personalized outreach email or multi-touch sequence to a prospect, create it as an email draft for review, and add the contact to a sequence in your sales engagement tool when asked. Use when…
- **end-of-day**: The closing beat of the day - every call processed or explicitly skipped, the CRM brought current, commitments captured, and tomorrow's top three teed up. Use when the user says "end of day", "close o…
- **expansion-whitespace**: Find the expansion whitespace in an account or a book - what they own vs. what they could own, the evidence for each play, and the open opps to create. Use when the user asks "what's the whitespace at…
- **forecast**: Generate the commit / best-case / pipeline narrative for a forecast call or a 1:1 with your manager - what's closing, what's at risk, what changed since last time. Use when the user asks "write my for…
- **handle-objection**: Work through a live objection or competitive threat - what's really being said, the response that has worked before, and the proof points to use, grounded in your own win/loss history and customer quo…
- **inbox-sweep**: Batch-process unread customer emails - classify, prioritize, and draft replies. Use when the user asks "sweep my inbox", "what customer emails need a reply", "draft replies to my customer emails", or…
- **lead-triage**: Score and route an inbound lead, or rank a backlog of leads, against your ICP and qualification framework, then recommend a priority and next action. Use when the user asks "triage this lead", "triage…
- **log-activity**: Log a call, meeting, or email exchange to the CRM after the fact as a completed activity on the right account, opportunity, and contact - drafted from your description or a transcript, shown with its…
- **pipeline-review**: Stage-by-stage pipeline health check - coverage, aging, conversion, and at-risk deals - from CRM opportunity data. Use when the user asks "review my pipeline", "pipeline health", "where's my pipeline…
- **renewal-radar**: Upcoming renewals with timing, risk, and uplift potential - and the renewal opportunity records to keep them honest. Use when the user asks "what renewals are coming up", "renewal radar", "is [account…
- **rep-context**: Leader's prep on a single rep before a 1:1 - their pipeline, recent activity, what they've been working on per chat and calendar, and where they might need help. Use when the user asks "prep for my 1:…
- **route-lead**: Decide who owns an unrouted lead or opportunity and manage the handoff - deterministic routing by the org's own rules, a routing card the human router accepts or overrides, and drafted handoff notes.
- **schedule-meeting**: Find a time, draft the invite, and book the meeting on Google Calendar or Outlook - then log it to the CRM as an event on the right account and opportunity. Use when the user says "schedule a follow-u…
- **setup**: First-run setup - checks which tools are connected, shows what's connected and what each one unlocks, learns how you write from your sent email, and renders a starter dashboard right away with no upfr…
- **stakeholder-map**: Map the people in a deal or account - roles, influence, sentiment, who's missing, and your best access path to the people you haven't reached. Use when the user asks "who are the players at [account]"…
- **team-pipeline**: Leader view - roll up a team's pipeline by rep and stage, flag at-risk deals, and surface coaching moments. Use when the user asks "show my team's pipeline", "team forecast", "prep for my team's pipel…
- **update-opportunity**: Guided updates to an opportunity - push the stage, move the close date, set next steps, fix amount or forecast category. Shows the before/after, writes what you ask for or accept, and verifies with a…
- **weekly-wrap**: End-of-week summary for a rep or leader - what closed, what moved, what slipped, and what's on deck Monday. Optionally drafts a chat post to the team channel. Use when the user says "weekly wrap", "we…
- **win-loss-review**: Analyze recently closed opportunities to find patterns in what wins and what loses - stage of loss, common objections from transcripts, deal characteristics. Leader-focused. Use when the user asks "wi…
