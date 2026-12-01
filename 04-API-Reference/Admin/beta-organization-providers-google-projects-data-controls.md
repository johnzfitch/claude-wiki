---
title: "Data Controls - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/providers/google/projects/data_controls"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-01T06:25:55Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Providers](https://platform.claude.com/docs/en/api/http/beta/organization/providers)
5.  [Google](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google)
6.  [Projects](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects)

# Data Controls

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [Get Google-Managed Project Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls/retrieve)

GET/v1/organizations/providers/google/projects/{project_number}/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get a Google Cloud project's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

##### [Update Google-Managed Project Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls/update)

POST/v1/organizations/providers/google/projects/{project_number}/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

##### Models



BetaGoogleManagedProjectBucketReference object{ bucket_name, project_number }



A Cloud Storage bucket, named by the project that holds it and by its own name.

bucket_name: string



The bucket's Cloud Storage name.

project_number: string



The number of the Google Cloud project that holds the bucket, in decimal.



BetaGoogleManagedProjectCMEKControl = [BetaGoogleManagedProjectCMEKDisabled](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_cmek_disabled) or [BetaGoogleManagedProjectCMEKEnabled](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_cmek_enabled)



The customer-managed encryption key control: the key in your Google Cloud KMS that is set for each region. It covers the project's requests that name no user profile, or a user profile that has no key of its own for the project.

One of the following:



BetaGoogleManagedProjectCMEKControlParams = [BetaGoogleManagedProjectCMEKDisabledParams](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_cmek_disabled_params) or [BetaGoogleManagedProjectCMEKEnabledParams](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_cmek_enabled_params)



The customer-managed encryption key control. Leave it out to keep the control as it is. Send `cmek`, `storage`, or both.

One of the following:



BetaGoogleManagedProjectCMEKDisabledParams object{ type: "disabled" }



Turns the control off and removes every region's key.

type: "disabled"





BetaGoogleManagedProjectCMEKEnabledParams object{ type: "enabled", external_key_ids }



Turns the control on, or changes its keys while it is on.

type: "enabled"



external_key_ids: optional map\[string\]



The External Key to use in each region, keyed by region code, such as `us` or `eu`. An External Key ID (`ekey_...`) sets that region's key, `null` removes it, and a region you leave out keeps its key. While the control is on, at least one region must have a key.



BetaGoogleManagedProjectCMEKDisabled object{ type: "disabled", retired_keys }



The control is off and has no keys.



type: "disabled"



defaultdisabled



retired_keys: array of [BetaGoogleManagedProjectRetiredKey](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_retired_key) { expires_at, external_key_id, region }



Keys that a region has retired, earliest `expires_at` first.



expires_at: string



When this entry is removed, in RFC 3339 format.

formatdate-time

external_key_id: string



The ID of the retired External Key (`ekey_...`).

region: string



The code of the region that retired the key.



BetaGoogleManagedProjectCMEKDisabledParams object{ type: "disabled" }



Turns the control off and removes every region's key.

type: "disabled"





BetaGoogleManagedProjectCMEKEnabled object{ type: "enabled", external_key_ids, retired_keys, status }



The control is on and has a key for at least one region.



BetaGoogleManagedProjectCMEKEnabledParams object{ type: "enabled", external_key_ids }



Turns the control on, or changes its keys while it is on.

type: "enabled"



external_key_ids: optional map\[string\]



The External Key to use in each region, keyed by region code, such as `us` or `eu`. An External Key ID (`ekey_...`) sets that region's key, `null` removes it, and a region you leave out keeps its key. While the control is on, at least one region must have a key.



BetaGoogleManagedProjectCMEKRegionActive object{ type: "active", effective_external_key_id, error, 2 more }



The configured key passed validation, and the region applies it.



type: "active"



defaultactive

effective_external_key_id: string or null



The ID of the External Key that the region applies now (`ekey_...`). While a replacement key is `pending` or `failed`, this is the previous key. `null` when the region applies no key.

error: string or null



Why Google Cloud KMS refused the region's latest use of the key. `null` when the region has no refusal to report. A `null` does not mean that the key works.



last_checked_at: string or null



When the region last got a successful answer from Google Cloud KMS for the key, in RFC 3339 format. `null` when it has none to report.

formatdate-time



validated_at: string



When the status last became `active`, in RFC 3339 format.

formatdate-time



BetaGoogleManagedProjectCMEKRegionFailed object{ type: "failed", effective_external_key_id, error }



The region stopped retrying validation before the configured key passed. To restart validation, send the region a key again. It can be the same key.



type: "failed"



defaultfailed

effective_external_key_id: string or null



The ID of the External Key that the region applies now (`ekey_...`). While a replacement key is `pending` or `failed`, this is the previous key. `null` when the region applies no key.

error: string



Why the region cannot use the configured key.



BetaGoogleManagedProjectCMEKRegionNotConfigured object{ type: "not_configured", effective_external_key_id }



No key is set for this region.



type: "not_configured"



defaultnot_configured

effective_external_key_id: string or null



The ID of the External Key that the region applies now (`ekey_...`). While a replacement key is `pending` or `failed`, this is the previous key. `null` when the region applies no key.



BetaGoogleManagedProjectCMEKRegionPending object{ type: "pending", effective_external_key_id, error }



The region is validating the configured key, or the key has passed validation and the region has not started to apply it.



type: "pending"



defaultpending

effective_external_key_id: string or null



The ID of the External Key that the region applies now (`ekey_...`). While a replacement key is `pending` or `failed`, this is the previous key. `null` when the region applies no key.

error: string or null



Why the latest validation attempt failed. `null` when no attempt has failed.



BetaGoogleManagedProjectCMEKRegionStatus = [BetaGoogleManagedProjectCMEKRegionNotConfigured](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_cmek_region_not_configured) or [BetaGoogleManagedProjectCMEKRegionPending](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_cmek_region_pending) or [BetaGoogleManagedProjectCMEKRegionActive](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_cmek_region_active) or 2 more



One of the following:



BetaGoogleManagedProjectCMEKRegionSuspended object{ type: "suspended", effective_external_key_id }



Anthropic has withdrawn or paused its approval of customer-managed keys for this project, so the region does not apply the control.



type: "suspended"



defaultsuspended

effective_external_key_id: string or null



The ID of the External Key that the region applies now (`ekey_...`). While a replacement key is `pending` or `failed`, this is the previous key. `null` when the region applies no key.



BetaGoogleManagedProjectDataControls object{ type: "google_managed_project_data_controls", cmek, project_number, 2 more }



A Google Cloud project's encryption key and storage bucket settings for Claude on Google Cloud's Agent Platform. Your organization has one of these objects for each Google Cloud project that it has proved it owns. You can read and update it, but not create or delete it. Keys and buckets are set for each region. A request's region depends on the Google endpoint it is sent to: `us` is the US multi-region endpoint and the regional endpoint of every location whose name starts with `us-`, `eu` is the EU multi-region endpoint and the regional endpoint of every location whose name starts with `europe-`, `sg` is the `asia-southeast1` regional endpoint, and `global` is the global endpoint, wherever Google serves the request. Anthropic may add regions.



type: "google_managed_project_data_controls"



Object type. Always `google_managed_project_data_controls`.

defaultgoogle_managed_project_data_controls



cmek: [BetaGoogleManagedProjectCMEKControl](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_cmek_control)



The customer-managed encryption key control: the key in your Google Cloud KMS that is set for each region. It covers the project's requests that name no user profile, or a user profile that has no key of its own for the project.

One of the following:

project_number: string



The number of the Google Cloud project that these controls belong to, in decimal.



storage: [BetaGoogleManagedProjectStorageControl](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_storage_control)



The customer-owned storage control: your Cloud Storage bucket that is set for each region. It covers the project's requests that name no user profile, or a user profile that has no bucket of its own for the project.

One of the following:



updated_at: string



When an update last changed a control, or a region's status last changed, in RFC 3339 format. A region that starts or stops reading `suspended`, a change to `last_checked_at` alone, and the removal of a retired entry do not count.

formatdate-time



BetaGoogleManagedProjectEffectiveBucket object{ bucket_name, project_number }



A Cloud Storage bucket, named by the project that holds it and by its own name.

bucket_name: string



The bucket's Cloud Storage name.

project_number: string



The number of the Google Cloud project that holds the bucket, in decimal.



BetaGoogleManagedProjectRetiredBucket object{ bucket_name, expires_at, project_number, region }



A bucket that a region has retired. Until `expires_at`, keep the bucket and Anthropic's access to it as they were when the bucket passed verification.

bucket_name: string



The bucket's Cloud Storage name.



expires_at: string



When this entry is removed, in RFC 3339 format.

formatdate-time

project_number: string



The number of the Google Cloud project that holds the bucket, in decimal.

region: string



The code of the region that retired the bucket.



BetaGoogleManagedProjectRetiredKey object{ expires_at, external_key_id, region }



A key that a region has retired. Keep the key usable until `expires_at`.



expires_at: string



When this entry is removed, in RFC 3339 format.

formatdate-time

external_key_id: string



The ID of the retired External Key (`ekey_...`).

region: string



The code of the region that retired the key.



BetaGoogleManagedProjectStorageBucket object{ bucket_name, kms_key_name, location, 2 more }



The bucket configured for a region.

bucket_name: string



The bucket's Cloud Storage name.

kms_key_name: string or null



The resource name of the Cloud KMS key that the bucket encrypts objects under by default. `null` until the region has confirmed the bucket, and when the bucket has no default key.

location: string or null



The bucket's location, as Cloud Storage reports it. `null` until the region has confirmed the bucket.

project_id: string or null



The ID of the project that holds the bucket. `null` until the region has confirmed the bucket.

project_number: string



The number of the Google Cloud project that holds the bucket, in decimal.



BetaGoogleManagedProjectStorageControl = [BetaGoogleManagedProjectStorageDisabled](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_storage_disabled) or [BetaGoogleManagedProjectStorageEnabled](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_storage_enabled)



The customer-owned storage control: your Cloud Storage bucket that is set for each region. It covers the project's requests that name no user profile, or a user profile that has no bucket of its own for the project.

One of the following:



BetaGoogleManagedProjectStorageControlParams = [BetaGoogleManagedProjectStorageDisabledParams](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_storage_disabled_params) or [BetaGoogleManagedProjectStorageEnabledParams](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_storage_enabled_params)



The customer-owned storage control. Leave it out to keep the control as it is. Send `cmek`, `storage`, or both.

One of the following:



BetaGoogleManagedProjectStorageDisabled object{ type: "disabled", retired_buckets }



The control is off and has no buckets.



type: "disabled"



defaultdisabled



retired_buckets: array of [BetaGoogleManagedProjectRetiredBucket](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_retired_bucket) { bucket_name, expires_at, project_number, region }



Buckets that a region has retired, earliest `expires_at` first.

bucket_name: string



The bucket's Cloud Storage name.



expires_at: string



When this entry is removed, in RFC 3339 format.

formatdate-time

project_number: string



The number of the Google Cloud project that holds the bucket, in decimal.

region: string



The code of the region that retired the bucket.



BetaGoogleManagedProjectStorageDisabledParams object{ type: "disabled" }



Turns the control off and removes every region's bucket.

type: "disabled"





BetaGoogleManagedProjectStorageEnabled object{ type: "enabled", buckets, retired_buckets, status }



The control is on and has a bucket for at least one region.



BetaGoogleManagedProjectStorageEnabledParams object{ type: "enabled", buckets }



Turns the control on, or changes its buckets while it is on.

type: "enabled"





buckets: optional map\[[BetaGoogleManagedProjectBucketReference](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_bucket_reference) { bucket_name, project_number }\]



The bucket to use in each region, keyed by region code, such as `us` or `eu`. An object with `project_number` and `bucket_name` sets that region's bucket, `null` removes it, and a region you leave out keeps its bucket. A bucket can serve only one region. While the control is on, at least one region must have a bucket.

bucket_name: string



The bucket's Cloud Storage name.

project_number: string



The number of the Google Cloud project that holds the bucket, in decimal.



BetaGoogleManagedProjectStorageFailedCheck object{ check, message, role }



One check that a verification attempt failed.



BetaGoogleManagedProjectStorageRegionActive object{ type: "active", effective_bucket, failed_checks, validated_at }



The configured bucket passed verification, and the region applies it.



BetaGoogleManagedProjectStorageRegionFailed object{ type: "failed", effective_bucket, failed_checks }



The region stopped retrying verification before the configured bucket passed. To restart verification, send the region a bucket again. It can be the same bucket.



BetaGoogleManagedProjectStorageRegionNotConfigured object{ type: "not_configured", effective_bucket }



No bucket is set for this region.



type: "not_configured"



defaultnot_configured



effective_bucket: [BetaGoogleManagedProjectEffectiveBucket](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_effective_bucket) { bucket_name, project_number } or null



The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

bucket_name: string



The bucket's Cloud Storage name.

project_number: string



The number of the Google Cloud project that holds the bucket, in decimal.



BetaGoogleManagedProjectStorageRegionPending object{ type: "pending", effective_bucket, failed_checks }



The region is verifying the configured bucket.



BetaGoogleManagedProjectStorageRegionStatus = [BetaGoogleManagedProjectStorageRegionNotConfigured](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_storage_region_not_configured) or [BetaGoogleManagedProjectStorageRegionPending](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_storage_region_pending) or [BetaGoogleManagedProjectStorageRegionActive](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_storage_region_active) or 2 more



One of the following:



BetaGoogleManagedProjectStorageRegionSuspended object{ type: "suspended", effective_bucket }



Anthropic has withdrawn or paused its approval of customer-owned storage for this project, so the region does not apply the control.



type: "suspended"



defaultsuspended



effective_bucket: [BetaGoogleManagedProjectEffectiveBucket](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls#beta_google_managed_project_effective_bucket) { bucket_name, project_number } or null



The bucket that the region applies now. While a replacement bucket is `pending` or `failed`, this is the previous bucket. `null` when the region applies no bucket.

bucket_name: string



The bucket's Cloud Storage name.

project_number: string



The number of the Google Cloud project that holds the bucket, in decimal.
