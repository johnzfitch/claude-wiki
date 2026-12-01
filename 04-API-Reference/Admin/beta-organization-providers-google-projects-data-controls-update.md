---
title: "Update Google-Managed Project Data Controls - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/providers/google/projects/data_controls/update"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-01T06:26:07Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Providers](https://platform.claude.com/docs/en/api/http/beta/organization/providers)
5.  [Google](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google)
6.  [Projects](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects)
7.  [Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls)

# Update Google-Managed Project Data Controls

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

POST/v1/organizations/providers/google/projects/{project_number}/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

Your organization must have proved that it owns the project. Only one organization at a time can have controls turned on for a project.

**Requires a credential that identifies a user or a service account**: an OAuth access token with the `org:admin` scope, or an organization-scoped API key that belongs to a user or service account whose organization role can update these controls. The `admin`, `owner` and `primary_owner` roles can. An Admin API key gets a `403` error.

##### Path parameters

project_number: string



The Google Cloud project's number, such as `123456789012`, not its project ID.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](../Endpoints/versioning.md).



"anthropic-beta": array of [AnthropicBeta](../Endpoints/platform-claude-com-http-beta.md#anthropic_beta)



This endpoint is in beta: requests must send `google-managed-data-controls-2026-09-01` in this header.

One of the following:

string



"computer-use-2024-10-22"



"computer-use-2025-01-24"



"output-128k-2025-02-19"



"mcp-client-2025-04-04"



"mcp-client-2025-11-20"



"dev-full-thinking-2025-05-14"



"interleaved-thinking-2025-05-14"



"code-execution-2025-05-22"



"context-1m-2025-08-07"



"context-management-2025-06-27"



"model-context-window-exceeded-2025-08-26"



"fast-mode-2026-02-01"



"output-300k-2026-03-24"



"user-profiles-2026-03-24"



"user-profiles-2026-08-18"



"user-profiles-2026-09-04"



"advisor-tool-2026-03-01"



"managed-agents-2026-04-01"



"dreaming-2026-04-21"



"thinking-token-count-2026-05-13"



"server-side-fallback-2026-06-01"



"server-side-fallback-2026-07-01"



"fallback-credit-2026-06-01"



"fallback-credit-2026-07-01"



"agent-memory-2026-07-22"



"mid-conversation-tool-changes-2026-07-01"



"compact-2026-01-12"



"computer-use-2025-11-24"



"mcp-tunnels-2026-06-22"



"structured-outputs-2025-11-13"



"task-budgets-2026-03-13"



"thinking-display-updates-2026-08-18"



"mid-conversation-output-config-2026-07-01"



"thinking-binding-controls-2026-08-01"



"mid-conversation-system-clear-at-2026-08-21"



"compact-2026-09-04"



"inline-tools-2026-09-15"



"mcp-client-2026-09-15"



"ce-plugins-2026-09-01"



"spend-limit-reads-2026-09-26"



"telemetry-destinations-2026-08-11"



"webhooks-2026-10-07"



"admin-user-sign-out-2026-10-08"



"message-threads-2026-08-12"



"analytics-usage-cost-2026-08-24"



"experimental-claude-tag-2026-10-21"



"ce-claude-code-managed-settings-2026-10-06"



"efs-2026-10-01"



"google-managed-data-controls-2026-09-01"



"user-profiles-billing-2026-10-01"





"message-batches-2024-09-24"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"prompt-caching-2024-07-31"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"pdfs-2024-09-25"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"token-counting-2024-11-01"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"token-efficient-tools-2025-02-19"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"files-api-2025-04-14"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: https://platform.claude.com/docs/en/build-with-claude/files#migrate-from-files-api-2025-04-14



"extended-cache-ttl-2025-04-11"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"skills-2025-10-02"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: https://platform.claude.com/docs/en/build-with-claude/skills-guide#migrate-from-skills-2025-10-02



"cache-diagnosis-2026-04-07"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"ce-user-management-2026-07-13"⁠Deprecated



This value is no longer needed. Remove it from your requests.

##### Body



cmek: optional [BetaGoogleManagedProjectCMEKControlParams](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_cmek_control_params)



The customer-managed encryption key control. Leave it out to keep the control as it is. Send `cmek`, `storage`, or both.

One of the following:



BetaGoogleManagedProjectCMEKDisabledParams object{ type: "disabled" }



Turns the control off and removes every region's key.

type: "disabled"





BetaGoogleManagedProjectCMEKEnabledParams object{ type: "enabled", external_key_ids }



Turns the control on, or changes its keys while it is on.

type: "enabled"



external_key_ids: optional map\[string\]



The External Key to use in each region, keyed by region code, such as `us` or `eu`. An External Key ID (`ekey_...`) sets that region's key, `null` removes it, and a region you leave out keeps its key. While the control is on, at least one region must have a key.



storage: optional [BetaGoogleManagedProjectStorageControlParams](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_storage_control_params)



The customer-owned storage control. Leave it out to keep the control as it is. Send `cmek`, `storage`, or both.

One of the following:

##### Returns



BetaGoogleManagedProjectDataControls object{ type: "google_managed_project_data_controls", cmek, project_number, 2 more }



A Google Cloud project's encryption key and storage bucket settings for Claude on Google Cloud's Agent Platform. Your organization has one of these objects for each Google Cloud project that it has proved it owns. You can read and update it, but not create or delete it. Keys and buckets are set for each region. A request's region depends on the Google endpoint it is sent to: `us` is the US multi-region endpoint and the regional endpoint of every location whose name starts with `us-`, `eu` is the EU multi-region endpoint and the regional endpoint of every location whose name starts with `europe-`, `sg` is the `asia-southeast1` regional endpoint, and `global` is the global endpoint, wherever Google serves the request. Anthropic may add regions.



type: "google_managed_project_data_controls"



Object type. Always `google_managed_project_data_controls`.

defaultgoogle_managed_project_data_controls



cmek: [BetaGoogleManagedProjectCMEKControl](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_cmek_control)



The customer-managed encryption key control: the key in your Google Cloud KMS that is set for each region. It covers the project's requests that name no user profile, or a user profile that has no key of its own for the project.

One of the following:

project_number: string



The number of the Google Cloud project that these controls belong to, in decimal.



storage: [BetaGoogleManagedProjectStorageControl](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_storage_control)



The customer-owned storage control: your Cloud Storage bucket that is set for each region. It covers the project's requests that name no user profile, or a user profile that has no bucket of its own for the project.

One of the following:



updated_at: string



When an update last changed a control, or a region's status last changed, in RFC 3339 format. A region that starts or stops reading `suspended`, a change to `last_checked_at` alone, and the removal of a retired entry do not count.

formatdate-time

##### Errors

Any method can also return the general [HTTP errors](../Endpoints/errors.md).

Each code below is the value of `error.details.error_code` in the response body.

error code [cmek_not_approved](../Endpoints/platform-claude-com-http-beta.md#beta_cmek_not_approved)HTTP status 400

Anthropic has not approved customer-managed encryption keys for the organization, project or user profile this request applies to, or has paused or withdrawn its approval. If you did not expect this, contact Anthropic.

error code [external_key_not_found](../Endpoints/platform-claude-com-http-beta.md#beta_external_key_not_found)HTTP status 400

The organization has no active External Key with this ID. The message names the field.

error code [external_key_provider_mismatch](../Endpoints/platform-claude-com-http-beta.md#beta_external_key_provider_mismatch)HTTP status 400

The External Key is held by a key management service that this endpoint does not take. The message names the field and the service it takes.

error code [gcp_project_not_verified](../Endpoints/platform-claude-com-http-beta.md#beta_gcp_project_not_verified)HTTP status 400

The organization has not proved that it owns the Google Cloud project that holds the key or bucket. The message names the field.

error code [key_profile_mismatch](https://platform.claude.com/docs/en/api/http/organization/workspaces#key_profile_mismatch)HTTP status 400

After this request, the External Key and the Workspace would not have the same user profile. A key and its Workspace must have the same user profile, or both have none.

error code [organization_not_eligible](platform-claude-com-http-beta-organization.md#beta_organization_not_eligible)HTTP status 400

The feature isn't offered to this organization. The error's `message` names the kind of organization or, when it names none, says to contact your Anthropic account team.

error code [region_not_supported](../Endpoints/platform-claude-com-http-beta.md#beta_region_not_supported)HTTP status 400

The request names a region code that the control does not take from this organization. The message names the field.

error code [storage_not_approved](../Endpoints/platform-claude-com-http-beta.md#beta_storage_not_approved)HTTP status 400

Anthropic has not approved keeping data in a customer-owned storage bucket for the organization, project or user profile this request applies to, or has paused or withdrawn its approval. If you did not expect this, contact Anthropic.

error code [sandbox_egress_restricted](https://platform.claude.com/docs/en/api/http/$shared#sandbox_egress_restricted)HTTP status 403

The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

error code [gcp_project_controlled_by_another_organization](../Endpoints/platform-claude-com-http-beta.md#beta_gcp_project_controlled_by_another_organization)HTTP status 409

Another organization has data controls turned on for this Google Cloud project, or turned them off recently. The message says how long to wait.

error code [storage_in_use](../Endpoints/platform-claude-com-http-beta.md#beta_storage_in_use)HTTP status 409

The bucket is already in use, or was in use recently. Name a different bucket.

error code [authorization_check_unavailable](platform-claude-com-http-beta-organization.md#beta_authorization_check_unavailable)HTTP status 503

One of the organization's approvals from Anthropic could not be read right now, so nothing was done. Retry after the `Retry-After` delay.

Update Google-Managed Project Data Controls

cURL



```python
curl https://api.anthropic.com/v1/organizations/providers/google/projects/$PROJECT_NUMBER/data_controls \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: google-managed-data-controls-2026-09-01' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{}'
```

Response 200







```python
{
  "cmek": {
    "retired_keys": [
      {
        "expires_at": "2019-12-27T18:11:19.117Z",
        "external_key_id": "ekey_01SDCCSbTxrXDpWc1phhtcfK",
        "region": "us"
      }
    ],
    "type": "disabled"
  },
  "project_number": "123456789012",
  "storage": {
    "retired_buckets": [
      {
        "bucket_name": "bucket_name",
        "expires_at": "2019-12-27T18:11:19.117Z",
        "project_number": "project_number",
        "region": "us"
      }
    ],
    "type": "disabled"
  },
  "type": "google_managed_project_data_controls",
  "updated_at": "2019-12-27T18:11:19.117Z"
}
```

##### Returns Examples

Response 200







```python
{
  "cmek": {
    "retired_keys": [
      {
        "expires_at": "2019-12-27T18:11:19.117Z",
        "external_key_id": "ekey_01SDCCSbTxrXDpWc1phhtcfK",
        "region": "us"
      }
    ],
    "type": "disabled"
  },
  "project_number": "123456789012",
  "storage": {
    "retired_buckets": [
      {
        "bucket_name": "bucket_name",
        "expires_at": "2019-12-27T18:11:19.117Z",
        "project_number": "project_number",
        "region": "us"
      }
    ],
    "type": "disabled"
  },
  "type": "google_managed_project_data_controls",
  "updated_at": "2019-12-27T18:11:19.117Z"
