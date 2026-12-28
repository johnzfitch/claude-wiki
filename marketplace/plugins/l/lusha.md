---
title: "Lusha"
source_url: https://claude.com/marketplace/plugins/lusha
description: "Prospect, enrich, and build call-ready lead lists using Lusha's B2B intelligence platform — verified phone numbers, company signals, and lookalike targeting."
updated: 2026-12-28
---

# Lusha

Prospect, enrich, and build call-ready lead lists using Lusha's B2B intelligence platform — verified phone numbers, company signals, and lookalike targeting.

[Add to Claude](https://claude.ai/plugins/id/6154d9bf-d175-4e71-8160-d68e396013d9%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install lusha@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Sales, Contacts and leads, Websites
- **Source:** [GitHub](https://github.com/lusha-oss/lusha-mcp-plugin)
- **Listed:** June 2026
- **More info:** [Developer website](https://www.lusha.com/), [Support](https://docs.lusha.com/mcp/overview), [Privacy policy](https://www.lusha.com/legal/privacy-notice/), [Terms of service](https://www.lusha.com/terms_and_conditions)

Connect Lusha to Claude to access verified B2B data, contact data, and company data without leaving your chat. Lusha is a B2B database and sales intelligence platform with 300M+ verified contacts, direct emails, phone numbers, and mobile numbers, plus actionable buyer signals - used for prospecting, data enrichment, and lead enrichment across sales, marketing, and RevOps workflows. Backed by GDPR, CCPA, SOC 2 Type II, and ISO 27701 compliance. It is perfect for building prospect lists, researching accounts before a call, qualifying inbound leads, and natural language prospecting inside Claude.

## What’s included

### Connectors

- **Lusha**: Connects to mcp.lusha.com
  - Plugin URL: `https://mcp.lusha.com/mcp/claude`
  - Sign-in: Required
  - Tools: `contacts_search`, `companies_search`, `prospecting_contact_search`, `prospecting_contact_enrich`, `prospecting_company_search`, `prospecting_company_enrich`, `prospecting_contact_filters`, `prospecting_company_filters`, `account_usage`, `lookalike_companies`, `lookalike_contacts`, `signals_contacts_get`, `signals_contacts_search`, `signals_contact_filters`, `signals_companies_get`, `signals_companies_search`, `signals_company_filters`, `decision_makers_search`, `purchase_options`, `recommendations_companies`, `recommendations_companies_filters`, `recommendations_contacts`, `recommendations_contacts_filters`, `website_visits_search`

### Skills

- **enrich-contact**: Look up a person and get their verified phone numbers, email, and company context. Use when the user says "look up [name]", "get me the contact info for [person]", "find [name]'s phone number", "who i…
- **lookalike-prospect**: Find companies or contacts similar to a set of references, then enrich results with verified phone numbers. Use when the user says "find companies like my best customers", "find more contacts like the…
- **outreach-research**: Builds a reusable outreach positioning brief: what the user's company sells, to which personas, with what proof, and against which competitors. Use when asked to build, review or update a positioning…
- **outreach-sequence**: Drafts personalized B2B outreach (Email 1, optional Email 2 and 3, and LinkedIn copy) for contacts the user already has, from an outreach-research positioning brief plus Lusha buying signals. Use when…
- **prospect**: Build a targeted list of contacts or companies from Lusha and return verified phone numbers alongside emails. Use when the user says "find me [title] at [company type]", "build a list of [ICP descript…
- **save-or-export**: Save Lusha contacts or companies from this conversation to a Lusha Workspace table, or export them to the user's CRM (Salesforce, HubSpot and other supported CRMs). Use when the user says "save these…
- **score-my-list**: Score and rank a list of companies or contacts the user already has (a CSV, a pasted list of domains or names, or a Lusha Workspace table) by fit to their ICP and by live buying signals, then split it…
- **set-up-my-icp**: Set up the user's Ideal Customer Profile (an ICP Target Profile in Lusha) by asking the profile questions one at a time, drafting each answer from what is already known about their company and custome…
- **signal-prospect**: Find companies or contacts triggered by a buying signal, then surface verified phone numbers for the right decision makers. Use when the user says "find companies that just raised funding", "who's sur…
- **website-visitor-followup**: Turn the companies visiting the user's own website into a call list: rank recent visitors by engagement, keep the hot ones, check them against the user's ICP, find the decision makers and reveal their…
- **work-my-accounts**: Tell the user which accounts to work next and why, from Lusha's recommendations ranked on their own ICP and live buying signals, then find and enrich the decision makers at the accounts they pick. Use…
