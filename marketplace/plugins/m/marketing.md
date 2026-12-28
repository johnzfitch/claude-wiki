---
title: "Marketing"
source_url: https://claude.com/marketplace/plugins/marketing
description: "Create content, plan campaigns, and analyze performance across marketing channels. Maintain brand voice consistency, track competitors, and report on what's working."
updated: 2026-12-28
---

# Marketing

Create content, plan campaigns, and analyze performance across marketing channels. Maintain brand voice consistency, track competitors, and report on what's working.

[Add to Claude](https://claude.ai/plugins/id/88ac0c0d-7278-4d4b-8f03-55180b9dbc05%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=marketing)
- **Categories:** Marketing, Designs and media, Email and messages, Reference docs, Websites
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/marketing)
- **Listed:** January 2026

Marketing covers content creation, campaign planning, brand voice management, competitive analysis, and performance reporting. Draft blog posts, social media, email newsletters, landing pages, press releases, and case studies with `/draft-content`.

Plan full campaigns with `/campaign-plan` — get objectives, channel strategy, content calendars, and success metrics. Review any content against your brand voice and style guide with `/brand-review`, and generate competitive positioning briefs with `/competitive-brief`.

Build marketing performance reports with `/performance-report`, run comprehensive SEO audits with `/seo-audit`, and design multi-email nurture sequences with `/email-sequence`.

Configure your brand voice and style guide in local settings for automatic brand standards enforcement. Connect tools like Slack, Canva, Figma, HubSpot, Amplitude, Ahrefs, and Klaviyo via MCP for a richer workflow.

## What’s included

### Connectors

- **Ahrefs**: Connects to api.ahrefs.com
  - Plugin URL: `https://api.ahrefs.com/mcp/mcp`
  - Sign-in: Required
  - Tools: `batch-analysis`, `brand-radar-ai-responses`, `brand-radar-cited-domains`, `brand-radar-cited-pages`, `brand-radar-impressions-history`, `brand-radar-impressions-overview`, `brand-radar-mentions-history`, `brand-radar-mentions-overview`, `brand-radar-sov-history`, `brand-radar-sov-overview`, `doc`, `keywords-explorer-matching-terms`, `keywords-explorer-overview`, `keywords-explorer-related-terms`, `keywords-explorer-search-suggestions`, `keywords-explorer-volume-by-country`, `keywords-explorer-volume-history`, `management-keyword-list-keywords`, `management-locations`, `management-project-competitors`, `management-project-keywords`, `management-projects`, `public-crawler-ip-ranges`, `public-crawler-ips`, `rank-tracker-competitors-overview`, `rank-tracker-competitors-pages`, `rank-tracker-competitors-stats`, `rank-tracker-overview`, `rank-tracker-serp-overview`, `serp-overview`, `site-audit-issues`, `site-audit-page-content`, `site-audit-page-explorer`, `site-audit-projects`, `site-explorer-all-backlinks`, `site-explorer-anchors`, `site-explorer-backlinks-stats`, `site-explorer-best-by-external-links`, `site-explorer-best-by-internal-links`, `site-explorer-broken-backlinks`, `site-explorer-domain-rating`, `site-explorer-domain-rating-history`, `site-explorer-keywords-history`, `site-explorer-linked-anchors-external`, `site-explorer-linked-anchors-internal`, `site-explorer-linked-domains`, `site-explorer-metrics`, `site-explorer-metrics-by-country`, `site-explorer-metrics-history`, `site-explorer-organic-competitors`, `site-explorer-organic-keywords`, `site-explorer-outlinks-stats`, `site-explorer-pages-by-traffic`, `site-explorer-pages-history`, `site-explorer-paid-pages`, `site-explorer-refdomains-history`, `site-explorer-referring-domains`, `site-explorer-top-pages`, `site-explorer-total-search-volume-history`, `site-explorer-url-rating-history`, `subscription-info-limits-and-usage`
- **Amplitude** (Auto-connect): Connects to mcp.amplitude.com
  - Plugin URL: United States `https://mcp.amplitude.com/mcp`, EU `https://mcp.eu.amplitude.com/mcp`
  - Sign-in: Required
  - Tools: `get_amp_session_replay_info`, `get_amp_taxonomy`, `get_amp_user_data`, `get_amplitude_agent_analytics_info`, `get_amplitude_charts`, `get_amplitude_context`, `get_data_warehouse_destinations`, `get_from_url`, `get_session_replay_timeline`, `manage_amp_entities`, `manage_amp_events`, `manage_amp_properties`, `query_amplitude_data`, `render_amplitude_chart`, `run_amp`, `search_amp_data_taxonomy`, `search_amp_entities`, `use_amp_ai_visibility`, `use_amp_dashboards`, `use_amp_experiments`, `use_amp_flags`, `use_amp_notebooks`, `use_amp_skill`, `use_amplitude_ai_feedback`, `use_amplitude_chart_monitors`, `use_amplitude_cohorts`, `use_amplitude_data_connections`, `use_amplitude_metrics`
- **Amplitude EU** (Auto-connect): Connects to mcp.eu.amplitude.com
  - Plugin URL: United States `https://mcp.amplitude.com/mcp`, EU `https://mcp.eu.amplitude.com/mcp`
  - Sign-in: Required
  - Tools: `get_amp_session_replay_info`, `get_amp_taxonomy`, `get_amp_user_data`, `get_amplitude_agent_analytics_info`, `get_amplitude_charts`, `get_amplitude_context`, `get_data_warehouse_destinations`, `get_from_url`, `get_session_replay_timeline`, `manage_amp_entities`, `manage_amp_events`, `manage_amp_properties`, `query_amplitude_data`, `render_amplitude_chart`, `run_amp`, `search_amp_data_taxonomy`, `search_amp_entities`, `use_amp_ai_visibility`, `use_amp_dashboards`, `use_amp_experiments`, `use_amp_flags`, `use_amp_notebooks`, `use_amp_skill`, `use_amplitude_ai_feedback`, `use_amplitude_chart_monitors`, `use_amplitude_cohorts`, `use_amplitude_data_connections`, `use_amplitude_metrics`
- **Canva** (Auto-connect): Connects to mcp.canva.com
  - Plugin URL: `https://mcp.canva.com/mcp`
  - Sign-in: Required
  - Tools: `search-designs`, `get-design`, `get-design-pages`, `get-design-content`, `search`, `fetch`, `import-design-from-url`, `get-design-import-from-url-status`, `export-design`, `get-export-formats`, `get-design-export-status`, `create-folder`, `move-item-to-folder`, `list-folder-items`, `add-comment-thread-to-design`, `generate-design`, `get-design-generation-job`
- **Figma** (Auto-connect): Connects to mcp.figma.com
  - Plugin URL: `https://mcp.figma.com/mcp`
  - Sign-in: Required
  - Tools: `generate_diagram`, `get_design_context`, `get_screenshot`, `get_metadata`, `create_design_system_rules`, `get_variable_defs`, `get_code_connect_map`, `get_figjam`, `whoami`
- **Gmail**: Sends data to another service
  - Plugin URL: `https://gmailmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `create_draft`, `create_filter`, `create_label`, `delete_label`, `forward`, `get_message`, `get_thread`, `label_message`, `label_thread`, `list_drafts`, `list_filters`, `list_labels`, `mark_message_spam`, `mark_thread_spam`, `reply`, `search_threads`, `send_message`, `trash_message`, `trash_thread`, `unlabel_message`, `unlabel_thread`, `unmark_message_spam`, `unmark_thread_spam`, `untrash_message`, `untrash_thread`, `update_draft`, `update_label`
- **Google Calendar**: Sends data to another service
  - Plugin URL: `https://calendarmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `create_event`, `delete_event`, `get_event`, `list_calendars`, `list_events`, `respond_to_event`, `search_events`, `suggest_time`, `update_event`
- **HubSpot** (Auto-connect): Connects to mcp.hubspot.com
  - Plugin URL: `https://mcp.hubspot.com/anthropic`
  - Sign-in: Required
  - Tools: `get_crm_objects`, `manage_crm_objects`, `search_crm_objects`, `query_crm_data`, `search_owners`, `discover_hubspot_schema`, `get_properties`, `search_properties`, `manage_custom_properties`, `manage_custom_pipelines`, `manage_custom_object_types`, `manage_segment`, `query_segments`, `search_communications`, `search_conversations`, `get_conversation_channel_metadata`, `get_social_channels`, `read_social_posts`, `manage_social_posts`, `get_social_post_analytics`, `manage_marketing_email`, `get_marketing_email_analytics`, `manage_website_page`, `manage_landing_page`, `manage_blog_post`, `get_content_analytics_report`, `import-claude-design-from-url`, `manage_campaign_objects`, `read_campaign_data`, `get_campaign_attribution_reports`, `get_aeo_metrics`, `manage_aeo_prompts`, `manage_aeo_recommendations`, `manage_saved_reports`, `search_intent_signals`, `get_task`, `update_task`, `get_organization_details`, `get_user_details`, `manage_onboarding`, `tool_guidance`, `render_asset`, `render_hubspot_home`, `show_feedback_form`
- **Klaviyo**: Connects to mcp.klaviyo.com
  - Plugin URL: `https://mcp.klaviyo.com/mcp?include-mcp-app=true`
  - Sign-in: Required
  - Tools: `get_account_details`, `get_campaigns`, `get_campaign`, `create_campaign`, `assign_template_to_campaign_message`, `get_catalog_items`, `get_events`, `get_metrics`, `get_metric`, `query_metric_aggregates`, `get_flows`, `get_flow`, `get_lists`, `get_list`, `get_segments`, `get_segment`, `upload_image_from_url`, `get_profiles`, `get_profile`, `create_profile`, `update_profile`, `subscribe_profile_to_marketing`, `unsubscribe_profile_from_marketing`, `get_campaign_report`, `get_flow_report`, `create_email_template`, `get_email_template`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`
- **Similarweb**: Connects to mcp.similarweb.com
  - Plugin URL: `https://mcp.similarweb.com/`
  - Sign-in: Required
  - Tools: `get-websites-traffic-and-engagement`, `get-websites-traffic-sources`, `get-websites-website-rank`, `get-website-content-subdomains-agg`, `get-websites-similar-sites-agg`, `get-websites-referrals-agg`, `get-websites-audience-interests-agg`, `get-websites-audience-overlap-agg`, `get-websites-deduplicated-audience`, `get-pages-leading-folders-agg`, `get-pages-popular-pages-agg`, `get-websites-ppc-spend`, `get-segments-traffic-and-engagement`, `get-segments-traffic-sources`, `get-website-analysis-ad-networks-agg`, `get-websites-geography-agg`, `get-website-content-technologies-agg`, `get-websites-demographics-agg`, `get-websites-traffic-by-demographics-agg`, `get-websites-top-sites-by-category-agg`, `get-app-engagement-installs-penetration`, `get-app-app-store-rank`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`
- **Supermetrics**: Connects to mcp.supermetrics.com
  - Plugin URL: `https://mcp.supermetrics.com/mcp`
  - Sign-in: Required
  - Tools: `data_query`, `manage_campaign`, `manage_social_media`, `manage_dashboards`, `manage_business_context`, `manage_audits_and_monitors`, `campaign_and_resource_get`, `marketing_utilities`, `creative_picker`, `supermetrics_guide`, `data_source_discovery`, `accounts_discovery`, `field_discovery`, `get_async_query_results`, `get_today`, `get_user_and_team`, `manage_user_and_team`, `get_support_tickets`, `contact_supermetrics`, `get_business_context`, `get_dashboards`, `read_audits_and_monitors`, `instagram_insights`

### Skills

- **brand-review**: Review content against your brand voice, style guide, and messaging pillars, flagging deviations by severity with specific before/after fixes. Use when checking a draft before it ships, when auditing…
- **campaign-plan**: Generate a full campaign brief with objectives, audience, messaging, channel strategy, content calendar, and success metrics. Use when planning a product launch, lead-gen push, or awareness campaign,…
- **competitive-brief**: Research competitors and generate a positioning and messaging comparison with content gaps, opportunities, and threats. Use when building sales battlecards, when finding positioning gaps and messaging…
- **content-creation**: Draft marketing content across channels — blog posts, social media, email newsletters, landing pages, press releases, and case studies. Use when writing any marketing content, when you need channel-sp…
- **draft-content**: Draft blog posts, social media, email newsletters, landing pages, press releases, and case studies with channel-specific formatting and SEO recommendations. Use when writing any marketing content, whe…
- **email-sequence**: Design and draft multi-email sequences with full copy, timing, branching logic, exit conditions, and performance benchmarks. Use when building onboarding, lead nurture, re-engagement, win-back, or pro…
- **performance-report**: Build a marketing performance report with key metrics, trend analysis, wins and misses, and prioritized optimization recommendations. Use when wrapping a campaign, when preparing weekly, monthly, or q…
- **seo-audit**: Run a comprehensive SEO audit — keyword research, on-page analysis, content gaps, technical checks, and competitor comparison. Use when assessing a site's SEO health, when finding keyword opportunitie…
