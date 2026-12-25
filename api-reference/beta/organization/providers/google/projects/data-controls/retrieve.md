---
title: "Get Google-Managed Project Data Controls (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/providers/google/projects/data_controls/retrieve
description: "GET /v1/organizations/providers/google/projects/{project_number}/data_controls"
updated: 2026-12-01
---

# Get Google-Managed Project Data Controls (Beta)

**GET** `/v1/organizations/providers/google/projects/{project_number}/data_controls`

Get a Google Cloud project's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

Your organization must have proved that it owns the project.

## Path parameters

- `project_number: string`

  The Google Cloud project's number, such as `123456789012`, not its project ID.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../../versioning.md).

- `"anthropic-beta": array of AnthropicBeta`

  This endpoint is in beta: requests must send `google-managed-data-controls-2026-09-01` in this header.

  All values: [Anthropic Beta](../../../../../../beta.md#anthropic-beta)

## Returns

- `BetaGoogleManagedProjectDataControls object`

  A Google Cloud project's encryption key and storage bucket settings for Claude on Google Cloud's Agent Platform. Your organization has one of these objects for each Google Cloud project that it has proved it owns. You can read and update it, but not create or delete it. Keys and buckets are set for each region. A request's region depends on the Google endpoint it is sent to: `us` is the US multi-region endpoint and the regional endpoint of every location whose name starts with `us-`, `eu` is the EU multi-region endpoint and the regional endpoint of every location whose name starts with `europe-`, `sg` is the `asia-southeast1` regional endpoint, and `global` is the global endpoint, wherever Google serves the request. Anthropic may add regions.

  - `type: "google_managed_project_data_controls"`

    Object type. Always `google_managed_project_data_controls`.

    default: google_managed_project_data_controls

  - `cmek: BetaGoogleManagedProjectCMEKControl`

    The customer-managed encryption key control: the key in your Google Cloud KMS that is set for each region. It covers the project's requests that name no user profile, or a user profile that has no key of its own for the project.

    - `BetaGoogleManagedProjectCMEKDisabled object`

      The control is off and has no keys.

      - `type: "disabled"`

        default: disabled

      - `retired_keys: array of BetaGoogleManagedProjectRetiredKey`

        Keys that a region has retired, earliest `expires_at` first.

        - `expires_at: string`

          When this entry is removed, in RFC 3339 format.

          format: date-time

        - `external_key_id: string`

          The ID of the retired External Key (`ekey_...`).

        - `region: string`

          The code of the region that retired the key.

    - `BetaGoogleManagedProjectCMEKEnabled object`

      The control is on and has a key for at least one region.

      - `type: "enabled"`

        default: enabled

      - `external_key_ids: map[string]`

        The ID of the External Key configured for each region (`ekey_...`), keyed by region code. A region with no key is left out.

      - `retired_keys: array of BetaGoogleManagedProjectRetiredKey`

        Keys that a region has retired, earliest `expires_at` first.

        - `expires_at: string`

          When this entry is removed, in RFC 3339 format.

          format: date-time

        - `external_key_id: string`

          The ID of the retired External Key (`ekey_...`).

        - `region: string`

          The code of the region that retired the key.

      - `status: map[BetaGoogleManagedProjectCMEKRegionStatus]`

        Each region's status for the control, keyed by region code. A region that your organization is not offered may have no entry, and Anthropic may add regions.

        - `BetaGoogleManagedProjectCMEKRegionNotConfigured object`

          No key is set for this region.

          - `type: "not_configured"`

            default: not_configured

          - `effective_external_key_id: string or null`

            The ID of the External Key that the region applies now (`ekey_...`). While a replacement key is `pending` or `failed`, this is the previous key. `null` when the region applies no key.

        - `BetaGoogleManagedProjectCMEKRegionPending object`

          The region is validating the configured key, or the key has passed validation and the region has not started to apply it.

          - `type: "pending"`

            default: pending

          - `effective_external_key_id: string or null`

            The ID of the External Key that the region applies now (`ekey_...`). While a replacement key is `pending` or `failed`, this is the previous key. `null` when the region applies no key.

          - `error: string or null`

            Why the latest validation attempt failed. `null` when no attempt has failed.

        - `BetaGoogleManagedProjectCMEKRegionActive object`

          The configured key passed validation, and the region applies it.

          - `type: "active"`

            default: active

          - `effective_external_key_id: string or null`

            The ID of the External Key that the region applies now (`ekey_...`). While a replacement key is `pending` or `failed`, this is the previous key. `null` when the region applies no key.

          - `error: string or null`

            Why Google Cloud KMS refused the region's latest use of the key. `null` when the region has no refusal to report. A `null` does not mean that the key works.

          - `last_checked_at: string or null`

            When the region last got a successful answer from Google Cloud KMS for the key, in RFC 3339 format. `null` when it has none to report.

            format: date-time

          - `validated_at: string`

            When the status last became `active`, in RFC 3339 format.

            format: date-time

        - `BetaGoogleManagedProjectCMEKRegionFailed object`

          The region stopped retrying validation before the configured key passed. To restart validation, send the region a key again. It can be the same key.

          - `type: "failed"`

            default: failed

          - `effective_external_key_id: string or null`

            The ID of the External Key that the region applies now (`ekey_...`). While a replacement key is `pending` or `failed`, this is the previous key. `null` when the region applies no key.

          - `error: string`

            Why the region cannot use the configured key.

        - `BetaGoogleManagedProjectCMEKRegionSuspended object`

          Anthropic has withdrawn or paused its approval of customer-managed keys for this project, so the region does not apply the control.

          - `type: "suspended"`

            default: suspended

          - `effective_external_key_id: string or null`

            The ID of the External Key that the region applies now (`ekey_...`). While a replacement key is `pending` or `failed`, this is the previous key. `null` when the region applies no key.

  - `project_number: string`

    The number of the Google Cloud project that these controls belong to, in decimal.

  - `storage: BetaGoogleManagedProjectStorageControl`

    The customer-owned storage control: your Cloud Storage bucket that is set for each region. It covers the project's requests that name no user profile, or a user profile that has no bucket of its own for the project.

    - `BetaGoogleManagedProjectStorageDisabled object`

      The control is off and has no buckets.

      - `type: "disabled"`

        default: disabled

      - `retired_buckets: array of BetaGoogleManagedProjectRetiredBucket`

        Buckets that a region has retired, earliest `expires_at` first.

        - `bucket_name: string`

          The bucket's Cloud Storage name.

        - `expires_at: string`

          When this entry is removed, in RFC 3339 format.

          format: date-time

        - `project_number: string`

          The number of the Google Cloud project that holds the bucket, in decimal.

        - `region: string`

          The code of the region that retired the bucket.

    - `BetaGoogleManagedProjectStorageEnabled object`

      The control is on and has a bucket for at least one region.

      - `type: "enabled"`

        default: enabled

      - `buckets: map[BetaGoogleManagedProjectStorageBucket]`

        The bucket configured for each region, keyed by region code. A region with no bucket is left out.

        - `bucket_name: string`

          The bucket's Cloud Storage name.

        - `kms_key_name: string or null`

          The resource name of the Cloud KMS key that the bucket encrypts objects under by default. `null` until the region has confirmed the bucket, and when the bucket has no default key.

        - `location: string or null`

          The bucket's location, as Cloud Storage reports it. `null` until the region has confirmed the bucket.

        - `project_id: string or null`

          The ID of the project that holds the bucket. `null` until the region has confirmed the bucket.

        - `project_number: string`

          The number of the Google Cloud project that holds the bucket, in decimal.

      - `retired_buckets: array of BetaGoogleManagedProjectRetiredBucket`

        Buckets that a region has retired, earliest `expires_at` first.

        - `bucket_name: string`

          The bucket's Cloud Storage name.

        - `expires_at: string`

          When this entry is removed, in RFC 3339 format.

          format: date-time

        - `project_number: string`

          The number of the Google Cloud project that holds the bucket, in decimal.

        - `region: string`

          The code of the region that retired the bucket.

      - `status: map[BetaGoogleManagedProjectStorageRegionStatus]`

        Each region's status for the control, keyed by region code. A region that your organization is not offered may have no entry, and Anthropic may add regions.

        - `BetaGoogleManagedProjectStorageRegionNotConfigured object`

          No bucket is set for this region.

          - `type: "not_configured"`

            default: not_configured

          - `effective_bucket: BetaGoogleManagedProjectEffectiveBucket or null`

            The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

            - `bucket_name: string`

              The bucket's Cloud Storage name.

            - `project_number: string`

              The number of the Google Cloud project that holds the bucket, in decimal.

        - `BetaGoogleManagedProjectStorageRegionPending object`

          The region is verifying the configured bucket.

          - `type: "pending"`

            default: pending

          - `effective_bucket: BetaGoogleManagedProjectEffectiveBucket or null`

            The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

          - `failed_checks: array of BetaGoogleManagedProjectStorageFailedCheck`

            The checks that the latest reported verification attempt failed. Empty when none has failed.

            - `check: "bucket_settings" or "deletion_policy" or "encryption" or 8 more`

              Which check failed, such as `label_mismatch` or `grant_mismatch`. Anthropic may add values.

              - `"bucket_settings"`
              - `"deletion_policy"`
              - `"encryption"`
              - `"grant_mismatch"`
              - `"kms_key_refused"`
              - `"label_mismatch"`
              - `"lifecycle_rules"`
              - `"location_mismatch"`
              - `"probe_failed"`
              - `"project_not_verified"`
              - `"versioning"`
            - `message: string`

              What failed and, where you can fix it, what to change.

            - `role: "ingest" or "maintenance" or "media_erasure" or 2 more or null`

              On a check about one of the accounts that Anthropic uses to reach the bucket, that account's kind of access, such as `ingest`. `null` on any other check. Anthropic may add values.

              - `"ingest"`
              - `"maintenance"`
              - `"media_erasure"`
              - `"read"`
              - `"verify"`
        - `BetaGoogleManagedProjectStorageRegionActive object`

          The configured bucket passed verification, and the region applies it.

          - `type: "active"`

            default: active

          - `effective_bucket: BetaGoogleManagedProjectEffectiveBucket or null`

            The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

          - `failed_checks: array of BetaGoogleManagedProjectStorageFailedCheck`

            The checks that the latest reported daily verification failed. Empty when it passed.

            - `check: "bucket_settings" or "deletion_policy" or "encryption" or 8 more`

              Which check failed, such as `label_mismatch` or `grant_mismatch`. Anthropic may add values.

            - `message: string`

              What failed and, where you can fix it, what to change.

            - `role: "ingest" or "maintenance" or "media_erasure" or 2 more or null`

              On a check about one of the accounts that Anthropic uses to reach the bucket, that account's kind of access, such as `ingest`. `null` on any other check. Anthropic may add values.

          - `validated_at: string`

            When the status last became `active`, in RFC 3339 format.

            format: date-time

        - `BetaGoogleManagedProjectStorageRegionFailed object`

          The region stopped retrying verification before the configured bucket passed. To restart verification, send the region a bucket again. It can be the same bucket.

          - `type: "failed"`

            default: failed

          - `effective_bucket: BetaGoogleManagedProjectEffectiveBucket or null`

            The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

          - `failed_checks: array of BetaGoogleManagedProjectStorageFailedCheck`

            The checks that the last reported verification attempt failed.

            - `check: "bucket_settings" or "deletion_policy" or "encryption" or 8 more`

              Which check failed, such as `label_mismatch` or `grant_mismatch`. Anthropic may add values.

            - `message: string`

              What failed and, where you can fix it, what to change.

            - `role: "ingest" or "maintenance" or "media_erasure" or 2 more or null`

              On a check about one of the accounts that Anthropic uses to reach the bucket, that account's kind of access, such as `ingest`. `null` on any other check. Anthropic may add values.

        - `BetaGoogleManagedProjectStorageRegionSuspended object`

          Anthropic has withdrawn or paused its approval of customer-owned storage for this project, so the region does not apply the control.

          - `type: "suspended"`

            default: suspended

          - `effective_bucket: BetaGoogleManagedProjectEffectiveBucket or null`

            The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

  - `updated_at: string`

    When an update last changed a control, or a region's status last changed, in RFC 3339 format. A region that starts or stops reading `suspended`, a change to `last_checked_at` alone, and the removal of a retired entry do not count.

    format: date-time

## Example

```bash
curl https://api.anthropic.com/v1/organizations/providers/google/projects/$PROJECT_NUMBER/data_controls \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: google-managed-data-controls-2026-09-01' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "cmek": {
    "retired_keys": [
      {
        "expires_at": "2019-12-27T18:11:19.117Z",
        "external_key_id": "ekey_01SDCCSbTxrXDpWc1phhtcfK",
        "region": "us"
      }
    ],
    "type": "disabled"
  },
  "project_number": "123456789012",
  "storage": {
    "retired_buckets": [
      {
        "bucket_name": "bucket_name",
        "expires_at": "2019-12-27T18:11:19.117Z",
        "project_number": "project_number",
        "region": "us"
      }
    ],
    "type": "disabled"
  },
  "type": "google_managed_project_data_controls",
  "updated_at": "2019-12-27T18:11:19.117Z"
}
```
