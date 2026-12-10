---
title: "External Storage - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/external_storage"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-10T06:25:36Z"
tags: ["api", "rag"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)

# External Storage

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [Create External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/create)

POST/v1/organizations/external_storage

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Register a bucket in the organization's own cloud account. It is saved as `pending_configuration` and verified when activated.

##### [List External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/list)

GET/v1/organizations/external_storage

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's External Storage, newest first.

##### [Get External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/retrieve)

GET/v1/organizations/external_storage/{external_storage_id}

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get one External Storage in the organization.

##### [Update External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/update)

POST/v1/organizations/external_storage/{external_storage_id}

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Rename External Storage or clear its name, in any status.

##### [Delete External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/delete)

DELETE/v1/organizations/external_storage/{external_storage_id}

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Delete External Storage. Storage that is pending configuration, available, or active but never attached is deleted at once, unless an Enterprise Frontier Safeguards workspace policy lists it. Other storage gets a 400 that says what to do next. On `draining` storage that 400 can mean this delete started a removal that can't be undone. To check, get the storage: if `status.removal_started` is true, delete it again later to finish.

##### [Activate External Storage](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage/activate)

POST/v1/organizations/external_storage/{external_storage_id}/activate

Requires `anthropic-beta: ``efs-2026-10-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Verify pending External Storage and make it available. Storage that is already available, active or draining comes back unchanged, without any check.

##### Models



BetaActiveExternalStorageStatus object{ type: "active", healthy, last_checked_at }



At least one Workspace has the storage attached.



type: "active"



defaultactive

healthy: boolean



Whether the bucket passed its latest recorded check. It can stay `true` after the bucket stops working, so don't use it for monitoring.



last_checked_at: string



When the bucket's latest recorded check ran, in RFC 3339.

formatdate-time



BetaAvailableExternalStorageStatus object{ type: "available", healthy, last_checked_at }



The storage is verified, no Workspace has it attached, and Anthropic doesn't use the bucket.



type: "available"



defaultavailable

healthy: boolean



Whether the bucket passed its latest recorded check. It can stay `true` after the bucket stops working, so don't use it for monitoring.



last_checked_at: string



When the bucket's latest recorded check ran, in RFC 3339.

formatdate-time



BetaAWSExternalStorageConfig object{ type: "aws", account_id, bucket_name, region }



An Amazon S3 bucket.



type: "aws"



defaultaws

account_id: string



12-digit ID of the AWS account that owns the bucket.

bucket_name: string



The bucket's name, without `s3://`.

region: string



The bucket's AWS region.



BetaAWSExternalStorageConfigParam object{ type: "aws", account_id, bucket_name, region }



An Amazon S3 bucket.

type: "aws"



account_id: string



12-digit ID of the AWS account that owns the bucket.

bucket_name: string



The bucket's name, without `s3://`: 3 to 63 lower-case letters, digits and hyphens, starting and ending with a letter or digit.

region: string



The bucket's AWS region. Activating the storage fails if Anthropic can't use buckets in that region.



BetaDeletedExternalStorage object{ type: "external_storage_deleted", id }





type: "external_storage_deleted"



defaultexternal_storage_deleted

id: string



The External Storage ID, which starts with `estrg_`. Through Claude Platform on AWS, storage whose `provider_config.type` is `aws` has its bucket ARN as its ID instead: `arn:<partition>:s3:::<bucket_name>`, where `<partition>` is the partition of the bucket's region.



BetaDrainingExternalStorageStatus object{ type: "draining", healthy, last_checked_at, removal_started }



No Workspace has the storage attached. A Workspace can attach it again, unless `removal_started` is true.



type: "draining"



defaultdraining

healthy: boolean



Whether the bucket passed its latest recorded check. It can stay `true` after the bucket stops working, so don't use it for monitoring.



last_checked_at: string



When the bucket's latest recorded check ran, in RFC 3339.

formatdate-time



removal_started: boolean



True once a delete has started removing this storage, which can't be undone. It then can't be attached, and another delete finishes the removal.

defaultfalse



BetaExternalStorage object{ type: "external_storage", id, created_at, 6 more }



A storage bucket in the organization's own cloud account. Anthropic writes inference data to it from each Workspace it is attached to.



BetaExternalStorageFailedCheck object{ check, message, role }



One check that an External Storage's verification failed.



BetaExternalStorageInUseErrorDetails object{ error_code }



error_code: "external_storage_in_use"





BetaExternalStorageInWorkspacePolicyErrorDetails object{ error_code }



error_code: "external_storage_in_workspace_policy"





BetaExternalStorageNotAvailableErrorDetails object{ error_code }



error_code: "external_storage_not_available"





BetaGCPExternalStorageConfig object{ type: "gcp", bucket_name, project_number, region }



A Google Cloud Storage bucket.



type: "gcp"



defaultgcp

bucket_name: string



The bucket's name, without `gs://`.

project_number: string



Number of the Google Cloud project that holds the bucket.

region: string



The bucket's Google Cloud region.



BetaGCPExternalStorageConfigParam object{ type: "gcp", bucket_name, project_number, region }



A Google Cloud Storage bucket.

type: "gcp"



bucket_name: string



The bucket's name, without `gs://`: 3 to 63 lower-case letters, digits and hyphens, starting and ending with a letter or digit. It can't start with `goog` or contain `google`.

project_number: string



Project number, not project ID, of the Google Cloud project that holds the bucket.

region: string



The bucket's Google Cloud region, such as `us-east5`: one of the single regions that the setup guide lists. Dual-regions and multi-regions aren't supported.



BetaGrantRequiredErrorDetails object{ error_code }



error_code: "grant_required"





BetaInvalidStorageARNErrorDetails object{ error_code }



error_code: "invalid_storage_arn"





BetaPendingConfigurationExternalStorageStatus object{ type: "pending_configuration" }



The storage isn't verified yet.



type: "pending_configuration"



defaultpending_configuration



BetaProviderNotAllowedErrorDetails object{ error_code }



error_code: "provider_not_allowed"





BetaStorageAlreadyRegisteredErrorDetails object{ error_code }



error_code: "storage_already_registered"





BetaStorageAttachLimitReachedErrorDetails object{ error_code }



error_code: "storage_attach_limit_reached"





BetaStorageCapacityReachedErrorDetails object{ error_code, field }



error_code: "storage_capacity_reached"



field: string



The request field at fault.



BetaStorageChangedConcurrentlyErrorDetails object{ error_code, field }



error_code: "storage_changed_concurrently"



field: string



The storage setting that changed.



BetaStorageNotAttachableErrorDetails object{ error_code, field }



error_code: "storage_not_attachable"



field: string



The request field at fault.



BetaStorageProfileStillRequiredErrorDetails object{ error_code }



error_code: "storage_profile_still_required"





BetaStorageVerificationFailedErrorDetails object{ error_code, failed_checks, field }





BetaUnsupportedRegionErrorDetails object{ error_code }



error_code: "unsupported_region"



##### Errors



HTTP status 400error_code: "external_storage_in_use"



The External Storage is `active` or `draining`, so this delete didn't erase it. The message says what to do next. On `draining` storage this delete may have started a removal that can't be undone: get the storage and read `status.removal_started`.



details: [BetaExternalStorageInUseErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_external_storage_in_use_error_details) { error_code }



error_code: "external_storage_in_use"





HTTP status 400error_code: "external_storage_in_workspace_policy"



The External Storage can't be deleted while an Enterprise Frontier Safeguards workspace policy lists it as allowed storage.



details: [BetaExternalStorageInWorkspacePolicyErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_external_storage_in_workspace_policy_error_details) { error_code }



error_code: "external_storage_in_workspace_policy"





HTTP status 400error_code: "external_storage_not_available"



External Storage isn't available for this Workspace, so only `internal` storage is accepted. The error's `message` says why.



details: [BetaExternalStorageNotAvailableErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_external_storage_not_available_error_details) { error_code }



error_code: "external_storage_not_available"





HTTP status 400error_code: "grant_required"



Anthropic has not approved External Storage for the organization, for the Workspace or, for storage bound to a user profile, for that user profile. Contact your Anthropic account team.



details: [BetaGrantRequiredErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_grant_required_error_details) { error_code }



error_code: "grant_required"





HTTP status 400error_code: "invalid_storage_arn"



On Claude Platform on AWS, the External Storage ID in the request is neither a bucket ARN nor an `estrg_` ID, or is the `estrg_` ID of AWS storage. Name AWS storage by its bucket ARN, `arn:<partition>:s3:::<bucket_name>`, which responses return as its `id`.



details: [BetaInvalidStorageARNErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_invalid_storage_arn_error_details) { error_code }



error_code: "invalid_storage_arn"





HTTP status 400error_code: "provider_not_allowed"



The request can't use External Storage on this cloud provider. The error's message says why.



details: [BetaProviderNotAllowedErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_provider_not_allowed_error_details) { error_code }



error_code: "provider_not_allowed"





HTTP status 400error_code: "storage_attach_limit_reached"



The Workspace has reached its limit of 100 different External Storage resources attached over its lifetime. Detached storage counts toward the limit until it is deleted.



details: [BetaStorageAttachLimitReachedErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_attach_limit_reached_error_details) { error_code }



error_code: "storage_attach_limit_reached"





HTTP status 400error_code: "storage_capacity_reached"



Anthropic has no room for this External Storage at the moment. Contact your Anthropic account team.



details: [BetaStorageCapacityReachedErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_capacity_reached_error_details) { error_code, field }



error_code: "storage_capacity_reached"



field: string



The request field at fault.



HTTP status 400error_code: "storage_not_attachable"



This External Storage can't be attached to the setting named in `field`. The error's `message` says why.



details: [BetaStorageNotAttachableErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_not_attachable_error_details) { error_code, field }



error_code: "storage_not_attachable"



field: string



The request field at fault.



HTTP status 400error_code: "storage_profile_still_required"



This storage is bound to a different user profile from storage the Workspace has attached, or from active or draining storage it once had for safeguards data. Detaching storage the Workspace uses only for transcripts clears this. Detaching safeguards storage doesn't, so use a new Workspace instead.



details: [BetaStorageProfileStillRequiredErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_profile_still_required_error_details) { error_code }



error_code: "storage_profile_still_required"





HTTP status 400error_code: "storage_verification_failed"



The External Storage failed verification, so the request changed nothing. `failed_checks` lists what to fix.



details: [BetaStorageVerificationFailedErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_verification_failed_error_details) { error_code, failed_checks, field }





HTTP status 400error_code: "unsupported_region"



`provider_config.region` is not a region where External Storage is available.



details: [BetaUnsupportedRegionErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_unsupported_region_error_details) { error_code }



error_code: "unsupported_region"





HTTP status 409error_code: "storage_already_registered"



The organization already has External Storage for this bucket that it has not deleted. List the organization's External Storage to find it.



details: [BetaStorageAlreadyRegisteredErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_already_registered_error_details) { error_code }



error_code: "storage_already_registered"





HTTP status 409error_code: "storage_changed_concurrently"



Another request changed this storage setting while this one was running, so this request left it as it is. Read the Workspace and send the request again if you still want the change.



details: [BetaStorageChangedConcurrentlyErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/external_storage#beta_storage_changed_concurrently_error_details) { error_code, field }



error_code: "storage_changed_concurrently"



field: string



The storage setting that changed.
