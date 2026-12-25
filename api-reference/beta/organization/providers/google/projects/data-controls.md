---
title: "Data Controls (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/providers/google/projects/data_controls
description: "Get Google-Managed Project Data Controls, Update Google-Managed Project Data Controls"
updated: 2026-12-01
---

# Data Controls (Beta)

## Get Google-Managed Project Data Controls

**GET** `/v1/organizations/providers/google/projects/{project_number}/data_controls`

Get a Google Cloud project's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

Your organization must have proved that it owns the project.

[Parameters, response and examples](data-controls/retrieve.md)

## Update Google-Managed Project Data Controls

**POST** `/v1/organizations/providers/google/projects/{project_number}/data_controls`

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

Your organization must have proved that it owns the project. Only one organization at a time can have controls turned on for a project.

**Requires a credential that identifies a user or a service account**: an OAuth access token with the `org:admin` scope, or an organization-scoped API key that belongs to a user or service account whose organization role can update these controls. The `admin`, `owner` and `primary_owner` roles can. An Admin API key gets a `403` error.

[Parameters, response and examples](data-controls/update.md)

## Domain types

### Beta Google Managed Project Bucket Reference

- `BetaGoogleManagedProjectBucketReference object`

  A Cloud Storage bucket, named by the project that holds it and by its own name.

  - `bucket_name: string`

    The bucket's Cloud Storage name.

  - `project_number: string`

    The number of the Google Cloud project that holds the bucket, in decimal.

### Beta Google Managed Project CMEK Control

- `BetaGoogleManagedProjectCMEKControl = BetaGoogleManagedProjectCMEKDisabled or BetaGoogleManagedProjectCMEKEnabled`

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

### Beta Google Managed Project CMEK Control Params

- `BetaGoogleManagedProjectCMEKControlParams = BetaGoogleManagedProjectCMEKDisabledParams or BetaGoogleManagedProjectCMEKEnabledParams`

  The customer-managed encryption key control. Leave it out to keep the control as it is. Send `cmek`, `storage`, or both.

  - `BetaGoogleManagedProjectCMEKDisabledParams object`

    Turns the control off and removes every region's key.

    - `type: "disabled"`
  - `BetaGoogleManagedProjectCMEKEnabledParams object`

    Turns the control on, or changes its keys while it is on.

    - `type: "enabled"`
    - `external_key_ids: optional map[string]`

      The External Key to use in each region, keyed by region code, such as `us` or `eu`. An External Key ID (`ekey_...`) sets that region's key, `null` removes it, and a region you leave out keeps its key. While the control is on, at least one region must have a key.

### Beta Google Managed Project CMEK Disabled

- `BetaGoogleManagedProjectCMEKDisabled object`, described above

### Beta Google Managed Project CMEK Disabled Params

- `BetaGoogleManagedProjectCMEKDisabledParams object`

  Turns the control off and removes every region's key.

  - `type: "disabled"`

### Beta Google Managed Project CMEK Enabled

- `BetaGoogleManagedProjectCMEKEnabled object`, described above

### Beta Google Managed Project CMEK Enabled Params

- `BetaGoogleManagedProjectCMEKEnabledParams object`

  Turns the control on, or changes its keys while it is on.

  - `type: "enabled"`
  - `external_key_ids: optional map[string]`

    The External Key to use in each region, keyed by region code, such as `us` or `eu`. An External Key ID (`ekey_...`) sets that region's key, `null` removes it, and a region you leave out keeps its key. While the control is on, at least one region must have a key.

### Beta Google Managed Project CMEK Region Active

- `BetaGoogleManagedProjectCMEKRegionActive object`, described above

### Beta Google Managed Project CMEK Region Failed

- `BetaGoogleManagedProjectCMEKRegionFailed object`, described above

### Beta Google Managed Project CMEK Region Not Configured

- `BetaGoogleManagedProjectCMEKRegionNotConfigured object`, described above

### Beta Google Managed Project CMEK Region Pending

- `BetaGoogleManagedProjectCMEKRegionPending object`, described above

### Beta Google Managed Project CMEK Region Status

- `BetaGoogleManagedProjectCMEKRegionStatus = BetaGoogleManagedProjectCMEKRegionNotConfigured or BetaGoogleManagedProjectCMEKRegionPending or BetaGoogleManagedProjectCMEKRegionActive or 2 more`
  - `BetaGoogleManagedProjectCMEKRegionNotConfigured object`, described above
  - `BetaGoogleManagedProjectCMEKRegionPending object`, described above
  - `BetaGoogleManagedProjectCMEKRegionActive object`, described above
  - `BetaGoogleManagedProjectCMEKRegionFailed object`, described above
  - `BetaGoogleManagedProjectCMEKRegionSuspended object`, described above

### Beta Google Managed Project CMEK Region Suspended

- `BetaGoogleManagedProjectCMEKRegionSuspended object`, described above

### Beta Google Managed Project Data Controls

- `BetaGoogleManagedProjectDataControls object`

  A Google Cloud project's encryption key and storage bucket settings for Claude on Google Cloud's Agent Platform. Your organization has one of these objects for each Google Cloud project that it has proved it owns. You can read and update it, but not create or delete it. Keys and buckets are set for each region. A request's region depends on the Google endpoint it is sent to: `us` is the US multi-region endpoint and the regional endpoint of every location whose name starts with `us-`, `eu` is the EU multi-region endpoint and the regional endpoint of every location whose name starts with `europe-`, `sg` is the `asia-southeast1` regional endpoint, and `global` is the global endpoint, wherever Google serves the request. Anthropic may add regions.

  - `type: "google_managed_project_data_controls"`

    Object type. Always `google_managed_project_data_controls`.

    default: google_managed_project_data_controls

  - `cmek: BetaGoogleManagedProjectCMEKControl`

    The customer-managed encryption key control: the key in your Google Cloud KMS that is set for each region. It covers the project's requests that name no user profile, or a user profile that has no key of its own for the project.

    - `BetaGoogleManagedProjectCMEKDisabled object`, described above
    - `BetaGoogleManagedProjectCMEKEnabled object`, described above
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

### Beta Google Managed Project Effective Bucket

- `BetaGoogleManagedProjectEffectiveBucket object`

  A Cloud Storage bucket, named by the project that holds it and by its own name.

  - `bucket_name: string`

    The bucket's Cloud Storage name.

  - `project_number: string`

    The number of the Google Cloud project that holds the bucket, in decimal.

### Beta Google Managed Project Retired Bucket

- `BetaGoogleManagedProjectRetiredBucket object`

  A bucket that a region has retired. Until `expires_at`, keep the bucket and Anthropic's access to it as they were when the bucket passed verification.

  - `bucket_name: string`

    The bucket's Cloud Storage name.

  - `expires_at: string`

    When this entry is removed, in RFC 3339 format.

    format: date-time

  - `project_number: string`

    The number of the Google Cloud project that holds the bucket, in decimal.

  - `region: string`

    The code of the region that retired the bucket.

### Beta Google Managed Project Retired Key

- `BetaGoogleManagedProjectRetiredKey object`

  A key that a region has retired. Keep the key usable until `expires_at`.

  - `expires_at: string`

    When this entry is removed, in RFC 3339 format.

    format: date-time

  - `external_key_id: string`

    The ID of the retired External Key (`ekey_...`).

  - `region: string`

    The code of the region that retired the key.

### Beta Google Managed Project Storage Bucket

- `BetaGoogleManagedProjectStorageBucket object`

  The bucket configured for a region.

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

### Beta Google Managed Project Storage Control

- `BetaGoogleManagedProjectStorageControl = BetaGoogleManagedProjectStorageDisabled or BetaGoogleManagedProjectStorageEnabled`

  The customer-owned storage control: your Cloud Storage bucket that is set for each region. It covers the project's requests that name no user profile, or a user profile that has no bucket of its own for the project.

  - `BetaGoogleManagedProjectStorageDisabled object`, described above
  - `BetaGoogleManagedProjectStorageEnabled object`, described above

### Beta Google Managed Project Storage Control Params

- `BetaGoogleManagedProjectStorageControlParams = BetaGoogleManagedProjectStorageDisabledParams or BetaGoogleManagedProjectStorageEnabledParams`

  The customer-owned storage control. Leave it out to keep the control as it is. Send `cmek`, `storage`, or both.

  - `BetaGoogleManagedProjectStorageDisabledParams object`

    Turns the control off and removes every region's bucket.

    - `type: "disabled"`
  - `BetaGoogleManagedProjectStorageEnabledParams object`

    Turns the control on, or changes its buckets while it is on.

    - `type: "enabled"`
    - `buckets: optional map[BetaGoogleManagedProjectBucketReference]`

      The bucket to use in each region, keyed by region code, such as `us` or `eu`. An object with `project_number` and `bucket_name` sets that region's bucket, `null` removes it, and a region you leave out keeps its bucket. A bucket can serve only one region. While the control is on, at least one region must have a bucket.

      - `bucket_name: string`

        The bucket's Cloud Storage name.

      - `project_number: string`

        The number of the Google Cloud project that holds the bucket, in decimal.

### Beta Google Managed Project Storage Disabled

- `BetaGoogleManagedProjectStorageDisabled object`, described above

### Beta Google Managed Project Storage Disabled Params

- `BetaGoogleManagedProjectStorageDisabledParams object`

  Turns the control off and removes every region's bucket.

  - `type: "disabled"`

### Beta Google Managed Project Storage Enabled

- `BetaGoogleManagedProjectStorageEnabled object`, described above

### Beta Google Managed Project Storage Enabled Params

- `BetaGoogleManagedProjectStorageEnabledParams object`, described above

### Beta Google Managed Project Storage Failed Check

- `BetaGoogleManagedProjectStorageFailedCheck object`

  One check that a verification attempt failed.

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

### Beta Google Managed Project Storage Region Active

- `BetaGoogleManagedProjectStorageRegionActive object`

  The configured bucket passed verification, and the region applies it.

  - `type: "active"`

    default: active

  - `effective_bucket: BetaGoogleManagedProjectEffectiveBucket or null`

    The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

    - `bucket_name: string`

      The bucket's Cloud Storage name.

    - `project_number: string`

      The number of the Google Cloud project that holds the bucket, in decimal.

  - `failed_checks: array of BetaGoogleManagedProjectStorageFailedCheck`

    The checks that the latest reported daily verification failed. Empty when it passed.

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
  - `validated_at: string`

    When the status last became `active`, in RFC 3339 format.

    format: date-time

### Beta Google Managed Project Storage Region Failed

- `BetaGoogleManagedProjectStorageRegionFailed object`

  The region stopped retrying verification before the configured bucket passed. To restart verification, send the region a bucket again. It can be the same bucket.

  - `type: "failed"`

    default: failed

  - `effective_bucket: BetaGoogleManagedProjectEffectiveBucket or null`

    The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

    - `bucket_name: string`

      The bucket's Cloud Storage name.

    - `project_number: string`

      The number of the Google Cloud project that holds the bucket, in decimal.

  - `failed_checks: array of BetaGoogleManagedProjectStorageFailedCheck`

    The checks that the last reported verification attempt failed.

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

### Beta Google Managed Project Storage Region Not Configured

- `BetaGoogleManagedProjectStorageRegionNotConfigured object`, described above

### Beta Google Managed Project Storage Region Pending

- `BetaGoogleManagedProjectStorageRegionPending object`

  The region is verifying the configured bucket.

  - `type: "pending"`

    default: pending

  - `effective_bucket: BetaGoogleManagedProjectEffectiveBucket or null`

    The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

    - `bucket_name: string`

      The bucket's Cloud Storage name.

    - `project_number: string`

      The number of the Google Cloud project that holds the bucket, in decimal.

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

### Beta Google Managed Project Storage Region Status

- `BetaGoogleManagedProjectStorageRegionStatus = BetaGoogleManagedProjectStorageRegionNotConfigured or BetaGoogleManagedProjectStorageRegionPending or BetaGoogleManagedProjectStorageRegionActive or 2 more`
  - `BetaGoogleManagedProjectStorageRegionNotConfigured object`, described above
  - `BetaGoogleManagedProjectStorageRegionPending object`, described above
  - `BetaGoogleManagedProjectStorageRegionActive object`, described above
  - `BetaGoogleManagedProjectStorageRegionFailed object`, described above
  - `BetaGoogleManagedProjectStorageRegionSuspended object`, described above

### Beta Google Managed Project Storage Region Suspended

- `BetaGoogleManagedProjectStorageRegionSuspended object`

  Anthropic has withdrawn or paused its approval of customer-owned storage for this project, so the region does not apply the control.

  - `type: "suspended"`

    default: suspended

  - `effective_bucket: BetaGoogleManagedProjectEffectiveBucket or null`

    The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

    - `bucket_name: string`

      The bucket's Cloud Storage name.

    - `project_number: string`

      The number of the Google Cloud project that holds the bucket, in decimal.
