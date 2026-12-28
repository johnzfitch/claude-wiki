---
title: "Blackthorn Forge MCP for Native Salesforce Event Management"
source_url: https://claude.com/marketplace/plugins/blackthorn-beacon-event-management-for-salesforce
description: "Blackthorn's MCP server for Salesforce events: create, query, and report on events, attendees, tickets, sessions, forms, and email campaigns, over 100 availabl…"
updated: 2026-12-28
---

# Blackthorn Forge MCP for Native Salesforce Event Management

Blackthorn's MCP server for Salesforce events: create, query, and report on events, attendees, tickets, sessions, forms, and email campaigns, over 100 available tools, live against your org.

[Add to Claude](https://claude.ai/directory/bb966230-ca18-4d33-8601-7d54184931c1)

- **Developer tier:** Verified
- **Categories:** Education, Nonprofit
- **Made by:** [Blackthorn.io](https://blackthorn.io/)
- **Sign-in:** Required
- **Plugin URL:** `https://forge.blackthorn.io/api/mcp`
- **Listed:** August 2026
- **More info:** [Documentation](https://forge.blackthorn.io/about), [Support](https://community.blackthorn.io/s/support-request), [Privacy policy](https://docs.blackthorn.io/docs/blackthorn-privacy-policy)

Blackthorn Events turns Salesforce into an event platform; this MCP server lets Claude operate it directly, no exports, no copy-paste.

Connect with Salesforce OAuth 2.0 + PKCE and Claude gets 94 tools across the event lifecycle:

\- Reporting: dashboards, event metrics, ROI, pipeline/finance snapshots, registration funnels, attendee status, session popularity, email performance, donation reports, CSV export.

\- Events, sessions & tickets: create/update events, ticket types, sessions; clone an event (dry-run preview first) in seconds.

\- Attendees & registrations: create, update, look up, and manage records.

\- Speakers & sponsors: create and update records tied to your events.

\- Forms: build registration forms, add questions, create managed dropdowns.

\- Email & audiences: browse templates, list segments/audiences, schedule campaigns, pull performance metrics.

\- Escape hatch: a SOQL query tool (SELECT-only, LIMIT-enforced) and an object-describe tool for anything else.

\- Every write is guarded: deletes require an explicit confirm flag, and the server resolves event names to Salesforce IDs for you, it never asks for a raw record ID or echoes internal field names into chat.

Salesforce stays the system of record. Reads/writes go through standard Salesforce APIs into the Blackthorn-managed objects your team already uses, no shadow database, no bulk copy of your CRM data. Claude never sees your Salesforce password; refresh tokens are encrypted at rest.

Typical asks: "What's registration looking like for the Q3 conference, give me the funnel and where people drop off," "Clone last year's user conference into a new event for October," "Add a dietary-restrictions question to the registration form," "Which sponsors haven't been invoiced yet," "Export the VIP segment as a CSV," or "Schedule the reminder email for everyone who hasn't checked in yet."

Built for planners, marketers, and ops teams running events on Blackthorn's Salesforce-native package.

## Tools

`salesforce_sobject_create`, `salesforce_sobject_get`, `salesforce_sobject_update`, `salesforce_soql_query`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
