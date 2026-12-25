---
title: "Get Eligibility List (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/user_profiles/eligibility_lists/retrieve
description: "GET /v1/user_profiles/eligibility_lists/{eligibility_list_id}"
updated: 2026-12-09
---

# Get Eligibility List (Beta)

**GET** `/v1/user_profiles/eligibility_lists/{eligibility_list_id}`

Read one version of an eligibility list. Only platforms that Anthropic has approved for this can call it.

## Path parameters

- `eligibility_list_id: string`

  The ID of the version to read (`elst_...`).

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `platform-efs-attestation-2026-11-05` in this header.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

- `"anthropic-workspace-id": optional string`

  Optional header to select the Workspace for this request. The value is a Workspace ID (for example, `wrkspc_011CZkZaBF1tNoB5wlCeusgy`).

  Only needed for credentials that can act on more than one Workspace. A credential that belongs to a specific Workspace may omit it; if sent, it must match that Workspace.

## Returns

- `BetaEligibilityList object`

  One version of an eligibility list: the organizations that Anthropic has determined meet the definition in one of its policies. Each version is complete, is one file, and never changes.

  - `type: "eligibility_list"`

    Object type. Always `eligibility_list`.

  - `id: string`

    Unique identifier for this version, prefixed `elst_`. Each version of a list has a new one.

  - `created_at: string`

    When Anthropic published this version, in RFC 3339 format.

    format: date-time

  - `file: BetaEligibilityListFile`

    The length and hash of this version's file, for checking a downloaded copy.

    - `sha256: string`

      The SHA-256 of the file's bytes, as 64 lowercase hexadecimal characters.

    - `size_bytes: number`

      The file's length in bytes.

      format: int32

  - `policy: string`

    The policy attestation key that names this version's list.

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `eligibility_list_not_found` (HTTP status 404)

  No version of an eligibility list that the organization can read has this ID.

- `authorization_check_unavailable` (HTTP status 503)

  One of the organization's approvals from Anthropic could not be read right now, so nothing was done. Retry, after the `Retry-After` delay if the response gives one.

## Example

```bash
curl https://api.anthropic.com/v1/user_profiles/eligibility_lists/$ELIGIBILITY_LIST_ID \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: platform-efs-attestation-2026-11-05' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "id": "elst_011CZkZEw1jJdr7oATSiWoB2",
  "created_at": "2026-11-20T17:00:00Z",
  "file": {
    "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
    "size_bytes": 5641440
  },
  "policy": "efs_edc_20261119",
  "type": "eligibility_list"
}
```

## Example (Claude Platform on AWS)

```bash
curl https://aws-external-anthropic.$AWS_REGION.api.aws/v1/user_profiles/eligibility_lists/$ELIGIBILITY_LIST_ID \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: platform-efs-attestation-2026-11-05' \
    --aws-sigv4 "aws:amz:$AWS_REGION:aws-external-anthropic" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "anthropic-workspace-id: $ANTHROPIC_AWS_WORKSPACE_ID"
```

## Example (Google Cloud, Anthropic managed)

```bash
curl https://claude.googleapis.com/v1/projects/$ANTHROPIC_GOOGLE_CLOUD_PROJECT/locations/global/claudeOrganization/invoke/v1/user_profiles/eligibility_lists/$ELIGIBILITY_LIST_ID \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: platform-efs-attestation-2026-11-05' \
    -H "Authorization: Bearer $(gcloud auth application-default print-access-token)"
```
