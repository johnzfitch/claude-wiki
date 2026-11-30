---
title: "Update Workspace - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/workspaces/update"
category: "04-API-Reference/Admin"
fetched_at: "2026-11-30T06:30:31Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces)

# Update Workspace

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

POST/v1/organizations/workspaces/{workspace_id}

Update Workspace

##### Path parameters

workspace_id: string



##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](../Endpoints/versioning.md).



"anthropic-beta": optional array of [AnthropicBeta](../Endpoints/platform-claude-com-http-beta.md#anthropic_beta)



Optional. Send `efs-2026-10-01` in this header to use this endpoint's beta features: additional parameters, accepted values and response fields.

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

data_residency: optional [BetaDataResidencyUpdateConfig](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces#beta_data_residency_update_config) { allowed_inference_geos, default_inference_geo } or null



Data residency configuration for the workspace.



allowed_inference_geos: optional array of [BetaAllowedInferenceGeo](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces#beta_allowed_inference_geo) or "unrestricted" or null



Permitted inference geo values. Use 'unrestricted' to allow all geos, or a list of specific geos.

One of the following:



Geos = array of [BetaAllowedInferenceGeo](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces#beta_allowed_inference_geo)



One of the following:

"global"



"us"



"unrestricted"





default_inference_geo: optional "global" or "us" or null



Default inference geo applied when requests omit the parameter. Must be a member of `allowed_inference_geos` unless `allowed_inference_geos` is `"unrestricted"`.

One of the following:

"global"



"us"





display_color: optional string



Hex color code representing the Workspace in the Anthropic Console.

maxLength7

pattern^#\[0-9A-Fa-f\]{6}\$

external_key_id: optional string



ID of the customer-managed encryption key (CMEK) configuration to use for this Workspace. Setting this field requires CMEK to be enabled for your organization. When set, data stored for this Workspace is encrypted with the referenced key. Create key configurations with the External Keys API. On Claude Platform on AWS the value for an AWS KMS key is the key's ARN, and your organization's own key must be a single-Region key in the same Region as the Workspace. If that key is outside the Workspace's AWS account, it can be attached only by updating an active Workspace. On that platform the key is validated against this Workspace when it is attached, so a key-policy problem is reported as an error on this request. This field is write-once: once a key is attached to a Workspace it cannot be detached or replaced. To rotate key material, rotate the underlying key on your cloud KMS; the `external_key_id` stays the same.



inference_data_privacy: optional [BetaInferenceDataPrivacyUpdateParam](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces#beta_inference_data_privacy_update_param) { human_review, safeguards_storage, transcripts_storage } or null

⁠





Changes to where the Workspace's retained inference data and transcript copies go, and to whether Anthropic's human review applies. Requires the `efs-2026-10-01` `anthropic-beta` value. An omitted member is unchanged. Cannot be null. An Admin API key can't set this field, because it doesn't belong to a user or a service account. Use an API key that belongs to one, or an OAuth token.



name: optional string



Name of the Workspace.

minLength1

maxLength255

tags: optional map\[string\] or null



User-defined tags as string key-value pairs. Keys may not begin with `anthropic`.

user_profile_id: optional string



ID of a user profile to attach to the Workspace. Every inference request through the Workspace must then name this user profile; the API rejects a request that names none or a different one. Once set, it can't be replaced or removed (sending the same ID again changes nothing); only deleting the user profile clears it. It can't be set on a Workspace whose External Key isn't bound to this user profile. The default Workspace can't have a user profile.

##### Returns



BetaWorkspace object{ type: "workspace", id, archived_at, 9 more }



##### Errors

Any method can also return the general [HTTP errors](../Endpoints/errors.md).

Each code below is the value of `error.details.error_code` in the response body.

error code [approval_required](platform-claude-com-http-beta-organization.md#beta_approval_required)HTTP status 400

Turning human review off needs Anthropic's approval for the organization, and the organization doesn't have it. Contact Anthropic support to request approval.

error code [external_key_validation_failed](https://platform.claude.com/docs/en/api/http/organization/external_keys#external_key_validation_failed)HTTP status 400

The External Key failed Anthropic's validation, so the request was refused. The message gives the reason, if there is one.

error code [external_key_validation_timed_out](https://platform.claude.com/docs/en/api/http/organization/external_keys#external_key_validation_timed_out)HTTP status 400

Anthropic's validation of the External Key did not finish in time, so the request was refused. Wait a moment, then send the request again.

error code [external_storage_not_available](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_external_storage_not_available)HTTP status 400

External Storage isn't available for this Workspace, so only `internal` storage is accepted. The error's `message` says why.

error code [grant_required](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_grant_required)HTTP status 400

Anthropic has not approved External Storage for the organization, for the Workspace or, for storage bound to a user profile, for that user profile. Contact your Anthropic account team.

error code [human_review_not_available](platform-claude-com-http-beta-organization.md#beta_human_review_not_available)HTTP status 400

Human review can't be set as requested on this Workspace, so the request changed nothing. The error's `message` says what to do instead.

error code [human_review_on_with_external_storage](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces#beta_human_review_on_with_external_storage)HTTP status 400

The request would leave the Workspace with `inference_data_privacy.safeguards_storage` set to External Storage and `inference_data_privacy.human_review` enabled. Anthropic doesn't offer human review of data in a customer's own storage. Set `human_review` to `disabled`, or `safeguards_storage` to `internal`.

error code [invalid_storage_arn](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_invalid_storage_arn)HTTP status 400

On Claude Platform on AWS, the External Storage ID in the request is neither a bucket ARN nor an `estrg_` ID, or is the `estrg_` ID of AWS storage. Name AWS storage by its bucket ARN, `arn:<partition>:s3:::<bucket_name>`, which responses return as its `id`.

error code [key_profile_mismatch](https://platform.claude.com/docs/en/api/http/organization/workspaces#key_profile_mismatch)HTTP status 400

After this request, the External Key and the Workspace would not have the same user profile. A key and its Workspace must have the same user profile, or both have none.

error code [organization_not_eligible](platform-claude-com-http-beta-organization.md#beta_organization_not_eligible)HTTP status 400

The feature isn't offered to this organization. The error's `message` names the kind of organization or, when it names none, says to contact your Anthropic account team.

error code [storage_attach_limit_reached](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_attach_limit_reached)HTTP status 400

The Workspace has reached its limit of 100 different External Storage resources attached over its lifetime. Detached storage counts toward the limit until it is deleted.

error code [storage_not_attachable](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_not_attachable)HTTP status 400

This External Storage can't be attached to the setting named in `field`. The error's `message` says why.

error code [storage_profile_mismatch](https://platform.claude.com/docs/en/api/http/organization/workspaces#storage_profile_mismatch)HTTP status 400

The Workspace's storage and its user profile don't match: the Workspace and its storage must have the same user profile, or both have none.

error code [storage_profile_still_required](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_profile_still_required)HTTP status 400

This storage is bound to a different user profile from storage the Workspace has attached, or from active or draining storage it once had for safeguards data. Detaching storage the Workspace uses only for transcripts clears this. Detaching safeguards storage doesn't, so use a new Workspace instead.

error code [storage_verification_failed](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_verification_failed)HTTP status 400

The External Storage failed verification, so the request changed nothing. `failed_checks` lists what to fix.

error code [transcripts_storage_required](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces#beta_transcripts_storage_required)HTTP status 400

In an organization managed through AWS or Google Cloud, the request would leave the Workspace with `inference_data_privacy.human_review` disabled and `inference_data_privacy.transcripts_storage` not set to External Storage. With human review disabled, the organization reviews its own flagged requests, and it receives them only in that storage.

error code [user_profile_not_found](https://platform.claude.com/docs/en/api/http/user_profiles#user_profile_not_found)HTTP status 400

The request depends on a user profile that does not exist in the organization or is no longer active. The request either names this user profile by ID, or names a resource, such as an External Key, that is bound to it.

error code [workspace_policy_violation](https://platform.claude.com/docs/en/api/http/organization/workspaces#workspace_policy_violation)HTTP status 400

The request breaks the organization's Workspace Policy. The message says which rule it broke; an organization admin can see and change the policy in the Console.

error code [sandbox_egress_restricted](https://platform.claude.com/docs/en/api/http/$shared#sandbox_egress_restricted)HTTP status 403

The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

error code [external_key_changed](https://platform.claude.com/docs/en/api/http/organization/external_keys#external_key_changed)HTTP status 409

The external key changed while the request was validating it. Send the request again.

error code [storage_changed_concurrently](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_changed_concurrently)HTTP status 409

Another request changed this storage setting while this one was running, so this request left it as it is. Read the Workspace and send the request again if you still want the change.

error code [workspace_changed_concurrently](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces#beta_workspace_changed_concurrently)HTTP status 409

Another request changed the Workspace, so this request left the setting named in `field` as it is. The error's `message` says which of this request's other changes are in place. Read the Workspace and send the request again if you still want the change.

error code [authorization_check_unavailable](platform-claude-com-http-beta-organization.md#beta_authorization_check_unavailable)HTTP status 503

One of the organization's approvals from Anthropic could not be read right now, so nothing was done. Retry after the `Retry-After` delay.

error code [change_outcome_unknown](https://platform.claude.com/docs/en/api/http/organization#change_outcome_unknown)HTTP status 503

Some of the request's changes may have been saved and others not. Send the same request again to finish it; changes already saved aren't repeated.

Update Workspace

cURL



```python
curl https://api.anthropic.com/v1/organizations/workspaces/$WORKSPACE_ID \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "display_color": "#6C5BB9",
          "external_key_id": "ekey_01SDCCSbTxrXDpWc1phhtcfK",
          "name": "Workspace Name",
          "tags": {
            "env": "prod",
            "team": "platform"
          },
          "user_profile_id": "uprof_01SDCCSbTxrXDpWc1phhtcfK"
        }'
```

Response 200







```python
{
  "id": "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
  "archived_at": "2024-11-01T23:59:27.427722Z",
  "compartment_id": "f8a7b6c5-4d3e-4f1a-8b9c-0d1e2f3a4b5c",
  "created_at": "2024-10-30T23:58:27.427722Z",
  "data_residency": {
    "allowed_inference_geos": "unrestricted",
    "default_inference_geo": "global",
    "workspace_geo": "us"
  },
  "display_color": "#6C5BB9",
  "external_key_id": "ekey_01SDCCSbTxrXDpWc1phhtcfK",
  "name": "Workspace Name",
  "tags": {
    "env": "prod",
    "team": "platform"
  },
  "type": "workspace",
  "user_profile_id": "uprof_01SDCCSbTxrXDpWc1phhtcfK",
  "inference_data_privacy": {
    "human_review": {
      "type": "disabled"
    },
    "safeguards_storage": {
      "type": "internal"
    },
    "transcripts_storage": {
      "type": "internal"
    }
  }
}
```

##### Returns Examples

Response 200







```python
{
  "id": "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
  "archived_at": "2024-11-01T23:59:27.427722Z",
  "compartment_id": "f8a7b6c5-4d3e-4f1a-8b9c-0d1e2f3a4b5c",
  "created_at": "2024-10-30T23:58:27.427722Z",
  "data_residency": {
    "allowed_inference_geos": "unrestricted",
    "default_inference_geo": "global",
    "workspace_geo": "us"
  },
  "display_color": "#6C5BB9",
  "external_key_id": "ekey_01SDCCSbTxrXDpWc1phhtcfK",
  "name": "Workspace Name",
  "tags": {
    "env": "prod",
    "team": "platform"
  },
  "type": "workspace",
  "user_profile_id": "uprof_01SDCCSbTxrXDpWc1phhtcfK",
