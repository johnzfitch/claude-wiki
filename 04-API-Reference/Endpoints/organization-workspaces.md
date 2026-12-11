---
title: "Workspaces - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/workspaces"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-11T06:24:10Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this API exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)

# Workspaces

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Workspaces](https://platform.claude.com/docs/en/api/http/organization/workspaces/list)

GET/v1/organizations/workspaces

##### [Create Workspace](https://platform.claude.com/docs/en/api/http/organization/workspaces/create)

POST/v1/organizations/workspaces

##### [Get Workspace](https://platform.claude.com/docs/en/api/http/organization/workspaces/retrieve)

GET/v1/organizations/workspaces/{workspace_id}

##### [Update Workspace](https://platform.claude.com/docs/en/api/http/organization/workspaces/update)

POST/v1/organizations/workspaces/{workspace_id}

##### [Archive Workspace](https://platform.claude.com/docs/en/api/http/organization/workspaces/archive)

POST/v1/organizations/workspaces/{workspace_id}/archive

##### Models



AllowedInferenceGeo = "global" or "us"



One of the following:

"global"



"us"





BAAConfirmationRequiredErrorDetails object{ error_code }



error_code: "baa_confirmation_required"





DataResidency object{ allowed_inference_geos, default_inference_geo, workspace_geo }





allowed_inference_geos: array of [AllowedInferenceGeo](https://platform.claude.com/docs/en/api/http/organization/workspaces#allowed_inference_geo) or "unrestricted"



Permitted inference geo values. 'unrestricted' means all geos are allowed.

One of the following:



Geos = array of [AllowedInferenceGeo](https://platform.claude.com/docs/en/api/http/organization/workspaces#allowed_inference_geo)



One of the following:

"global"



"us"



"unrestricted"





default_inference_geo: "global" or "us"



Default inference geo applied when requests omit the parameter.

One of the following:

"global"



"us"



workspace_geo: "us"



Geographic region for workspace data storage. Immutable after creation.



DataResidencyCreateConfig object{ allowed_inference_geos, default_inference_geo, workspace_geo }





allowed_inference_geos: optional array of [AllowedInferenceGeo](https://platform.claude.com/docs/en/api/http/organization/workspaces#allowed_inference_geo) or "unrestricted" or null



Permitted inference geo values. Defaults to 'unrestricted' if omitted, which allows all geos. Use the string 'unrestricted' to allow all geos, or a list of specific geos.

One of the following:



Geos = array of [AllowedInferenceGeo](https://platform.claude.com/docs/en/api/http/organization/workspaces#allowed_inference_geo)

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

Default inference geo applied when requests omit the parameter. Defaults to 'global' if omitted. Must be a member of `allowed_inference_geos` unless `allowed_inference_geos` is `"unrestricted"`.

One of the following:

"global"



"us"



workspace_geo: optional "us" or null



Geographic region for workspace data storage. Immutable after creation. Defaults to 'us' if omitted.



DataResidencyUpdateConfig object{ allowed_inference_geos, default_inference_geo }





allowed_inference_geos: optional array of [AllowedInferenceGeo](https://platform.claude.com/docs/en/api/http/organization/workspaces#allowed_inference_geo) or "unrestricted" or null



Permitted inference geo values. Use 'unrestricted' to allow all geos, or a list of specific geos.

One of the following:



Geos = array of [AllowedInferenceGeo](https://platform.claude.com/docs/en/api/http/organization/workspaces#allowed_inference_geo)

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

KeyProfileMismatchErrorDetails object{ error_code }



error_code: "key_profile_mismatch"





NoBillingWorkspaceRole = "workspace_admin" or "workspace_developer" or "workspace_restricted_developer" or "workspace_user"



One of the following:

"workspace_admin"



"workspace_developer"



"workspace_restricted_developer"



"workspace_user"





StorageAttachedDuringArchiveErrorDetails object{ error_code }



error_code: "storage_attached_during_archive"





StorageProfileMismatchErrorDetails object{ error_code, field }



error_code: "storage_profile_mismatch"



field: string



The storage setting that doesn't match the Workspace's user profile.



UserProfileClearedErrorDetails object{ error_code }



error_code: "user_profile_cleared"





Workspace object{ type: "workspace", id, archived_at, 8 more }





WorkspaceCreatedIncompleteErrorDetails object{ error_code, workspace_id }



error_code: "workspace_created_incomplete"



workspace_id: string



ID of the Workspace the request created.



WorkspaceMember object{ type: "workspace_member", user_id, workspace_id, workspace_role }





type: "workspace_member"



Object type.

For Workspace Members, this is always `"workspace_member"`.

defaultworkspace_member

user_id: string



ID of the User.

workspace_id: string



ID of the Workspace.



workspace_role: [WorkspaceRole](https://platform.claude.com/docs/en/api/http/organization/workspaces#workspace_role)



Role of the Workspace Member.

One of the following:

"workspace_admin"



"workspace_billing"



"workspace_developer"



"workspace_restricted_developer"



"workspace_user"





WorkspaceMemberLimitExceededErrorDetails object{ error_code }



error_code: "workspace_member_limit_exceeded"



WorkspacePolicyField = "external_key_id"





WorkspacePolicyViolationErrorDetails object{ error_code, field }



error_code: "workspace_policy_violation"



field: [WorkspacePolicyField](https://platform.claude.com/docs/en/api/http/organization/workspaces#workspace_policy_field)



The request field the broken rule applies to. Other values may be returned.



WorkspaceRole = "workspace_admin" or "workspace_billing" or "workspace_developer" or 2 more



One of the following:

"workspace_admin"



"workspace_billing"



"workspace_developer"



"workspace_restricted_developer"



"workspace_user"



##### Errors



HTTP status 400error_code: "baa_confirmation_required"



The organization has a Business Associate Agreement (BAA), which does not cover Enterprise Frontier Safeguards, so the request changed nothing. Make the change in the Claude Console and confirm that no protected health information (PHI) will be sent to the Workspace.



details: [BAAConfirmationRequiredErrorDetails](https://platform.claude.com/docs/en/api/http/organization/workspaces#baa_confirmation_required_error_details) { error_code }



error_code: "baa_confirmation_required"





HTTP status 400error_code: "key_profile_mismatch"



After this request, the External Key and the Workspace would not have the same user profile. A key and its Workspace must have the same user profile, or both have none.



details: [KeyProfileMismatchErrorDetails](https://platform.claude.com/docs/en/api/http/organization/workspaces#key_profile_mismatch_error_details) { error_code }



error_code: "key_profile_mismatch"





HTTP status 400error_code: "storage_profile_mismatch"



The Workspace's storage and its user profile don't match: the Workspace and its storage must have the same user profile, or both have none.



details: [StorageProfileMismatchErrorDetails](https://platform.claude.com/docs/en/api/http/organization/workspaces#storage_profile_mismatch_error_details) { error_code, field }



error_code: "storage_profile_mismatch"



field: string



The storage setting that doesn't match the Workspace's user profile.



HTTP status 400error_code: "user_profile_cleared"



An earlier delete of a user profile removed it from the Workspace, and a user profile can't be attached to that Workspace again. Create a new Workspace for the user profile.



details: [UserProfileClearedErrorDetails](https://platform.claude.com/docs/en/api/http/organization/workspaces#user_profile_cleared_error_details) { error_code }



error_code: "user_profile_cleared"





HTTP status 400error_code: "workspace_member_limit_exceeded"



The workspace has reached the member limit that Anthropic set for it.



details: [WorkspaceMemberLimitExceededErrorDetails](https://platform.claude.com/docs/en/api/http/organization/workspaces#workspace_member_limit_exceeded_error_details) { error_code }



error_code: "workspace_member_limit_exceeded"





HTTP status 400error_code: "workspace_policy_violation"



The request breaks the organization's Workspace Policy. The message says which rule it broke; an organization admin can see and change the policy in the Console.



details: [WorkspacePolicyViolationErrorDetails](https://platform.claude.com/docs/en/api/http/organization/workspaces#workspace_policy_violation_error_details) { error_code, field }



error_code: "workspace_policy_violation"



field: [WorkspacePolicyField](https://platform.claude.com/docs/en/api/http/organization/workspaces#workspace_policy_field)



The request field the broken rule applies to. Other values may be returned.



HTTP status 409error_code: "storage_attached_during_archive"



The Workspace was archived, but External Storage was attached to it during the archive and is still attached. To detach it, archive the Workspace again as a caller with the `data-controls:external-storage:attach` permission.



details: [StorageAttachedDuringArchiveErrorDetails](https://platform.claude.com/docs/en/api/http/organization/workspaces#storage_attached_during_archive_error_details) { error_code }



error_code: "storage_attached_during_archive"





HTTP status 503error_code: "workspace_created_incomplete"



The Workspace was created, but some of what the request asked for did not take effect, or may not have. Don't send the create again. The error's `message` says what to do with the Workspace at `workspace_id`.



details: [WorkspaceCreatedIncompleteErrorDetails](https://platform.claude.com/docs/en/api/http/organization/workspaces#workspace_created_incomplete_error_details) { error_code, workspace_id }



error_code: "workspace_created_incomplete"



workspace_id: string



ID of the Workspace the request created.

#### Workspaces[Rate Limits](https://platform.claude.com/docs/en/api/http/organization/workspaces/rate_limits)

##### [List Workspace Rate Limits](https://platform.claude.com/docs/en/api/http/organization/workspaces/rate_limits/list)

GET/v1/organizations/workspaces/{workspace_id}/rate_limits

List a workspace's rate limits.

##### [Set Workspace Rate Limits](https://platform.claude.com/docs/en/api/http/organization/workspaces/rate_limits/update)

POST/v1/organizations/workspaces/{workspace_id}/rate_limits/{rate_limit_id}

Set or clear rate-limit overrides for one rate-limit group in a workspace.

#### Workspaces[Members](https://platform.claude.com/docs/en/api/http/organization/workspaces/members)

##### [List Workspace Members](https://platform.claude.com/docs/en/api/http/organization/workspaces/members/list)

GET/v1/organizations/workspaces/{workspace_id}/members

##### [Create Workspace Member](https://platform.claude.com/docs/en/api/http/organization/workspaces/members/add)

POST/v1/organizations/workspaces/{workspace_id}/members

##### [Get Workspace Member](https://platform.claude.com/docs/en/api/http/organization/workspaces/members/retrieve)

GET/v1/organizations/workspaces/{workspace_id}/members/{user_id}

##### [Update Workspace Member](https://platform.claude.com/docs/en/api/http/organization/workspaces/members/update)

POST/v1/organizations/workspaces/{workspace_id}/members/{user_id}

##### [Delete Workspace Member](https://platform.claude.com/docs/en/api/http/organization/workspaces/members/remove)

DELETE/v1/organizations/workspaces/{workspace_id}/members/{user_id}

#### Workspaces[Service Accounts](https://platform.claude.com/docs/en/api/http/organization/workspaces/service_accounts)

##### [List Service Account Workspace Members](https://platform.claude.com/docs/en/api/http/organization/workspaces/service_accounts/list)

GET/v1/organizations/workspaces/{workspace_id}/service_accounts

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Create Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/organization/workspaces/service_accounts/add)

POST/v1/organizations/workspaces/{workspace_id}/service_accounts

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Get Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/organization/workspaces/service_accounts/retrieve)

GET/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Update Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/organization/workspaces/service_accounts/update)

POST/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Delete Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/organization/workspaces/service_accounts/remove)

DELETE/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).
