---
title: "Leadfeeder"
source_url: https://claude.com/marketplace/plugins/leadfeeder
description: "Turn website visitor signals into pipeline. Six Leadfeeder-powered skills — Getting Started, Daily Visitor Brief, Visitor Company Brief, Outreach Companion, Find My Buyer, and Add to Pipeline — let you identify high-intent accounts, research buyers, find the right contacts, personalise outreach, and add companies to your lists, all from within Claude. New here? Type \"Set up my Leadfeeder brief\"…"
updated: 2026-12-28
---

# Leadfeeder

Turn website visitor signals into pipeline. Six Leadfeeder-powered skills — Getting Started, Daily Visitor Brief, Visitor Company Brief, Outreach Companion, Find My Buyer, and Add to Pipeline — let you identify high-intent accounts, research buyers, find the right contacts, personalise outreach, and add companies to your lists, all from within Claude. New here? Type "Set up my Leadfeeder brief" to run a 30-second readiness check first.

[Add to Claude](https://claude.ai/plugins/id/4ed556d2-8a41-41fe-9587-5063de564e1c%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Works with:** Claude
- **Categories:** Sales, Contacts and leads, Websites
- **Source:** [GitHub](https://github.com/leadfeeder/leadfeeder-mcp-plugin)
- **Listed:** September 2026
- **More info:** [Developer website](https://www.leadfeeder.com/)

The Leadfeeder plugin turns the companies visiting your website into pipeline without leaving Claude. Leadfeeder shows you which companies are on your site and how well they fit your ideal customer. With the plugin, you can ask Claude to identify high-intent accounts, research buyers, find the right contacts, personalise outreach, and add companies to your lists.

Six skills cover the work from first signal to saved account. Getting Started runs a 30-second readiness check. Daily Visitor Brief surfaces the high-intent accounts on your site. Visitor Company Brief researches a company that visited. Find My Buyer finds the right contacts there. Outreach Companion helps you personalise your outreach. Add to Pipeline adds companies to your Leadfeeder lists. The plugin also includes the Leadfeeder connector, which gives Claude access to your Leadfeeder data.

**How to use:**  
Install the plugin and sign in with your own Leadfeeder account. New here? Type “Set up my Leadfeeder brief” to run the readiness check first. Then describe what you want and Claude picks the right skill, whether that’s a brief on today’s visitors, research on a company that visited, the right contacts to reach, or a draft of personalised outreach.

## What’s included

### Connectors

- **Leadfeeder**: Connects to mcp.leadfeeder.com
  - Plugin URL: `https://mcp.leadfeeder.com/mcp`
  - Sign-in: Required
  - Tools: `add_company_to_lists`, `add_contact_to_lists`, `assign_tags_to_company`, `create_company_enrichment_job`, `create_custom_field`, `create_find_contact_data_job`, `create_list`, `create_tag`, `create_web_visits_custom_feed`, `delete_custom_field`, `delete_list`, `delete_tag`, `delete_web_visits_custom_feed`, `enrich_ip`, `estimate_company_enrichment_job`, `estimate_find_contact_data_job`, `get_account_info`, `get_buyer_persona`, `get_buyer_personas`, `get_campaign`, `get_campaign_stats`, `get_campaigns`, `get_companies_by_ids`, `get_company`, `get_company_enrichment_job`, `get_company_financials`, `get_company_ips`, `get_contact`, `get_contacts`, `get_current_user_info`, `get_custom_field`, `get_custom_fields`, `get_find_contact_data_job`, `get_icp`, `get_icps`, `get_list`, `get_lists`, `get_tag`, `get_tags`, `get_web_visits_companies`, `get_web_visits_custom_feed`, `get_web_visits_custom_feed_folders`, `get_web_visits_custom_feeds`, `get_web_visits_tracker`, `match_companies`, `remove_company_from_lists`, `remove_contact_from_lists`, `search_companies`, `search_companies_signals`, `search_contacts`, `search_web_visits`, `unassign_tags_from_company`, `update_campaign`, `update_custom_field`, `update_list`, `update_tag`, `update_web_visits_custom_feed`, `usage`

### Skills

- **a-getting-started**: One-time setup and readiness check for the Leadfeeder plugin — confirms the account is configured, checks that ICPs exist, verifies website visitors are actually being tracked, and then runs a sample…
- **add-to-pipeline**: Tag a company and/or add it to a list in Leadfeeder. Use this skill when the user wants to action a company — "tag Acme as Hot Lead", "add Acme to my DACH-Enterprise list", "mark Acme as Tier-1", "put…
- **daily-visitor-brief**: Build a prioritised daily brief of website visitor companies from Leadfeeder, ranked by ICP fit and engagement signal. Use this skill when the user asks "what should I work on today", "show me today's…
- **find-my-buyer**: Identify the best 1–5 contacts to reach out to at a named company, ranked by Buyer Persona fit and visit identification, plus a buying-committee coverage read showing which departments are covered and…
- **outreach-companion**: Pull visit context and recent signals for a named contact or company and return structured talking points for outreach. Use this skill when the user wants to prepare a personalised message — "draft ou…
- **visitor-company-brief**: Produce a deep, structured company brief on a single named company from Leadfeeder — firmographics, engagement history, contacts on file, recent intent signals, and a recommended next move. Use this s…
