---
title: "Get Google-Managed Project Data Controls - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/providers/google/projects/data_controls/retrieve"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-09T06:23:06Z"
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

# Get Google-Managed Project Data Controls

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

GET/v1/organizations/providers/google/projects/{project_number}/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get a Google Cloud project's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

Your organization must have proved that it owns the project.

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

"ce-connectors-2026-09-16"



"efs-2026-10-01"



"google-managed-data-controls-2026-09-01"



"platform-efs-attestation-2026-11-05"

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

Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: <https://platform.claude.com/docs/en/build-with-claude/files#migrate-from-files-api-2025-04-14>



"extended-cache-ttl-2025-04-11"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"skills-2025-10-02"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: <https://platform.claude.com/docs/en/build-with-claude/skills-guide#migrate-from-skills-2025-10-02>



"cache-diagnosis-2026-04-07"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"ce-user-management-2026-07-13"⁠Deprecated



This value is no longer needed. Remove it from your requests.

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

Get Google-Managed Project Data Controls

cURL



```python
curl https://api.anthropic.com/v1/organizations/providers/google/projects/$PROJECT_NUMBER/data_controls \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: google-managed-data-controls-2026-09-01' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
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

##### Response examples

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
