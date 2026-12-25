---
title: "Workspaces"
source_url: https://platform.claude.com/docs/en/api/organization/workspaces
description: "Archive Workspace, Create Workspace, List Workspaces, Members, Rate Limits, Get Workspace, Service Accounts, Update Workspace"
updated: 2026-12-11
---

# Workspaces

## List Workspaces

**GET** `/v1/organizations/workspaces`

List Workspaces

[Parameters, response and examples](workspaces/list.md)

## Create Workspace

**POST** `/v1/organizations/workspaces`

Create Workspace

[Parameters, response and examples](workspaces/create.md)

## Get Workspace

**GET** `/v1/organizations/workspaces/{workspace_id}`

Get Workspace

[Parameters, response and examples](workspaces/retrieve.md)

## Update Workspace

**POST** `/v1/organizations/workspaces/{workspace_id}`

Update Workspace

[Parameters, response and examples](workspaces/update.md)

## Archive Workspace

**POST** `/v1/organizations/workspaces/{workspace_id}/archive`

Archive Workspace

[Parameters, response and examples](workspaces/archive.md)

## Domain types

### Allowed Inference Geo

- `AllowedInferenceGeo = "global" or "us"`
  - `"global"`
  - `"us"`

### BAA Confirmation Required Error Details

- `BAAConfirmationRequiredErrorDetails object`
  - `error_code: "baa_confirmation_required"`

### Data Residency

- `DataResidency object`
  - `allowed_inference_geos: array of AllowedInferenceGeo or "unrestricted"`

    Permitted inference geo values. 'unrestricted' means all geos are allowed.

    - `Geos = array of AllowedInferenceGeo`
      - `"global"`
      - `"us"`
    - `"unrestricted"`
  - `default_inference_geo: "global" or "us"`

    Default inference geo applied when requests omit the parameter.

    - `"global"`
    - `"us"`
  - `workspace_geo: "us"`

    Geographic region for workspace data storage. Immutable after creation.

### Data Residency Create Config

- `DataResidencyCreateConfig object`
  - `allowed_inference_geos: optional array of AllowedInferenceGeo or "unrestricted" or null`

    Permitted inference geo values. Defaults to 'unrestricted' if omitted, which allows all geos. Use the string 'unrestricted' to allow all geos, or a list of specific geos.

    - `Geos = array of AllowedInferenceGeo`
      - `"global"`
      - `"us"`
    - `"unrestricted"`
  - `default_inference_geo: optional "global" or "us" or null`

    Default inference geo applied when requests omit the parameter. Defaults to 'global' if omitted. Must be a member of `allowed_inference_geos` unless `allowed_inference_geos` is `"unrestricted"`.

    - `"global"`
    - `"us"`
  - `workspace_geo: optional "us" or null`

    Geographic region for workspace data storage. Immutable after creation. Defaults to 'us' if omitted.

### Data Residency Update Config

- `DataResidencyUpdateConfig object`
  - `allowed_inference_geos: optional array of AllowedInferenceGeo or "unrestricted" or null`

    Permitted inference geo values. Use 'unrestricted' to allow all geos, or a list of specific geos.

    - `Geos = array of AllowedInferenceGeo`
      - `"global"`
      - `"us"`
    - `"unrestricted"`
  - `default_inference_geo: optional "global" or "us" or null`

    Default inference geo applied when requests omit the parameter. Must be a member of `allowed_inference_geos` unless `allowed_inference_geos` is `"unrestricted"`.

    - `"global"`
    - `"us"`

### Key Profile Mismatch Error Details

- `KeyProfileMismatchErrorDetails object`
  - `error_code: "key_profile_mismatch"`

### No Billing Workspace Role

- `NoBillingWorkspaceRole = "workspace_admin" or "workspace_developer" or "workspace_restricted_developer" or "workspace_user"`
  - `"workspace_admin"`
  - `"workspace_developer"`
  - `"workspace_restricted_developer"`
  - `"workspace_user"`

### Storage Attached During Archive Error Details

- `StorageAttachedDuringArchiveErrorDetails object`
  - `error_code: "storage_attached_during_archive"`

### Storage Profile Mismatch Error Details

- `StorageProfileMismatchErrorDetails object`
  - `error_code: "storage_profile_mismatch"`
  - `field: string`

    The storage setting that doesn't match the Workspace's user profile.

### User Profile Cleared Error Details

- `UserProfileClearedErrorDetails object`
  - `error_code: "user_profile_cleared"`

### Workspace

- `Workspace object`
  - `type: "workspace"`

    Object type.

    For Workspaces, this is always `"workspace"`.

    default: workspace

  - `id: string`

    ID of the Workspace.

  - `archived_at: string or null`

    RFC 3339 datetime string indicating when the Workspace was archived, or `null` if the Workspace is not archived.

    format: date-time

  - `compartment_id: string`

    Identifier for this Workspace's encryption compartment. When you configure an
    AWS KMS customer-managed encryption key (CMEK) that isn't bound to a user
    profile, reference this value in your KMS key-policy condition so the key is
    scoped to this compartment. On GCP and Azure, Anthropic enforces the compartment
    binding automatically; you do not need to reference this value in your key
    configuration. See the CMEK integration guide for the required key
    configuration; unless your organization is on Claude Platform on AWS, it
    includes a separate value used during key validation. On Claude Platform on AWS
    there is no separate validation value: your organization's own key is validated
    against this Workspace's own value when it is attached, so if its key policy
    uses the compartment condition, add this value to it before attaching the key.

  - `created_at: string`

    RFC 3339 datetime string indicating when the Workspace was created.

    format: date-time

  - `data_residency: DataResidency`

    Data residency configuration.

    - `allowed_inference_geos: array of AllowedInferenceGeo or "unrestricted"`

      Permitted inference geo values. 'unrestricted' means all geos are allowed.

      - `Geos = array of AllowedInferenceGeo`
        - `"global"`
        - `"us"`
      - `"unrestricted"`
    - `default_inference_geo: "global" or "us"`

      Default inference geo applied when requests omit the parameter.

      - `"global"`
      - `"us"`
    - `workspace_geo: "us"`

      Geographic region for workspace data storage. Immutable after creation.

  - `display_color: string`

    Hex color code representing the Workspace in the Anthropic Console.

  - `external_key_id: string or null`

    ID of the customer-managed encryption key (CMEK) configuration to use for this
    Workspace. Setting this field requires CMEK to be enabled for your
    organization. When set, data stored for this Workspace is encrypted with the
    referenced key. Create key configurations with the External Keys API. On
    Claude Platform on AWS the value for an AWS KMS key is the key's ARN, and your
    organization's own key must be a single-Region key in the same Region as the
    Workspace. If that key is outside the Workspace's AWS account, it can be attached
    only by updating an active Workspace. On that platform the key is validated
    against this Workspace when it is attached, so a key-policy problem is reported
    as an error on this request. This field is write-once: once a key is attached to
    a Workspace it cannot be detached or replaced. To rotate key material, rotate
    the underlying key on your cloud KMS; the `external_key_id` stays the same.

  - `name: string`

    Name of the Workspace.

  - `tags: map[string]`

    User-defined tags as string key-value pairs. Keys may not begin with `anthropic`.

  - `user_profile_id: string or null`

    ID of the user profile attached to the Workspace, or null if it has none. Every inference request through a Workspace that has a user profile must name that profile.

### Workspace Created Incomplete Error Details

- `WorkspaceCreatedIncompleteErrorDetails object`
  - `error_code: "workspace_created_incomplete"`
  - `workspace_id: string`

    ID of the Workspace the request created.

### Workspace Member

- `WorkspaceMember object`
  - `type: "workspace_member"`

    Object type.

    For Workspace Members, this is always `"workspace_member"`.

    default: workspace_member

  - `user_id: string`

    ID of the User.

  - `workspace_id: string`

    ID of the Workspace.

  - `workspace_role: WorkspaceRole`

    Role of the Workspace Member.

    - `"workspace_admin"`
    - `"workspace_billing"`
    - `"workspace_developer"`
    - `"workspace_restricted_developer"`
    - `"workspace_user"`

### Workspace Member Limit Exceeded Error Details

- `WorkspaceMemberLimitExceededErrorDetails object`
  - `error_code: "workspace_member_limit_exceeded"`

### Workspace Policy Field

- `WorkspacePolicyField = "external_key_id"`

### Workspace Policy Violation Error Details

- `WorkspacePolicyViolationErrorDetails object`
  - `error_code: "workspace_policy_violation"`
  - `field: WorkspacePolicyField`

    The request field the broken rule applies to. Other values may be returned.

### Workspace Role

- `WorkspaceRole = "workspace_admin" or "workspace_billing" or "workspace_developer" or 2 more`
  - `"workspace_admin"`
  - `"workspace_billing"`
  - `"workspace_developer"`
  - `"workspace_restricted_developer"`
  - `"workspace_user"`

## Errors

### baa_confirmation_required

HTTP status 400

- `error_code: "baa_confirmation_required"`

  The organization has a Business Associate Agreement (BAA), which does not cover Enterprise Frontier Safeguards, so the request changed nothing. Make the change in the Claude Console and confirm that no protected health information (PHI) will be sent to the Workspace.

  - `details: BAAConfirmationRequiredErrorDetails`
    - `error_code: "baa_confirmation_required"`

### key_profile_mismatch

HTTP status 400

- `error_code: "key_profile_mismatch"`

  After this request, the External Key and the Workspace would not have the same user profile. A key and its Workspace must have the same user profile, or both have none.

  - `details: KeyProfileMismatchErrorDetails`
    - `error_code: "key_profile_mismatch"`

### storage_profile_mismatch

HTTP status 400

- `error_code: "storage_profile_mismatch"`

  The Workspace's storage and its user profile don't match: the Workspace and its storage must have the same user profile, or both have none.

  - `details: StorageProfileMismatchErrorDetails`
    - `error_code: "storage_profile_mismatch"`
    - `field: string`

      The storage setting that doesn't match the Workspace's user profile.

### user_profile_cleared

HTTP status 400

- `error_code: "user_profile_cleared"`

  An earlier delete of a user profile removed it from the Workspace, and a user profile can't be attached to that Workspace again. Create a new Workspace for the user profile.

  - `details: UserProfileClearedErrorDetails`
    - `error_code: "user_profile_cleared"`

### workspace_member_limit_exceeded

HTTP status 400

- `error_code: "workspace_member_limit_exceeded"`

  The workspace has reached the member limit that Anthropic set for it.

  - `details: WorkspaceMemberLimitExceededErrorDetails`
    - `error_code: "workspace_member_limit_exceeded"`

### workspace_policy_violation

HTTP status 400

- `error_code: "workspace_policy_violation"`

  The request breaks the organization's Workspace Policy. The message says which rule it broke; an organization admin can see and change the policy in the Console.

  - `details: WorkspacePolicyViolationErrorDetails`
    - `error_code: "workspace_policy_violation"`
    - `field: WorkspacePolicyField`

      The request field the broken rule applies to. Other values may be returned.

### storage_attached_during_archive

HTTP status 409

- `error_code: "storage_attached_during_archive"`

  The Workspace was archived, but External Storage was attached to it during the archive and is still attached. To detach it, archive the Workspace again as a caller with the `data-controls:external-storage:attach` permission.

  - `details: StorageAttachedDuringArchiveErrorDetails`
    - `error_code: "storage_attached_during_archive"`

### workspace_created_incomplete

HTTP status 503

- `error_code: "workspace_created_incomplete"`

  The Workspace was created, but some of what the request asked for did not take effect, or may not have. Don't send the create again. The error's `message` says what to do with the Workspace at `workspace_id`.

  - `details: WorkspaceCreatedIncompleteErrorDetails`
    - `error_code: "workspace_created_incomplete"`
    - `workspace_id: string`

      ID of the Workspace the request created.

## Workspaces › Rate Limits

### List Workspace Rate Limits

**GET** `/v1/organizations/workspaces/{workspace_id}/rate_limits`

List a workspace's rate limits.

By default, returns only the groups and limiter types that have a
workspace-level override. With `include_inherited=true`, returns every
group with organization-level limits the workspace can see, listing for
each the values it inherits from the organization as well as its own
overrides. Each value's `source` says which it is.

When `limit` is omitted, every matching entry is returned in a single
page; when `limit` truncates the result, follow `next_page` to fetch
the remaining entries.

[Parameters, response and examples](workspaces/rate-limits/list.md)

### Set Workspace Rate Limits

**POST** `/v1/organizations/workspaces/{workspace_id}/rate_limits/{rate_limit_id}`

Set or clear rate-limit overrides for one rate-limit group in a workspace.

Only the limiter types named in `limits` change: an integer `value` sets
that type's override and `null` clears it. Types not named keep their
current value. A value above the organization's own limit is stored, but
the organization limit still applies, so the lower of the two is
enforced.

Returns the targeted group's entry with this request applied, in the shape
`GET /v1/organizations/workspaces/{workspace_id}/rate_limits` returns.
Changes take effect within about an hour.

[Parameters, response and examples](workspaces/rate-limits/update.md)

## Workspaces › Members

### List Workspace Members

**GET** `/v1/organizations/workspaces/{workspace_id}/members`

List Workspace Members

[Parameters, response and examples](workspaces/members/list.md)

### Create Workspace Member

**POST** `/v1/organizations/workspaces/{workspace_id}/members`

Create Workspace Member

[Parameters, response and examples](workspaces/members/add.md)

### Get Workspace Member

**GET** `/v1/organizations/workspaces/{workspace_id}/members/{user_id}`

Get Workspace Member

[Parameters, response and examples](workspaces/members/retrieve.md)

### Update Workspace Member

**POST** `/v1/organizations/workspaces/{workspace_id}/members/{user_id}`

Update Workspace Member

[Parameters, response and examples](workspaces/members/update.md)

### Delete Workspace Member

**DELETE** `/v1/organizations/workspaces/{workspace_id}/members/{user_id}`

Delete Workspace Member

[Parameters, response and examples](workspaces/members/remove.md)

## Workspaces › Service Accounts

### List Service Account Workspace Members

**GET** `/v1/organizations/workspaces/{workspace_id}/service_accounts`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../api-guides/manage-claude/wif-admin-api.md).

List the service accounts that are members of a workspace.

Each entry includes the service account's `workspace_role`. Use `limit`
and the `next_page` cursor to paginate. Archived workspaces return 400;
use `GET /service_accounts/{id}/workspaces` to audit memberships of an
archived workspace. The implicit default-workspace membership is not
included in this list. Memberships of archived service accounts are
omitted from the results.

[Parameters, response and examples](workspaces/service-accounts/list.md)

### Create Service Account Workspace Member

**POST** `/v1/organizations/workspaces/{workspace_id}/service_accounts`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../api-guides/manage-claude/wif-admin-api.md).

Add a service account to a workspace with the given `workspace_role`.

The role determines what the service account can do in the workspace and
which workspace-scoped permissions it can be granted when authenticating
through federation. Every service account is already an implicit
`workspace_user` member of the default workspace; adding it explicitly
assigns a chosen role. If the service account is already an explicit
member of the workspace, its `workspace_role` is replaced with the
value supplied here. Archived workspaces return 400. Archived service
accounts cannot be added and are rejected.

[Parameters, response and examples](workspaces/service-accounts/add.md)

### Get Service Account Workspace Member

**GET** `/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../api-guides/manage-claude/wif-admin-api.md).

Retrieve a service account's membership in a workspace.

Returns the membership record, including the service account's
`workspace_role` in this workspace. Archived workspaces return 400. For
the default workspace, returns the implicit (`implicit: true`)
membership when no explicit membership exists; an explicitly added
membership is returned with its assigned role. An archived service
account returns 404.

[Parameters, response and examples](workspaces/service-accounts/retrieve.md)

### Update Service Account Workspace Member

**POST** `/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../api-guides/manage-claude/wif-admin-api.md).

Change a service account's role in a workspace.

The new `workspace_role` replaces the current one. Only explicit
memberships can be updated; to set a role on the implicit
default-workspace membership, add the service account explicitly with
`POST /workspaces/{workspace_id}/service_accounts`. Archived workspaces
return 400. Archived service accounts cannot be updated and are
rejected.

[Parameters, response and examples](workspaces/service-accounts/update.md)

### Delete Service Account Workspace Member

**DELETE** `/v1/organizations/workspaces/{workspace_id}/service_accounts/{service_account_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../api-guides/manage-claude/wif-admin-api.md).

Remove a service account from a workspace.

Removal is idempotent (returns 200 even if the membership was already
removed). A DELETE against the implicit default-workspace membership
returns 200 but is a no-op and the membership persists; deleting an
explicit default-workspace row reverts to the implicit `workspace_user`
membership. Archived workspaces return 400.

[Parameters, response and examples](workspaces/service-accounts/remove.md)
