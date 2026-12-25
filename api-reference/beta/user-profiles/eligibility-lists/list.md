---
title: "List Eligibility Lists (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/user_profiles/eligibility_lists/list
description: "GET /v1/user_profiles/eligibility_lists"
updated: 2026-12-09
---

# List Eligibility Lists (Beta)

**GET** `/v1/user_profiles/eligibility_lists`

List the versions of the eligibility list that `policy` names, newest first. To learn whether the newest version has changed from the one you hold, send `limit=1` and compare the `id`. Only platforms that Anthropic has approved for this can call it.

## Query parameters

- `policy: string`

  The policy attestation key that names the list. A value that names no list returns no versions.

- `limit: optional number`

  The maximum number of versions to return, from 1 to 1000. Defaults to 20.

  format: int32

- `page: optional string`

  The cursor for the page to return, taken from `next_page` in a previous response.

  Leave it out to get the first page.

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

- `data: array of BetaEligibilityList`

  Versions on this page.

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

- `next_page: string or null`

  Cursor for the next page, or `null` when there are no more results.

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `authorization_check_unavailable` (HTTP status 503)

  One of the organization's approvals from Anthropic could not be read right now, so nothing was done. Retry, after the `Retry-After` delay if the response gives one.

## Example

```bash
curl -G https://api.anthropic.com/v1/user_profiles/eligibility_lists \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: platform-efs-attestation-2026-11-05' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d 'policy=policy'
```

### Response (200)

```json
{
  "data": [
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
  ],
  "next_page": "next_page"
}
```

## Example (Claude Platform on AWS)

```bash
curl -G https://aws-external-anthropic.$AWS_REGION.api.aws/v1/user_profiles/eligibility_lists \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: platform-efs-attestation-2026-11-05' \
    --aws-sigv4 "aws:amz:$AWS_REGION:aws-external-anthropic" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "anthropic-workspace-id: $ANTHROPIC_AWS_WORKSPACE_ID" \
    -d 'policy=policy'
```

## Example (Google Cloud, Anthropic managed)

```bash
curl -G https://claude.googleapis.com/v1/projects/$ANTHROPIC_GOOGLE_CLOUD_PROJECT/locations/global/claudeOrganization/invoke/v1/user_profiles/eligibility_lists \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: platform-efs-attestation-2026-11-05' \
    -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
    -d 'policy=policy'
```
