---
title: "Small Business"
source_url: https://claude.com/marketplace/plugins/small-business
description: "Pre-built small business workflows to help you run and grow your business. Supports a majority of the tools you already use. You approve every step that touches money or customers. Install and then ask Claude to help you get onboarded."
updated: 2026-12-28
---

# Small Business

Pre-built small business workflows to help you run and grow your business. Supports a majority of the tools you already use. You approve every step that touches money or customers. Install and then ask Claude to help you get onboarded.

[Add to Claude](https://claude.ai/plugins/id/dab4db2f-d14c-4d0a-80d8-66f3f8b59717%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=small-business)
- **Categories:** Operations, APIs, Contacts and leads, Databases, Designs and media, Email and messages, Files and documents, Finances, Tickets and tasks
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/small-business)
- **Listed:** May 2026

Claude for Small Business gives owners 43 ready-to-run workflows for running and growing the business, inside the tools you already use. Describe the job in plain English or run a command, and Claude does the work. Every workflow starts in approval mode: Claude drafts and stages the work, and nothing sends, posts, or pays until you say so. Once you trust a workflow, you can let it run on its own schedule. Full spec here: [https://academy.claude.com/tutorials/how-to-install-the-claude-for-small-business-plugin](../../../academy/tutorials/install-claude-small-business-plugin.md)

**Run the business**

\- `/monday-brief`: cash, sales, pipeline, your calendar, and the one thing that most needs you, on one page

\- `/close-month`: reconciles your books against your payment processors and writes the close packet for your accountant

\- `/plan-payroll`: checks you'll have the cash, chases overdue invoices, and gets the run ready for you to submit

\- `/pay-the-bills`, `/restock`, and `/tax-prep` handle bills, reorders, and quarterly taxes or 1099s

**Grow the business**

\- `/speed-to-lead`: answers new inquiries on nights and weekends with real meeting times and logs them to your CRM

\- `/grow-pipeline` and `/call-list`: find prospects that look like your best customers, write outreach in your voice, and tell you who to call today

\- `/marketing-monday`: what's working, what customers are saying, and what competitors changed

\- Ask Claude to "turn this into a proposal," "plan next week's content," or "win back customers who stopped buying"

**Make it yours**

Run `/smb-onboard` (or say "set me up") and Claude learns your business and helps you connect your tools. If a tool you rely on doesn't have a connector, \`build-connector\` links it through Zapier. \`build-agent\` turns a task you do by hand every week into a workflow you can run by name or on a schedule.

**Connectors**

Works with 37 partner connectors, including Intuit QuickBooks, PayPal, HubSpot, Shopify, Salesforce, Gusto, Square, Stripe, Xero, Canva, Docusign, Google Workspace, Microsoft 365, Slack, and Zapier. No connectors? Upload a spreadsheet or statement and most workflows still run.

## What’s included

### Connectors

- **Airwallex**: Connects to mcp.airwallex.com
  - Plugin URL: `https://mcp.airwallex.com/mcp`
  - Sign-in: Required
  - Tools: `activate_card`, `add_billing_invoice_line_items`, `create_beneficiary`, `create_billing_coupon`, `create_billing_customer`, `create_billing_invoice`, `create_billing_meter`, `create_billing_price`, `create_billing_product`, `create_billing_subscription`, `create_card`, `create_cardholder`, `create_payment_link`, `delete_billing_invoice_line_items`, `finalize_billing_invoice`, `get_account_balances`, `get_account_details`, `get_beneficiary_schema`, `get_fx_rate`, `list_balance_history`, `list_beneficiaries`, `list_billing_coupons`, `list_billing_customers`, `list_billing_invoice_line_items`, `list_billing_invoices`, `list_billing_meters`, `list_billing_payment_sources`, `list_billing_prices`, `list_billing_products`, `list_billing_subscription_items`, `list_billing_transactions`, `list_cardholders`, `list_cards`, `list_fx_conversion_amendments`, `list_fx_conversions`, `list_global_account_transactions`, `list_global_accounts`, `list_issuing_transactions`, `list_payment_intents`, `list_payment_links`, `list_refunds`, `list_spend_bills`, `list_spend_card_expenses`, `list_spend_vendors`, `list_transfers`, `mark_billing_invoice_as_paid`, `retrieve_billing_customer`, `retrieve_billing_invoice`, `retrieve_billing_transaction`, `retrieve_card`, `retrieve_card_limits`, `retrieve_spend_bill`, `retrieve_spend_vendor`, `search_public_docs`, `submit_tool_feedback`, `update_billing_coupon`, `update_billing_customer`, `update_billing_invoice`, `update_billing_invoice_line_items`, `update_billing_meter`, `update_card`, `update_cardholder`, `verify_beneficiary_account`, `void_billing_invoice`
- **Apollo Io** (Auto-connect): Connects to mcp.apollo.io
  - Plugin URL: `https://mcp.apollo.io/mcp`
  - Sign-in: Required
  - Tools: `apollo_enrich_organization`, `apollo_enrich_person`, `apollo_bulk_enrich_people`, `apollo_search_people`, `apollo_search_organizations`, `apollo_search_contacts`, `apollo_get_job_postings`, `apollo_create_contacts`, `apollo_update_contacts`, `apollo_search_sequences`, `apollo_add_contacts_to_sequence`, `apollo_remove_contacts_from_sequence`, `apollo_list_email_accounts`
- **Atlassian** (Auto-connect): Connects to mcp.atlassian.com
  - Plugin URL: `https://mcp.atlassian.com/v2/mcp`
  - Sign-in: Required
  - Tools: `atlassianUserInfo`, `getAccessibleAtlassianResources`, `discover`, `executeRead`, `executeWrite`, `executeDestructive`, `getJiraIssue`, `createJiraIssue`, `editJiraIssue`, `transitionJiraIssue`, `addOrEditJiraIssueComment`, `searchJiraIssuesUsingJql`, `getConfluenceContent`, `createConfluenceContent`, `updateConfluenceContent`, `searchConfluence`, `getTeamworkGraphContext`, `getTeamworkGraphObject`, `addTeamworkGraphContext`, `search`, `getLoomVideo`
- **Canva** (Auto-connect): Connects to mcp.canva.com
  - Plugin URL: `https://mcp.canva.com/mcp`
  - Sign-in: Required
  - Tools: `search-designs`, `get-design`, `get-design-pages`, `get-design-content`, `search`, `fetch`, `import-design-from-url`, `get-design-import-from-url-status`, `export-design`, `get-export-formats`, `get-design-export-status`, `create-folder`, `move-item-to-folder`, `list-folder-items`, `add-comment-thread-to-design`, `generate-design`, `get-design-generation-job`
- **Clay**: Connects to api.clay.com
  - Plugin URL: `https://api.clay.com/v3/mcp`
  - Sign-in: Required
  - Tools: `find-and-enrich-contacts-at-company`, `find-and-enrich-list-of-contacts`, `find-and-enrich-company`, `add-contact-data-points`, `add-company-data-points`, `get-credits-available`, `get-existing-search`
- **DocuSign**: Connects to mcp.docusign.com
  - Plugin URL: `https://mcp.docusign.com/mcp`
  - Sign-in: Required
  - Tools: `getUserInfo`, `getUser`, `getUsers`, `getAccount`, `getEnvelopes`, `getEnvelope`, `getTemplates`, `resolveEnvelopeSendMethod`, `createEnvelope`, `createEnvelopeWithDocuments`, `updateEnvelope`, `listEnvelopeDocuments`, `listRecipients`, `updateEnvelopeRecipients`, `updateEnvelopeTabs`, `sendReminder`, `getAllAgreements`, `getAgreementDetails`, `getAgreementFilterSkill`, `getEnvelopeVsAgreementSkill`, `getWorkflowsList`, `getWorkflowTriggerRequirements`, `triggerWorkflow`, `getWorkflowInstancesList`, `getWorkflowInstance`, `pauseNewWorkflowInstances`, `resumeWorkflow`, `cancelWorkflowInstance`, `getClmWorkflowDefinitions`, `startClmWorkflow`, `stopClmWorkflow`
- **Emergent**: Connects to mcp.emergent.sh
- **Expensify**: Connects to www.expensify.com
  - Plugin URL: `https://www.expensify.com/mcp`
  - Sign-in: Required
  - Tools: `GetCurrentUser`, `GetWorkspaceList`, `Search`
- **Gmail**: Connects to gmailmcp.googleapis.com
  - Plugin URL: `https://gmailmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `apply_sensitive_message_label`, `apply_sensitive_thread_label`, `create_draft`, `create_filter`, `create_label`, `delete_label`, `forward`, `get_message`, `get_thread`, `label_message`, `label_thread`, `list_drafts`, `list_filters`, `list_labels`, `mark_message_spam`, `mark_thread_spam`, `reply`, `search_threads`, `send_message`, `trash_message`, `trash_thread`, `unlabel_message`, `unlabel_thread`, `unmark_message_spam`, `unmark_thread_spam`, `untrash_message`, `untrash_thread`, `update_draft`, `update_label`
- **Google Calendar**: Connects to calendarmcp.googleapis.com
  - Plugin URL: `https://calendarmcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `create_event`, `delete_event`, `get_event`, `list_calendars`, `list_events`, `respond_to_event`, `search_events`, `suggest_time`, `update_event`
- **Google Drive**: Connects to drivemcp.googleapis.com
  - Plugin URL: `https://drivemcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `copy_file`, `create_file`, `download_file_content`, `get_file_metadata`, `get_file_permissions`, `list_recent_files`, `read_file_content`, `search_files`, `share_file`, `trash_file`, `update_file`
- **Gusto**: Connects to mcp.api.gusto.com
  - Plugin URL: `https://mcp.api.gusto.com/anthropic`
  - Sign-in: Required
  - Tools: `get_company_onboarding_status`, `list_employees`, `record_time`, `list_payrolls`, `run_payroll`, `create_company`, `list_time_records`, `list_contractors`, `get_contractor`, `calculate_rd_tax_credit`, `check_rd_credit_qualification`, `get_company`, `get_company_onboarding_package`, `get_compensation`, `list_contractor_payment_groups`, `get_contractor_payment_group`, `list_contractor_payments`, `get_contractor_payment`, `get_departments`, `get_employee`, `get_employee_earnings_summary`, `list_employee_home_addresses`, `get_employee_home_address`, `get_employee_rehire`, `list_employee_work_addresses`, `get_employee_work_address`, `get_job`, `list_locations`, `get_location`, `get_onboarding_answer`, `list_pay_schedules`, `get_pay_schedule`, `get_payroll`, `get_time_off_balances`, `list_time_off_requests`, `get_time_off_request`, `get_time_sheet`, `get_token_info`, `list_custom_fields_schema`, `list_earning_types`, `list_employee_custom_fields`, `list_employee_employment_history`, `list_employee_jobs`, `list_employee_terminations`, `list_job_compensations`, `list_pay_periods`, `list_pay_schedule_assignments`, `list_payroll_blockers`, `manage_account`, `save_company_onboarding_answer`, `search_workers_comp_class`, `submit_feedback`, `accept_reasonable_salary`, `calculate_reasonable_salary`, `check_plaid_connection_status`, `connect_bank_via_plaid`, `create_reports`, `get_reports`, `manage_company_members`, `open_secure_session`, `search_business_info`, `update_payroll`, `pay_contractors`, `review_contractor_payment`
- **HubSpot** (Auto-connect): Connects to mcp.hubspot.com
  - Plugin URL: `https://mcp.hubspot.com/anthropic`
  - Sign-in: Required
  - Tools: `get_crm_objects`, `manage_crm_objects`, `search_crm_objects`, `query_crm_data`, `search_owners`, `discover_hubspot_schema`, `get_properties`, `search_properties`, `manage_custom_properties`, `manage_custom_pipelines`, `manage_custom_object_types`, `manage_segment`, `query_segments`, `search_communications`, `search_conversations`, `get_conversation_channel_metadata`, `get_social_channels`, `read_social_posts`, `manage_social_posts`, `get_social_post_analytics`, `manage_marketing_email`, `get_marketing_email_analytics`, `manage_website_page`, `manage_landing_page`, `manage_blog_post`, `get_content_analytics_report`, `import-claude-design-from-url`, `manage_campaign_objects`, `read_campaign_data`, `get_campaign_attribution_reports`, `get_aeo_metrics`, `manage_aeo_prompts`, `manage_aeo_recommendations`, `manage_saved_reports`, `search_intent_signals`, `get_task`, `update_task`, `get_organization_details`, `get_user_details`, `manage_onboarding`, `tool_guidance`, `render_asset`, `render_hubspot_home`, `show_feedback_form`
- **Intuit Mailchimp**: Connects to ai-inc.mailchimp.com
  - Plugin URL: `https://ai-inc.mailchimp.com/claude/mcp/v2`
  - Sign-in: Required
  - Tools: `campaign-planner`, `edit-campaign`, `save-to-mailchimp`, `get-email-themes`, `replace-image`, `edit-text`, `apply-theme`, `set-active-campaign`, `get-enrichment`, `get-campaign-content`, `generate-image`, `scrape-product-images`
- **Intuit QuickBooks**: Connects to ai-inc.quickbooks.intuit.com
  - Sign-in: Not required
  - Tools: `accounts_balances`, `accounts_create`, `accounts_get`, `accounts_search`, `accounts_update`, `attachments_delete`, `attachments_search`, `attachments_upload`, `bank_feed_categorize`, `bank_feed_check_posting_status`, `bank_feed_create_rule`, `bank_feed_delete_excluded`, `bank_feed_delete_rule`, `bank_feed_get_match_candidates`, `bank_feed_list_connections`, `bank_feed_list_rules`, `bank_feed_list_transactions`, `bank_feed_review`, `bank_feed_run_read`, `bank_feed_sync`, `bank_feed_transaction_import_check`, `bank_feed_transaction_import_start`, `bank_feed_undo`, `bank_feed_update_rule`, `benchmarking_quickbooks_account`, `changes_list`, `company_close_books`, `company_get_connection_status`, `company_get_context`, `company_get_exchange_rate`, `company_get_info`, `company_get_preferences`, `company_list`, `company_select`, `company_set_exchange_rate`, `company_update_info`, `company_wait`, `contacts_create`, `contacts_get`, `contacts_search`, `contacts_update`, `industry_benchmark_widget`, `industry_recommendation`, `items_create`, `items_get`, `items_search`, `items_update`, `lists_create`, `lists_get`, `lists_search`, `lists_update`, `money_onboarding_application_metadata`, `onboarding_wait`, `qbo_lending_estimate_loan_payments`, `qbo_lending_help`, `qbo_payroll_assign_employee_work_location`, `qbo_payroll_get_company_deductions_contributions`, `qbo_payroll_get_company_info`, `qbo_payroll_get_company_last_payroll_run`, `qbo_payroll_get_company_pay_types`, `qbo_payroll_get_company_payroll_readiness`, `qbo_payroll_get_company_timeoff_details`, `qbo_payroll_get_employee_compensations`, `qbo_payroll_get_employee_contract_details`, `qbo_payroll_get_employee_deductions`, `qbo_payroll_get_employee_details`, `qbo_payroll_get_employee_manager_details`, `qbo_payroll_get_employee_payroll_readiness`, `qbo_payroll_get_employee_timeoff_assignments`, `qbo_payroll_get_employees`, `qbo_payroll_get_employees_by_work_location`, `qbo_payroll_get_employer_tax_setup`, `qbo_payroll_get_pay_schedules`, `qbo_payroll_get_payslip_details`, `qbo_payroll_get_payslips`, `qbo_payroll_get_submitted_payroll`, `qbo_payroll_get_tax_filings_summary`, `qbo_payroll_preview_payroll`, `qbo_payroll_save_employee_contract_details`, `qbo_payroll_search_employee`, `qbo_sales_create_payment_link`, `qbo_sales_get_payment_links`, `qbo_sales_send_payment_link`, `qbo_sales_update_payment_link`, `quickbooks_labs_ping`, `reconciliation_begin`, `reconciliation_cancel`, `reconciliation_finish`, `reconciliation_get`, `reconciliation_history`, `reconciliation_list_accounts`, `reconciliation_list_lines`, `reconciliation_review`, `reconciliation_set_cleared`, `reconciliation_undo`, `reconciliation_update`, `recurring_create`, `recurring_delete`, `recurring_search`, `recurring_update`, `reports_balance_sheet`, `reports_list`, `reports_profit_and_loss`, `reports_run`, `reports_trial_balance`, `tax_create_agency`, `tax_create_code`, `tax_get`, `tax_search`, `transactions_create`, `transactions_delete`, `transactions_get`, `transactions_reclassify_lines`, `transactions_search`, `transactions_search_lines`, `transactions_send`, `transactions_update`, `transactions_void`, `attachments_begin_upload`, `attachments_link`, `company_directory`, `contacts_deactivate`, `feedback_send`, `qbo_payroll_create_employee`, `qbo_payroll_update_employee`, `qbo_sales_create_estimate`, `qbo_sales_create_invoice`, `qbo_sales_create_recurring_invoice`, `qbo_sales_delete_estimate`, `qbo_sales_delete_invoice`, `qbo_sales_delete_recurring_invoice`, `qbo_sales_duplicate_estimate`, `qbo_sales_duplicate_invoice`, `qbo_sales_get_estimates`, `qbo_sales_get_invoices`, `qbo_sales_get_recurring_invoices`, `qbo_sales_get_settings`, `qbo_sales_operate_recurring_invoice`, `qbo_sales_send_estimate`, `qbo_sales_send_invoice`, `qbo_sales_send_invoice_reminder`, `qbo_sales_update_estimate`, `qbo_sales_update_invoice`, `qbo_sales_update_recurring_invoice`, `qbo_sales_update_settings`, `quickbooks_labs_connect`, `transactions_get_pdf`
- **Monday Com** (Auto-connect): Connects to mcp.monday.com
  - Plugin URL: `https://mcp.monday.com/mcp`
  - Sign-in: Required
  - Tools: `create_items_and_tasks`, `create_workflows_and_approvals`, `create_dashboards_and_portfolios`, `create_notifications_and_updates`, `create_forms_and_intake`, `get_board_and_project_status_insights`, `update_items_owners_and_status`, `create_boards_and_projects`, `get_board_items`, `list_users_and_teams`, `get_updates`, `create_update`, `list_automations`, `move_object`, `create_workspace`, `create_folder`, `list_workspaces`, `get_user_context`, `search`, `create-sequence`, `get-timeline-items`, `create-timeline-item`, `manage_agent`, `get_monday_knowledge`, `get_assets`, `create_doc`, `update_doc`, `read_docs`, `all_api_read`, `all_api_write`, `search_meetings_content`, `send_feedback`, `vibe_create`
- **Myob**: Connects to mcp.myob.com
  - Plugin URL: `https://mcp.myob.com/mcp`
  - Sign-in: Required
  - Tools: `myob_get_business_info`, `myob_get_financial_year_dates`, `myob_get_outstanding_customer_balances`, `myob_get_outstanding_payables`, `myob_get_profit_loss`, `myob_get_sales_invoice_totals`, `myob_get_standard_payment_terms`
- **Notion** (Auto-connect): Connects to mcp.notion.com
  - Plugin URL: `https://mcp.notion.com/mcp`
  - Sign-in: Required
  - Tools: `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`, `notion-query-data-sources`, `notion-memory-search`, `notion-create-comment`, `notion-get-comments`, `notion-query-meeting-notes`, `notion-create-database`, `notion-update-data-source`, `notion-duplicate-page`, `notion-get-enabled-skills`, `notion-update-enabled-skills`, `notion-convert-page-to-skill`, `notion-upload-skill`, `notion-download-skill`, `notion-list-recent-pages`, `notion-list-favorite-pages`, `notion-list-shared-pages`, `notion-list-private-pages`, `notion-query-multiple-data-sources`, `notion-create-view`, `notion-update-view`, `notion-update-comment`, `notion-set-discussion-resolved`, `notion-set-comment-reaction`, `notion-delete-comment`, `notion-create-attachment`, `notion-download-attachment`, `notion-create-file-upload`, `notion-get-file-download-urls`, `notion-list-page-backlinks`, `notion-delete-pages`, `notion-restore-pages`, `notion-create-folder`, `notion-update-folder`, `notion-delete-databases`, `notion-move-pages`, `notion-connector-search`, `notion-complete-mcp-setup`, `notion-create-suggested-edit`, `notion-get-suggested-edit`, `notion-resolve-suggested-edit`, `notion-view-version`, `notion-calendar-list-calendars`, `notion-calendar-list-events`, `notion-calendar-list-coworkers-events`, `notion-calendar-list-calendar-resources`, `notion-calendar-list-contacts`, `notion-calendar-create-events`, `notion-calendar-update-events`, `notion-calendar-cancel-events`, `notion-search-agents`, `notion-spawn-session`, `notion-send-message-to-session`, `notion-query-sessions`, `notion-search-sessions`, `notion-get-session-status`, `notion-wait-session`, `notion-stop-session`, `notion-list-session-events`, `notion-read-session-event`, `notion-get-tool-access`, `notion-get-async-task`, `notion-get-users`, `notion-get-teams`, `notion-get-groups`, `notion-get-self`
- **PayPal**: Connects to mcp.paypal.com
  - Plugin URL: `https://mcp.paypal.com/mcp`
  - Sign-in: Required
  - Tools: `create_product`, `list_product`, `show_product_details`, `list_disputes`, `get_dispute`, `accept_dispute_claim`, `create_invoice`, `list_invoices`, `get_invoice`, `send_invoice`, `send_invoice_reminder`, `cancel_sent_invoice`, `generate_invoice_qr_code`, `create_order`, `create_refund`, `get_order`, `get_refund`, `pay_order`, `list_transaction`, `create_shipment_tracking`, `get_shipment_tracking`, `cancel_subscription`, `create_subscription`, `create_subscription_plan`, `list_subscription_plans`, `show_subscription_details`, `show_subscription_plan_details`, `update_subscription`
- **Ramp** (Auto-connect): Connects to mcp.ramp.com
  - Sign-in: Required
  - Tools: `execute_query`, `clear_table`, `load_spend_export`, `load_spend_exports`, `load_purchase_orders`, `load_cards`, `load_limits`, `load_entities`, `load_departments`, `load_users`, `load_memos`, `load_locations`, `load_spend_programs`, `load_vendors`, `get_ramp_categories`, `submit_feedback`, `get_current_user`
- **Ringex Chat**: Connects to mcp.labs.ringcentral.com
- **Shopify**: Connects to setup.shopify.com
  - Plugin URL: `https://setup.shopify.com/mcp`
  - Sign-in: Not required
  - Tools: `search_products`, `get-shop-info`, `get-product`, `create-product`, `update-product`, `list-orders`, `get-order`, `list-customers`, `get-inventory-levels`, `set-inventory`, `create-discount`, `add-to-collection`, `run-analytics-query`, `bulk-update-product-status`, `search_collections`, `get-collection`, `create-collection`, `update-collection`, `upload-image`, `switch-shop`, `graphql_schema`, `graphql_query`, `graphql_mutation`, `validate_graphql_codeblocks`, `search_docs_chunks`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`
- **Square**: Connects to mcp.squareup.com
  - Plugin URL: `https://mcp.squareup.com/mcp`
  - Sign-in: Required
  - Tools: `get_service_info`, `get_type_info`, `make_api_request`
- **Stripe**: Connects to mcp.stripe.com
  - Plugin URL: `https://mcp.stripe.com/`
  - Sign-in: Required
  - Tools: `stripe_implementation_planner`, `send_stripe_mcp_feedback`, `search_stripe_documentation`, `stripe_api_search`, `stripe_api_details`, `stripe_api_read`, `stripe_api_write`, `get_balance_summary`, `stripe_analytics`, `list_available_accounts_or_orgs`, `manage_stripe_accounts`
- **TikTok**: Connects to business-api.tiktok.com
  - Plugin URL: `https://business-api.tiktok.com/open_mcp/tt-ads-mcp-layer-anthropic`
  - Sign-in: Required
  - Tools: `advertiser_info_get`, `app_info_get`, `app_list_get`, `app_optimization_event_get`, `auth_advertiser_get`, `bc_get`, `catalog_feed_get`, `catalog_get`, `catalog_overview_get`, `catalog_product_get`, `catalog_set_get`, `catalog_video_package_get`, `creative_portfolio_list_get`, `custom_conversion_list_get`, `dmp_custom_audience_list_get`, `dmp_saved_audience_list_get`, `file_image_ad_search`, `file_music_get`, `identity_get`, `identity_video_get`, `page_get`, `pixel_list_get`, `report_integrated_get`, `smart_plus_ad_create`, `smart_plus_ad_get`, `smart_plus_ad_status_update`, `smart_plus_ad_update`, `smart_plus_adgroup_budget_update`, `smart_plus_adgroup_create`, `smart_plus_adgroup_get`, `smart_plus_adgroup_status_update`, `smart_plus_adgroup_update`, `smart_plus_campaign_create`, `smart_plus_campaign_get`, `smart_plus_campaign_status_update`, `smart_plus_campaign_update`, `tool_execute`, `tool_get`, `tool_list`
- **Trello**: Connects to mcp.trello.com
  - Plugin URL: `https://mcp.trello.com/v1`
  - Sign-in: Required
  - Tools: `trelloReadBoard`, `trelloReadCard`, `trelloReadChecklist`, `trelloReadInbox`, `trelloReadList`, `trelloReadMember`, `trelloReadPlanner`, `trelloReadWorkspace`, `trelloSearch`, `trelloWriteBoard`, `trelloWriteCard`, `trelloWriteChecklist`, `trelloWriteInbox`, `trelloWriteList`, `trelloWritePlanner`
- **Wix**: Connects to mcp.wix.com
  - Plugin URL: `https://mcp.wix.com/mcp`
  - Sign-in: Required
  - Tools: `WixREADME`, `SearchWixWDSDocumentation`, `SearchWixRESTDocumentation`, `SearchWixSDKDocumentation`, `SearchBuildAppsDocumentation`, `SearchWixHeadlessDocumentation`, `ReadFullDocsArticle`, `ReadFullDocsMethodSchema`, `CallWixSiteAPI`, `ListWixSites`, `ManageWixSite`, `SupportAndFeedback`
- **Xero**: Connects to mcp.xero.com
  - Plugin URL: `https://mcp.xero.com/mcp`
  - Sign-in: Required
  - Tools: `get_financial_position`, `get_cash_position`, `get_profit_and_loss`, `get_top_customers_by_revenue`, `get_organisation_financial_year`, `get_organisation_info`, `get_aged_receivables`, `get_aged_payables`, `get_invoices`, `show_invoices_summary`, `get_contacts`, `get_bills`, `get_repeating_invoices`, `get_repeating_bills`, `get_tracking_categories`, `get_purchase_orders`, `get_chart_of_accounts`, `get_bank_account_transactions`, `get_1099_report_summary`, `get_connected_organisations`
- **Zapier**: Connects to mcp.zapier.com
  - Plugin URL: `https://mcp.zapier.com/api/v1/connect`
  - Sign-in: Required
  - Tools: `create_workflow`, `search_triggers`, `execute_zapier_write_action`, `execute_zapier_read_action`, `discover_zapier_actions`, `inspect_zapier_actions`, `enable_zapier_action`, `run_workflow`, `enable_workflow`, `publish_workflow_draft`, `create_workflow_draft`, `update_workflow_draft`, `run_workflow_draft`, `import_zap_to_workflow`, `list_workflows`, `get_workflow`, `list_workflow_runs`, `check_workflow_run`, `get_run_output`, `get_trigger_fields`, `get_trigger_field_choices`, `get_trigger_run`, `update_workflow`, `disable_workflow`, `delete_workflow`, `list_workflow_versions`, `get_workflow_version`, `list_workflow_drafts`, `get_workflow_draft`, `discard_workflow_draft`, `write_code_action`, `list_zapier_connections`, `manage_zapier_connections`, `disable_zapier_action`, `auto_provision_mcp`, `list_zapier_skills`, `get_zapier_skill`, `create_zapier_skill`, `update_zapier_skill`, `delete_zapier_skill`, `get_configuration_url`, `send_feedback`
- **Zoho Books**: Connects to claude-zohobooks.zohomcp.com
  - Plugin URL: United States `https://claude-zohobooks.zohomcp.com/mcp/message`, Europe `https://claude-zohobooks.zohomcp.eu/mcp/message`, India `https://claude-zohobooks.zohomcp.in/mcp/message`, Australia `https://claude-zohobooks.zohomcp.com.au/mcp/message`, Canada `https://claude-zohobooks.zohomcp.ca/mcp/message`, Saudi Arabia `https://claude-zohobooks.zohomcp.sa/mcp/message`, Japan `https://claude-zohobooks.zohomcp.jp/mcp/message`, UAE `https://claude-zohobooks.zohomcp.ae/mcp/message`
  - Sign-in: Required
  - Tools: `get_item`, `list_contacts`, `list_taxes`, `delete_contact`, `get_expense`, `get_invoice`, `get_user`, `create_item`, `delete_sales_order`, `delete_item`, `update_tax`, `delete_estimate`, `list_invoices`, `update_estimate`, `create_purchase_order`, `update_purchase_order`, `create_sales_order`, `get_customer_payment`, `get_contact`, `list_purchase_orders`, `list_users`, `delete_customer_payment`, `list_sales_orders`, `get_purchase_order`, `create_estimate`, `get_estimate`, `list_organizations`, `list_expenses`, `get_sales_order`, `create_expense`, `update_expense`, `update_item`, `list_items`, `create_tax`, `get_tax`, `list_estimates`, `create_invoice`, `update_invoice`, `update_sales_order`, `get_organization`, `delete_tax`, `update_customer_payment`, `create_contact`, `update_contact`, `create_customer_payment`, `delete_expense`, `list_customer_payments`, `delete_purchase_order`, `delete_invoice`
- **Zoho Crm**: Connects to claude-zohocrm.zohomcp.com
  - Plugin URL: United States `https://claude-zohocrm.zohomcp.com/mcp/message`, Europe `https://claude-zohocrm.zohomcp.eu/mcp/message`, India `https://claude-zohocrm.zohomcp.in/mcp/message`, Australia `https://claude-zohocrm.zohomcp.com.au/mcp/message`, Canada `https://claude-zohocrm.zohomcp.ca/mcp/message`, Saudi Arabia `https://claude-zohocrm.zohomcp.sa/mcp/message`, Japan `https://claude-zohocrm.zohomcp.jp/mcp/message`, UAE `https://claude-zohocrm.zohomcp.ae/mcp/message`
  - Sign-in: Required
  - Tools: `Get_Organization`, `Get_Modules`, `Get_Module`, `Get_Fields`, `Get_Layouts`, `Get_Layout`, `Get_Users`, `Get_User`, `Search_Records`, `Get_Records`, `Get_Record`, `executeCOQLQuery`, `Create_Records`, `Update_Record`, `Update_Records`, `Upsert_Records`, `Delete_Record`, `Delete_Records`, `Create_Field`, `Create_Notes`, `Update_Notes`, `Delete_Notes`, `Update_Users`, `Update_User`, `getTimelines`, `Add_Tags_To_Multiple_Records`, `getBulkReadJobDetails`, `getVariables`, `getVariableById`, `putVariableById`, `Get_Tags`, `Create_Tags`, `getAssignmentRules`, `getRelatedLists`, `updateRelatedRecords`, `getRelatedRecords`, `getRelatedRecord`, `delinkRelatedRecord`, `updateSpecificRelatedRecord`, `getAllTerritories`, `convertInventory`
- **Zoho Desk**: Connects to claude-zohodesk.zohomcp.com
  - Plugin URL: United States `https://claude-zohodesk.zohomcp.com/mcp/message`, Europe `https://claude-zohodesk.zohomcp.eu/mcp/message`, India `https://claude-zohodesk.zohomcp.in/mcp/message`, Australia `https://claude-zohodesk.zohomcp.com.au/mcp/message`, Canada `https://claude-zohodesk.zohomcp.ca/mcp/message`, Saudi Arabia `https://claude-zohodesk.zohomcp.sa/mcp/message`, Japan `https://claude-zohodesk.zohomcp.jp/mcp/message`, UAE `https://claude-zohodesk.zohomcp.ae/mcp/message`
  - Sign-in: Required
  - Tools: `getAccount`, `getContact`, `createTicket`, `updateTicket`, `getTickets`, `getTicket`, `deleteTicket`, `getTicketsByContact`, `getTicketsMetrics`, `markTicketAsRead`, `getTicketHistory`, `sendReply`, `getThreads`, `getThread`, `getTicketConversations`, `createTicketComment`, `updateTicketComment`, `getTicketComments`, `getTicketComment`, `deleteTicketComment`, `searchTickets`, `searchContacts`, `searchAccounts`, `createTask`, `updateTask`, `getTasks`, `getTask`, `deleteTask`, `createEvent`, `updateEvent`, `getEvents`, `getEvent`, `deleteEvent`, `createCall`, `updateCall`, `getCalls`, `getCall`, `deleteCall`, `getDepartments`, `getOrganizations`, `getReplyMailAddresses`
- **Zoho Projects**: Connects to claude-zohoprojects.zohomcp.com
  - Plugin URL: United States `https://claude-zohoprojects.zohomcp.com/mcp/message`, Europe `https://claude-zohoprojects.zohomcp.eu/mcp/message`, India `https://claude-zohoprojects.zohomcp.in/mcp/message`, Australia `https://claude-zohoprojects.zohomcp.com.au/mcp/message`, Canada `https://claude-zohoprojects.zohomcp.ca/mcp/message`, Saudi Arabia `https://claude-zohoprojects.zohomcp.sa/mcp/message`, Japan `https://claude-zohoprojects.zohomcp.jp/mcp/message`, UAE `https://claude-zohoprojects.zohomcp.ae/mcp/message`
  - Sign-in: Required
  - Tools: `getAllPortals`, `getPortalDetails`, `getAllProjects`, `getProjectDetails`, `createProject`, `updateProject`, `trashProject`, `restoreProject`, `getTaskListsByPortal`, `getAllProjectTaskLists`, `getTaskListDetails`, `createTaskList`, `createDefaultTasklist`, `updateTaskList`, `getTasksByPortal`, `getTasksByProject`, `getTaskDetails`, `createTask`, `updateTask`, `getPhases`, `getProjectPhases`, `getPhaseDetail`, `createPhase`, `updatePhase`, `getAllPortalIssues`, `getProjectIssues`, `getMyIssues`, `getIssueDetails`, `createProjectIssue`, `updateIssue`
- **Zoom**: Connects to mcp.zoom.us

### Skills

- **ad-manager**: The ads consultant that becomes an ads agent. Reads paid-ad performance natively through the TikTok Ads connector, or via a build-connector Zapier connection for other ad platforms, explains in plain…
- **ap-processor**: Works the bill pile end to end: reads bills and vendor statements out of the AP inbox or from uploaded PDFs and phone photos, pulls out vendor, amount, due date, and line detail, codes each one to the…
- **brand-style**: Sets and updates the owner's brand look and output preferences, which every page and document the plugin produces then follows automatically. Captures the brand from a pasted website link or a plain-w…
- **build-agent**: Turns a task the owner keeps doing by hand into a named, reusable skill they can trigger by name or put on a schedule. Watches them do it once or listens to them describe it, works out what varies and…
- **build-connector**: Gets Claude talking to a tool nobody built an official connector for. Works out what the system is, checks the Claude connector directory for an existing connector first, and when there isn't one conn…
- **business-pulse**: Produces a one-page cross-functional business snapshot for SMB owners — cash position (the ledger: MYOB, NetSuite, QuickBooks, Xero, or Zoho Books), sales trend (PayPal/Square/Stripe), pipeline moveme…
- **call-list**: Builds today's call list. Runs lead-triage to rank the top-5 leads most worth calling, supplies talking points from email history, blocks time on the calendar, and drafts follow-up messages. Trigger o…
- **canva-creator**: Takes an approved content brief and executes a campaign end-to-end: builds the posting calendar, generates Canva designs for social posts, drafts caption and email copy, and stages social sends in Hub…
- **cash-flow-snapshot**: Reads AR/AP, historical cash timing, and known fixed costs from the ledger (MYOB, NetSuite, QuickBooks, Xero, or Zoho Books) or from PayPal, Square, or Stripe — or a CSV upload — and produces a 30/60/…
- **close-month**: Closes the books and turns them into a decision as a three-link chain — month-end-prep reconciles the ledger against every connected payment processor and writes the P&L narrative, cash-flow-snapshot…
- **content-strategy**: Analyzes sales data from PayPal and QuickBooks to find top performers and slow movers, layers in seasonality, and produces a prioritized 30-day content brief: what to push, what offers to run, what to…
- **contract-review**: Lightweight NDA, MSA, and vendor contract review for SMBs without legal on staff. Reads contracts from local files, mail attachments (Gmail or M365), a connected file store (Google Drive or M365), or…
- **crm-autopilot**: Keeps the CRM current without the owner ever opening it. Creates and updates contacts and deals from email, calendar, and call transcripts; logs activity automatically; drafts follow-ups on deals that…
- **grant-rfp-writer**: Finds grant and solicitation opportunities the organization actually qualifies for, runs a hard go/no-go before anyone starts writing, drafts the application or response from past submissions and real…
- **grow-pipeline**: Fills the funnel end to end without the owner babysitting it — reads the market and the competition for context, builds a ranked list of named prospects with a reason attached to each, writes personal…
- **growth-pulse**: Answers one question for an SMB owner — is the growth engine actually working? Pulls sales trend by channel, funnel conversion, campaign return, best and worst performing products, and customer sentim…
- **hiring-screener**: Takes a pile of applications and turns it into a ranked shortlist, scored only against the job's stated rubric, with drafted replies to every candidate, scheduled interviews, and an onboarding checkli…
- **inbox-manager**: Turns a full inbox into a short, ranked list of what actually needs the owner. Reads the mail, sorts it into needs-you, drafted-and-waiting, and handled, writes replies in the owner's own voice, pulls…
- **inventory-planner**: Works out what to reorder and when, from what is actually selling: pulls sales history and stock on hand from Shopify, Square, NetSuite, or an uploaded CSV, computes 7-day and 28-day sales velocity pe…
- **invoice-chase**: Drafts overdue-invoice reminder emails from the ledger (MYOB, NetSuite, QuickBooks, Xero, or Zoho Books) plus PayPal, Stripe, and Airwallex data, matched to each customer's payment history and tone (g…
- **job-post-builder**: Builds end-to-end hiring packets — job post, structured interview guide with scoring rubric, and offer letter template — from a hiring brief. Triggers on: "help me hire", "we're hiring for", "write a…
- **lead-finder**: Builds a ranked list of prospects worth contacting. Works out the owner's ideal customer profile from the customers they already have, finds look-alike companies and the right contact at each, enriche…
- **lead-triage**: Scores inbound HubSpot leads by engagement signals, company fit, and urgency markers, ranks the ones worth a call today with talking points, drafts the follow-ups, and proposes calendar times for the…
- **marketing-monday**: Delivers the weekly growth briefing as one merged read — whether the growth engine is working, what customers are saying in public and private, what competitors actually changed, and the three growth…
- **monday-brief**: Runs the owner's Monday morning briefing as a two-link chain — business-pulse for the cross-connector snapshot of cash, sales, and pipeline, and report-builder for any saved KPI reports the owner has…
- **month-end-prep**: Reconciles the accounting ledger (MYOB, NetSuite, QuickBooks, Xero, or Zoho Books) against PayPal, Shopify, Square, and Stripe settlements, flags transactions that need attention, suspicious duplicate…
- **outreach-composer**: Writes prospect outreach and follow-up sequences that sound like the owner wrote them, not like an AI did. Learns a voice profile from the owner's own sent mail, grounds every message in something spe…
- **pay-the-bills**: Works the bill pile from the AP inbox all the way to a staged payment run — reads and codes every bill, then checks the cash position before a dollar is committed, then stages the run for one-click ap…
- **payroll-prep**: Gets payroll ready to run without anyone getting shorted: pulls timesheets from Gusto, QuickBooks Payroll, or an uploaded spreadsheet, totals regular, overtime, and PTO hours by person, flags every an…
- **plan-payroll**: Runs the payroll-confidence chain end to end — forecasts cash across the payroll window with cash-flow-snapshot, ranks and drafts overdue-invoice reminders with invoice-chase to close any gap, then as…
- **proposal-builder**: Turns whatever came out of a discovery conversation — a call transcript, a voice memo, jobsite photos, an RFP document, a set of drawings, or scrappy notes — into a branded, costed proposal, estimate,…
- **reactivate**: Wins back customers who have quietly stopped buying — finds the ones whose gap has stretched past their own normal rhythm or who are showing churn signals, ranks them by what the relationship was wort…
- **report-builder**: Turns a plain-English description of a recurring report into a real, repeatable report — defines the metrics, pulls them from whatever data sources are connected, delivers a chat summary plus an XLSX…
- **report-pack**: Delivers the owner's custom recurring report pack on a set cadence — runs the saved report definition from report-builder, wraps it in a business-pulse snapshot so the numbers have context, and hands…
- **restock**: Turns what is actually selling into a reorder decision and gets it all the way into the books — computes sales velocity and conservative stockout dates per item, sizes the reorder, drafts the purchase…
- **review-reputation**: Watches what customers are saying in public and in private, then does something about it. Aggregates Google, Yelp, and Facebook reviews alongside disputes, tickets, and email into themes backed by ver…
- **seo-ai-visibility**: Audits and fixes both halves of being found — classic search and AI answers. Search side: rankings, site structure, page speed, titles and descriptions, and content that answers what customers search…
- **smb-onboard**: Claude as the trainer. Walks an SMB owner through connecting their first two tools, runs one recipe to prove immediate value, interviews them about their business (industry, size, top three headaches)…
- **smb-router**: The front door to the Small Business plugin. Listens to what the owner needs right now — vague or specific — and routes them to the best skill or slash command for the moment. Also serves as a guide:…
- **social-content-engine**: Runs the owner's content operation as a standing thing rather than a one-off: keeps a rolling posting calendar, learns the owner's voice, generates on-brand Canva graphics, writes captions that sound…
- **speed-to-lead**: Makes sure no inbound lead goes unanswered. Watches web forms, the shared inbox, and the CRM for new inquiries, qualifies each one against the owner's criteria, drafts a reply in the owner's voice wit…
- **tax-prep**: Prepares tax materials as a two-link chain — month-end-prep confirms the books are closed and reconciled first, then tax-season-organizer calculates the quarterly estimated payment or builds the year-…
- **tax-season-organizer**: Prepares tax-season materials for the owner's accountant, not tax advice. US federal tax; a non-US business gets its closed-books packet instead. Two modes: (1) quarterly estimated tax from YTD net in…
- **ticket-deflector**: Reads a forwarded customer email or ticket, pulls order and refund status from a payments connector (PayPal, Square, or Stripe) or Shopify, account history from the CRM, and open tickets from a suppor…
