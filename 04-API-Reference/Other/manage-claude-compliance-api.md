---
title: "Compliance API - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/compliance-api"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:43Z"
tags: ["api"]
---

# Compliance API

Programmatic access to your organization’s Claude activity, chats, files, projects, sessions in Claude apps, and users for compliance, audit, and governance.

The Compliance API gives Claude Enterprise and Claude Console customers programmatic access to their organization’s Activity Feed. For Claude Enterprise organizations, it also covers the directory of users, roles, and groups across every linked organization; the effective settings in force for each organization; the underlying chats, files, and projects in claude.ai organizations; and sessions in Cowork, Claude Code, Claude Science, Claude for Microsoft 365, the Claude add-ins for Google Docs, Google Sheets, and Google Slides, Claude in Chrome, Claude Tag, and the new projects experience. Security, legal, and compliance teams use it to audit activity, retrieve or delete content, and feed events into downstream tooling.



What you can reach depends on your credential. To compare the key types, see [Which key do you need?](manage-claude-compliance-api-access.md#which-key-do-you-need) on the Compliance API setup page.

The following call returns the most recent activity event in your organization. Any key with the `read:compliance_activities` scope can make it. To create a key and grant it that scope, see [Set up the Compliance API](manage-claude-compliance-api-access.md).

cURL



```python
curl --fail-with-body -sS \
  "https://api.anthropic.com/v1/compliance/activities?limit=1" \
  -H "x-api-key: $ANTHROPIC_COMPLIANCE_ACCESS_KEY" \
  -H "anthropic-version: 2026-10-21"
```

A successful response returns a JSON object containing `data` (an array of `Activity` records), `has_more`, `first_id`, and `last_id`:

Response



```python
{
  "data": [
    {
      "id": "activity_01DeFgHjKmNpQrStUvWxYzAb",
      "created_at": "2026-04-10T08:09:10Z",
      "organization_id": "org_01Wv6QeBcDfGhJkLmNpQrSt8",
      "organization_uuid": "abcdef01-2345-6789-abcd-ef0123456789",
      "actor": {
        "type": "user_actor",
        "email_address": "user@example.com",
        "user_id": "user_01TuVwXyZaBcDeFgH2JkLmN4",
        "ip_address": "192.0.2.34",
        "user_agent": "Mozilla/5.0..."
      },
      "type": "claude_chat_created",
      "claude_chat_id": "claude_chat_01CdEfGhJkMnPqRsTuVwXyZa",
      "claude_project_id": "claude_proj_01KGp4eZNug9ri4kE35RSppq"
    }
  ],
  "has_more": true,
  "first_id": "activity_01DeFgHjKmNpQrStUvWxYzAb",
  "last_id": "activity_01DeFgHjKmNpQrStUvWxYzAb"
}
```

------------------------------------------------------------------------

## How the Compliance API works

Every endpoint lives under `/v1/compliance/*` and takes the `anthropic-version` header ([API versions](../Endpoints/versioning.md)) on every request. How you send a request depends on your organization:

- **Organizations with a Compliance Access Key or an Admin API key:** Send requests to `https://api.anthropic.com` and pass the key in the `x-api-key` header. To provision a key, see [Set up the Compliance API](manage-claude-compliance-api-access.md).
- **Claude Models on Google Cloud (Anthropic managed) organizations:** You don’t create these keys. To read the Activity Feed or call the [Safety Cases API](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#get-access), use the platform’s credentials and its base URL without the workspace. See [Making requests on Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#making-requests).
- **Claude Platform on AWS organizations:** You don’t create these keys. To read the Activity Feed or call the [Safety Cases API](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#get-access), use the platform’s base URL and credentials. See [Making requests on Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md#making-requests).

A credential’s type and scopes determine what it reaches:

- The Activity Feed (`GET /v1/compliance/activities`) is available to any key that carries the `read:compliance_activities` scope. For filters, pagination, and the full `Activity` object, see [Query the Activity Feed](manage-claude-compliance-activity-feed.md).
- The Safety Case endpoints accept some Compliance Access Keys and Console Admin API keys. See [Get access to the Safety Cases API](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#get-access).
- To [read a flagged message](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#read-a-message), use an OAuth access token instead of a key.
- The remaining endpoints require a Compliance Access Key carrying the relevant scope.

A Claude Enterprise tenant has one parent organization (the top-level container that centralizes identity) with linked organizations of two kinds: claude.ai organizations, where users chat and store content, and Claude Console organizations, where users manage Claude API workloads. For a key that covers the parent organization, the directory endpoints (organizations, users, roles, and groups) return data from every linked organization of either kind. The content endpoints (chats, files, projects, project attachments, and sessions) serve Claude Enterprise data only:

| Content endpoints | What they return |
|:---|:---|
| Chat, file, and project endpoints | claude.ai chats, files, and projects. |
| Local session endpoints | Transcripts of sessions on users’ machines (local sessions), captured while users are signed in with their Claude Enterprise account: sessions in Cowork, Claude Code, Claude Science, Claude for Microsoft 365, the Claude add-ins for Google Docs, Google Sheets, and Google Slides, and Claude in Chrome. |
| Remote session endpoints | Transcripts of remote sessions: Cowork sessions started on claude.ai web or mobile, and Claude Tag sessions started in Slack. Remote sessions run in the cloud in Anthropic-managed environments. Claude Tag sessions can also run on a self-hosted runner pool. Sessions in the [new projects experience](manage-claude-compliance-content-data.md#the-new-projects-experience) are remote sessions too, wherever they run. |

A standalone Claude Console organization (one with no parent organization) is not part of a Claude Enterprise tenant; it uses Admin API keys.

All `/v1/compliance/*` endpoints share a rate limit of 600 requests per minute for each parent organization (for a standalone Claude Console organization, for each organization). The local session endpoints count only against that shared limit, and the remote session endpoints carry a second request budget on top. See [429 Too Many Requests](manage-claude-compliance-errors.md#429-too-many-requests) for the response headers and retry contract.

------------------------------------------------------------------------

## Versioning

You must send the `anthropic-version` header on every request. Set it to an available version, for example, `2026-10-21`; see [API versions](../Endpoints/versioning.md) for the list.

If the `anthropic-version` value is empty or is not an available version, every endpoint returns a [400 `invalid_request_error`](manage-claude-compliance-errors.md#missing-or-invalid-version-header). If a request omits the header, some endpoints return a 400 `invalid_request_error`, and the others process it as version `2023-06-01`. Always send the header, so that the same code works on every endpoint.

------------------------------------------------------------------------

## Compliance API versus related features

A few adjacent features overlap with the Compliance API; here is how to choose.

### Export audit logs

The audit log export is a separate feature on the [Data and privacy](https://claude.ai/admin-settings/data-privacy-controls) page under **Organization settings** in claude.ai. It lets owners and primary owners download a CSV of organization events. It’s significantly narrower than the Compliance API: a capped lookback window, CSV download only, and no access to chat, file, or project content. Standardize on the Compliance API for ongoing programmatic use.

### Analytics API

Anthropic provides two analytics APIs: the Claude Enterprise Analytics API and the [Claude Code Analytics API](manage-claude-claude-code-analytics-api.md). Both return aggregated usage and cost figures for IT, FinOps, and platform teams, whereas the Compliance API returns per-event records for security, legal, and compliance teams. The two API families answer different questions, use different keys, and are provisioned separately.

### OpenTelemetry logging

[Cowork’s OpenTelemetry logging](https://support.claude.com/en/articles/14477985-monitor-claude-cowork-activity-with-opentelemetry) and [Claude Code monitoring](../../13-Enterprise-Admin/monitoring-usage.md) stream per-event telemetry, including token, cost, and host metadata, to a collector you run as activity occurs, whereas the Compliance API returns retained per-session transcripts from Anthropic on request and works with your existing Compliance Access Key. OpenTelemetry logging can also capture prompts and responses, but Anthropic recommends the Compliance API for retrieving the content of Cowork and Claude Code sessions. For a table comparing local sessions, remote sessions, and OpenTelemetry logging, see the introduction to [Retrieve session transcripts](manage-claude-compliance-sessions.md).

### Inference hooks

[Inference hooks](manage-claude-inference-hooks.md) act inline: your organization’s AI security server receives each governed prompt before inference and can deny it in real time, whereas the Compliance API retrieves records after the fact and returns richer data, such as organization settings and full non-text files.

------------------------------------------------------------------------

## In this section

[Set up the Compliance API](manage-claude-compliance-api-access.md)

Enable the Compliance API for your organization, then create a Compliance Access Key (with scoped permissions) or an Admin API key, and learn which to use.

[Query the Activity Feed](manage-claude-compliance-activity-feed.md)

Retrieve, filter, and paginate the shared Activity Feed. Supported by both key types.

[Retrieve and delete chats, files, and projects](manage-claude-compliance-content-data.md)

Read chat content, files, and project attachments; delete chats, files, and projects on demand. Compliance Access Key required.

[Retrieve session transcripts](manage-claude-compliance-sessions.md)

List the sessions your users run in Claude apps and agents, such as Cowork and Claude Code, and retrieve their transcripts. Compliance Access Key required.

[List organizations, users, roles, groups, and settings](manage-claude-compliance-org-data.md)

Enumerate linked organizations, members, roles, and directory groups, and read each organization’s effective settings.

[Design your compliance integration](manage-claude-compliance-integration-patterns.md)

Choose a feed-consumption pattern, plan SIEM correlation, and decide your retention approach.

[Security posture in the Compliance API](manage-claude-compliance-security-posture-overview.md)

Get changes on the Security posture page into your SIEM and other security tools.

[Handle Compliance API errors](manage-claude-compliance-errors.md)

Common 400, 401, 403, 404, 409, 429, and 5xx responses from the Compliance API, with the cause and fix for each.

[API reference](../Admin/compliance.md)

Endpoint paths, parameters, and response schemas for every Compliance API call.

[Compliance API FAQ](manage-claude-compliance-faq.md)

Answers to common key, scope, availability, and integration questions.

[PreviousBuild an integration](manage-claude-inference-hooks-endpoint.md)[NextSet up the Compliance API](manage-claude-compliance-api-access.md)
