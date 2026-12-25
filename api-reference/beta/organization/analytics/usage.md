---
title: "Usage (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/analytics/usage
description: "Get Token Usage By Dimension"
---

# Usage (Beta)

## Get Token Usage By Dimension

**GET** `/v1/organizations/analytics/usage`

Get token usage across a date range, broken out by dimension.

Returns one row per combination of the requested `group_by[]`
dimensions (and time bucket, when `time_bucket_width` is set) that has
usage in the range, ranked by the `order_by` metric or ordered by time
bucket; every combination is returned across pages. With no `group_by[]`
and no `time_bucket_width`, a single row aggregates the whole range.
Includes all usage, whether or not it is attributable to a seat user.
Requires an API key with the `read:analytics` scope, or an Admin API key.
This endpoint is in beta and is not available to organizations with HIPAA
readiness enabled: their API requests return a 400 error. A parent
organization's report across its child organizations leaves out the child
organizations that have HIPAA readiness enabled. If the parent has child
organizations and all of them have HIPAA readiness enabled, the request
returns a 400 error.

[Parameters, response and examples](usage/list.md)

## Domain types

### Beta Analytics Usage Group

- `BetaAnalyticsUsageGroup object`

  The dimension values one usage row is broken out by; each is null
  unless its dimension is in `group_by[]`.

  - `actor: BetaAnalyticsActor or null`

    The identity the usage is attributed to: the user if one is attributed, else the service account, else the federated (cloud-platform) identity, else the API key. Populated only when `actor` is in `group_by[]`; null for usage with no attributable identity, and for users' and federated identities' usage when the reader is a member who can see only some workspaces. Distinct identities the server cannot render also read null, each as its own row.

    - `BetaAnalyticsReportUserActor object`
      - `type: "user_actor"`

        Actor type. Always `"user_actor"`.

      - `deleted: boolean`

        True when the account has been deleted, or when the user is no longer a member of the organization or its associated organizations (for example, their membership was removed or they were deprovisioned via your identity provider). `email_address` and `name` follow the rules described on those fields. The `user_id` is still populated for reconciliation.

      - `email_address: string or null`

        The user's current email address, including for most users who are no longer members of the organization. Null when the account has been deleted and for system-minted service accounts. Can also be withheld (null) for a user who is no longer a member.

      - `name: string or null`

        The user's current full name. `"Deleted User"` when the account has been deleted, or when the user is no longer a member and the organization hides removed users' names. Otherwise null when the user has not set one, or when `email_address` is withheld.

      - `user_id: string`

        Tagged user ID.

    - `BetaAnalyticsServiceAccountActor object`
      - `type: "service_account_actor"`
      - `service_account_id: string`

        Tagged service account ID.

    - `BetaAnalyticsFederatedActor object`
      - `type: "federated_actor"`
      - `provider: BetaAnalyticsFederatedActorProvider`

        The trusted provider that asserted the caller's identity.

        - `BetaAnalyticsFederatedActorAWSProvider object`
          - `type: "aws"`
          - `account_id: string`

            The AWS account the organization is bound to.

          - `signed_principal: string`

            The AWS-signed ARN of the IAM principal that made the requests.

        - `BetaAnalyticsFederatedActorAzureProvider object`
          - `type: "azure"`
          - `subscription_id: string`

            The Azure subscription the organization is bound to.

        - `BetaAnalyticsFederatedActorGCPProvider object`
          - `type: "gcp"`
          - `project_number: string`

            The Google Cloud project the organization is bound to.

        - `BetaAnalyticsFederatedActorOIDCProvider object`
          - `type: "oidc"`
          - `issuer: string or null`

            The federation issuer's URL.

      - `subject: string or null`

        The provider's identifier for the caller: on `aws`, the IAM principal ARN (one role is one actor across its sessions); on `gcp`, the caller's IAM principal identifier as Google Cloud reports it, such as `serviceAccount:<email>`, `user:<email>`, or a `principal://...` URI.

    - `BetaAnalyticsAPIActor object`
      - `type: "api_actor"`
      - `api_key_id: string`

        Tagged API key ID.

  - `actor_type: BetaAnalyticsActorType or null`

    Kind of identity the usage is attributed to; matches `actor.type` when `actor` is set. Populated only when `actor_type` is in `group_by[]`.

    - `"api_actor"`
    - `"federated_actor"`
    - `"service_account_actor"`
    - `"user_actor"`
  - `agent_id: string or null`

    Claude Managed Agents agent whose session incurred the usage. Populated only when `agent_id` is in `group_by[]`; null for usage outside a managed session.

  - `api_key_id: string or null`

    API key that authenticated the requests, as a tagged API key ID, whichever identity `actor` resolves to. Populated only when `api_key_id` is in `group_by[]`; null for usage not authenticated by an API key.

  - `claude_project_id: string or null`

    claude.ai Project the usage ran in, as its Project ID (for example `claude_proj_...` or `chan_...`), never the Project name. Claude Enterprise organizations only: where the organization can't use this dimension, a request that groups or filters by it gets a 400. Null unless `claude_project_id` is in `group_by[]`; also null for usage outside a Project, for products that do not record a Project, for most usage from before Project IDs were captured, and for some usage that had no Project assigned when it ran. Grouping by it cannot be combined with `group_by[]=rbac_group_id` or the `rbac_group_ids[]` filter. Grouped only by it, by Project tags, or by both (on `/cost`, `cost_type` and `token_type` don't count as other dimensions), the date range may span at most 3 days with `time_bucket_width` "1h" and at most 6 hours with "1m"; a parent organization's API key can group by it only with daily buckets or none, and can't group by a Project tag. Grouping by it or a Project tag with any other dimension needs daily buckets or none, an `ending_at`, and a date range of at most 3 days; a parent organization's API key can't group that way.

  - `claude_tag_category: BetaAnalyticsClaudeTagCategory or null`

    Claude Tag (Claude in Slack) spend category: `engaged` (a person addressed Claude in a channel or thread), `proactive` (Claude responded without being addressed), `scheduled` (a scheduled routine ran), `monitoring` (Claude watching a channel it was asked to monitor), or `dm` (direct messages with Claude). Populated only when `claude_tag_category` is in `group_by[]`; null for usage that is not Claude Tag. New categories may be added over time.

    - `"dm"`
    - `"engaged"`
    - `"monitoring"`
    - `"proactive"`
    - `"scheduled"`
  - `claude_tag_user_id: string or null`

    Slack user ID (for example `U0123ABCDEF`) of the member the Claude Tag (Claude in Slack) usage is attributed to, not a claude.ai user ID. Populated only when `claude_tag_user_id` is in `group_by[]`; null for usage that is not Claude Tag and for Claude Tag usage that is not attributed to a single user (for example `monitoring`, and `proactive` usage Claude initiated), so per-user rows can sum to less than the Claude Tag total. Cannot be combined with `group_by[]=rbac_group_id` or the `rbac_group_ids[]` filter.

  - `context_window: BetaAnalyticsContextWindow or null`

    Context-window pricing tier of the usage or cost. Null unless `context_window` is in `group_by[]`; it can also be null on grouped rows with no context-window tier, such as code execution.

    - `"0-200k"`
    - `"200k-1M"`
  - `deployment_id: string or null`

    Deployment that started the Claude Managed Agents session. Populated only when `deployment_id` is in `group_by[]`; null for usage outside a managed session and for sessions no deployment started.

  - `environment_id: string or null`

    Claude Managed Agents environment the session ran in. Populated only when `environment_id` is in `group_by[]`; null for usage outside a managed session.

  - `inference_geo: BetaAnalyticsUsageCostInferenceGeo or null`

    Inference region of the usage or cost. Null unless `inference_geo` is in `group_by[]`; it can also be null on grouped rows where the region is not set (the rows that `inference_geos[]=not_available` matches).

    - `"global"`
    - `"us"`
  - `model: string or null`

    Model that produced the usage or cost, as a model name in the form the `models[]` filter accepts (for example, `claude-opus-5-5`). Null unless `model` is in `group_by[]`; it can also be null on grouped rows whose usage or cost is not attributed to a specific model, such as code execution or some flat fees.

  - `organization_id: string or null`

    UUID of the child organization the usage belongs to, on a parent organization's report across its children. Null unless `organization_id` is in `group_by[]`.

  - `product: string or null`

    Product surface that produced the usage or cost. Null unless product is in `group_by[]`; it can also be null on grouped rows whose usage cannot be attributed to a known surface. Values include `chat`, `claude_code`, `cowork`, `office_agent`, `claude_in_chrome`, `claude_design`, `claude_tag`, `chat_cowork_unified`, `claude_meetings`, and `science`. `claude_tag` is Claude Tag, the Claude product in Slack. `chat_cowork_unified` is Chat and Cowork unified, Cowork's features inside claude.ai chat: chat and Cowork usage by a member who has it turned on is reported under this value instead of `chat` or `cowork`. It is accepted as a filter only where Chat and Cowork unified is available. `claude_meetings` is work that Claude Meetings runs for the organization rather than for a user account. Some of that work is reported under `claude_code` instead, including work from before the organization's reports began to show `claude_meetings`. Other Claude Meetings usage, such as Claude using a member's connectors in a meeting, is reported as a member's own usage and not under `claude_meetings`. `science` is Claude Science. Use of the Claude Science plugin in chat and Cowork can be reported under `chat`, `cowork`, or `chat_cowork_unified` instead. `cc_security_autopatch` is work that Claude Security runs for the organization. Some unattributed usage is reported as "other".

  - `rbac_group_id: string or null`

    RBAC group (team) the usage is attributed to, in the public tagged `rbac_group_...` spelling — the same spelling the activity resources use for this key, so the same team has one id across resources and it round-trips as an `rbac_group_ids[]` filter value. Populated only when `rbac_group_id` is in `group_by[]`. Any-membership semantics: a user in several groups contributes their full usage to each of those groups' rows, so the named-group rows overlap and their sum can exceed the org total. A null value is the single unassigned row: users in no group on that (UTC) day. For the true org total, run the same query without `group_by[]`.

  - `service_tier: BetaAnalyticsServiceTier or null`

    Service tier the usage was served at. Populated only when `service_tier` is in `group_by[]`; null for usage with no service tier (for example, code execution).

    - `"batch"`
    - `"flex"`
    - `"flex_discount"`
    - `"priority"`
    - `"priority_on_demand"`
    - `"standard"`
  - `session_id: string or null`

    Claude Managed Agents session that incurred the usage. Populated only when `session_id` is in `group_by[]`; null for usage outside a managed session.

  - `slack_channel_id: string or null`

    Slack channel the usage originated from. Populated only when `slack_channel_id` is in `group_by[]`; null for usage outside Slack, for some Claude Tag usage that has no channel recorded, and for usage recorded before channel attribution was enabled.

  - `speed: BetaAnalyticsSpeed or null`

    Inference speed mode of the usage or cost: `fast` or `standard`. Null unless `speed` is in `group_by[]`.

    - `"fast"`
    - `"standard"`
  - `tags: map[map[string]] or null`

    The row's value for each tag in `group_by[]`, under its namespace, as in `{"claude_project": {"cost_code": "CC4410"}}`. A value is null for usage with no value for that key. Keys match ignoring case, so a row's key can differ in case from the key you sent. Under `claude_apps`, a value that isn't one of the key's values shows as `anthropic:unknown:<id>`, where `<id>` is the value's ID, or as `anthropic:unknown` if it has no ID. You can filter on these labels. Null unless a tag is in `group_by[]`.

  - `user_profile_id: string or null`

    User profile the usage was attributed to, as a tagged `uprof_` ID. Populated only when `user_profile_id` is in `group_by[]`; null for usage that named no profile.

  - `workspace_id: string or null`

    Workspace the usage occurred in, as a tagged workspace ID, including a Claude Platform organization's default workspace. Populated only when `workspace_id` is in `group_by[]`; null for usage in a Claude Enterprise organization's default workspace, which is its only workspace.

### Beta Analytics Usage Group By

- `BetaAnalyticsUsageGroupBy = "actor" or "actor_type" or "agent_id" or 18 more`
  - `"actor"`
  - `"actor_type"`
  - `"agent_id"`
  - `"api_key_id"`
  - `"claude_project_id"`
  - `"claude_tag_category"`
  - `"claude_tag_user_id"`
  - `"context_window"`
  - `"deployment_id"`
  - `"environment_id"`
  - `"inference_geo"`
  - `"model"`
  - `"organization_id"`
  - `"product"`
  - `"rbac_group_id"`
  - `"service_tier"`
  - `"session_id"`
  - `"slack_channel_id"`
  - `"speed"`
  - `"user_profile_id"`
  - `"workspace_id"`

### Beta Analytics Usage Item

- `BetaAnalyticsUsageItem object`
  - `ending_at: string`

    End of the period this row covers (exclusive), as an RFC 3339 UTC timestamp: the end of the row's time bucket when a time-bucket width is set; otherwise the requested `ending_at` (or, when omitted, the earlier of now and `starting_at` plus 31 days) rounded down to the hour, because without a time bucket the report covers whole hours.

    format: date-time

  - `group: BetaAnalyticsUsageGroup`

    The dimension values this row's usage is broken out by.

    - `actor: BetaAnalyticsActor or null`

      The identity the usage is attributed to: the user if one is attributed, else the service account, else the federated (cloud-platform) identity, else the API key. Populated only when `actor` is in `group_by[]`; null for usage with no attributable identity, and for users' and federated identities' usage when the reader is a member who can see only some workspaces. Distinct identities the server cannot render also read null, each as its own row.

      - `BetaAnalyticsReportUserActor object`, described above
      - `BetaAnalyticsServiceAccountActor object`
        - `type: "service_account_actor"`
        - `service_account_id: string`

          Tagged service account ID.

      - `BetaAnalyticsFederatedActor object`, described above
      - `BetaAnalyticsAPIActor object`
        - `type: "api_actor"`
        - `api_key_id: string`

          Tagged API key ID.

    - `actor_type: BetaAnalyticsActorType or null`

      Kind of identity the usage is attributed to; matches `actor.type` when `actor` is set. Populated only when `actor_type` is in `group_by[]`.

      - `"api_actor"`
      - `"federated_actor"`
      - `"service_account_actor"`
      - `"user_actor"`
    - `agent_id: string or null`

      Claude Managed Agents agent whose session incurred the usage. Populated only when `agent_id` is in `group_by[]`; null for usage outside a managed session.

    - `api_key_id: string or null`

      API key that authenticated the requests, as a tagged API key ID, whichever identity `actor` resolves to. Populated only when `api_key_id` is in `group_by[]`; null for usage not authenticated by an API key.

    - `claude_project_id: string or null`

      claude.ai Project the usage ran in, as its Project ID (for example `claude_proj_...` or `chan_...`), never the Project name. Claude Enterprise organizations only: where the organization can't use this dimension, a request that groups or filters by it gets a 400. Null unless `claude_project_id` is in `group_by[]`; also null for usage outside a Project, for products that do not record a Project, for most usage from before Project IDs were captured, and for some usage that had no Project assigned when it ran. Grouping by it cannot be combined with `group_by[]=rbac_group_id` or the `rbac_group_ids[]` filter. Grouped only by it, by Project tags, or by both (on `/cost`, `cost_type` and `token_type` don't count as other dimensions), the date range may span at most 3 days with `time_bucket_width` "1h" and at most 6 hours with "1m"; a parent organization's API key can group by it only with daily buckets or none, and can't group by a Project tag. Grouping by it or a Project tag with any other dimension needs daily buckets or none, an `ending_at`, and a date range of at most 3 days; a parent organization's API key can't group that way.

    - `claude_tag_category: BetaAnalyticsClaudeTagCategory or null`

      Claude Tag (Claude in Slack) spend category: `engaged` (a person addressed Claude in a channel or thread), `proactive` (Claude responded without being addressed), `scheduled` (a scheduled routine ran), `monitoring` (Claude watching a channel it was asked to monitor), or `dm` (direct messages with Claude). Populated only when `claude_tag_category` is in `group_by[]`; null for usage that is not Claude Tag. New categories may be added over time.

      - `"dm"`
      - `"engaged"`
      - `"monitoring"`
      - `"proactive"`
      - `"scheduled"`
    - `claude_tag_user_id: string or null`

      Slack user ID (for example `U0123ABCDEF`) of the member the Claude Tag (Claude in Slack) usage is attributed to, not a claude.ai user ID. Populated only when `claude_tag_user_id` is in `group_by[]`; null for usage that is not Claude Tag and for Claude Tag usage that is not attributed to a single user (for example `monitoring`, and `proactive` usage Claude initiated), so per-user rows can sum to less than the Claude Tag total. Cannot be combined with `group_by[]=rbac_group_id` or the `rbac_group_ids[]` filter.

    - `context_window: BetaAnalyticsContextWindow or null`

      Context-window pricing tier of the usage or cost. Null unless `context_window` is in `group_by[]`; it can also be null on grouped rows with no context-window tier, such as code execution.

      - `"0-200k"`
      - `"200k-1M"`
    - `deployment_id: string or null`

      Deployment that started the Claude Managed Agents session. Populated only when `deployment_id` is in `group_by[]`; null for usage outside a managed session and for sessions no deployment started.

    - `environment_id: string or null`

      Claude Managed Agents environment the session ran in. Populated only when `environment_id` is in `group_by[]`; null for usage outside a managed session.

    - `inference_geo: BetaAnalyticsUsageCostInferenceGeo or null`

      Inference region of the usage or cost. Null unless `inference_geo` is in `group_by[]`; it can also be null on grouped rows where the region is not set (the rows that `inference_geos[]=not_available` matches).

      - `"global"`
      - `"us"`
    - `model: string or null`

      Model that produced the usage or cost, as a model name in the form the `models[]` filter accepts (for example, `claude-opus-5-5`). Null unless `model` is in `group_by[]`; it can also be null on grouped rows whose usage or cost is not attributed to a specific model, such as code execution or some flat fees.

    - `organization_id: string or null`

      UUID of the child organization the usage belongs to, on a parent organization's report across its children. Null unless `organization_id` is in `group_by[]`.

    - `product: string or null`

      Product surface that produced the usage or cost. Null unless product is in `group_by[]`; it can also be null on grouped rows whose usage cannot be attributed to a known surface. Values include `chat`, `claude_code`, `cowork`, `office_agent`, `claude_in_chrome`, `claude_design`, `claude_tag`, `chat_cowork_unified`, `claude_meetings`, and `science`. `claude_tag` is Claude Tag, the Claude product in Slack. `chat_cowork_unified` is Chat and Cowork unified, Cowork's features inside claude.ai chat: chat and Cowork usage by a member who has it turned on is reported under this value instead of `chat` or `cowork`. It is accepted as a filter only where Chat and Cowork unified is available. `claude_meetings` is work that Claude Meetings runs for the organization rather than for a user account. Some of that work is reported under `claude_code` instead, including work from before the organization's reports began to show `claude_meetings`. Other Claude Meetings usage, such as Claude using a member's connectors in a meeting, is reported as a member's own usage and not under `claude_meetings`. `science` is Claude Science. Use of the Claude Science plugin in chat and Cowork can be reported under `chat`, `cowork`, or `chat_cowork_unified` instead. `cc_security_autopatch` is work that Claude Security runs for the organization. Some unattributed usage is reported as "other".

    - `rbac_group_id: string or null`

      RBAC group (team) the usage is attributed to, in the public tagged `rbac_group_...` spelling — the same spelling the activity resources use for this key, so the same team has one id across resources and it round-trips as an `rbac_group_ids[]` filter value. Populated only when `rbac_group_id` is in `group_by[]`. Any-membership semantics: a user in several groups contributes their full usage to each of those groups' rows, so the named-group rows overlap and their sum can exceed the org total. A null value is the single unassigned row: users in no group on that (UTC) day. For the true org total, run the same query without `group_by[]`.

    - `service_tier: BetaAnalyticsServiceTier or null`

      Service tier the usage was served at. Populated only when `service_tier` is in `group_by[]`; null for usage with no service tier (for example, code execution).

      - `"batch"`
      - `"flex"`
      - `"flex_discount"`
      - `"priority"`
      - `"priority_on_demand"`
      - `"standard"`
    - `session_id: string or null`

      Claude Managed Agents session that incurred the usage. Populated only when `session_id` is in `group_by[]`; null for usage outside a managed session.

    - `slack_channel_id: string or null`

      Slack channel the usage originated from. Populated only when `slack_channel_id` is in `group_by[]`; null for usage outside Slack, for some Claude Tag usage that has no channel recorded, and for usage recorded before channel attribution was enabled.

    - `speed: BetaAnalyticsSpeed or null`

      Inference speed mode of the usage or cost: `fast` or `standard`. Null unless `speed` is in `group_by[]`.

      - `"fast"`
      - `"standard"`
    - `tags: map[map[string]] or null`

      The row's value for each tag in `group_by[]`, under its namespace, as in `{"claude_project": {"cost_code": "CC4410"}}`. A value is null for usage with no value for that key. Keys match ignoring case, so a row's key can differ in case from the key you sent. Under `claude_apps`, a value that isn't one of the key's values shows as `anthropic:unknown:<id>`, where `<id>` is the value's ID, or as `anthropic:unknown` if it has no ID. You can filter on these labels. Null unless a tag is in `group_by[]`.

    - `user_profile_id: string or null`

      User profile the usage was attributed to, as a tagged `uprof_` ID. Populated only when `user_profile_id` is in `group_by[]`; null for usage that named no profile.

    - `workspace_id: string or null`

      Workspace the usage occurred in, as a tagged workspace ID, including a Claude Platform organization's default workspace. Populated only when `workspace_id` is in `group_by[]`; null for usage in a Claude Enterprise organization's default workspace, which is its only workspace.

  - `starting_at: string`

    Start of the period this row covers (inclusive), as an RFC 3339 UTC timestamp: the start of the row's time bucket when a time-bucket width is set, otherwise the requested `starting_at` rounded down to the hour.

    format: date-time

  - `usage: BetaAnalyticsUsageMetrics`

    Token usage for this row.

    - `cache_creation: BetaCacheCreation`

      The number of input tokens for cache creation.

      - `ephemeral_1h_input_tokens: number`

        The number of input tokens used to create the 1 hour cache entry.

        default: 0, minimum: 0

      - `ephemeral_5m_input_tokens: number`

        The number of input tokens used to create the 5 minute cache entry.

        default: 0, minimum: 0

    - `cache_read_input_tokens: number`

      The number of input tokens read from the cache.

    - `output_tokens: number`

      The number of output tokens generated.

    - `requests: number or null`

      Number of API requests in this row's scope. For sandbox / code-execution events, this counts execution spans rather than HTTP requests (these rows surface with `product: null`).

    - `server_tool_use: BetaAnalyticsServerToolUse`

      Server-side tool usage metrics.

      - `web_search_requests: number`

        The number of web search requests made.

    - `total_tokens: number`

      Total token count across all token types. This is the value the default `order_by` (`total_tokens`) sorts on.

    - `uncached_input_tokens: number`

      The number of uncached input tokens processed.

### Beta Analytics Usage Metrics

- `BetaAnalyticsUsageMetrics object`

  The token usage of one row.

  - `cache_creation: BetaCacheCreation`

    The number of input tokens for cache creation.

    - `ephemeral_1h_input_tokens: number`

      The number of input tokens used to create the 1 hour cache entry.

      default: 0, minimum: 0

    - `ephemeral_5m_input_tokens: number`

      The number of input tokens used to create the 5 minute cache entry.

      default: 0, minimum: 0

  - `cache_read_input_tokens: number`

    The number of input tokens read from the cache.

  - `output_tokens: number`

    The number of output tokens generated.

  - `requests: number or null`

    Number of API requests in this row's scope. For sandbox / code-execution events, this counts execution spans rather than HTTP requests (these rows surface with `product: null`).

  - `server_tool_use: BetaAnalyticsServerToolUse`

    Server-side tool usage metrics.

    - `web_search_requests: number`

      The number of web search requests made.

  - `total_tokens: number`

    Total token count across all token types. This is the value the default `order_by` (`total_tokens`) sorts on.

  - `uncached_input_tokens: number`

    The number of uncached input tokens processed.

### Beta Analytics Usage Order By

- `BetaAnalyticsUsageOrderBy = "output_tokens" or "requests" or "time" or 2 more`
  - `"output_tokens"`
  - `"requests"`
  - `"time"`
  - `"total_tokens"`
  - `"uncached_input_tokens"`
