---
title: "External Keys"
source_url: https://platform.claude.com/docs/en/api/organization/external_keys
description: "Create External Key, Delete External Key, List External Keys, Get External Key, Update External Key, Validate External Key"
updated: 2026-12-11
---

# External Keys

## Create External Key

**POST** `/v1/organizations/external_keys`

Create an external key config owned by the caller's organization.

[Parameters, response and examples](external-keys/create.md)

## List External Keys

**GET** `/v1/organizations/external_keys`

List external key configs in the caller's organization.

Results are ordered by creation time (newest first). Use the
`next_page` cursor from the response to fetch subsequent pages.

[Parameters, response and examples](external-keys/list.md)

## Get External Key

**GET** `/v1/organizations/external_keys/{external_key_id}`

Retrieve a single external key config in the caller's organization by ID.

[Parameters, response and examples](external-keys/retrieve.md)

## Update External Key

**POST** `/v1/organizations/external_keys/{external_key_id}`

Partially update an external key config. Omitted fields are left unchanged.

`display_name` is always editable. `geo` and `provider_config` cannot
be changed once any workspace references this config, and a Google Cloud
key's provider and `key_name` cannot be changed at all.

[Parameters, response and examples](external-keys/update.md)

## Delete External Key

**DELETE** `/v1/organizations/external_keys/{external_key_id}`

Delete an external key config.

The request is rejected if any workspace still references this config.

[Parameters, response and examples](external-keys/delete.md)

## Validate External Key

**POST** `/v1/organizations/external_keys/{external_key_id}/validate`

Validate an external key config against the customer's KMS.

Anthropic performs an encrypt/decrypt roundtrip against the configured
KMS key and waits up to 30 seconds for the result. The response status is
`success` if the roundtrip succeeded, or `failure` with an error
message if it failed or timed out.

[Parameters, response and examples](external-keys/validate.md)

## Domain types

### AWS External Key Config

- `AWSExternalKeyConfig object`
  - `type: "aws"`
  - `kms_arn: string`

    Full ARN of the AWS KMS key. On Claude Platform on AWS, alias ARNs are rejected, and your organization's own key must be a single-Region key.

    maxLength: 2048

  - `region: optional string or null`

    AWS region. Derived from `kms_arn` if omitted.

  - `role_arn: optional string or null`

    **Deprecated**: Leave this field out.

    IAM role ARN. This field is ignored.

### Azure External Key Config

- `AzureExternalKeyConfig object`
  - `type: "azure"`
  - `key_name: string`

    Name of the key within the vault.

  - `tenant_id: string`

    Azure AD tenant ID.

  - `vault_uri: string`

    Key Vault data-plane URI — `https://{vault-name}.vault.azure.net` or `https://{hsm-name}.managedhsm.azure.net`.

  - `client_id: optional string or null`

    Azure AD application (client) ID. Omit to use Anthropic's multitenant app. Provide only if using a single-tenant app registration in the customer's directory.

### Azure External Key Config Param

- `AzureExternalKeyConfigParam object`

  Azure Key Vault provider configuration.

  - `type: "azure"`
  - `key_name: string`

    Name of the key within the vault.

  - `tenant_id: string`

    Azure AD tenant ID.

  - `vault_uri: string`

    Key Vault data-plane URI — `https://{vault-name}.vault.azure.net` or `https://{hsm-name}.managedhsm.azure.net`.

  - `client_id: optional string or null`

    Azure AD application (client) ID. Omit to use Anthropic's multitenant app. Provide only if using a single-tenant app registration in the customer's directory.

### External Key

- `ExternalKey object`

  CMEK external key config belonging to the caller's organization.

  Configs are organization-scoped. Workspaces attach to a config; once any
  workspace references it, the provider fields become effectively immutable
  (existing encrypted data needs the config for decrypt).

  - `type: "external_key"`

    default: external_key

  - `id: string`

    Identifier of the external key config: a tagged ID prefixed `ekey_`, or, on Claude Platform on AWS, an AWS KMS key's ARN.

  - `attachment: ExternalKeyAttachedAttachment or ExternalKeyUnattachedAttachment`

    Whether any workspace uses this config to encrypt its data — counting live and archived workspaces (an archived workspace's data remains encrypted under the config), excluding deleted ones. Only an attached config is used by the encryption path; an `unattached` config is inert and can be deleted.

    - `ExternalKeyAttachedAttachment object`
      - `type: "attached"`

        default: attached

    - `ExternalKeyUnattachedAttachment object`
      - `type: "unattached"`

        default: unattached

  - `created_at: string`

    format: date-time

  - `display_name: string or null`

    Human-friendly display name. Null if none was set.

  - `geo: string`

    Data residency geo. Selects the region this key is used in.

  - `provider_config: AWSExternalKeyConfig or GCPExternalKeyConfig or AzureExternalKeyConfig`

    KMS provider identity and auth coordinates.

    - `AWSExternalKeyConfig object`, described above
    - `GCPExternalKeyConfig object`
      - `type: "gcp"`
      - `key_name: string`

        Full resource name of the Cloud KMS key.

    - `AzureExternalKeyConfig object`, described above
  - `updated_at: string`

    format: date-time

  - `user_profile_id: string or null`

    ID of the user profile the key is bound to, or null if the key is not bound to one. A key bound to a user profile can only be attached to a Workspace that has the same user profile. A key that isn't bound can only be attached to a Workspace that has no user profile.

### External Key Attached Attachment

- `ExternalKeyAttachedAttachment object`
  - `type: "attached"`

    default: attached

### External Key Changed Error Details

- `ExternalKeyChangedErrorDetails object`
  - `error_code: "external_key_changed"`

### External Key In Workspace Policy Error Details

- `ExternalKeyInWorkspacePolicyErrorDetails object`
  - `error_code: "external_key_in_workspace_policy"`

### External Key Unattached Attachment

- `ExternalKeyUnattachedAttachment object`
  - `type: "unattached"`

    default: unattached

### External Key Validation Failed Error Details

- `ExternalKeyValidationFailedErrorDetails object`
  - `error_code: "external_key_validation_failed"`

### External Key Validation Timed Out Error Details

- `ExternalKeyValidationTimedOutErrorDetails object`
  - `error_code: "external_key_validation_timed_out"`

### GCP External Key Config

- `GCPExternalKeyConfig object`
  - `type: "gcp"`
  - `key_name: string`

    Full resource name of the Cloud KMS key.

### External Key Delete Response

- `ExternalKeyDeleteResponse object`

  Fields: see [Delete External Key](external-keys/delete.md).

### External Key Validate Response

- `ExternalKeyValidateResponse object`

  Result of a validation roundtrip against the customer's KMS.

  HTTP 200 for both outcomes — the operation completed; `status` says
  whether the key works.

  Fields: see [Validate External Key](external-keys/validate.md).

## Errors

### external_key_in_workspace_policy

HTTP status 400

- `error_code: "external_key_in_workspace_policy"`

  The External Key can't be deleted or reconfigured while the organization's Workspace Policy lists it as an allowed key.

  - `details: ExternalKeyInWorkspacePolicyErrorDetails`
    - `error_code: "external_key_in_workspace_policy"`

### external_key_validation_failed

HTTP status 400

- `error_code: "external_key_validation_failed"`

  The External Key failed Anthropic's validation, so the request was refused. The message gives the reason, if there is one.

  - `details: ExternalKeyValidationFailedErrorDetails`
    - `error_code: "external_key_validation_failed"`

### external_key_validation_timed_out

HTTP status 400

- `error_code: "external_key_validation_timed_out"`

  Anthropic's validation of the External Key did not finish in time, so the request was refused. Wait a moment, then send the request again.

  - `details: ExternalKeyValidationTimedOutErrorDetails`
    - `error_code: "external_key_validation_timed_out"`

### external_key_changed

HTTP status 409

- `error_code: "external_key_changed"`

  The external key changed while the request was validating it. Send the request again.

  - `details: ExternalKeyChangedErrorDetails`
    - `error_code: "external_key_changed"`
