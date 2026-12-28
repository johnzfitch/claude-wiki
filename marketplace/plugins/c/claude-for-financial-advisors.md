---
title: "Claude for Financial Advisors"
source_url: https://claude.com/marketplace/plugins/claude-for-financial-advisors
description: "Ready-to-run workflows for financial advisors in Claude Cowork, drawing live data from the tools their firm already uses through third-party connectors. The plugin holds no client data, and the advisor approves any write back to an external system. Claude gathers, organizes, summarizes, compares and presents information, while the advisor exercises judgment, makes the recommendation and gives the…"
updated: 2026-12-28
---

# Claude for Financial Advisors

Ready-to-run workflows for financial advisors in Claude Cowork, drawing live data from the tools their firm already uses through third-party connectors. The plugin holds no client data, and the advisor approves any write back to an external system. Claude gathers, organizes, summarizes, compares and presents information, while the advisor exercises judgment, makes the recommendation and gives the advice. For financial professional use only; not investment, legal, or tax advice.

[Add to Claude](https://claude.ai/plugins/id/1eee7fbd-34e3-478c-ab3f-9c87e61b1e41%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Sales, Financial services, Contacts and leads, Files and documents, Finances, Reference docs
- **Source:** [GitHub](https://github.com/anthropics/claude-for-financial-advisors)
- **Listed:** September 2026

## What’s included

### Connectors

- **55ip**: Connects to mcp.55-ip.com
  - Plugin URL: `https://mcp.55-ip.com/proposal-generation-mcp/mcp`
  - Sign-in: Required
  - Tools: `generate_proposal`, `generate_proposal_pdf`, `get_proposal_results`, `get_proposal_status`
- **Addepar**: Connects to mcp.addepar.com
  - Plugin URL: `https://mcp.addepar.com/`
  - Sign-in: Required
  - Tools: `get_all_entities`, `get_current_user`, `get_exposure`, `get_ownership_graph`, `get_performance_attribution`, `get_portfolio_attribute_metadata`, `get_portfolio_data`, `get_private_fund_cash_movements`, `get_transaction_attribute_metadata`, `get_transactions`, `get_upcoming_private_fund_capital_activity`, `search_addepar_product_docs`, `search_entities`, `search_portfolio_query_attributes`, `search_transaction_query_attributes`
- **Black Diamond**: Connects to bd3.bdreporting.com
  - Plugin URL: `https://bd3.bdreporting.com/mcp`
  - Sign-in: Required
  - Tools: `blackdiamond_ask_data_warehouse`, `blackdiamond_get_navigation_links`, `blackdiamond_get_user_context`, `blackdiamond_invoke_tool`, `blackdiamond_search_help_documentation`, `blackdiamond_search_tools`
- **Blackrock**: Connects to ac360-mcp.blackrock.com
  - Plugin URL: `https://ac360-mcp.blackrock.com/mcp`
  - Sign-in: Required
  - Tools: `acknowledge_terms`, `analyze_characteristics`, `analyze_esg`, `analyze_fund_health`, `analyze_opportunities`, `analyze_portfolio`, `analyze_risk`, `analyze_scenarios`, `build_comparison_link`, `clone_household_portfolio`, `clone_portfolio`, `compare_performance`, `create_household_portfolio`, `create_portfolio`, `get_advisor_center_link`, `get_analysis_date`, `get_model`, `get_portfolio`, `list_household_portfolios`, `list_models`, `list_portfolios`, `project_wealth`, `search_products`, `search_securities`, `show_terms`, `simulate_performance`, `update_advisory_fee`, `update_household_portfolio`, `update_portfolio`
- **Box**: Connects to mcp.box.com
  - Plugin URL: `https://mcp.box.com/`
  - Sign-in: Required
  - Tools: `who_am_i`, `search_folders_by_name`, `list_folder_content_by_folder_id`, `search_files_keyword`, `search_files_metadata`, `ai_qa_single_file`, `ai_qa_multi_file`, `ai_qa_hub`, `ai_extract_freeform`, `ai_extract_structured`, `get_file_content`, `upload_file`, `upload_file_version`, `create_folder`, `list_tasks`, `list_hubs`, `get_hub_details`, `get_hub_items`, `get_file_details`, `get_folder_details`
- **Cais**: Connects to mcp.caisgroup.com
  - Plugin URL: `https://mcp.caisgroup.com/mcp`
  - Sign-in: Required
  - Tools: `ask_caisey`, `get_caisey_session`, `list_caisey_sessions`, `render_citation_page`
- **Capital Group**: Connects to mcp.capitalgroup.com
  - Plugin URL: `https://mcp.capitalgroup.com/mcp`
  - Sign-in: Required
  - Tools: `research___knowledge_get_document`, `research___knowledge_get_image`, `research___knowledge_search`
- **Conquest Planning**: Connects to api.conquest-cloud.com
- **Daloopa**: Connects to mcp.daloopa.com
  - Plugin URL: `https://mcp.daloopa.com/server/mcp`
  - Sign-in: Required
  - Tools: `discover_companies`, `discover_company_series`, `get_company_fundamentals`
- **Dropbox** (Auto-connect): Connects to mcp.dropbox.com
  - Plugin URL: `https://mcp.dropbox.com/claude_app_mcp`
  - Sign-in: Required
  - Tools: `check_job_status`, `copy`, `create_file`, `create_file_request`, `create_folder`, `create_shared_link`, `delete`, `download_link`, `fetch`, `file_preview`, `get_file_metadata`, `get_file_request`, `get_shared_link_metadata`, `list_file_requests`, `list_folder`, `list_shared_links`, `move`, `search`, `who_am_i`
- **Factset**: Connects to mcp.factset.com
  - Plugin URL: `https://mcp.factset.com/content/v1`
  - Sign-in: Required
  - Tools: `FactSet_CalendarEvents`, `FactSet_EntityReference`, `FactSet_EstimatesConsensus`, `FactSet_Fundamentals`, `FactSet_FundsETF`, `FactSet_FundsScreener`, `FactSet_GeoRev`, `FactSet_GlobalPrices`, `FactSet_MergersAcquisitions`, `FactSet_Metrics`, `FactSet_Ownership`, `FactSet_People`, `FactSet_PrivateEquityVC`, `FactSet_RBICS`, `FactSet_SupplyChain`, `FactSet_UnstructuredContent`, `FactSet_CompanyScreener`, `FactSet_TermsConditions`, `FactSet_PrivateCompany`, `FactSet_DebtCapitalStructure`, `FactSet_Macroeconomics`, `FactSet_QFL`, `FactSet_BondPrices`, `FactSet_CorporateActivismGovernance`, `FactSet_SupplyChainV2`
- **Finny**: Connects to mcp.finny.com
  - Plugin URL: `https://mcp.finny.com/mcp`
  - Sign-in: Required
  - Tools: `get_campaign_performance`, `get_help_article`, `get_upload_status`, `list_campaigns`, `preview_prospect_upload`, `search_help_center`, `upload_prospects`
- **Flourish Financial**: Connects to www.flourish.com
  - Plugin URL: `https://www.flourish.com/api/mcp/v2.0`
  - Sign-in: Required
  - Tools: `flourish_get_me`, `flourish_get_pending_invitations`, `flourish_get_rates`, `flourish_get_user`, `flourish_invite_user`, `flourish_list_users`, `flourish_search_users_by_email`, `flourish_search_users_by_id`, `flourish_search_users_by_name`
- **Franklin Templeton**: Connects to api.frk.com
  - Plugin URL: `https://api.frk.com/mcp/v1/ft-funds-insights/mcp`
  - Sign-in: Required
  - Tools: `get_ft_query_funds`, `get_ft_search_insights`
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
- **Icapital**: Connects to s.icapitalnetwork.com
- **Invesco**: Connects to financial-professional-mcp.invesco.com
  - Plugin URL: `https://financial-professional-mcp.invesco.com/mcp`
  - Sign-in: Required
  - Tools: `get_model_positions`, `get_models`, `get_referral_script`
- **Jump**: Connects to my.jumpapp.com
  - Plugin URL: `https://my.jumpapp.com/mcp`
  - Sign-in: Required
  - Tools: `jump_get_document_content`, `jump_get_meeting_content`, `jump_list_documents`, `jump_list_meetings_beta`, `jump_search_jump_contact`, `jump_search_meeting_participants`, `jump_search_meetings`, `jump_semantic_document_search`, `jump_semantic_meeting_search`
- **Microsoft 365**: Connects to microsoft365.mcp.claude.com
  - Plugin URL: `https://microsoft365.mcp.claude.com/mcp`
  - Sign-in: Required
  - Tools: `sharepoint_search`, `sharepoint_folder_search`, `outlook_email_search`, `outlook_calendar_search`, `find_meeting_availability`, `chat_message_search`, `read_resource`
- **Moneyguide**: Connects to www.moneyguidepro.com
- **Morningstar**: Connects to mcp.morningstar.com
  - Plugin URL: `https://mcp.morningstar.com/mcp`
  - Sign-in: Required
  - Tools: `morningstar-id-lookup-tool`, `morningstar-data-tool`, `morningstar-analyst-research-tool`, `morningstar-articles-tool`, `morningstar-screener-tool`, `morningstar-fund-holdings-tool`
- **Msci**: Connects to mcp.msci.com
  - Plugin URL: `https://mcp.msci.com/mcp/v1.0/mcp`
  - Sign-in: Required
  - Tools: `calculate_metrics`, `get_index_dashboard`, `list_index_methodologies`, `search_index_methodology`, `search_index_methodology_stack`, `search_index_indexes`, `search_index_datapoints`, `fetch_index_data`, `search_index_securities`, `fetch_index_timeseries`, `get_pa_help`, `get_pci_user_profiles`, `get_pci_analysis_context`, `get_pci_measure_detail`, `get_tpm_logins`, `get_tpm_context`, `get_tpm_transparency_analysis`, `get_rai_catalog`, `get_rai_metadata`, `get_rai_results`, `get_rai_reference_docs`, `read_at_instruction_guidance`, `get_at_server_info`, `get_at_server_auth`, `list_at_pai_groups`, `list_at_pai_portfolios`, `get_at_pai_date_range`, `search_at_pai_portfolio`, `query_at_pai_agent`, `select_at_pai_workspace`, `get_at_pai_risk_report`, `manage_at_workflow`, `query_sustainability_climate_data`, `query_sustainability_climate_taxonomy`, `get_sustainability_climate_api_integration_help`, `search_MSCI_knowledge`
- **Nevis**: Connects to app.neviswealth.com
  - Plugin URL: `https://app.neviswealth.com/mcp`
  - Sign-in: Required
  - Tools: `nevis_create_client`, `nevis_create_note`, `nevis_create_note_comment`, `nevis_create_task`, `nevis_create_task_comment`, `nevis_delete_comment`, `nevis_delete_note`, `nevis_delete_task`, `nevis_get_client`, `nevis_get_current_user`, `nevis_get_note`, `nevis_get_task`, `nevis_list_client_summaries`, `nevis_list_clients`, `nevis_list_notes`, `nevis_list_tasks`, `nevis_list_users`, `nevis_update_client`, `nevis_update_comment`, `nevis_update_note`, `nevis_update_task`
- **Orion Advisor Solutions**: Connects to gateway.oriondenali.ai
  - Plugin URL: `https://gateway.oriondenali.ai/mcp`
  - Sign-in: Required
  - Tools: `orion_connect_generate_report_rb3`, `orion_connect_get_current_value`, `orion_connect_get_household_address`, `orion_connect_get_report_parameters`, `orion_connect_list_household_accounts`, `orion_connect_list_reports`, `orion_connect_lookup_account_owner`, `orion_connect_search_accounts`, `orion_connect_search_households`, `redtail_add_activity`, `redtail_add_opportunity`, `redtail_create_note`, `redtail_get_activity`, `redtail_get_contact`, `redtail_list_activity_reference_data`, `redtail_list_opportunity_reference_data`, `redtail_search_activities`, `redtail_search_contacts`, `redtail_search_opportunities`
- **Salesforce**: Connects to api.salesforce.com
  - Sign-in: Required
  - Tools: `describe`, `discover`, `dispatch`, `dispatch_readonly`, `display_widget`
- **Schwab**: Connects to agent.schwabinstitutional.com
  - Plugin URL: `https://agent.schwabinstitutional.com/mcp`
  - Sign-in: Required
  - Tools: `schwab-as-diagnostic-ping`, `schwab-as-get-account-holders`, `schwab-as-get-balances-detail`, `schwab-as-get-move-money-activities`, `schwab-as-get-object-status-events`, `schwab-as-get-positions-detail`, `schwab-as-get-standing-authorization-detail`, `schwab-as-get-statuses`, `schwab-as-get-tax-withholding-elections`, `schwab-as-get-transaction-detail`, `schwab-as-list-account-owners`, `schwab-as-list-accounts`, `schwab-as-list-alert-details`, `schwab-as-list-alerts`, `schwab-as-list-balances`, `schwab-as-list-client-inquiries`, `schwab-as-list-costbasis-preferences`, `schwab-as-list-document-preferences`, `schwab-as-list-master-accounts`, `schwab-as-list-positions`, `schwab-as-list-preferences-and-authorizations`, `schwab-as-list-profiles`, `schwab-as-list-rgl-transactions`, `schwab-as-list-standing-authorizations`, `schwab-as-list-status-feed`, `schwab-as-list-transactions`, `schwab-as-list-ugl-position-lots`, `schwab-as-list-ugl-positions`, `schwab-as-tools-guide`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`
- **Snowflake**: Sends data to another service
  - Sign-in: Required
  - Tools: `Cortex Agents`, `Cortex Search`
- **Sp Global**: Connects to kfinance.kensho.com
- **Tamarac**: Connects to envestnet.io
- **Vanguard Advisor Tools**: Connects to mcp.vanguard.com
  - Plugin URL: `https://mcp.vanguard.com/advisors`
  - Sign-in: Not required
  - Tools: `get_model_portfolios`
- **Wealth Com**: Connects to mcp.wealth.com
  - Plugin URL: `https://mcp.wealth.com/mcp`
  - Sign-in: Required
  - Tools: `find_client`, `get_clients`, `get_estate_risks`, `get_estate_snapshot`, `get_executive_summary`, `get_extraction_result`, `get_lookback_report`, `list_documents`, `upload_extract_document`
- **Wealthbox**: Connects to mcp.crmworkspace.com
  - Plugin URL: `https://mcp.crmworkspace.com/mcp`
  - Sign-in: Required
  - Tools: `AddRelatedContact`, `AddTag`, `CreateComment`, `CreateContact`, `CreateCustomObject`, `CreateEvent`, `CreateNote`, `CreateOpportunity`, `CreateProject`, `CreateTag`, `CreateTask`, `CreateWorkflow`, `GetContact`, `GetCustomFieldValue`, `GetCustomObject`, `GetCustomObjectType`, `GetEvent`, `GetMeeting`, `GetNote`, `GetOpportunity`, `GetOpportunityPipeline`, `GetOpportunityStage`, `GetProject`, `GetRepeatingTask`, `GetTask`, `GetUser`, `GetWorkflow`, `GetWorkflowTemplate`, `LinkContactToRecord`, `ListComments`, `ListContactSources`, `ListContactTypes`, `ListContacts`, `ListCustomFieldOptions`, `ListCustomFieldValues`, `ListCustomFields`, `ListCustomObjectTypes`, `ListCustomObjects`, `ListEventCategories`, `ListEvents`, `ListMeetings`, `ListNotes`, `ListOpportunities`, `ListOpportunityPipelines`, `ListOpportunityStages`, `ListProjects`, `ListRepeatingTasks`, `ListTags`, `ListTaskCategories`, `ListTasks`, `ListTeams`, `ListUsers`, `ListWorkflowSteps`, `ListWorkflowTemplates`, `ListWorkflows`, `ListWorkspaces`, `SetCustomFieldValue`, `UpdateContact`, `UpdateCustomObject`, `UpdateEvent`, `UpdateMeeting`, `UpdateNote`, `UpdateOpportunity`, `UpdateProject`, `UpdateTask`, `UpdateWorkflow`, `UpdateWorkflowStep`
- **Zocks**: Connects to mcp.zocks.io
  - Plugin URL: `https://mcp.zocks.io/v1/mcp`
  - Sign-in: Required
  - Tools: `contacts_search_contacts`, `contacts_get_contact_details`, `meetings_list_past_sessions`, `meetings_list_upcoming_sessions`, `meetings_get_transcript`, `ai_results_list_results`, `ai_results_get_ai_result`, `ai_results_get_agent_result`
- **Zoom**: Connects to mcp.zoom.us

### Skills

- **alts-brief**: Prepare a meeting-ready alternative-investments brief for a client, household, IRA, trust, or named account before a review: pulls the alts book from the alts platforms, iCapital, Addepar and CAIS (po…
- **compliance**: Write or review any client-facing message or material (emails, letters, newsletters, social posts, website copy, presentations, reports, proposals) to the SEC rules that govern investment advisers — t…
- **estate-and-tax-brief**: Prepare a meeting-ready estate and tax brief for a household: opens with what was discussed and actioned since the last meeting, in the CRM (Wealthbox/Redtail/Salesforce), pulls the estate plan from t…
- **onboarding**: Welcome and set up a new Claude for Financial Advisors user. Gets to know the advisor's firm, learns their day-to-day pain points and tech stack, walks them through connecting their tools, explains th…
- **portfolio-rebalance-review**: Run a portfolio review for a client or household — performance pulled from the connected portfolio platform (Orion Connect, Addepar or Envestnet/Tamarac), holdings and tax lots from the custodian (Sch…
- **post-meeting**: Turn a client meeting into next-best-action follow-up for a financial advisor — no drafting required. Given a meeting from the meeting-intelligence tool or the CRM (for example Zocks or Wealthbox), or…
- **pre-meeting**: Prepare a complete client review meeting prep document for a financial advisor, for whatever timeframe the review covers (quarterly, annual, ad hoc). Given a household name or email and a timeframe, p…
- **prospect-intake**: Start a new prospect's intake, with or without their files in hand — a request naming a new prospect and attaching no documents is a normal starting point, because Step 1 searches the connected tools…

### Agents

- **compliance-lookup**: Check one thing against one connected system on behalf of the compliance skill — who a testimonial's author is to the firm (client status, relationships, conflicts), or whether a specific factual clai…
- **compliance-scan**: Scan one piece of client-facing content against the Marketing Rule's seven general prohibitions and the specific content rules (performance, testimonials, third-party ratings, promissory language, fid…
- **holdings-sanity**: Run the seven data-sanity checks over one household's holdings and performance data before any drift or tax figure is computed from it — temporal, magnitude, aggregation, reconciliation, completeness,…
- **research-read**: Search one connected research platform, an asset manager's published research (for example Capital Group), for the topics a skill hands it, and return each topic's findings as finished entries with th…
- **source-extract**: Pull one system's data for one already-identified household and return it as a filled field schema. Dispatched once per source by a skill that needs several systems read at once — email, CRM, portfoli…
- **statement-extract**: Read one account statement, export, or screenshot and return its accounts and holdings as a normalized record, with every unreadable field marked rather than guessed and every computed figure marked a…
- **titling-compare**: Compare what a household's estate plan intends against how its accounts are actually titled and beneficiaried, row by row, and return a comparison table plus categorized mismatches. Reports unmatched…
