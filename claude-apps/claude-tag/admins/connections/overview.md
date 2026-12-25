---
title: "Per-service connection guides"
source_url: https://claude.com/docs/claude-tag/admins/connections/overview
description: "Step-by-step setup for each tool Claude Tag can connect to. Each guide covers the dedicated account to create, the credential to enter, and the URL to allow."
updated: 2026-12-04
---

# Per-service connection guides

Each guide covers one service: how to create the credential as a dedicated identity, what to paste into the connect form, and the **Allowed websites** value. For the model behind connectors (credential types, Agent Proxy, allowed websites, bundles), see [Give Claude access](../add-connections.md).

> [!WARNING]
> Always connect a dedicated account for Claude (for example, `claude@yourcompany.example.com`), not your personal login. Anyone in a channel where the connector applies can use it through Claude, so whatever this account can reach is available to every member of those channels. See [Create a dedicated account per service](../add-connections.md#create-a-dedicated-account-per-service). Before you add a connector, see [where a new connector applies](../add-connections.md#add-a-connector).

| Service | Category | Guide |
| :--- | :--- | :--- |
| Datadog | Monitoring | [Connect Datadog](datadog.md) |
| Sentry | Monitoring | [Connect Sentry](sentry.md) |
| PagerDuty | Monitoring | [Connect PagerDuty](pagerduty.md) |
| Linear | Issue tracking | [Connect Linear](linear.md) |
| Asana | Issue tracking | [Connect Asana](asana.md) |
| Jira and Confluence | Issue tracking | [Connect Jira and Confluence](atlassian.md) |
| Notion | Knowledge and docs | [Connect Notion](notion.md) |
| Google (Drive, Calendar, Gmail) | Knowledge and docs | [Connect Google](google.md) |
| HubSpot | Go-to-market | [Connect HubSpot](hubspot.md) |
| Salesforce | Go-to-market | [Connect Salesforce](salesforce.md) |
| Gong | Go-to-market | [Connect Gong](gong.md) |
| GitLab | Code | [Connect GitLab](gitlab.md) |
| BigQuery (custom) | Data warehouse | [Connect BigQuery](bigquery.md) |
| Snowflake | Data warehouse | [Connect Snowflake](snowflake.md) |
| Amplitude | Product analytics | [Connect Amplitude](amplitude.md) |
| Stripe | Billing | [Connect Stripe](stripe.md) |
| Vercel | Deployments | [Connect Vercel](vercel.md) |

GitHub is managed through the Claude GitHub App rather than a credential; see [Configure GitHub access](../configure-github.md).

Services marked (custom) aren't in the **Add a connector** list. Add them with **Custom connector** following their guide.

## Connect a service that has no guide

You can add any app that has an API as a custom connector or a custom MCP server, including services this page has no guide for. See [Connect a custom service](custom.md) for the credential types and form fields.

## When a connector fails after setup

If Claude says it can't reach a service you connected, start with the checks at the top of [Troubleshoot Claude Tag setup](../troubleshooting.md). Open the channel's page from the **Channels** tab under **Claude's access** and confirm the connector is listed in its **Claude's access** table. Then rerun the test in a new thread.

Two entries on the troubleshooting page cover connector failures directly:

* [A connection works in one channel but not another](../troubleshooting.md#a-connection-works-in-one-channel-but-not-another): the connector, or the bundle that holds it, likely doesn't apply to the failing channel
* [I hit an authentication error and couldn't finish this turn](../troubleshooting.md#i-hit-an-authentication-error-and-couldnt-finish-this-turn): Claude posts that message when its own request fails an authentication check. A connected service's failing credential surfaces as a tool error inside Claude's reply instead
