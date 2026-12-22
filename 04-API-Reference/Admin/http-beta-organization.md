---
title: "Organization - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-18T06:27:05Z"
tags: ["api"]
---

# Organization

API version

API version: Latest

Language

Language: cURL

Stability

Stability: Beta

##### Endpoints

##### [Get Current Organization](http-beta-organization-retrieve.md)

GET/v1/organizations/me

Retrieve information about the organization associated with the authenticated API key.

##### Models



BetaApprovalRequiredErrorDetails object{ error_code, field }



error_code: "approval_required"



field: string



The request field that needs the approval.



BetaAuthorizationCheckUnavailableErrorDetails object{ error_code }



error_code: "authorization_check_unavailable"





BetaHumanReviewNotAvailableErrorDetails object{ error_code }



error_code: "human_review_not_available"





BetaInvalidTagValueErrorDetails object{ error_code }



error_code: "invalid_tag_value"





BetaLegalAttestationRequiredErrorDetails object{ error_code }



error_code: "legal_attestation_required"





BetaOrganization object{ type: "organization", id, name }





type: "organization"



Object type.

For Organizations, this is always `"organization"`.

defaultorganization



id: string



ID of the Organization.

formatuuid

name: string



Name of the Organization.



BetaOrganizationNotEligibleErrorDetails object{ error_code }



error_code: "organization_not_eligible"





BetaOrganizationRole = "admin" or "billing" or "claude_code_user" or 6 more



One of the following:

"admin"



"billing"



"claude_code_user"



"developer"



"managed"



"membership_admin"



"owner"



"primary_owner"



"user"





BetaReportPageTooLargeErrorDetails object{ error_code }



error_code: "report_page_too_large"





BetaTooManyReportGroupsErrorDetails object{ error_code }



error_code: "too_many_report_groups"



##### Errors



HTTP status 400error_code: "approval_required"



Turning human review off needs Anthropic's approval for the organization, and the organization doesn't have it. Contact Anthropic support to request approval.



details: [BetaApprovalRequiredErrorDetails](platform-claude-com-http-beta-organization.md#beta_approval_required_error_details) { error_code, field }



error_code: "approval_required"



field: string



The request field that needs the approval.



HTTP status 400error_code: "human_review_not_available"



Human review can't be set as requested on this Workspace, so the request changed nothing. The error's `message` says what to do instead.



details: [BetaHumanReviewNotAvailableErrorDetails](platform-claude-com-http-beta-organization.md#beta_human_review_not_available_error_details) { error_code }



error_code: "human_review_not_available"





HTTP status 400error_code: "invalid_tag_value"



A tag value is not a string of 1 to 256 characters with no leading or trailing whitespace, no `anthropic:` prefix in any letter case, and no control, line-break, invisible or blank-looking characters. A project's tags also take `null`, which removes a key's value.



details: [BetaInvalidTagValueErrorDetails](platform-claude-com-http-beta-organization.md#beta_invalid_tag_value_error_details) { error_code }



error_code: "invalid_tag_value"





HTTP status 400error_code: "legal_attestation_required"



The organization must accept legal terms each time it enables a connector, which only a signed-in owner can do, so the connector cannot be enabled through this API. An owner who enables it in claude.ai approves the Connector Request.



details: [BetaLegalAttestationRequiredErrorDetails](platform-claude-com-http-beta-organization.md#beta_legal_attestation_required_error_details) { error_code }



error_code: "legal_attestation_required"





HTTP status 400error_code: "organization_not_eligible"



The feature isn't offered to this organization. The error's `message` names the kind of organization or, when it names none, says to contact your Anthropic account team.



details: [BetaOrganizationNotEligibleErrorDetails](platform-claude-com-http-beta-organization.md#beta_organization_not_eligible_error_details) { error_code }



error_code: "organization_not_eligible"





HTTP status 400error_code: "report_page_too_large"



The requested page of the report has more usage than one page can hold. Send a lower `limit` and page through the rest.



details: [BetaReportPageTooLargeErrorDetails](platform-claude-com-http-beta-organization.md#beta_report_page_too_large_error_details) { error_code }



error_code: "report_page_too_large"





HTTP status 400error_code: "too_many_report_groups"



A day in the report has usage in more groups than the report can return. The error message names the endpoint to use instead.



details: [BetaTooManyReportGroupsErrorDetails](platform-claude-com-http-beta-organization.md#beta_too_many_report_groups_error_details) { error_code }



error_code: "too_many_report_groups"





HTTP status 503error_code: "authorization_check_unavailable"



One of the organization's approvals from Anthropic could not be read right now, so nothing was done. Retry, after the `Retry-After` delay if the response gives one.



details: [BetaAuthorizationCheckUnavailableErrorDetails](platform-claude-com-http-beta-organization.md#beta_authorization_check_unavailable_error_details) { error_code }



error_code: "authorization_check_unavailable"



#### Organization[API Keys](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys)

##### [List API Keys](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys/list)

GET/v1/organizations/api_keys

##### [Retrieve API Key (Admin API)](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys/retrieve)

GET/v1/organizations/api_keys/{api_key_id}

Retrieve information about a single API key in your organization, looked up by its ID. This Admin API endpoint requires an Admin API key, is intended for programmatic key management, and never returns the key's secret value. To view or create your own API keys, go to [API keys](../Other/platform-claude-com-playground.md) in the Claude Console.

##### [Update API Key](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys/update)

POST/v1/organizations/api_keys/{api_key_id}

##### [Delete Admin API Key](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys/delete)

DELETE/v1/organizations/api_keys/{api_key_id}

Only an Admin API key can be deleted. Archive any other API key instead.

#### Organization[External Keys](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys)

##### [Create External Key](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/create)

POST/v1/organizations/external_keys

Create an external key config owned by the caller's organization.

##### [List External Keys](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/list)

GET/v1/organizations/external_keys

List external key configs in the caller's organization.

##### [Get External Key](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/retrieve)

GET/v1/organizations/external_keys/{external_key_id}

Retrieve a single external key config in the caller's organization by ID.

##### [Update External Key](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/update)

POST/v1/organizations/external_keys/{external_key_id}

Partially update an external key config. Omitted fields are left unchanged.

##### [Delete External Key](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/delete)

DELETE/v1/organizations/external_keys/{external_key_id}

Delete an external key config.

##### [Validate External Key](https://platform.claude.com/docs/en/api/http/beta/organization/external_keys/validate)

POST/v1/organizations/external_keys/{external_key_id}/validate

Validate an external key config against the customer's KMS.

#### OrganizationFederation[Issuers](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers)

##### [Create Federation Issuer](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers/create)

POST/v1/organizations/federation_issuers

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [List Federation Issuers](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers/list)

GET/v1/organizations/federation_issuers

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Get Federation Issuer](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers/retrieve)

GET/v1/organizations/federation_issuers/{federation_issuer_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Update Federation Issuer](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers/update)

POST/v1/organizations/federation_issuers/{federation_issuer_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Archive Federation Issuer](https://platform.claude.com/docs/en/api/http/beta/organization/federation/issuers/archive)

POST/v1/organizations/federation_issuers/{federation_issuer_id}/archive

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### OrganizationFederation[Rules](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules)

##### [Create Federation Rule](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/create)

POST/v1/organizations/federation_rules

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [List Federation Rules](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/list)

GET/v1/organizations/federation_rules

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Get Federation Rule](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/retrieve)

GET/v1/organizations/federation_rules/{federation_rule_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Update Federation Rule](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/update)

POST/v1/organizations/federation_rules/{federation_rule_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Archive Federation Rule](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/archive)

POST/v1/organizations/federation_rules/{federation_rule_id}/archive

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### OrganizationFederationRules[Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/workspaces)

##### [Add Federation Rule Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/workspaces/add)

POST/v1/organizations/federation_rules/{federation_rule_id}/workspaces

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [List Federation Rule Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/workspaces/list)

GET/v1/organizations/federation_rules/{federation_rule_id}/workspaces

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Remove Federation Rule Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/federation/rules/workspaces/remove)

DELETE/v1/organizations/federation_rules/{federation_rule_id}/workspaces/{workspace_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### Organization[Invites](https://platform.claude.com/docs/en/api/http/beta/organization/invites)

##### [Create Invite](https://platform.claude.com/docs/en/api/http/beta/organization/invites/create)

POST/v1/organizations/invites

Invite a user to join the organization by email.

##### [List Invites](https://platform.claude.com/docs/en/api/http/beta/organization/invites/list)

GET/v1/organizations/invites

List the organization's invites.

##### [Get Invite](https://platform.claude.com/docs/en/api/http/beta/organization/invites/retrieve)

GET/v1/organizations/invites/{invite_id}

Retrieve an invite by ID.

##### [Delete Invite](https://platform.claude.com/docs/en/api/http/beta/organization/invites/delete)

DELETE/v1/organizations/invites/{invite_id}

Delete a pending invite.

#### Organization[Service Accounts](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts)

##### [Create Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/create)

POST/v1/organizations/service_accounts

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [List Service Accounts](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/list)

GET/v1/organizations/service_accounts

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Get Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/retrieve)

GET/v1/organizations/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Update Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/update)

POST/v1/organizations/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Archive Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/archive)

POST/v1/organizations/service_accounts/{service_account_id}/archive

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### OrganizationService Accounts[Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/workspaces)

##### [Add Workspace To Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/workspaces/add)

POST/v1/organizations/service_accounts/{service_account_id}/workspaces

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [List Workspaces For Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/workspaces/list)

GET/v1/organizations/service_accounts/{service_account_id}/workspaces

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Remove Workspace From Service Account](https://platform.claude.com/docs/en/api/http/beta/organization/service_accounts/workspaces/remove)

DELETE/v1/organizations/service_accounts/{service_account_id}/workspaces/{workspace_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### Organization[External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage)

##### [Create External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/create)

POST/v1/organizations/external_storage

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Register a bucket in the organization's own cloud account. It is saved as `pending_configuration` and verified when activated.

##### [List External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/list)

GET/v1/organizations/external_storage

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's External Storage, newest first.

##### [Get External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/retrieve)

GET/v1/organizations/external_storage/{external_storage_id}

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get one External Storage in the organization.

##### [Update External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/update)

POST/v1/organizations/external_storage/{external_storage_id}

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Rename External Storage or clear its name, in any status.

##### [Delete External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/delete)

DELETE/v1/organizations/external_storage/{external_storage_id}

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Delete External Storage. Storage that is pending configuration, available, or active but never attached is deleted at once, unless an Enterprise Frontier Safeguards workspace policy lists it. Other storage gets a 400 that says what to do next. On `draining` storage that 400 can mean this delete started a removal that can't be undone. To check, get the storage: if `status.removal_started` is true, delete it again later to finish.

##### [Activate External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/activate)

POST/v1/organizations/external_storage/{external_storage_id}/activate

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Verify pending External Storage and make it available. Storage that is already available, active or draining comes back unchanged, without any check.

#### OrganizationProvidersGoogleProjects[Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls)

##### [Get Google-Managed Project Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls/retrieve)

GET/v1/organizations/providers/google/projects/{project_number}/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get a Google Cloud project's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

##### [Update Google-Managed Project Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls/update)

POST/v1/organizations/providers/google/projects/{project_number}/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

#### Organization[Users](https://platform.claude.com/docs/en/api/http/beta/organization/users)

##### [List Users](https://platform.claude.com/docs/en/api/http/beta/organization/users/list)

GET/v1/organizations/users

List the organization's members.

##### [Get User](https://platform.claude.com/docs/en/api/http/beta/organization/users/retrieve)

GET/v1/organizations/users/{user_id}

Retrieve a member of the organization by user ID.

##### [Update User](https://platform.claude.com/docs/en/api/http/beta/organization/users/update)

POST/v1/organizations/users/{user_id}

Update a member's organization role.

##### [Remove User](https://platform.claude.com/docs/en/api/http/beta/organization/users/remove)

DELETE/v1/organizations/users/{user_id}

Remove a member from the organization.

##### [Sign Out User](https://platform.claude.com/docs/en/api/http/beta/organization/users/sign_out)

POST/v1/organizations/users/{user_id}/sign_out

Requires `anthropic-beta: ``admin-user-sign-out-2026-10-08`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Sign a member out of Claude everywhere, without removing them from the organization. This ends their sign-in sessions and removes their trusted devices wherever they use Claude, including other organizations and individual plans. It also ends the OAuth tokens issued to them for this organization, so apps such as Claude Code must sign in again.

#### Organization[Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces)

##### [List Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/list)

GET/v1/organizations/workspaces

##### [Create Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/create)

POST/v1/organizations/workspaces

##### [Get Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/retrieve)

GET/v1/organizations/workspaces/{workspace_id}

##### [Update Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/update)

POST/v1/organizations/workspaces/{workspace_id}

##### [Archive Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/archive)

POST/v1/organizations/workspaces/{workspace_id}/archive

#### OrganizationWorkspaces[Rate Limits](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/rate_limits)

##### [List Workspace Rate Limits](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/rate_limits/list)

GET/v1/organizations/workspaces/{workspace_id}/rate_limits

List a workspace's rate limits.

##### [Set Workspace Rate Limits](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/rate_limits/update)

POST/v1/organizations/workspaces/{workspace_id}/rate_limits/{rate_limit_id}

Set or clear rate-limit overrides for one rate-limit group in a workspace.

#### OrganizationWorkspaces[Members](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members)

##### [List Workspace Members](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members/list)

GET/v1/organizations/workspaces/{workspace_id}/members

##### [Create Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members/add)

POST/v1/organizations/workspaces/{workspace_id}/members

##### [Get Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members/retrieve)

GET/v1/organizations/workspaces/{workspace_id}/members/{user_id}

##### [Update Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members/update)

POST/v1/organizations/workspaces/{workspace_id}/members/{user_id}

##### [Delete Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/members/remove)

DELETE/v1/organizations/workspaces/{workspace_id}/members/{user_id}

#### OrganizationWorkspaces[Service Accounts](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts)

##### [List Service Account Workspace Members](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts/list)

GET/v1/organizations/workspaces/{workspace_id}/service_accounts

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Create Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts/add)

POST/v1/organizations/workspaces/{workspace_id}/service_accounts

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Get Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts/retrieve)

GET/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Update Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts/update)

POST/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

##### [Delete Service Account Workspace Member](https://platform.claude.com/docs/en/api/http/beta/organization/workspaces/service_accounts/remove)

DELETE/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../Other/manage-claude-wif-admin-api.md).

#### Organization[Rate Limits](https://platform.claude.com/docs/en/api/http/beta/organization/rate_limits)

##### [List Organization Rate Limits](https://platform.claude.com/docs/en/api/http/beta/organization/rate_limits/list)

GET/v1/organizations/rate_limits

List Messages API rate limits for your organization.

#### Organization[Compliance Settings](https://platform.claude.com/docs/en/api/http/beta/organization/compliance_settings)

##### [Get Compliance Settings](https://platform.claude.com/docs/en/api/http/beta/organization/compliance_settings/retrieve)

GET/v1/organizations/compliance_settings

Retrieve your organization's Compliance Settings.

##### [Update Compliance Settings](https://platform.claude.com/docs/en/api/http/beta/organization/compliance_settings/update)

POST/v1/organizations/compliance_settings

Update your organization's Compliance Settings.

#### Organization[IP Allowlist](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist)

##### [Get IP Allowlist](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist/retrieve)

GET/v1/organizations/ip_allowlist

Requires `anthropic-beta: ``admin-ip-allowlist-2026-10-22`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the organization's IP allowlist and whether it is enforced.

##### [Replace IP Allowlist](https://platform.claude.com/docs/en/api/http/beta/organization/ip_allowlist/update)

POST/v1/organizations/ip_allowlist

Requires `anthropic-beta: ``admin-ip-allowlist-2026-10-22`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Replace the organization's IP allowlist with a new list, in one atomic write. Ranges the request leaves out are removed. This does not turn enforcement on or off.

#### Organization[Usage Report](https://platform.claude.com/docs/en/api/http/beta/organization/usage_report)

##### [Get Messages Usage Report](https://platform.claude.com/docs/en/api/http/beta/organization/usage_report/retrieve_messages)

GET/v1/organizations/usage_report/messages

\[Legacy\] Get a report of your organization's Messages API usage, aggregated into time buckets.

##### [Get Claude Code Usage Report](https://platform.claude.com/docs/en/api/http/beta/organization/usage_report/retrieve_claude_code)

GET/v1/organizations/usage_report/claude_code

Retrieve daily aggregated usage metrics for Claude Code users. Enables organizations to analyze developer productivity and build custom dashboards.

#### Organization[Cost Report](https://platform.claude.com/docs/en/api/http/beta/organization/cost_report)

##### [Get Cost Report](https://platform.claude.com/docs/en/api/http/beta/organization/cost_report/retrieve)

GET/v1/organizations/cost_report

\[Legacy\] Get a report of your organization's Claude API costs in USD, aggregated into daily buckets.

#### Organization[MCP Tunnels](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels)

##### [List Tunnels](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/list)

Deprecated

GET/v1/organizations/tunnels

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](../Endpoints/http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Get Tunnel](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/retrieve)

Deprecated

GET/v1/organizations/tunnels/{tunnel_id}

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](../Endpoints/http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Archive Tunnel](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/archive)

Deprecated

POST/v1/organizations/tunnels/{tunnel_id}/archive

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](../Endpoints/http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Reveal Tunnel Token](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/reveal_token)

Deprecated

POST/v1/organizations/tunnels/{tunnel_id}/reveal_token

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](../Endpoints/http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Rotate Tunnel Token](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/rotate_token)

Deprecated

POST/v1/organizations/tunnels/{tunnel_id}/rotate_token

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](../Endpoints/http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

#### OrganizationMCP Tunnels[Tunnel Certificates](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/tunnel_certificates)

##### [Create Tunnel Certificate](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/tunnel_certificates/create)

Deprecated

POST/v1/organizations/tunnels/{tunnel_id}/certificates

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](../Endpoints/http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [List Tunnel Certificates](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/tunnel_certificates/list)

Deprecated

GET/v1/organizations/tunnels/{tunnel_id}/certificates

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](../Endpoints/http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Get Tunnel Certificate](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/tunnel_certificates/retrieve)

Deprecated

GET/v1/organizations/tunnels/{tunnel_id}/certificates/{certificate_id}

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](../Endpoints/http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

##### [Archive Tunnel Certificate](https://platform.claude.com/docs/en/api/http/beta/organization/mcp_tunnels/tunnel_certificates/archive)

Deprecated

POST/v1/organizations/tunnels/{tunnel_id}/certificates/{certificate_id}/archive

Requires `anthropic-beta: ``mcp-tunnels-2026-05-19`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

**Deprecated.** This Admin API endpoint is superseded by `/v1/tunnels` on the Claude API and will be removed after a migration window. New integrations should use [`/v1/tunnels`](../Endpoints/http-beta-tunnels.md) with the `anthropic-beta: mcp-tunnels-2026-06-22` header and a WIF token carrying the `workspace:manage_tunnels` scope. Existing integrations continue to work with the `mcp-tunnels-2026-05-19` header and `org:manage_tunnels` scope during the migration window.

#### OrganizationAnalytics[Summaries](http-beta-organization-analytics-summaries.md)

##### [Get Activity Summaries](http-beta-organization-analytics-summaries-list.md)

GET/v1/organizations/analytics/summaries

Get organization-wide activity summaries for a date range.

#### OrganizationAnalytics[Users](platform-claude-com-http-beta-organization-analytics-users.md)

##### [List User Activity](platform-claude-com-http-beta-organization-analytics-users-list.md)

GET/v1/organizations/analytics/users

Get per-user activity for a given day, with cursor-based pagination.

#### OrganizationAnalyticsAppsChat[Projects](http-beta-organization-analytics-apps-chat-projects.md)

##### [Get Chat Project Usage](http-beta-organization-analytics-apps-chat-projects-list.md)

GET/v1/organizations/analytics/apps/chat/projects

Get per-project activity for a given day, with cursor-based pagination.

#### OrganizationAnalytics[Projects](https://platform.claude.com/docs/en/api/http/beta/organization/analytics/projects)

##### [Get Project Usage](https://platform.claude.com/docs/en/api/http/beta/organization/analytics/projects/list)

GET/v1/organizations/analytics/projects

Get per-project activity for a given day, with cursor-based pagination.

#### OrganizationAnalytics[Connectors](http-beta-organization-analytics-connectors.md)

##### [Get Connector Usage](platform-claude-com-http-beta-organization-analytics-connectors-list.md)

GET/v1/organizations/analytics/connectors

Get per-connector usage for a given day, with cursor-based pagination.

#### OrganizationAnalytics[Plugins](platform-claude-com-http-beta-organization-analytics-plugins.md)

##### [Get Plugin Usage](platform-claude-com-http-beta-organization-analytics-plugins-list.md)

GET/v1/organizations/analytics/plugins

Get per-plugin install + invocation usage for a given day, with pagination.

#### OrganizationAnalytics[Skills](http-beta-organization-analytics-skills.md)

##### [Get Skill Usage](platform-claude-com-http-beta-organization-analytics-skills-list.md)

GET/v1/organizations/analytics/skills

Get per-skill usage for a given day, with cursor-based pagination.

#### OrganizationAnalytics[Artifacts](http-beta-organization-analytics-artifacts.md)

##### [Get Artifact Activity](platform-claude-com-http-beta-organization-analytics-artifacts-list.md)

GET/v1/organizations/analytics/artifacts

Get artifact-creation activity for a given day, broken out by MIME type.

#### OrganizationAnalytics[Usage](platform-claude-com-http-beta-organization-analytics-usage.md)

##### [Get Token Usage By Dimension](platform-claude-com-http-beta-organization-analytics-usage-list.md)

GET/v1/organizations/analytics/usage

Requires `anthropic-beta: ``analytics-usage-cost-2026-08-24`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get token usage across a date range, broken out by dimension.

#### OrganizationAnalytics[Cost](platform-claude-com-http-beta-organization-analytics-cost.md)

##### [Get Cost By Dimension](platform-claude-com-http-beta-organization-analytics-cost-list.md)

GET/v1/organizations/analytics/cost

Requires `anthropic-beta: ``analytics-usage-cost-2026-08-24`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get cost in USD across a date range, broken out by dimension.

#### OrganizationAnalytics[Usage Report](http-beta-organization-analytics-usage-report.md)

##### [Get Token Usage Over Time](http-beta-organization-analytics-usage-report-list.md)

GET/v1/organizations/analytics/usage_report

\[Legacy\] Get token usage over time across a date range.

#### OrganizationAnalytics[User Usage Report](http-beta-organization-analytics-user-usage-report.md)

##### [Get Per-User Token Usage](http-beta-organization-analytics-user-usage-report-list.md)

GET/v1/organizations/analytics/user_usage_report

\[Legacy\] Get per-user token usage across a date range.

#### OrganizationAnalytics[Cost Report](http-beta-organization-analytics-cost-report.md)

##### [Get Cost Over Time](http-beta-organization-analytics-cost-report-list.md)

GET/v1/organizations/analytics/cost_report

\[Legacy\] Get cost in USD over time across a date range.

#### OrganizationAnalytics[User Cost Report](http-beta-organization-analytics-user-cost-report.md)

##### [Get Per-User Cost](http-beta-organization-analytics-user-cost-report-list.md)

GET/v1/organizations/analytics/user_cost_report

\[Legacy\] Get per-user cost in USD across a date range.

#### Organization[Spend Limits](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits)

##### [Set Spend Limit](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/set)

POST/v1/organizations/spend_limits

Set a spend limit.

##### [Get Spend Limit](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/retrieve)

GET/v1/organizations/spend_limits/{spend_limit_id}

Retrieve a spend limit by ID.

##### [Delete Spend Limit](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/delete)

DELETE/v1/organizations/spend_limits/{spend_limit_id}

Delete a spend limit.

##### [List Spend Limits](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/list)

GET/v1/organizations/spend_limits

Requires `anthropic-beta: ``spend-limit-reads-2026-09-26`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's spend limits.

#### OrganizationSpend Limits[Effective](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/effective)

##### [List Effective Spend Limits](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/effective/list)

GET/v1/organizations/spend_limits/effective

List each member's effective spend limit and period-to-date spend.

#### OrganizationSpend Limits[Increase Requests](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/increase_requests)

##### [List Spend Limit Increase Requests](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/increase_requests/list)

GET/v1/organizations/spend_limit_increase_requests

List spend limit increase requests, most recent first.

##### [Get Spend Limit Increase Request](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/increase_requests/retrieve)

GET/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}

Retrieve a spend limit increase request.

##### [Approve Spend Limit Increase Request](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/increase_requests/approve)

POST/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/approve

Approve a pending spend limit increase request.

##### [Deny Spend Limit Increase Request](https://platform.claude.com/docs/en/api/http/beta/organization/spend_limits/increase_requests/deny)

POST/v1/organizations/spend_limit_increase_requests/{spend_limit_increase_request_id}/deny

Deny a pending spend limit increase request.

#### Organization[RBAC Groups](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups)

##### [Create RBAC Group](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/create)

POST/v1/organizations/rbac_groups

Create an RBAC Group in the Claude Enterprise tenant. Groups created via the API have source type `"direct"`.

##### [List RBAC Groups](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/list)

GET/v1/organizations/rbac_groups

List RBAC Groups in the Claude Enterprise tenant.

##### [Get RBAC Group](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/retrieve)

GET/v1/organizations/rbac_groups/{rbac_group_id}

Retrieve an RBAC Group by ID.

##### [Update RBAC Group](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/update)

POST/v1/organizations/rbac_groups/{rbac_group_id}

Update an RBAC Group's name. Groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

##### [Delete RBAC Group](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/delete)

DELETE/v1/organizations/rbac_groups/{rbac_group_id}

Delete an RBAC Group. Groups provisioned by an identity provider (source type `"scim"`) cannot be deleted via the API while a directory is connected.

#### OrganizationRBAC Groups[Members](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/members)

##### [List RBAC Group Members](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/members/list)

GET/v1/organizations/rbac_groups/{rbac_group_id}/members

List members of an RBAC Group.

##### [Add RBAC Group Member](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/members/add)

POST/v1/organizations/rbac_groups/{rbac_group_id}/members

Add a User to an RBAC Group. Membership of groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

##### [Remove RBAC Group Member](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_groups/members/remove)

DELETE/v1/organizations/rbac_groups/{rbac_group_id}/members/{user_id}

Remove a User from an RBAC Group. Membership of groups provisioned by an identity provider (source type `"scim"`) cannot be modified via the API.

#### Organization[RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_roles)

##### [List RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_roles/list)

GET/v1/organizations/rbac_roles

List RBAC Roles in the organization.

##### [Get RBAC Role](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_roles/retrieve)

GET/v1/organizations/rbac_roles/{rbac_role_id}

Retrieve an RBAC Role by ID.

#### OrganizationRBAC Roles[Permissions](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_roles/permissions)

##### [List RBAC Role Permissions](https://platform.claude.com/docs/en/api/http/beta/organization/rbac_roles/permissions/list)

GET/v1/organizations/rbac_roles/{rbac_role_id}/permissions

List the permissions an RBAC Role grants.

#### Organization[Plugins](https://platform.claude.com/docs/en/api/http/beta/organization/plugins)

##### [Create Plugin](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/create)

POST/v1/organizations/plugins

Create an organization-owned Plugin and its first version by uploading the version's files.

##### [Get Plugin](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/retrieve)

GET/v1/organizations/plugins/{plugin_id}

Retrieve a Plugin by ID.

##### [Update Plugin](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/update)

POST/v1/organizations/plugins/{plugin_id}

Change which stored version of an organization-owned Plugin is served to members, for example to roll back to an earlier one. This pins the served version: later uploads through this API are stored but no longer change what is served, and pinning cannot currently be undone, here or in claude.ai.

##### [List Plugins](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/list)

GET/v1/organizations/plugins

List the Plugins created under the organization, newest first: those in the organization's own plugin marketplaces and those in members' personal plugin marketplaces.

##### [Delete Plugin](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/delete)

DELETE/v1/organizations/plugins/{plugin_id}

Permanently delete a Plugin and every version it holds, exactly as when an administrator deletes it in claude.ai. The Plugin may belong to the organization or to a member, including a member who has since left the organization. Do not delete a Plugin only because your pipeline did not create it: a member or an administrator might have added it in claude.ai.

#### OrganizationPlugins[Versions](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions)

##### [Create Plugin Version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions/create)

POST/v1/organizations/plugins/{plugin_id}/versions

Add a version to an organization-owned Plugin by uploading the new version's files; it becomes the version served to members unless the Plugin's served version has been pinned.

##### [List Plugin Versions](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions/list)

GET/v1/organizations/plugins/{plugin_id}/versions

List a Plugin's versions, newest first.

##### [Get Plugin Version](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions/retrieve)

GET/v1/organizations/plugins/{plugin_id}/versions/{version}

Retrieve one version of a Plugin by its ID, or the Plugin's newest version.

##### [Download Plugin Version Archive](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/versions/download)

GET/v1/organizations/plugins/{plugin_id}/versions/{version}/content

Download one version's `.zip` archive, exactly as stored. Downloads of Plugins from members' personal plugin marketplaces can be recorded on the Compliance API activity feed.

#### OrganizationPlugins[Installation Settings](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings)

##### [List Plugin Installation Settings](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings/list)

GET/v1/organizations/plugins/{plugin_id}/installation_settings

List an organization-owned Plugin's installation settings, which say which members it is for, most recently created first.

##### [Set Plugin Installation Setting](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings/update)

POST/v1/organizations/plugins/{plugin_id}/installation_settings/{target}

Set or change an organization-owned Plugin's installation setting for the whole organization or for one RBAC Group.

##### [Remove Plugin Installation Setting](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/installation_settings/remove)

DELETE/v1/organizations/plugins/{plugin_id}/installation_settings/{target}

Remove an organization-owned Plugin's own installation setting for the whole organization or for one RBAC Group.

#### OrganizationPlugins[Shares](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/shares)

##### [List Plugin Shares](https://platform.claude.com/docs/en/api/http/beta/organization/plugins/shares/list)

GET/v1/organizations/plugins/{plugin_id}/shares

List the shares the owner of a member-owned Plugin has given — to every member of the organization, to an RBAC Group, or to one member — most recently granted first.

#### Organization[Plugin Marketplaces](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces)

##### [List Plugin Marketplaces](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/list)

GET/v1/organizations/plugin_marketplaces

List the plugin marketplaces Plugins live in, newest first: the organization's own and its members' personal ones.

##### [Get Plugin Marketplace](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/retrieve)

GET/v1/organizations/plugin_marketplaces/{marketplace_id}

Retrieve a plugin marketplace by ID.

##### [Update Plugin Marketplace](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/update)

POST/v1/organizations/plugin_marketplaces/{marketplace_id}

Set the default installation setting of one of the organization's own plugin marketplaces. Every Plugin in it without a setting of its own gets this default as its organization-wide setting, including Plugins added later.

##### [Validate Plugin Marketplace Repository](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/validate_repository)

POST/v1/organizations/plugin_marketplaces/validate_repository

Check whether a plugin marketplace held in a public GitHub repository would synchronize into claude.ai, without connecting or storing it.

##### [Validate Plugin Marketplace Archive](https://platform.claude.com/docs/en/api/http/beta/organization/plugin_marketplaces/validate_archive)

POST/v1/organizations/plugin_marketplaces/validate_archive

Check whether a plugin marketplace, uploaded as a `.zip` of the marketplace directory, would synchronize into claude.ai, without connecting or storing it.

#### Organization[Connectors](https://platform.claude.com/docs/en/api/http/beta/organization/connectors)

##### [List Connectors](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/list)

GET/v1/organizations/connectors

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's Connectors, the most recently added first.

##### [Get Connector](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/retrieve)

GET/v1/organizations/connectors/{connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve one of the organization's Connectors by ID.

#### OrganizationConnectors[RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/rbac_roles)

##### [List Connector RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/rbac_roles/list)

GET/v1/organizations/connectors/{connector_id}/rbac_roles

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List what each of the organization's RBAC Roles grants for one Connector.

#### Organization[Connector Requests](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests)

##### [List Connector Requests](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/list)

GET/v1/organizations/connector_requests

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's Connector Requests, the most recently requested first.

##### [Get Connector Request](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/retrieve)

GET/v1/organizations/connector_requests/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the organization's Connector Request for one directory connector.

##### [Approve Connector Request](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/approve)

POST/v1/organizations/connector_requests/{directory_connector_id}/approve

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Approve the organization's Connector Request for one directory connector: enable the connector for the organization and approve every member waiting on it.

##### [Deny Connector Request](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/deny)

POST/v1/organizations/connector_requests/{directory_connector_id}/deny

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Deny the organization's Connector Request for one directory connector: every member waiting on it is denied, and with `block` the connector is also blocked, so that members can no longer ask for it.

#### OrganizationConnector Requests[Requesters](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/requesters)

##### [List Connector Request Requesters](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/requesters/list)

GET/v1/organizations/connector_requests/{directory_connector_id}/requesters

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the members who asked for one directory connector, one entry per request, newest first.

#### Organization[Connector Request Blocks](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks)

##### [List Connector Request Blocks](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/list)

GET/v1/organizations/connector_request_blocks

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's Connector Request Blocks, the most recently set first.

##### [Get Connector Request Block](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/retrieve)

GET/v1/organizations/connector_request_blocks/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the organization's Connector Request Block for one directory connector.

##### [Set Connector Request Block](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/set)

POST/v1/organizations/connector_request_blocks/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Block one directory connector for the organization, whether or not any member asked for it.

##### [Delete Connector Request Block](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/delete)

DELETE/v1/organizations/connector_request_blocks/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Remove the organization's Connector Request Block for one directory connector, so that members can ask for the connector again.

#### Organization[Telemetry Destinations](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations)

##### [Create a Telemetry Destination](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/create)

POST/v1/organizations/telemetry_destinations

Register an OpenTelemetry destination for the organization.

##### [List Telemetry Destinations](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/list)

GET/v1/organizations/telemetry_destinations

List the organization's destinations, newest first, optionally only those that cover given workspaces.

##### [Retrieve a Telemetry Destination](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/retrieve)

GET/v1/organizations/telemetry_destinations/{destination_id}

Read a destination's configuration, state, and most recent delivery results.

##### [Update a Telemetry Destination](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/update)

POST/v1/organizations/telemetry_destinations/{destination_id}

Change a telemetry destination's settings, its state, or which workspaces it covers.

##### [Delete a Telemetry Destination](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/delete)

DELETE/v1/organizations/telemetry_destinations/{destination_id}

Delete a destination and its workspace list.

##### [Test a Telemetry Destination](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/test)

POST/v1/organizations/telemetry_destinations/{destination_id}/test

Send one test span, named `anthropic.test`, to the destination with its registered headers, once and without retries, and report the destination's answer. The response is 200 whether or not the destination answered with a 2xx status: its `result` has the type `success`, or the type `failure` and the reason in `error`. The destination's configuration, `state` and `delivery_health` do not change. A disabled destination can be tested too. Wait 10 seconds between tests of one destination; a request that comes sooner may be answered with status 429.

#### OrganizationTelemetry Destinations[Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/workspaces)

##### [List Telemetry Destination Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/workspaces/list)

GET/v1/organizations/telemetry_destinations/{destination_id}/workspaces

List the workspaces on a destination's workspace list, newest entry first.

##### [Add a Telemetry Destination Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/workspaces/add)

POST/v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}

Add one workspace to a destination's workspace list.

##### [Remove a Telemetry Destination Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/telemetry_destinations/workspaces/remove)

DELETE/v1/organizations/telemetry_destinations/{destination_id}/workspaces/{workspace_id}

Remove one workspace from a destination's workspace list.

#### Organization[Webhooks](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks)

##### [Create Organization Webhook Endpoint](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/create)

POST/v1/organizations/webhooks

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Create an organization webhook endpoint.

##### [List Organization Webhook Endpoints](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/list)

GET/v1/organizations/webhooks

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's webhook endpoints.

##### [Get Organization Webhook Endpoint](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/retrieve)

GET/v1/organizations/webhooks/{webhook_endpoint_id}

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve an organization webhook endpoint by ID.

##### [Update Organization Webhook Endpoint](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/update)

POST/v1/organizations/webhooks/{webhook_endpoint_id}

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Update an organization webhook endpoint. Only the fields you send are changed.

##### [Delete Organization Webhook Endpoint](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/delete)

DELETE/v1/organizations/webhooks/{webhook_endpoint_id}

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Delete an organization webhook endpoint.

##### [Regenerate Organization Webhook Endpoint Signing Secret](https://platform.claude.com/docs/en/api/http/beta/organization/webhooks/regenerate_signing_secret)

POST/v1/organizations/webhooks/{webhook_endpoint_id}/regenerate_signing_secret

Requires `anthropic-beta: ``webhooks-2026-10-07`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Replace an organization webhook endpoint's signing secret. The old secret stops working immediately. The new secret is returned only in this response.

#### OrganizationApps[Project Tag Keys](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys)

##### [List Project Tag Keys](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys/list)

GET/v1/organizations/apps/project_tag_keys

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's tag keys, newest first.

##### [Get Project Tag Key](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys/retrieve)

GET/v1/organizations/apps/project_tag_keys/{project_tag_key_id}

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve a tag key, archived or not.

#### OrganizationAppsProject Tag Keys[Values](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys/values)

##### [List Project Tag Values](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys/values/list)

GET/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the values on a tag key's list, ordered by their lower-case form.

##### [Add Project Tag Value](https://platform.claude.com/docs/en/api/http/beta/organization/apps/project_tag_keys/values/create)

POST/v1/organizations/apps/project_tag_keys/{project_tag_key_id}/values

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Add a value to a tag key's list. A value that's already on the list is returned unchanged. If it's archived, it stays archived, so check `archived_at` in the response.

#### OrganizationAppsProjects[Tags](https://platform.claude.com/docs/en/api/http/beta/organization/apps/projects/tags)

##### [Get Project Tags](https://platform.claude.com/docs/en/api/http/beta/organization/apps/projects/tags/retrieve)

GET/v1/organizations/apps/projects/{claude_project_id}/tags

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve a project's tags.

##### [Update Project Tags](https://platform.claude.com/docs/en/api/http/beta/organization/apps/projects/tags/update)

POST/v1/organizations/apps/projects/{claude_project_id}/tags

Requires `anthropic-beta: ``ce-project-tags-2026-10-09`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Set or remove a project's tags, merging the changes into the tags it has. Values for keys you don't name are kept.

#### OrganizationClaude CodeManaged Settings[Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration)

##### [Get Claude Code Managed Settings Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration/retrieve)

GET/v1/organizations/claude_code/managed_settings/configuration

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the organization's Claude Code managed settings mode and RBAC Group order.

##### [Update Claude Code Managed Settings Configuration](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/configuration/update)

POST/v1/organizations/claude_code/managed_settings/configuration

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Change the organization's Claude Code managed settings mode, the RBAC Group order, or both, in one atomic write.

#### OrganizationClaude CodeManaged Settings[RBAC Groups](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups)

##### [List RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/list)

GET/v1/organizations/claude_code/managed_settings/rbac_groups

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the RBAC Groups that have Claude Code managed settings, highest precedence first.

##### [Get RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/retrieve)

GET/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve an RBAC Group's Claude Code managed settings.

##### [Set RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/set)

POST/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Create or replace an RBAC Group's Claude Code managed settings.

##### [Delete RBAC Group Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_groups/delete)

DELETE/v1/organizations/claude_code/managed_settings/rbac_groups/{rbac_group_id}

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Delete an RBAC Group's Claude Code managed settings and remove the group from `rbac_group_order`.

#### OrganizationClaude CodeManaged Settings[RBAC Group Default](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default)

##### [Get RBAC Group Default Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default/retrieve)

GET/v1/organizations/claude_code/managed_settings/rbac_group_default

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the default Claude Code managed settings, which members who belong to no RBAC Group in `rbac_group_order` receive in `rbac_groups` mode.

##### [Update RBAC Group Default Claude Code Managed Settings](https://platform.claude.com/docs/en/api/http/beta/organization/claude_code/managed_settings/rbac_group_default/update)

POST/v1/organizations/claude_code/managed_settings/rbac_group_default

Requires `anthropic-beta: ``ce-claude-code-managed-settings-2026-10-06`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Set or replace the default Claude Code managed settings, or clear them with `null`.

#### OrganizationClaude Tag[Slack Channels](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels)

##### [Set Up Slack Channel](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels/create)

POST/v1/organizations/claude_tag/slack_channels

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Set a Slack channel up for Claude Tag and return it with its identifier. If the channel is already set up, whether in claude.ai, by Claude's first use in it or by an earlier request, the existing channel is returned, so the request can be repeated. `settings`, when sent, is applied as an update applies it. Before a channel is set up, Claude's Slack app confirms with Slack that the channel is in the workspace, is not archived and is visible to the app; a channel that fails the confirmation returns 404. Setting the channel up and applying `settings` are two steps: when the second is refused, the response is the refusal, the channel stays set up with every setting unset, and the error's `details.slack_channel_id` holds the channel's identifier.

##### [List Slack Channels](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels/list)

GET/v1/organizations/claude_tag/slack_channels

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the set-up Slack channels of one Slack workspace, newest first by `created_at`. A channel that is not set up is not listed: Slack holds the full list of a workspace's channels. Pass `slack_channel_id` as well to look one channel up by its Slack identifiers: `data` then holds that channel, or is empty when it is not set up, and `limit` and `page` are ignored. A workspace that the organization owns only through a Slack Enterprise Grid returns 404 until it is set up. With `include_inherited=true` each channel's `settings` holds what applies in it, and the request fails with 503 rather than resolve against a settings level that could not be read. A `page` cursor resumes only a request with the same `include_inherited`.

##### [Get Slack Channel](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels/retrieve)

GET/v1/organizations/claude_tag/slack_channels/{id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get one Slack channel and its settings. By default `settings` holds what the channel itself stores: a setting that is null there is not set on the channel and is inherited. With `include_inherited=true`, `settings` holds what applies in the channel once the settings levels above it are taken into account, and the request fails with 503 rather than resolve against a settings level that could not be read. Either way `sources` names the settings level each value comes from, so a caller tells the channel's own value from an inherited one by its source, not by whether it is null.

##### [Update Slack Channel](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels/update)

POST/v1/organizations/claude_tag/slack_channels/{id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Change the settings a Slack channel stores. The update is partial: a setting left out is unchanged, and a setting sent as null is cleared, so the channel inherits it. If any value is refused, no setting in the request is stored. A group direct message takes no settings and returns 400.

##### [Remove Slack Channel](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_channels/delete)

DELETE/v1/organizations/claude_tag/slack_channels/{id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Remove a Slack channel from Claude Tag. This deletes the channel's stored settings and its Bundle Targets at once, and then, in the background, the channel's sessions and their transcripts, its memory, its routines and the artifacts published from it. None of it can be restored. The channel in Slack and its messages are unchanged. The request is refused with 400 and `error.details.error_code` `slack_channel_enabled` while `enabled` resolves to `true` for the channel, as a read with `include_inherited=true` returns it: set `enabled` to `false` on the channel first. This guards against removing a channel in use by mistake; it is not a way to keep Claude out, because the removal deletes the channel's own `enabled: false` with its other settings, after which the channel inherits again and Claude's next use of it can set it up anew with a new identifier. The identifier returns 404 as soon as the request returns, so a repeated removal returns 404. A group direct message returns 400, and so does a channel that holds configuration this API does not manage.

#### OrganizationClaude Tag[Slack Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_workspaces)

##### [List Slack Workspaces](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_workspaces/list)

GET/v1/organizations/claude_tag/slack_workspaces

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the set-up Slack workspaces the organization owns, newest first by `created_at`. Pass `slack_workspace_id` to look one workspace up by its Slack identifier: `data` then holds that workspace, or is empty when it is not set up. A workspace of a Slack Enterprise Grid the organization has connected returns 404 until it is set up. With `include_inherited=true` each workspace's `settings` holds what applies in it, and the request fails with 503 rather than resolve against a settings level that could not be read. A `page` cursor resumes only a request with the same `include_inherited`.

##### [Get Slack Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_workspaces/retrieve)

GET/v1/organizations/claude_tag/slack_workspaces/{id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get one Slack workspace and its settings. By default `settings` holds what the workspace itself stores: a setting that is null there is not set on the workspace and is inherited. With `include_inherited=true`, `settings` holds what applies in the workspace once the organization's Slack defaults are taken into account, and the request fails with 503 rather than resolve against a settings level that could not be read. Either way `sources` names the settings level each value comes from.

##### [Update Slack Workspace](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/slack_workspaces/update)

POST/v1/organizations/claude_tag/slack_workspaces/{id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Change the settings a Slack workspace stores. The update is partial: a setting left out is unchanged, and a setting sent as null is cleared, so the workspace inherits it. If any value is refused, no setting in the request is stored.

#### OrganizationClaude Tag[Bundles](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles)

##### [List Bundles](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/list)

GET/v1/organizations/claude_tag/bundles

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's Bundles, newest first by `created_at`. A Bundle that Claude Tag manages for itself is not listed.

##### [Get Bundle](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/retrieve)

GET/v1/organizations/claude_tag/bundles/{bundle_id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get one Bundle. What the Bundle grants is not returned. Get Bundle Plugins and Get Bundle Repositories return its Plugins and repositories.

##### [Update Bundle](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/update)

POST/v1/organizations/claude_tag/bundles/{bundle_id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Change a Bundle's instructions. The update is partial: a field left out is unchanged, and `instructions` sent as null or as an empty string clears them. The later of two updates wins. Sessions that start after the change use the new instructions; sessions already running keep the ones they started with. Some Bundles are managed in claude.ai, and an update of one returns 400.

#### OrganizationClaude TagBundles[Plugins](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/plugins)

##### [Get Bundle Plugins](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/plugins/retrieve)

GET/v1/organizations/claude_tag/bundles/{bundle_id}/plugins

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get the identifiers of the Plugins a Bundle holds.

##### [Update Bundle Plugins](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/plugins/update)

POST/v1/organizations/claude_tag/bundles/{bundle_id}/plugins

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Replace the Plugins a Bundle holds. `plugin_ids` replaces the whole list, null or an empty list clears it, and leaving it out changes nothing. Each Plugin the update adds must be available to the organization; one the Bundle already holds can always be kept. The later of two updates wins. Some Bundles are managed in claude.ai, and an update of one returns 400.

#### OrganizationClaude TagBundles[Repositories](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/repositories)

##### [Get Bundle Repositories](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/repositories/retrieve)

GET/v1/organizations/claude_tag/bundles/{bundle_id}/repositories

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get the GitHub repositories a Bundle grants Claude write access or read-only access to, by their current names. Access to a personal account's repositories and access that Claude's GitHub App cannot use now are not returned.

##### [Update Bundle Repositories](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/repositories/update)

POST/v1/organizations/claude_tag/bundles/{bundle_id}/repositories

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Replace the GitHub repositories a Bundle grants Claude write access or read-only access to. A list left out is unchanged, and null or an empty list clears it. To move a repository from one list to the other, send both lists. An entry the list does not hold must be available to the organization. Access that a read does not return is left as it is, except that adding `owner/*` removes access to a repository that Claude's GitHub App no longer reaches in that GitHub organization. The later of two updates wins. Some Bundles are managed in claude.ai, and an update of one returns 400.

#### OrganizationClaude TagBundles[Targets](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/targets)

##### [List Bundle Targets](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/targets/list)

GET/v1/organizations/claude_tag/bundles/{bundle_id}/targets

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the Slack channels and Slack workspaces a Bundle is attached to, newest first by `created_at`. Only channels and workspaces the organization owns are listed; a Bundle that is attached to anything else has no Bundle Target for it.

##### [Attach Bundle](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/targets/create)

POST/v1/organizations/claude_tag/bundles/{bundle_id}/targets

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Attach a Bundle to a Slack channel or a Slack workspace. A Bundle attached to a workspace can be used in the workspace and in every channel in it. Attaching a Bundle to a channel or workspace it is already attached to returns the existing Bundle Target. The channel or workspace must be set up: attaching never sets a channel up. A group direct message takes no Bundle and returns 400.

##### [Get Bundle Target](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/targets/retrieve)

GET/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get one Bundle Target. Returns 404 when `target_id` is the identifier of another Bundle's Bundle Target, or the Bundle Target was detached.

##### [Detach Bundle](https://platform.claude.com/docs/en/api/http/beta/organization/claude_tag/bundles/targets/delete)

DELETE/v1/organizations/claude_tag/bundles/{bundle_id}/targets/{target_id}

Requires `anthropic-beta: ``experimental-claude-tag-2026-10-21`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Detach a Bundle from a Slack channel or a Slack workspace. A repeated detach returns 404.

[PreviousParse Unverified](../Endpoints/http-beta-webhooks-parse-unverified.md)[NextGet Current Organization](http-beta-organization-retrieve.md)
