---
title: "Loomi Connect"
source_url: https://claude.com/marketplace/plugins/loomi-connect
description: "Bloomreach's layer for exposing commerce intelligence, marketing, analytics, and search."
updated: 2026-12-28
---

# Loomi Connect

Bloomreach's layer for exposing commerce intelligence, marketing, analytics, and search.

[Add to Claude](https://claude.ai/directory/ee12b15f-6df9-4f42-be60-5a35917fd361)

- **Developer tier:** Verified
- **Categories:** Commerce & shopping, Sales & marketing
- **Made by:** [Bloomreach Product](https://www.bloomreach.com/en)
- **Sign-in:** Required
- **Listed:** September 2026
- **More info:** [Documentation](https://documentation.bloomreach.com/loomi-connect/docs/what-is-loomi-connect), [Support](mailto:loomi-connect@bloomreach.com), [Privacy policy](https://www.bloomreach.com/en/legal/services-privacy-notice)

Loomi Connect lets Claude work with your Bloomreach Marketing and Search accounts after you sign in with Bloomreach SSO. Access follows your existing IAM permissions: Claude can only see and change what your user is already allowed to do.

Read access covers Marketing and analytics objects (projects, customers and events, segmentations, campaigns, scenarios, reports, catalogs, and related configuration) plus Search merchandising, catalogs, categories, and performance data.

Write tools can create and update Marketing campaigns and scenarios as drafts (nothing goes live until activated in the Bloomreach UI), manage related Marketing objects such as filters and catalog items where permitted, and create or update Search ranking rules and A/B experiments. Search merchandising writes change live search configuration immediately for site visitors.

Requires a Bloomreach account with Loomi Connect enabled. Sign in via Bloomreach SSO; no separate API keys for Claude.

## Tools

`calculate_report`, `call_tool`, `create_discovery_experiment`, `create_email_campaign`, `create_scenario`, `create_sms_campaign`, `estimate_eql_cost`, `execute_analytics_eql`, `get_autosuggest_results`, `get_campaign_calendar`, `get_catalog_usages`, `get_cloud_organization_details`, `get_customer_prediction_score`, `get_customer_properties`, `get_customer_property_schema`, `get_customer_recommendations`, `get_customer_schema`, `get_discovery_api_requests`, `get_discovery_brand_performance`, `get_discovery_category_performance`, `get_discovery_category_performance_table`, `get_discovery_experiment_report`, `get_discovery_media_rule`, `get_discovery_multi_slot_customizations`, `get_discovery_overall_performance`, `get_discovery_page_performance`, `get_discovery_product_performance`, `get_discovery_product_performance_table`, `get_discovery_products_overview`, `get_discovery_query_performance`, `get_discovery_search_performance`, `get_discovery_trend`, `get_discovery_unique_visitors`, `get_discovery_weblayer_customizations`, `get_event_schema`, `get_facet_rule`, `get_mapping`, `get_pixel_event_details`, `get_pixel_event_stream`, `get_pixel_health_status`, `get_project_overview`, `get_ranking_rule`, `list_all_tools`, `list_api_params`, `list_catalog_jobs`, `list_categories`, `list_category_facets`, `list_category_media_rules`, `list_category_ranking_rules`, `list_cloud_organizations`, `list_customer_events`, `list_customers`, `list_customers_in_segment`, `list_discovery_accounts`, `list_discovery_audiences`, `list_discovery_sites`, `list_facets_global`, `list_global_media_rules`, `list_project_users`, `list_project_variables`, `list_projects`, `list_projects_with_overview`, `list_ranking_rules_global`, `list_site_search_facets`, `list_site_search_media_rules`, `list_site_search_ranking_rules`, `list_synonyms_br_generated`, `list_synonyms_user`, `list_workspaces`, `search_aggregates`, `search_api_triggers`, `search_autosegments`, `search_autosuggest_exclusion_rules`, `search_banners`, `search_catalog_items`, `search_catalogs`, `search_customer_filters`, `search_dashboards`, `search_datahub_catalogs`, `search_datahub_jobs`, `search_discovery_assets`, `search_discovery_catalog_products`, `search_discovery_catalogs`, `search_discovery_experiments`, `search_discovery_product_grid_insights`, `search_dynamic_categories`, `search_email_campaigns`, `search_event_segmentations`, `search_experiments`, `search_expressions`, `search_funnels`, `search_in_app_messages`, `search_initiatives`, `search_integrations`, `search_item_collections`, `search_predictions`, `search_ranking_algorithms`, `search_recommendations`, `search_redirects`, `search_reports`, `search_running_aggregates`, `search_scenarios`, `search_segmentations`, `search_sms_campaigns`, `search_surveys`, `search_tools`, `search_trends`, `start_discovery_experiment`, `submit_llm_feedback`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
