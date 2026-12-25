---
title: "Delete External Storage (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/external_storage/delete
description: "DELETE /v1/organizations/external_storage/{external_storage_id}"
updated: 2026-12-10
---

# Delete External Storage (Beta)

**DELETE** `/v1/organizations/external_storage/{external_storage_id}`

Delete External Storage. Storage that is pending configuration, available, or active
but never attached is deleted at once, unless an Enterprise Frontier Safeguards workspace
policy lists it. Other storage gets a 400 that says what to do next. On `draining`
storage that 400 can mean this delete started a removal that can't be undone. To check,
get the storage: if `status.removal_started` is true, delete it again later to finish.

## Path parameters

- `external_storage_id: string`

  The External Storage ID, which starts with `estrg_`. Through Claude Platform on AWS, storage whose `provider_config.type` is `aws` has its bucket ARN as its ID instead: `arn:<partition>:s3:::<bucket_name>`, where `<partition>` is the partition of the bucket's region.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `efs-2026-10-01` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `BetaDeletedExternalStorage object`
  - `type: "external_storage_deleted"`

    default: external_storage_deleted

  - `external_storage_id: string`

    The External Storage ID, which starts with `estrg_`. Through Claude Platform on AWS, storage whose `provider_config.type` is `aws` has its bucket ARN as its ID instead: `arn:<partition>:s3:::<bucket_name>`, where `<partition>` is the partition of the bucket's region.

  - `id: string`

    **Deprecated**: Use `external_storage_id` instead; `id` always has the same value.

    The External Storage ID, which starts with `estrg_`. Through Claude Platform on AWS, storage whose `provider_config.type` is `aws` has its bucket ARN as its ID instead: `arn:<partition>:s3:::<bucket_name>`, where `<partition>` is the partition of the bucket's region.

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `external_storage_in_use` (HTTP status 400)

  The External Storage is `active` or `draining`, so this delete didn't erase it. The message says what to do next. On `draining` storage this delete may have started a removal that can't be undone: get the storage and read `status.removal_started`.

- `external_storage_in_workspace_policy` (HTTP status 400)

  The External Storage can't be deleted while an Enterprise Frontier Safeguards workspace policy lists it as allowed storage.

- `invalid_storage_arn` (HTTP status 400)

  On Claude Platform on AWS, the External Storage ID in the request is neither a bucket ARN nor an `estrg_` ID, or is the `estrg_` ID of AWS storage. Name AWS storage by its bucket ARN, `arn:<partition>:s3:::<bucket_name>`, which responses return as its `id`.

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/external_storage/$EXTERNAL_STORAGE_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: efs-2026-10-01' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "id": "estrg_01SDCCSbTxrXDpWc1phhtcfK",
  "external_storage_id": "estrg_01SDCCSbTxrXDpWc1phhtcfK",
  "type": "external_storage_deleted"
}
```

## Example (Claude Platform on AWS)

```bash
curl https://aws-external-anthropic.$AWS_REGION.api.aws/v1/organizations/external_storage/$EXTERNAL_STORAGE_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: efs-2026-10-01' \
    --aws-sigv4 "aws:amz:$AWS_REGION:aws-external-anthropic" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "anthropic-workspace-id: $ANTHROPIC_AWS_WORKSPACE_ID"
```
