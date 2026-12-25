---
title: "Download Eligibility List (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/user_profiles/eligibility_lists/download
description: "GET /v1/user_profiles/eligibility_lists/{eligibility_list_id}/content"
updated: 2026-12-09
---

# Download Eligibility List (Beta)

**GET** `/v1/user_profiles/eligibility_lists/{eligibility_list_id}/content`

Download the file of one version of an eligibility list. Compare the copy's length and SHA-256 with the version's `file.size_bytes` and `file.sha256`, and download again if either differs. Only platforms that Anthropic has approved for this can call it.

## Path parameters

- `eligibility_list_id: string`

  The ID of the version whose file to download (`elst_...`).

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

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `eligibility_list_file_retired` (HTTP status 404)

  The version's file has been retired. List the versions again and download the newest.

- `eligibility_list_not_found` (HTTP status 404)

  No version of an eligibility list that the organization can read has this ID.

- `authorization_check_unavailable` (HTTP status 503)

  One of the organization's approvals from Anthropic could not be read right now, so nothing was done. Retry, after the `Retry-After` delay if the response gives one.

## Example

```bash
curl https://api.anthropic.com/v1/user_profiles/eligibility_lists/$ELIGIBILITY_LIST_ID/content \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: platform-efs-attestation-2026-11-05' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

## Example (Claude Platform on AWS)

```bash
curl https://aws-external-anthropic.$AWS_REGION.api.aws/v1/user_profiles/eligibility_lists/$ELIGIBILITY_LIST_ID/content \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: platform-efs-attestation-2026-11-05' \
    --aws-sigv4 "aws:amz:$AWS_REGION:aws-external-anthropic" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "anthropic-workspace-id: $ANTHROPIC_AWS_WORKSPACE_ID"
```

## Example (Google Cloud, Anthropic managed)

```bash
curl https://claude.googleapis.com/v1/projects/$ANTHROPIC_GOOGLE_CLOUD_PROJECT/locations/global/claudeOrganization/invoke/v1/user_profiles/eligibility_lists/$ELIGIBILITY_LIST_ID/content \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: platform-efs-attestation-2026-11-05' \
    -H "Authorization: Bearer $(gcloud auth application-default print-access-token)"
```
