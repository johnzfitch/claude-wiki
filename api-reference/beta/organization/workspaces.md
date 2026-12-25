---
title: "Workspaces (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/workspaces
description: "Archive Workspace, Create Workspace, List Workspaces, Members, Rate Limits, Get Workspace, Service Accounts, Update Workspace"
updated: 2026-12-08
---

# Workspaces (Beta)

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

### Beta Allowed Inference Geo

- `BetaAllowedInferenceGeo = "global" or "us"`
  - `"global"`
  - `"us"`

### Beta Anthropic Human Review

- `BetaAnthropicHumanReview object`

  The Workspace's human review setting.

  - `type: "disabled" or "enabled"`
    - `"disabled"`
    - `"enabled"`

### Beta Anthropic Human Review Param

- `BetaAnthropicHumanReviewParam object`

  Whether Anthropic's human review applies to the Workspace's inference
  data.

  - `type: "disabled" or "enabled"`
    - `"disabled"`
    - `"enabled"`

### Beta Data Residency

- `BetaDataResidency object`
  - `allowed_inference_geos: array of BetaAllowedInferenceGeo or "unrestricted"`

    Permitted inference geo values. 'unrestricted' means all geos are allowed.

    - `Geos = array of BetaAllowedInferenceGeo`
      - `"global"`
      - `"us"`
    - `"unrestricted"`
  - `default_inference_geo: "global" or "us"`

    Default inference geo applied when requests omit the parameter.

    - `"global"`
    - `"us"`
  - `workspace_geo: "us"`

    Geographic region for workspace data storage. Immutable after creation.

### Beta Data Residency Create Config

- `BetaDataResidencyCreateConfig object`
  - `allowed_inference_geos: optional array of BetaAllowedInferenceGeo or "unrestricted" or null`

    Permitted inference geo values. Defaults to 'unrestricted' if omitted, which allows all geos. Use the string 'unrestricted' to allow all geos, or a list of specific geos.

    - `Geos = array of BetaAllowedInferenceGeo`
      - `"global"`
      - `"us"`
    - `"unrestricted"`
  - `default_inference_geo: optional "global" or "us" or null`

    Default inference geo applied when requests omit the parameter. Defaults to 'global' if omitted. Must be a member of `allowed_inference_geos` unless `allowed_inference_geos` is `"unrestricted"`.

    - `"global"`
    - `"us"`
  - `workspace_geo: optional "us" or null`

    Geographic region for workspace data storage. Immutable after creation. Defaults to 'us' if omitted.

### Beta Data Residency Update Config

- `BetaDataResidencyUpdateConfig object`
  - `allowed_inference_geos: optional array of BetaAllowedInferenceGeo or "unrestricted" or null`

    Permitted inference geo values. Use 'unrestricted' to allow all geos, or a list of specific geos.

    - `Geos = array of BetaAllowedInferenceGeo`
      - `"global"`
      - `"us"`
    - `"unrestricted"`
  - `default_inference_geo: optional "global" or "us" or null`

    Default inference geo applied when requests omit the parameter. Must be a member of `allowed_inference_geos` unless `allowed_inference_geos` is `"unrestricted"`.

    - `"global"`
    - `"us"`

### Beta External Storage Member

- `BetaExternalStorageMember object`

  The organization's External Storage that `external_storage_id` names.

  - `type: "external"`

    default: external

  - `external_storage_id: string`

    The External Storage ID, which starts with `estrg_`. Through Claude Platform on AWS, storage whose `provider_config.type` is `aws` has its bucket ARN as its ID instead: `arn:<partition>:s3:::<bucket_name>`, where `<partition>` is the partition of the bucket's region.

### Beta External Storage Member Param

- `BetaExternalStorageMemberParam object`

  The organization's External Storage that `external_storage_id` names.

  - `type: "external"`
  - `external_storage_id: string`

    The External Storage ID, which starts with `estrg_`. Through Claude Platform on AWS, storage whose `provider_config.type` is `aws` has its bucket ARN as its ID instead: `arn:<partition>:s3:::<bucket_name>`, where `<partition>` is the partition of the bucket's region.

### Beta Human Review On With External Storage Error Details

- `BetaHumanReviewOnWithExternalStorageErrorDetails object`
  - `error_code: "human_review_on_with_external_storage"`

### Beta Inference Data Privacy

- `BetaInferenceDataPrivacy object`
  - `human_review: optional BetaAnthropicHumanReview`

    The Workspace's human review setting. Human review is off only while this is `disabled` and Anthropic's approval stands.

    - `type: "disabled" or "enabled"`
      - `"disabled"`
      - `"enabled"`
  - `safeguards_storage: optional BetaStorageMember`

    Where the data Anthropic's safeguards systems retain for the Workspace goes. `external` sends it to the External Storage that `external_storage_id` names. `internal` means no External Storage: it goes to Anthropic's storage or, on a cloud provider's platform, to that provider's storage. `none` means that the organization's zero data retention applies, even if External Storage is still attached. A recent change may not have taken effect yet.

    - `BetaInternalStorage object`

      No External Storage for this purpose.

      - `type: "internal"`

        default: internal

    - `BetaExternalStorageMember object`, described above
    - `BetaNoStorage object`

      The organization's zero data retention applies. For `safeguards_storage` only.

      - `type: "none"`

        default: none

  - `transcripts_storage: optional BetaStorageMember`

    Where copies of the Workspace's transcripts and its cases (Anthropic's safety findings about those transcripts) go. `external` sends them to the External Storage that `external_storage_id` names. `internal` means no External Storage, so no copies are made. A recent change may not have taken effect yet.

### Beta Inference Data Privacy Create Param

- `BetaInferenceDataPrivacyCreateParam object`

  Where the Workspace's retained inference data and transcript copies go, and
  whether Anthropic's human review applies. A member cannot be null; omit it
  instead.

  - `human_review: optional BetaAnthropicHumanReviewParam`

    Whether Anthropic's human review applies to the Workspace. `disabled` needs Anthropic's approval. When omitted, `enabled`. Cannot be null.

    - `type: "disabled" or "enabled"`
      - `"disabled"`
      - `"enabled"`
  - `safeguards_storage: optional BetaStorageMemberParam`

    Where the data Anthropic's safeguards systems retain for the Workspace goes. `external` sends it, once the attach takes effect, to the External Storage that `external_storage_id` names. `internal` means no External Storage: it goes to Anthropic's storage or, on a cloud provider's platform, to that provider's storage. Organizations with zero data retention must use the Console to change to `internal`. For these organizations, `none` turns retention off and detaches this field's External Storage, while changing to `external` turns retention on. If an existing Workspace can't change to `external`, create a new one with that storage. When omitted, `internal`, or `none` with zero data retention. Cannot be null.

    - `BetaInternalStorageParam object`

      No External Storage for this purpose.

      - `type: "internal"`
    - `BetaExternalStorageMemberParam object`

      The organization's External Storage that `external_storage_id` names.

      - `type: "external"`
      - `external_storage_id: string`

        The External Storage ID, which starts with `estrg_`. Through Claude Platform on AWS, storage whose `provider_config.type` is `aws` has its bucket ARN as its ID instead: `arn:<partition>:s3:::<bucket_name>`, where `<partition>` is the partition of the bucket's region.

    - `BetaNoStorageParam object`

      The organization's zero data retention applies. For `safeguards_storage` only.

      - `type: "none"`
  - `transcripts_storage: optional BetaStorageMemberParam`

    Where copies of the Workspace's transcripts and its cases (Anthropic's safety findings about those transcripts) go. `external` sends them, once the attach takes effect, to the External Storage that `external_storage_id` names. `internal` means no External Storage, so no copies are made. When omitted, `internal`. Cannot be null.

### Beta Inference Data Privacy Update Param

- `BetaInferenceDataPrivacyUpdateParam object`

  Changes to where the Workspace's retained inference data and transcript
  copies go, and to whether Anthropic's human review applies. An omitted member
  is unchanged; a member cannot be null.

  - `human_review: optional BetaAnthropicHumanReviewParam`

    Whether Anthropic's human review applies to the Workspace from now on. `disabled` needs Anthropic's approval. When omitted, unchanged. Cannot be null.

    - `type: "disabled" or "enabled"`
      - `"disabled"`
      - `"enabled"`
  - `safeguards_storage: optional BetaStorageMemberParam`

    Where the data Anthropic's safeguards systems retain for the Workspace goes once the change takes effect. `external` sends it to the External Storage that `external_storage_id` names. `internal` means no External Storage: it goes to Anthropic's storage or, on a cloud provider's platform, to that provider's storage. Organizations with zero data retention must use the Console to change to `internal`. For these organizations, `none` turns retention off and detaches this field's External Storage, while changing to `external` turns retention on. If an existing Workspace can't change to `external`, create a new one with that storage. When omitted, unchanged. Cannot be null.

    - `BetaInternalStorageParam object`

      No External Storage for this purpose.

      - `type: "internal"`
    - `BetaExternalStorageMemberParam object`

      The organization's External Storage that `external_storage_id` names.

      - `type: "external"`
      - `external_storage_id: string`

        The External Storage ID, which starts with `estrg_`. Through Claude Platform on AWS, storage whose `provider_config.type` is `aws` has its bucket ARN as its ID instead: `arn:<partition>:s3:::<bucket_name>`, where `<partition>` is the partition of the bucket's region.

    - `BetaNoStorageParam object`

      The organization's zero data retention applies. For `safeguards_storage` only.

      - `type: "none"`
  - `transcripts_storage: optional BetaStorageMemberParam`

    Where copies of the Workspace's transcripts and its cases (Anthropic's safety findings about those transcripts) go once the change takes effect. `external` sends them to the External Storage that `external_storage_id` names. `internal` means no External Storage, so no more copies are made. When omitted, unchanged. Cannot be null.

### Beta Internal Storage

- `BetaInternalStorage object`

  No External Storage for this purpose.

  - `type: "internal"`

    default: internal

### Beta Internal Storage Param

- `BetaInternalStorageParam object`

  No External Storage for this purpose.

  - `type: "internal"`

### Beta No Billing Workspace Role

- `BetaNoBillingWorkspaceRole = "workspace_admin" or "workspace_developer" or "workspace_restricted_developer" or "workspace_user"`
  - `"workspace_admin"`
  - `"workspace_developer"`
  - `"workspace_restricted_developer"`
  - `"workspace_user"`

### Beta No Storage

- `BetaNoStorage object`

  The organization's zero data retention applies. For `safeguards_storage` only.

  - `type: "none"`

    default: none

### Beta No Storage Param

- `BetaNoStorageParam object`

  The organization's zero data retention applies. For `safeguards_storage` only.

  - `type: "none"`

### Beta Storage Member

- `BetaStorageMember = BetaInternalStorage or BetaExternalStorageMember or BetaNoStorage`
  - `BetaInternalStorage object`

    No External Storage for this purpose.

    - `type: "internal"`

      default: internal

  - `BetaExternalStorageMember object`, described above
  - `BetaNoStorage object`

    The organization's zero data retention applies. For `safeguards_storage` only.

    - `type: "none"`

      default: none

### Beta Storage Member Param

- `BetaStorageMemberParam = BetaInternalStorageParam or BetaExternalStorageMemberParam or BetaNoStorageParam`
  - `BetaInternalStorageParam object`

    No External Storage for this purpose.

    - `type: "internal"`
  - `BetaExternalStorageMemberParam object`

    The organization's External Storage that `external_storage_id` names.

    - `type: "external"`
    - `external_storage_id: string`

      The External Storage ID, which starts with `estrg_`. Through Claude Platform on AWS, storage whose `provider_config.type` is `aws` has its bucket ARN as its ID instead: `arn:<partition>:s3:::<bucket_name>`, where `<partition>` is the partition of the bucket's region.

  - `BetaNoStorageParam object`

    The organization's zero data retention applies. For `safeguards_storage` only.

    - `type: "none"`

### Beta Transcripts Storage Required Error Details

- `BetaTranscriptsStorageRequiredErrorDetails object`
  - `error_code: "transcripts_storage_required"`

### Beta Workspace

- `BetaWorkspace object`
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

  - `data_residency: BetaDataResidency`

    Data residency configuration.

    - `allowed_inference_geos: array of BetaAllowedInferenceGeo or "unrestricted"`

      Permitted inference geo values. 'unrestricted' means all geos are allowed.

      - `Geos = array of BetaAllowedInferenceGeo`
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

  - `inference_data_privacy: optional BetaInferenceDataPrivacy`

    Where the Workspace's retained inference data and transcript copies go, and whether Anthropic's human review applies. The API returns this object only if you send `efs-2026-10-01` in the `anthropic-beta` header. The object includes `safeguards_storage` even if your organization doesn't have External Storage enabled. Each of the object's other fields appears only if the corresponding feature is enabled.

    - `human_review: optional BetaAnthropicHumanReview`

      The Workspace's human review setting. Human review is off only while this is `disabled` and Anthropic's approval stands.

      - `type: "disabled" or "enabled"`
        - `"disabled"`
        - `"enabled"`
    - `safeguards_storage: optional BetaStorageMember`

      Where the data Anthropic's safeguards systems retain for the Workspace goes. `external` sends it to the External Storage that `external_storage_id` names. `internal` means no External Storage: it goes to Anthropic's storage or, on a cloud provider's platform, to that provider's storage. `none` means that the organization's zero data retention applies, even if External Storage is still attached. A recent change may not have taken effect yet.

      - `BetaInternalStorage object`

        No External Storage for this purpose.

        - `type: "internal"`

          default: internal

      - `BetaExternalStorageMember object`, described above
      - `BetaNoStorage object`

        The organization's zero data retention applies. For `safeguards_storage` only.

        - `type: "none"`

          default: none

    - `transcripts_storage: optional BetaStorageMember`

      Where copies of the Workspace's transcripts and its cases (Anthropic's safety findings about those transcripts) go. `external` sends them to the External Storage that `external_storage_id` names. `internal` means no External Storage, so no copies are made. A recent change may not have taken effect yet.

### Beta Workspace Changed Concurrently Error Details

- `BetaWorkspaceChangedConcurrentlyErrorDetails object`
  - `error_code: "workspace_changed_concurrently"`
  - `field: BetaWorkspaceChangedConcurrentlyField`

    The request field whose change was refused. Other values may be returned. The value is a name with no data of its own.

### Beta Workspace Changed Concurrently Field

- `BetaWorkspaceChangedConcurrentlyField = "inference_data_privacy.human_review"`

### Beta Workspace Member

- `BetaWorkspaceMember object`
  - `type: "workspace_member"`

    Object type.

    For Workspace Members, this is always `"workspace_member"`.

    default: workspace_member

  - `user_id: string`

    ID of the User.

  - `workspace_id: string`

    ID of the Workspace.

  - `workspace_role: BetaWorkspaceRole`

    Role of the Workspace Member.

    - `"workspace_admin"`
    - `"workspace_billing"`
    - `"workspace_developer"`
    - `"workspace_restricted_developer"`
    - `"workspace_user"`

### Beta Workspace Role

- `BetaWorkspaceRole = "workspace_admin" or "workspace_billing" or "workspace_developer" or 2 more`
  - `"workspace_admin"`
  - `"workspace_billing"`
  - `"workspace_developer"`
  - `"workspace_restricted_developer"`
  - `"workspace_user"`

## Errors

### human_review_on_with_external_storage

HTTP status 400

- `error_code: "human_review_on_with_external_storage"`

  The request would leave the Workspace with `inference_data_privacy.safeguards_storage` set to External Storage and `inference_data_privacy.human_review` enabled. Anthropic doesn't offer human review of data in a customer's own storage. Set `human_review` to `disabled`, or `safeguards_storage` to `internal`.

  - `details: BetaHumanReviewOnWithExternalStorageErrorDetails`
    - `error_code: "human_review_on_with_external_storage"`

### transcripts_storage_required

HTTP status 400

- `error_code: "transcripts_storage_required"`

  The request would leave the Workspace with `inference_data_privacy.human_review` disabled and `inference_data_privacy.transcripts_storage` not set to External Storage. With human review disabled, the organization reviews its own flagged requests, and for this Workspace it can receive them only in that storage.

  - `details: BetaTranscriptsStorageRequiredErrorDetails`
    - `error_code: "transcripts_storage_required"`

### workspace_changed_concurrently

HTTP status 409

- `error_code: "workspace_changed_concurrently"`

  Another request changed the Workspace, so this request left the setting named in `field` as it is. The error's `message` says which of this request's other changes are in place. Read the Workspace and send the request again if you still want the change.

  - `details: BetaWorkspaceChangedConcurrentlyErrorDetails`
    - `error_code: "workspace_changed_concurrently"`
    - `field: BetaWorkspaceChangedConcurrentlyField`

      The request field whose change was refused. Other values may be returned. The value is a name with no data of its own.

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

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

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

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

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

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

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

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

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

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Remove a service account from a workspace.

Removal is idempotent (returns 200 even if the membership was already
removed). A DELETE against the implicit default-workspace membership
returns 200 but is a no-op and the membership persists; deleting an
explicit default-workspace row reverts to the implicit `workspace_user`
membership. Archived workspaces return 400.

[Parameters, response and examples](workspaces/service-accounts/remove.md)
