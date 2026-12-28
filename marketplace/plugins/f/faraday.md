---
title: "Faraday"
source_url: https://claude.com/marketplace/plugins/faraday
description: "Get the context you need to engage your customers effectively"
updated: 2026-12-28
---

# Faraday

Get the context you need to engage your customers effectively

[Add to Claude](https://claude.ai/directory/4912525b-6ae0-41b4-b24d-a4090368c1ee)

- **Developer tier:** Verified
- **Categories:** Data & analytics, Developer tools, Sales & marketing
- **Made by:** [Faraday, Inc.](https://faraday.ai/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.faraday.ai/mcp`
- **Listed:** August 2026
- **More info:** [Documentation](https://faraday.ai/docs/features/mcp), [Support](mailto:support@faraday.ai), [Privacy policy](https://faraday.ai/legal)

Faraday is a customer context platform. This connector lets Claude configure and operate your Faraday account in natural language — from configuration through deployment.

With it, Claude can:

\- \*\*Ingest\*\* customer, order, and event data by wiring up Connections (warehouses,

cloud storage, SaaS sources, hosted CSVs) and Datasets that map source columns

into per-person Traits and event Streams.

\- \*\*Define populations\*\* as Cohorts from behavioral and demographic predicates,

drawing on Faraday's consumer-data catalog.

\- \*\*Model behavior\*\* — train Outcomes (propensity models for churn, conversion,

LTV, lead scoring), discover Persona Sets, and build Recommenders.

\- \*\*Deliver\*\* per-person fields and predictions by assembling Scopes (population +

payload) and Targets that send to your destinations (ad platforms, ESPs,

CRMs/CDPs, data warehouses, files, or webhooks).

Every tool operates only within the Faraday account you authenticate as, over

Faraday's own first-party API. Read tools (\`list\_\*\`, \`get\_\*\`) return

configuration and statistics; write tools (\`create\_\*\`, \`update\_\*\`, \`delete\_\*\`)

change your account. Catalog and configuration reads return field metadata and

counts, not raw consumer records.

Authentication is OAuth 2.0 — on first use Claude opens a browser to sign in to

Faraday and authorize access. No API keys are stored in Claude.

Requires a Faraday account. Learn more at https://faraday.ai.

## Tools

`archive_resource`, `archive_use_case`, `create_account`, `create_attribute`, `create_cohort`, `create_connection`, `create_dataset`, `create_market_opportunity_analysis`, `create_outcome`, `create_persona_set`, `create_place`, `create_recommender`, `create_scope`, `create_stream`, `create_target`, `create_trait`, `create_upload`, `create_use_case`, `create_webhook_endpoint`, `delete_resource`, `delete_upload`, `delete_webhook_endpoint`, `force_update_resource`, `get_account`, `get_account_billing`, `get_account_overview`, `get_account_overview_revision`, `get_account_usage`, `get_account_usage_all`, `get_attribute`, `get_cohort`, `get_cohort_membership`, `get_connection`, `get_dataset`, `get_dataset_ingress_logs`, `get_graph`, `get_market_opportunity_analysis`, `get_outcome`, `get_outcome_analysis`, `get_outcome_report`, `get_persona_set`, `get_persona_set_dimensions`, `get_place`, `get_recommender`, `get_recommender_analysis`, `get_scope`, `get_scope_analysis`, `get_scope_efficacy`, `get_stream`, `get_stream_analysis`, `get_target`, `get_target_analysis`, `get_target_analysis_report`, `get_trait`, `get_trait_dimensions`, `get_upload`, `get_usage_stats`, `get_use_case`, `get_use_case_revision`, `get_webhook_endpoint`, `link_resource_to_use_case`, `list_accessible_accounts`, `list_account_overview_revisions`, `list_accounts`, `list_attributes`, `list_cohorts`, `list_connections`, `list_datasets`, `list_market_opportunity_analyses`, `list_outcomes`, `list_persona_sets`, `list_places`, `list_recommenders`, `list_scopes`, `list_streams`, `list_targets`, `list_traits`, `list_uploads`, `list_use_case_revisions`, `list_use_cases`, `list_webhook_endpoints`, `rotate_connection_credentials`, `unarchive_resource`, `unarchive_use_case`, `unlink_resource_from_use_case`, `update_account`, `update_account_overview`, `update_attribute`, `update_cohort`, `update_connection`, `update_dataset`, `update_market_opportunity_analysis`, `update_outcome`, `update_persona`, `update_persona_set`, `update_place`, `update_recommender`, `update_scope`, `update_stream`, `update_target`, `update_trait`, `update_use_case`, `update_webhook_endpoint`, `whoami`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
