---
title: "Shared"
source_url: https://platform.claude.com/docs/en/api/$shared
---

# Shared

## Domain types

### Access Transparency Not Approved Error Details

- `AccessTransparencyNotApprovedErrorDetails object`

  - `error_code: "access_transparency_not_approved"`

### Access Transparency Required Error Details

- `AccessTransparencyRequiredErrorDetails object`

  - `error_code: "access_transparency_required"`

### API Error Object

- `APIErrorObject object`

  - `type: "api_error"`

    The broad category of the error.

    default: api_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Internal server error

### Authentication Error Object

- `AuthenticationErrorObject object`

  - `type: "authentication_error"`

    The broad category of the error.

    default: authentication_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Authentication error

### Authorization Check Inconclusive Error Details

- `AuthorizationCheckInconclusiveErrorDetails object`

  - `error_code: "authorization_check_inconclusive"`

### Authorization Check Unavailable Error Details

- `AuthorizationCheckUnavailableErrorDetails object`

  - `error_code: "authorization_check_unavailable"`

### Billing Error Object

- `BillingErrorObject object`

  - `type: "billing_error"`

    The broad category of the error.

    default: billing_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Billing error

### Claude Code Key Creator Not Member Error Details

- `ClaudeCodeKeyCreatorNotMemberErrorDetails object`

  - `error_code: "claude_code_key_creator_not_member"`

### Claude Code Version Too Old Error Details

- `ClaudeCodeVersionTooOldErrorDetails object`

  - `error_code: "claude_code_version_too_old"`

### CMEK Context Unavailable Error Details

- `CMEKContextUnavailableErrorDetails object`

  - `error_code: "cmek_context_unavailable"`

### CMEK Key Disabled Error Details

- `CMEKKeyDisabledErrorDetails object`

  - `error_code: "cmek_key_disabled"`

### CMEK Key Network Blocked Error Details

- `CMEKKeyNetworkBlockedErrorDetails object`

  - `error_code: "cmek_key_network_blocked"`

### CMEK Key Unreachable Error Details

- `CMEKKeyUnreachableErrorDetails object`

  - `error_code: "cmek_key_unreachable"`

### CMEK Not Approved Error Details

- `CMEKNotApprovedErrorDetails object`

  - `error_code: "cmek_not_approved"`

### Contract Spend Limit Reached Error Details

- `ContractSpendLimitReachedErrorDetails object`

  - `error_code: "contract_spend_limit_reached"`

### Enforced Spend Limit Reached Error Details

- `EnforcedSpendLimitReachedErrorDetails object`

  - `error_code: "enforced_spend_limit_reached"`

### Error Details

- `ErrorDetails = AccessTransparencyNotApprovedErrorDetails or AvailableToolsLimitExceededErrorDetails or ClaudeCodeKeyCreatorNotMemberErrorDetails or 210 more`

  - `AccessTransparencyNotApprovedErrorDetails object`

    Access Transparency applies to this request, and Anthropic has not approved Access Transparency for the request's user profile or, if there is none, for the organization. Use an approved user profile, use a workspace without Access Transparency if your organization has one, or contact Anthropic support.

    - `error_code: "access_transparency_not_approved"`

  - `AvailableToolsLimitExceededErrorDetails object`

    The tools available after a message exceed a limit on their number or their size.

    - `error_code: "available_tools_limit_exceeded"`

  - `ClaudeCodeKeyCreatorNotMemberErrorDetails object`

    The API key belongs to the Claude Code workspace, and the user who created it is no longer a member of the organization or of that workspace.

    - `error_code: "claude_code_key_creator_not_member"`

  - `ClaudeCodeVersionTooOldErrorDetails object`

    The request comes from a Claude Code version older than the minimum that the requested model or the organization requires. Update Claude Code, then retry.

    - `error_code: "claude_code_version_too_old"`

  - `CMEKKeyDisabledErrorDetails object`

    The workspace's customer-managed encryption key is disabled or revoked. Re-enable the key, then retry.

    - `error_code: "cmek_key_disabled"`

  - `CMEKKeyNetworkBlockedErrorDetails object`

    The key management service's network access controls blocked the request to the workspace's customer-managed encryption key. The key itself may be healthy.

    - `error_code: "cmek_key_network_blocked"`

  - `CMEKNotApprovedErrorDetails object`

    Anthropic has not approved customer-managed encryption keys for the organization, project or user profile this request applies to, or has paused or withdrawn its approval. If you did not expect this, contact Anthropic.

    - `error_code: "cmek_not_approved"`

  - `CompactionBlockAmbiguousErrorDetails object`

    `messages` holds more than one `compaction` block with content. Send only the block the conversation returned last.

    - `error_code: "compaction_block_ambiguous"`

  - `CompactionBlockMisplacedErrorDetails object`

    The `compaction` block is not the first block of the conversation, or is in a `system` message.

    - `error_code: "compaction_block_misplaced"`

  - `CompactionContentMismatchErrorDetails object`

    The `compaction` block's `content` differs from the text its `signature` recorded.

    - `error_code: "compaction_content_mismatch"`

  - `CompactionIncompleteTurnErrorDetails object`

    The compaction request ends on an `assistant` turn that is not finished.

    - `error_code: "compaction_incomplete_turn"`

  - `CompactionNothingToSummarizeErrorDetails object`

    `messages` holds no `user` or `assistant` content to summarize or adopt.

    - `error_code: "compaction_nothing_to_summarize"`

  - `CompactionSignatureInvalidErrorDetails object`

    The `compaction` block's `signature` does not verify.

    - `error_code: "compaction_signature_invalid"`

  - `CompactionTooManyToolReferencesErrorDetails object`

    The conversation references more distinct tools than a `compaction` block can record.

    - `error_code: "compaction_too_many_tool_references"`

  - `CompactionToolChangesMismatchErrorDetails object`

    The `compaction` block's `tool_changes` differs from what was returned with the block.

    - `error_code: "compaction_tool_changes_mismatch"`

  - `HumanReviewExemptionNotApprovedErrorDetails object`

    Human review is off for this request, and Anthropic has not approved that for the user profile the request names or, if none is named or attached to the workspace, for the organization. Name an approved user profile, use a workspace with human review on, or contact Anthropic support.

    - `error_code: "human_review_exemption_not_approved"`

  - `ImageDimensionsTooLargeErrorDetails object`

    The longest side of one or more images in the request exceeds the image size limit. Scale each image in `paths` so that neither side exceeds `max_side_length_pixels`, or remove it, then retry.

    - `error_code: "image_dimensions_too_large"`

    - `max_side_length_pixels: number`

      The limit the images exceeded: the largest width or height, in pixels, that an image on this request may have.

    - `paths: array of string`

      The position of every image over the limit, in the order you sent them, nested blocks included, such as `messages.0.content.1`, or `messages.0.content.1.content.0` for an image in a `tool_result` block.

  - `InferenceGeoRequiredErrorDetails object`

    The request sets no `inference_geo`, and its workspace has no default inference geo that the request can use. Set `inference_geo` on the request, or set the workspace's default.

    - `error_code: "inference_geo_required"`

  - `MediaDownloadFailedErrorDetails object`

    One or more images or documents in the request could not be downloaded from their URLs, and trying again is not expected to help. Fix the URL of each block in `paths`, send its content another way, or remove it, then retry.

    - `error_code: "media_download_failed"`

    - `paths: array of string`

      The position of every image or document block you sent that failed with this code, in the order you sent them, nested blocks included, such as `messages.0.content.1`, or `messages.0.content.1.content.0` for a block in a `tool_result` block.

  - `MediaProcessingFailedErrorDetails object`

    The content of one or more images or documents in the request is corrupt, is not the kind of file that the block takes, or cannot be rendered. Replace or remove each block in `paths`, then retry. Token counting stops at the first PDF that fails, and then lists only that block.

    - `error_code: "media_processing_failed"`

    - `paths: array of string`

      The position of every image or document block you sent that failed with this code, in the order you sent them, nested blocks included, such as `messages.0.content.1`, or `messages.0.content.1.content.0` for a block in a `tool_result` block.

  - `OrganizationOnHoldErrorDetails object`

    Anthropic has disabled the organization for trust and safety reasons. An organization disabled for any other reason, such as billing, does not get this code. `appeal_url`, when present, is where the organization can appeal.

    - `error_code: "organization_on_hold"`

    - `appeal_url: optional string or null`

  - `OrganizationURLFetchDisabledErrorDetails object`

    Anthropic has turned off URL image and document sources, the `web_fetch` tool and `mcp_servers` for the organization, so the request cannot use them.

    - `error_code: "organization_url_fetch_disabled"`

  - `RequestBodyEncodingInvalidErrorDetails object`

    The request body is not valid for its `Content-Encoding`.

    - `error_code: "request_body_encoding_invalid"`

  - `RequestBodyEncodingUnsupportedErrorDetails object`

    The request's `Content-Encoding` is not supported.

    - `error_code: "request_body_encoding_unsupported"`

  - `RequestJSONValuesLimitExceededErrorDetails object`

    The request body holds more JSON values than the limit. Each string, number, boolean, null, array and object counts, at any depth; object keys do not. Send a request with fewer values.

    - `error_code: "request_json_values_limit_exceeded"`

  - `StorageNotApprovedErrorDetails object`

    Anthropic has not approved keeping data in a customer-owned storage bucket for the organization, project or user profile this request applies to, or has paused or withdrawn its approval. If you did not expect this, contact Anthropic.

    - `error_code: "storage_not_approved"`

  - `ThreadAlreadyContinuedErrorDetails object`

    The response that `previous_message_id` names has already been continued, and each response can be continued only once. Continue from the Thread's most recent response `id`.

    - `error_code: "thread_already_continued"`

  - `ThreadContinueInFlightErrorDetails object`

    Another request is still continuing from the same `previous_message_id`. Wait for it to complete and continue from its response `id`, or replay the full conversation with `thread: {"type": "create"}`.

    - `error_code: "thread_continue_in_flight"`

  - `ThreadFingerprintMismatchErrorDetails object`

    A field that must stay the same across a Thread's turns differs from the value stored with the Thread; the message names each such field. Send the stored values, or replay the full conversation with `thread: {"type": "create"}` to change them.

    - `error_code: "thread_fingerprint_mismatch"`

  - `ThreadUnsupportedRequestErrorDetails object`

    The request combines `thread` with a request field or an organization setting that Threads do not support; `unsupported`, when present, names it. Send the full conversation without `thread`, or change that field.

    - `error_code: "thread_unsupported_request"`

    - `unsupported: optional array of ThreadUnsupportedFeatureName or null`

      Each entry names a request field or an organization setting that Threads do not support. On a value you do not recognize, send the full conversation without `thread`.

      - `"cache_control"`

      - `"context_management"`

      - `"fallbacks"`

      - `"hipaa"`

      - `"inference_hooks"`

      - `"thinking"`

  - `ToolNameConflictErrorDetails object`

    A tool made available in `messages` takes a name that an available tool of another kind, or of another MCP server, already holds.

    - `error_code: "tool_name_conflict"`

  - `ToolReferenceUnresolvedErrorDetails object`

    A tool change or MCP tool listing references a tool or MCP server that is not defined at that position in the conversation.

    - `error_code: "tool_reference_unresolved"`

  - `UserProfileRequiredErrorDetails object`

    The request sets `billing_policy.bill_to` to `"user_profile"` but names no user profile. Name the profile to bill in the `anthropic-user-profile-id` header.

    - `error_code: "user_profile_required"`

  - `LinkedOrganizationBillingUnavailableErrorDetails object`

    Anthropic cannot currently bill the organization linked to the request's user profile, for a reason that lies with that organization's own account. The response does not say what the reason is.

    - `error_code: "linked_organization_billing_unavailable"`

  - `LinkedOrganizationSpendLimitReachedErrorDetails object`

    The organization linked to the request's user profile has reached a spend limit that it set, or lacks credit for the request. The response does not say which applies.

    - `error_code: "linked_organization_spend_limit_reached"`

  - `LinkedBillingRequiredErrorDetails object`

    The organization can only send requests that are billed to a customer through Linked billing. This request doesn't bill a user profile, or it bills one that's linked to the organization itself. Set `billing_policy.bill_to` to `"user_profile"` and name the customer's user profile in the `anthropic-user-profile-id` header.

    - `error_code: "linked_billing_required"`

  - `OrganizationMediaURLsDisabledErrorDetails object`

    An admin of the organization has turned off URL sources in the Console, so the request cannot give an image or document by URL.

    - `error_code: "organization_media_urls_disabled"`

  - `UserProfileBillingNotAuthorizedErrorDetails object`

    The customer that the request's user profile represents has not authorized the caller to bill them, or the authorization that the request's credential uses has ended. The response does not say which applies.

    - `error_code: "user_profile_billing_not_authorized"`

  - `UserProfileNotBillableErrorDetails object`

    The request's user profile cannot be billed. The response gives no more specific error code and does not say what the reason is.

    - `error_code: "user_profile_not_billable"`

  - `ThreadNotFoundErrorDetails object`

    No usable Thread state was found for `previous_message_id`. Replay the full conversation with `thread: {"type": "create"}` to start a new Thread.

    - `error_code: "thread_not_found"`

  - `SkillReadBlockedUndecryptableErrorDetails object`

    A custom skill the request names is stored under an encryption key state the workspace cannot currently decrypt.

    - `error_code: "skill_read_blocked_undecryptable"`

  - `RequestBodyTooLargeAfterDecodingErrorDetails object`

    The compressed request body exceeds the request size limit once decoded.

    - `error_code: "request_body_too_large_after_decoding"`

  - `ContractSpendLimitReachedErrorDetails object`

    The organization has reached the spend limit of its contract.

    - `error_code: "contract_spend_limit_reached"`

  - `EnforcedSpendLimitReachedErrorDetails object`

    The organization has crossed the monthly API usage threshold of its API tier.

    - `error_code: "enforced_spend_limit_reached"`

  - `RampLimitExceededErrorDetails object`

    The request would exceed a ramp limit, which caps how fast usage can grow. Retry after the time in the `retry-after` header.

    - `error_code: "ramp_limit_exceeded"`

  - `SchemaCompilationRateLimitExceededErrorDetails object`

    The request's JSON schemas can't be compiled now, usually because the organization reached its schema compilation limit. Retry after the time in the `retry-after` header.

    - `error_code: "schema_compilation_rate_limit_exceeded"`

  - `AuthorizationCheckInconclusiveErrorDetails object`

    A required authorization check could not be completed for this request, and retrying will not help. Contact Anthropic support.

    - `error_code: "authorization_check_inconclusive"`

  - `AuthorizationCheckUnavailableErrorDetails object`

    One of the organization's approvals from Anthropic could not be read right now, so nothing was done. Retry, after the `Retry-After` delay if the response gives one.

    - `error_code: "authorization_check_unavailable"`

  - `CMEKKeyUnreachableErrorDetails object`

    The workspace's customer-managed encryption key could not be reached. Retry the request; if this continues, check that the key is available in your key management service, or contact Anthropic support.

    - `error_code: "cmek_key_unreachable"`

  - `StorageNotReadyErrorDetails object`

    This workspace's storage isn't ready. Try again in a minute. If it still isn't ready after 10 minutes, check its status under Storage destinations in the Claude Console, then contact your Anthropic account team.

    - `error_code: "storage_not_ready"`

  - `CompactionUnavailableErrorDetails object`

    The compaction could not be completed for a transient server reason. Retry the request.

    - `error_code: "compaction_unavailable"`

  - `DocumentTextLimitExceededErrorDetails object`

    The request's PDFs hold too much text, or its cited documents and web search results could be split into too many sentences. Send less text.

    - `error_code: "document_text_limit_exceeded"`

  - `WorkspaceHumanReviewDisabledErrorDetails object`

    The request's Workspace has Human Review turned off, and this operation is not available there. Use a Workspace with Human Review on.

    - `error_code: "workspace_human_review_disabled"`

  - `StorageQuotaExceededErrorDetails object`

    The organization's file storage quota is exhausted. Delete files to free up space, then retry the upload.

    - `error_code: "storage_quota_exceeded"`

  - `FileNotDownloadableErrorDetails object`

    The file has `downloadable: false`. Only files generated by a tool, such as the code execution tool, can be downloaded.

    - `error_code: "file_not_downloadable"`

  - `FileExpiredErrorDetails object`

    The file's `expires_at` has passed, so its content is no longer available.

    - `error_code: "file_expired"`

  - `CMEKContextUnavailableErrorDetails object`

    The workspace's encryption settings could not be read, so the request was refused. Retry in a few minutes.

    - `error_code: "cmek_context_unavailable"`

  - `OrgAPIKeyLimitExceededErrorDetails object`

    The organization has reached its limit of active API keys.

    - `error_code: "org_api_key_limit_exceeded"`

  - `WorkspaceAPIKeyLimitExceededErrorDetails object`

    The workspace has reached its limit of active API keys.

    - `error_code: "workspace_api_key_limit_exceeded"`

  - `APIKeyRequesterUnconfirmedErrorDetails object`

    The API could not confirm that this request came from your organization, so it refused a change to an API key. If you were updating an API key, the key did not change. If you were archiving a service account, it is archived, but some of its API keys are not. If you were removing a user, they are still a member, but they may be signed out and some of their API keys may be turned off. It is safe to send the same request again. If the error continues, contact Anthropic support and give them the `request_id` from this response.

    - `error_code: "api_key_requester_unconfirmed"`

  - `SandboxEgressRestrictedErrorDetails object`

    The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

    - `error_code: "sandbox_egress_restricted"`

  - `UserProfileNotFoundErrorDetails object`

    The request depends on a user profile that does not exist in the organization or is no longer active. The request either names this user profile by ID, or names a resource, such as an External Key, that is bound to it.

    - `error_code: "user_profile_not_found"`

  - `ExternalKeyInWorkspacePolicyErrorDetails object`

    The External Key can't be deleted or reconfigured while the organization's Workspace Policy lists it as an allowed key.

    - `error_code: "external_key_in_workspace_policy"`

  - `AlreadyMemberErrorDetails object`

    The email address already belongs to a user in the organization. The message names the user.

    - `error_code: "already_member"`

  - `CannotInviteEmailsWithUnverifiedDomainsErrorDetails object`

    The email address's domain is not one of the verified domains of the organization's parent organization.

    - `error_code: "cannot_invite_emails_with_unverified_domains"`

  - `EmailDomainNotAllowedErrorDetails object`

    The organization restricts invites to an allowed list of email domains, and the list is empty or does not include the email address's domain.

    - `error_code: "email_domain_not_allowed"`

  - `InviteAlreadyExistsErrorDetails object`

    A pending invite already exists for the email address. The message names the invite.

    - `error_code: "invite_already_exists"`

  - `OrgMemberLimitExceededErrorDetails object`

    The organization has reached the member limit that Anthropic set for it. Pending invites count toward the limit.

    - `error_code: "org_member_limit_exceeded"`

  - `RBACGroupGrantsOwnerAccessErrorDetails object`

    A role attached to an RBAC Group in the request grants owner access, so this API does not add members to that group (directly or through an invite), remove its members, or delete it. Make the change in the organization's admin settings in Claude.

    - `error_code: "rbac_group_grants_owner_access"`

  - `RBACGroupOwnerAccessUnconfirmedErrorDetails object`

    The API could not finish checking whether an RBAC Group in the request grants owner access, so it made no change. Retrying the same request will not help. Make the change in the organization's admin settings in Claude.

    - `error_code: "rbac_group_owner_access_unconfirmed"`

  - `CannotRemoveLastMemberErrorDetails object`

    The user is the organization's only member. Add another member before removing this one.

    - `error_code: "cannot_remove_last_member"`

  - `ConcurrentMembershipChangeErrorDetails object`

    Another change to the organization's members is in progress. Retry the request once it completes.

    - `error_code: "concurrent_membership_change"`

  - `AccessTransparencyRequiredErrorDetails object`

    The request needs Access Transparency, which is off, and can't turn it on. The error's `message` says what to do next.

    - `error_code: "access_transparency_required"`

  - `ExternalKeyValidationFailedErrorDetails object`

    The External Key failed Anthropic's validation, so the request was refused. The message gives the reason, if there is one.

    - `error_code: "external_key_validation_failed"`

  - `ExternalKeyValidationTimedOutErrorDetails object`

    Anthropic's validation of the External Key did not finish in time, so the request was refused. Wait a moment, then send the request again.

    - `error_code: "external_key_validation_timed_out"`

  - `KeyProfileMismatchErrorDetails object`

    After this request, the External Key and the Workspace would not have the same user profile. A key and its Workspace must have the same user profile, or both have none.

    - `error_code: "key_profile_mismatch"`

  - `WorkspacePolicyViolationErrorDetails object`

    The request breaks the organization's Workspace Policy. The message says which rule it broke; an organization admin can see and change the policy in the Console.

    - `error_code: "workspace_policy_violation"`

    - `field: WorkspacePolicyField`

      The request field the broken rule applies to. Other values may be returned.

  - `ExternalKeyChangedErrorDetails object`

    The external key changed while the request was validating it. Send the request again.

    - `error_code: "external_key_changed"`

  - `WorkspaceCreatedIncompleteErrorDetails object`

    The Workspace was created, but some of what the request asked for did not take effect, or may not have. Don't send the create again. The error's `message` says what to do with the Workspace at `workspace_id`.

    - `error_code: "workspace_created_incomplete"`

    - `workspace_id: string`

      ID of the Workspace the request created.

  - `BAAConfirmationRequiredErrorDetails object`

    The organization has a Business Associate Agreement (BAA), which does not cover Enterprise Frontier Safeguards, so the request changed nothing. Make the change in the Claude Console and confirm that no protected health information (PHI) will be sent to the Workspace.

    - `error_code: "baa_confirmation_required"`

  - `StorageProfileMismatchErrorDetails object`

    The Workspace's storage and its user profile don't match: the Workspace and its storage must have the same user profile, or both have none.

    - `error_code: "storage_profile_mismatch"`

    - `field: string`

      The storage setting that doesn't match the Workspace's user profile.

  - `UserProfileClearedErrorDetails object`

    An earlier delete of a user profile removed it from the Workspace, and a user profile can't be attached to that Workspace again. Create a new Workspace for the user profile.

    - `error_code: "user_profile_cleared"`

  - `ChangeOutcomeUnknownErrorDetails object`

    Some of the request's changes may have been saved and others not. Send the same request again to finish it; changes already saved aren't repeated.

    - `error_code: "change_outcome_unknown"`

  - `StorageAttachedDuringArchiveErrorDetails object`

    The Workspace was archived, but External Storage was attached to it during the archive and is still attached. To detach it, archive the Workspace again as a caller with the `data-controls:external-storage:attach` permission.

    - `error_code: "storage_attached_during_archive"`

  - `WorkspaceMemberLimitExceededErrorDetails object`

    The workspace has reached the member limit that Anthropic set for it.

    - `error_code: "workspace_member_limit_exceeded"`

  - `ComplianceAPIInUseErrorDetails object`

    The Compliance API can't be disabled because the organization has a feature that requires it. The error message says which feature. For help, contact Anthropic support.

    - `error_code: "compliance_api_in_use"`

  - `OrganizationTypeNotSupportedErrorDetails object`

    The endpoint does not support the organization's type. Each endpoint's description says which organization types it supports.

    - `error_code: "organization_type_not_supported"`

  - `ParentOrganizationRequiredErrorDetails object`

    The endpoint serves only organizations that belong to a parent organization, and this organization belongs to none.

    - `error_code: "parent_organization_required"`

  - `RBACRoleNotFoundErrorDetails object`

    No RBAC Role with this ID was found.

    - `error_code: "rbac_role_not_found"`

  - `UnsupportedCharsetErrorDetails object`

    The request's `Content-Type` header names a charset other than UTF-8, ISO-8859-1 or US-ASCII. Send the request with no charset, or with one of these.

    - `error_code: "unsupported_charset"`

  - `PluginNameTakenErrorDetails object`

    The marketplace already holds this name. `plugin_id` is the Plugin that holds it, and can be absent.

    - `error_code: "plugin_name_taken"`

    - `plugin_id: optional string or null`

  - `SkillNameTakenErrorDetails object`

    One of the Plugin's skills has the name of an organization skill that this API does not list. `skill_name` is that name.

    - `error_code: "skill_name_taken"`

    - `skill_name: string`

  - `RegistrationPendingErrorDetails object`

    The Plugin version was stored but is not yet usable in claude.ai. `plugin_id` and `plugin_version_id` identify what was stored.

    - `error_code: "registration_pending"`

    - `plugin_id: string`

    - `plugin_version_id: string`

  - `ScanFailedErrorDetails object`

    The version in `plugin_version_id` did not pass its content scan, so it cannot be served.

    - `error_code: "scan_failed"`

    - `plugin_version_id: string`

  - `ScanPendingErrorDetails object`

    The content scan of the version in `plugin_version_id` is still running. Retry once the scan finishes.

    - `error_code: "scan_pending"`

    - `plugin_version_id: string`

  - `BetaMCPServerNameInvalidErrorDetails object`

    The model does not accept the name of an MCP server that the request names, in `mcp_servers` or in an `mcp_tool_use` block. Rename the server everywhere the request names it, then retry.

    - `error_code: "mcp_server_name_invalid"`

  - `BetaResumptionRequestChangedErrorDetails object`

    The request differs from the paused request in a field that it must keep, or the blocks you appended are not the complete blocks returned before the pause. The message names the first field that differs. Send the same value, or the complete blocks.

    - `error_code: "resumption_request_changed"`

  - `BetaResumptionTokenInvalidErrorDetails object`

    `resumption.token` is malformed or was not issued by Anthropic. Send the token from the paused response, unchanged.

    - `error_code: "resumption_token_invalid"`

  - `BetaResumptionTokenRequiredErrorDetails object`

    With `resumption` enabled, only a token can continue this response. Send the token from the paused response. If it has no token, start a new turn or disable `resumption`.

    - `error_code: "resumption_token_required"`

  - `BetaResumptionTokenUnusableErrorDetails object`

    The request could not continue from `resumption.token`. To start a new turn, remove the token and the blocks you appended, or on a Thread, create a new Thread.

    - `error_code: "resumption_token_unusable"`

  - `BetaOrganizationMCPServersDisabledErrorDetails object`

    An admin of the organization has turned off MCP servers in the Console, so the request cannot use `mcp_servers`.

    - `error_code: "organization_mcp_servers_disabled"`

  - `BetaResumptionTokenCheckUnavailableErrorDetails object`

    The server cannot check `resumption.token`, for a temporary reason. The token stays usable. Send the same request again.

    - `error_code: "resumption_token_check_unavailable"`

  - `BetaEnvironmentCreateDisabledErrorDetails object`

    Anthropic has turned off creating environments for this organization. Existing environments still work.

    - `error_code: "environment_create_disabled"`

  - `BetaEnvironmentArchivedErrorDetails object`

    The environment is archived, so it cannot be updated.

    - `error_code: "environment_archived"`

  - `BetaInvalidConfigTypeChangeErrorDetails object`

    `config.type` differs from the environment's stored type, which cannot change after creation.

    - `error_code: "invalid_config_type_change"`

  - `BetaEnvironmentUpdateDisabledErrorDetails object`

    Anthropic has turned off updating environments for this organization. Existing environments still work as they are.

    - `error_code: "environment_update_disabled"`

  - `BetaHeartbeatPreconditionFailedErrorDetails object`

    `expected_last_heartbeat` does not match the stored heartbeat, so another worker may hold the lease.

    - `current_state: BetaWorkLeaseState`

      The lease as the server holds it.

      - `last_heartbeat: string or null`

        RFC 3339 timestamp of the stored heartbeat, or null if there has been none

      - `lease_extended: boolean`

        Always false: a refused heartbeat does not extend the lease

      - `state: "queued" or "starting" or "active" or 2 more`

        Current state of the work item

        - `"queued"`

        - `"starting"`

        - `"active"`

        - `"stopping"`

        - `"stopped"`

      - `ttl_seconds: number`

        TTL of the lease

    - `error_code: "heartbeat_precondition_failed"`

  - `BetaInvalidMetadataErrorDetails object`

    `metadata` has too many keys, a key or value that is too long, or a reserved key. The message names each problem.

    - `error_code: "invalid_metadata"`

  - `BetaEligibilityListNotFoundErrorDetails object`

    No version of an eligibility list that the organization can read has this ID.

    - `error_code: "eligibility_list_not_found"`

  - `BetaEligibilityListFileRetiredErrorDetails object`

    The version's file has been retired. List the versions again and download the newest.

    - `error_code: "eligibility_list_file_retired"`

  - `BetaGrantRequiredErrorDetails object`

    Anthropic has not approved External Storage for the organization, for the Workspace or, for storage bound to a user profile, for that user profile. Contact your Anthropic account team.

    - `error_code: "grant_required"`

  - `BetaOrganizationNotEligibleErrorDetails object`

    The feature isn't offered to this organization. The error's `message` names the kind of organization or, when it names none, says to contact your Anthropic account team.

    - `error_code: "organization_not_eligible"`

  - `BetaProviderNotAllowedErrorDetails object`

    The request can't use External Storage on this cloud provider. The error's message says why.

    - `error_code: "provider_not_allowed"`

  - `BetaUnsupportedRegionErrorDetails object`

    `provider_config.region` is not a region where External Storage is available.

    - `error_code: "unsupported_region"`

  - `BetaStorageAlreadyRegisteredErrorDetails object`

    The organization already has External Storage for this bucket that it has not deleted. List the organization's External Storage to find it.

    - `error_code: "storage_already_registered"`

  - `BetaInvalidStorageARNErrorDetails object`

    On Claude Platform on AWS, the External Storage ID in the request is neither a bucket ARN nor an `estrg_` ID, or is the `estrg_` ID of AWS storage. Name AWS storage by its bucket ARN, `arn:<partition>:s3:::<bucket_name>`, which responses return as its `id`.

    - `error_code: "invalid_storage_arn"`

  - `BetaExternalStorageInUseErrorDetails object`

    The External Storage is `active` or `draining`, so this delete didn't erase it. The message says what to do next. On `draining` storage this delete may have started a removal that can't be undone: get the storage and read `status.removal_started`.

    - `error_code: "external_storage_in_use"`

  - `BetaExternalStorageInWorkspacePolicyErrorDetails object`

    The External Storage can't be deleted while an Enterprise Frontier Safeguards workspace policy lists it as allowed storage.

    - `error_code: "external_storage_in_workspace_policy"`

  - `BetaStorageVerificationFailedErrorDetails object`

    The External Storage failed verification, so the request changed nothing. `failed_checks` lists what to fix.

    - `error_code: "storage_verification_failed"`

    - `failed_checks: array of BetaExternalStorageFailedCheck`

      One entry for each check that failed.

      - `check: "already_registered" or "assume_role" or "bucket_empty" or 33 more`

        Name of the check that failed, such as `versioning`, for code to branch on. New names may be added; `other` is a check this API does not name. The value is a name with no data of its own.

        - `"already_registered"`

        - `"assume_role"`

        - `"bucket_empty"`

        - `"bucket_not_confirmed"`

        - `"bucket_policy"`

        - `"bucket_settings"`

        - `"default_encryption"`

        - `"deletion_policy"`

        - `"encryption"`

        - `"grant_mismatch"`

        - `"key_usable"`

        - `"kms_key_refused"`

        - `"lifecycle_no_archive"`

        - `"lifecycle_rules"`

        - `"lifecycle_template"`

        - `"location_mismatch"`

        - `"object_lock"`

        - `"other"`

        - `"ownership_enforced"`

        - `"probe_failed"`

        - `"probe_object"`

        - `"probe_storage_class"`

        - `"public_access_block"`

        - `"region"`

        - `"replication"`

        - `"request_metrics"`

        - `"request_payment"`

        - `"transcripts_support"`

        - `"trust_ingest_role"`

        - `"trust_maintenance_role"`

        - `"trust_media_erasure_role"`

        - `"trust_read_role"`

        - `"trust_transcripts_role"`

        - `"trust_transcripts_verify_role"`

        - `"trust_verify_role"`

        - `"versioning"`

      - `message: string`

        What failed and how to fix it, in plain words.

      - `role: "ingest" or "maintenance" or "media_erasure" or 4 more or null`

        The part of your access grant that the check is about, such as `ingest`: on AWS, one of the IAM roles your setup created; on Google Cloud, the grant to one of Anthropic's service accounts. `null` when the check is not about one. New names may be added. The value is a name with no data of its own.

        - `"ingest"`

        - `"maintenance"`

        - `"media_erasure"`

        - `"read"`

        - `"transcripts"`

        - `"transcripts_verify"`

        - `"verify"`

    - `field: optional string or null`

      The request field at fault. Sent when the refused request is a Workspace's create or update.

  - `BetaExternalKeyNotFoundErrorDetails object`

    The organization has no active External Key with this ID. The message names the field.

    - `error_code: "external_key_not_found"`

  - `BetaExternalKeyProviderMismatchErrorDetails object`

    The External Key is held by a key management service that this endpoint does not take. The message names the field and the service it takes.

    - `error_code: "external_key_provider_mismatch"`

  - `BetaGCPProjectNotVerifiedErrorDetails object`

    The organization has not proved that it owns the Google Cloud project that holds the key or bucket. The message names the field.

    - `error_code: "gcp_project_not_verified"`

  - `BetaRegionNotSupportedErrorDetails object`

    The request names a region code that the control does not take from this organization. The message names the field.

    - `error_code: "region_not_supported"`

  - `BetaGCPProjectControlledByAnotherOrganizationErrorDetails object`

    Another organization has data controls turned on for this Google Cloud project, or turned them off recently. The message says how long to wait.

    - `error_code: "gcp_project_controlled_by_another_organization"`

  - `BetaStorageInUseErrorDetails object`

    The bucket is already in use, or was in use recently. Name a different bucket.

    - `error_code: "storage_in_use"`

  - `BetaCannotSignOutPrimaryOwnerErrorDetails object`

    The member is the organization's primary owner, whom no API key or token can sign out.

    - `error_code: "cannot_sign_out_primary_owner"`

  - `BetaCannotSignOutSelfErrorDetails object`

    The member is the user the API key or token belongs to.

    - `error_code: "cannot_sign_out_self"`

  - `BetaOrganizationNotEnrolledInBetaErrorDetails object`

    The beta that the endpoint requires is not enabled for the organization. The message names the beta value.

    - `error_code: "organization_not_enrolled_in_beta"`

  - `BetaCannotSignOutManagedMemberErrorDetails object`

    The member has the `managed` role, and this API key or token cannot sign them out. The error message says which keys and tokens can.

    - `error_code: "cannot_sign_out_managed_member"`

  - `BetaCannotSignOutMembershipAdminErrorDetails object`

    The member is a membership admin, and the person the API key or token belongs to is not allowed to sign out membership admins.

    - `error_code: "cannot_sign_out_membership_admin"`

  - `BetaCannotSignOutOwnerErrorDetails object`

    The member is an owner or has owner permissions, and this API key or token cannot sign them out. In a Claude Enterprise organization, an API key with the `write:members` scope can.

    - `error_code: "cannot_sign_out_owner"`

  - `BetaCannotSignOutPrivilegedMemberErrorDetails object`

    This OAuth token cannot sign out a membership admin or a member whose roles grant owner, user management, or identity and access management.

    - `error_code: "cannot_sign_out_privileged_member"`

  - `BetaApprovalRequiredErrorDetails object`

    Turning human review off needs Anthropic's approval for the organization, and the organization doesn't have it. Contact Anthropic support to request approval.

    - `error_code: "approval_required"`

    - `field: string`

      The request field that needs the approval.

  - `BetaExternalStorageNotAvailableErrorDetails object`

    External Storage isn't available for this Workspace, so only `internal` storage is accepted. The error's `message` says why.

    - `error_code: "external_storage_not_available"`

  - `BetaHumanReviewNotAvailableErrorDetails object`

    Human review can't be set as requested on this Workspace, so the request changed nothing. The error's `message` says what to do instead.

    - `error_code: "human_review_not_available"`

  - `BetaHumanReviewOnWithExternalStorageErrorDetails object`

    The request would leave the Workspace with `inference_data_privacy.safeguards_storage` set to External Storage and `inference_data_privacy.human_review` enabled. Anthropic doesn't offer human review of data in a customer's own storage. Set `human_review` to `disabled`, or `safeguards_storage` to `internal`.

    - `error_code: "human_review_on_with_external_storage"`

  - `BetaStorageCapacityReachedErrorDetails object`

    Anthropic has no room for this External Storage at the moment. Contact your Anthropic account team.

    - `error_code: "storage_capacity_reached"`

    - `field: string`

      The request field at fault.

  - `BetaStorageNotAttachableErrorDetails object`

    This External Storage can't be attached to the setting named in `field`. The error's `message` says why.

    - `error_code: "storage_not_attachable"`

    - `field: string`

      The request field at fault.

  - `BetaTranscriptsStorageRequiredErrorDetails object`

    The request would leave the Workspace with `inference_data_privacy.human_review` disabled and `inference_data_privacy.transcripts_storage` not set to External Storage. With human review disabled, the organization reviews its own flagged requests, and for this Workspace it can receive them only in that storage.

    - `error_code: "transcripts_storage_required"`

  - `BetaStorageAttachLimitReachedErrorDetails object`

    The Workspace has reached its limit of 100 different External Storage resources attached over its lifetime. Detached storage counts toward the limit until it is deleted.

    - `error_code: "storage_attach_limit_reached"`

  - `BetaStorageProfileStillRequiredErrorDetails object`

    This storage is bound to a different user profile from storage the Workspace has attached, or from active or draining storage it once had for safeguards data. Detaching storage the Workspace uses only for transcripts clears this. Detaching safeguards storage doesn't, so use a new Workspace instead.

    - `error_code: "storage_profile_still_required"`

  - `BetaStorageChangedConcurrentlyErrorDetails object`

    Another request changed this storage setting while this one was running, so this request left it as it is. Read the Workspace and send the request again if you still want the change.

    - `error_code: "storage_changed_concurrently"`

    - `field: string`

      The storage setting that changed.

  - `BetaWorkspaceChangedConcurrentlyErrorDetails object`

    Another request changed the Workspace, so this request left the setting named in `field` as it is. The error's `message` says which of this request's other changes are in place. Read the Workspace and send the request again if you still want the change.

    - `error_code: "workspace_changed_concurrently"`

    - `field: BetaWorkspaceChangedConcurrentlyField`

      The request field whose change was refused. Other values may be returned. The value is a name with no data of its own.

  - `BetaIPNotInAllowedRangeErrorDetails object`

    The organization's IP allowlist is enforced, and the request came from an address outside it or from an unknown address.

    - `error_code: "ip_not_in_allowed_range"`

  - `BetaIPAllowlistCannotRemoveLastRangeErrorDetails object`

    The list cannot be empty while it is enforced. Add a range, or turn enforcement off first.

    - `error_code: "ip_allowlist_cannot_remove_last_range"`

  - `BetaIPAllowlistDuplicateRangeErrorDetails object`

    Two elements of `ip_ranges` are the same network.

    - `error_code: "ip_allowlist_duplicate_range"`

    - `ip_range: string`

      The network, normalized.

  - `BetaIPAllowlistRangeTooBroadErrorDetails object`

    A range the request adds is broader than the API accepts.

    - `error_code: "ip_allowlist_range_too_broad"`

    - `ip_range: string`

      The range, normalized.

    - `min_prefix_length: number`

      The shortest prefix accepted for the range's IP version.

  - `BetaIPAllowlistTooManyChangesErrorDetails object`

    The request adds and removes more ranges than one request can. Make the change over several requests.

    - `added: number`

      The number of ranges the request adds.

    - `error_code: "ip_allowlist_too_many_changes"`

    - `max_changes: number`

      The most changes one request can make.

    - `removed: number`

      The number of ranges the request removes.

  - `BetaIPAllowlistTooManyRangesErrorDetails object`

    The list would grow past the most ranges it can hold.

    - `error_code: "ip_allowlist_too_many_ranges"`

    - `max_ranges: number`

      The most ranges the list can hold.

  - `BetaIPAllowlistWouldLockOutErrorDetails object`

    The list is enforced, and the new list leaves out the address the request came from.

    - `current_ip: string`

      The address the request came from.

    - `error_code: "ip_allowlist_would_lock_out"`

  - `BetaIPAllowlistChangesDisabledErrorDetails object`

    Anthropic sets this organization's IP allowlist, so only Anthropic support can change it.

    - `error_code: "ip_allowlist_changes_disabled"`

  - `BetaIPAllowlistBusyErrorDetails object`

    Other changes to the organization were in progress, so nothing was saved. Repeat the request.

    - `error_code: "ip_allowlist_busy"`

  - `BetaIPAllowlistVersionMismatchErrorDetails object`

    The list has changed since `ip_ranges_version` was read, so nothing was saved. Read the list again.

    - `error_code: "ip_allowlist_version_mismatch"`

  - `BetaReportPageTooLargeErrorDetails object`

    The requested page of the report has more usage than one page can hold. Send a lower `limit` and page through the rest.

    - `error_code: "report_page_too_large"`

  - `BetaTooManyReportGroupsErrorDetails object`

    A day in the report has usage in more groups than the report can return. The error message names the endpoint to use instead.

    - `error_code: "too_many_report_groups"`

  - `BetaSpendLimitsAdminAPIWritesNotEnabledErrorDetails object`

    The organization cannot retrieve, set or delete spend limits with an Admin API credential.

    - `error_code: "spend_limits_admin_api_writes_not_enabled"`

  - `BetaTooManyConnectorsErrorDetails object`

    The organization has more connectors than this endpoint can list or, with the `enabled` filter, more connector tool restrictions than it can filter by, and retrying will not help. The message says whether listing without `enabled` will.

    - `error_code: "too_many_connectors"`

  - `BetaTooManyConnectorRequestsErrorDetails object`

    There are more connector requests than this endpoint can read in one call, and retrying will not help. The message says which filter, if any, narrows the call.

    - `error_code: "too_many_connector_requests"`

  - `BetaConnectorPreviouslyRemovedErrorDetails object`

    The organization enabled this connector earlier and has since removed it, and only an owner in claude.ai can enable it again, which approves the Connector Request.

    - `error_code: "connector_previously_removed"`

  - `BetaConnectorRequestDeniedErrorDetails object`

    The Connector Request was denied and no member is waiting on it, so it cannot be approved. Enable the connector in claude.ai's settings, or remove any Connector Request Block and approve after a member asks again.

    - `error_code: "connector_request_denied"`

  - `BetaConnectorRequiresSetupErrorDetails object`

    Enabling the connector needs input that only claude.ai's settings can take, so it cannot be enabled through this API. An owner who enables it in claude.ai approves the Connector Request.

    - `error_code: "connector_requires_setup"`

    - `setup: "install_settings" or "oauth_client" or "organization_url" or 3 more`

      The input the connector needs: `url_choice`, a choice of URL; `organization_url`, an organization-specific URL; `oauth_client`, the organization's own OAuth client; `install_settings`, a choice of sign-in method or other install settings; `publisher_confirmation`, an owner's confirmation of its unverified publisher; `owner_account`, a signed-in owner's account. Values may be added, and any value means that an owner must enable the connector in claude.ai.

      - `"install_settings"`

      - `"oauth_client"`

      - `"organization_url"`

      - `"owner_account"`

      - `"publisher_confirmation"`

      - `"url_choice"`

  - `BetaConnectorUnavailableErrorDetails object`

    The connector cannot be enabled for the organization, through this API or in claude.ai: for example, the connector directory no longer lists it or does not offer it to the organization. Deny the Connector Request so that the members waiting on it are answered.

    - `error_code: "connector_unavailable"`

  - `BetaLegalAttestationRequiredErrorDetails object`

    The organization must accept legal terms each time it enables a connector, which only a signed-in owner can do, so the connector cannot be enabled through this API. An owner who enables it in claude.ai approves the Connector Request.

    - `error_code: "legal_attestation_required"`

  - `BetaBlockNotRemovedErrorDetails object`

    The connector was enabled and the Connector Request approved, but its Connector Request Block could not be removed. Repeat the request, or delete the block, to finish.

    - `error_code: "block_not_removed"`

  - `BetaConnectorRequestApprovedErrorDetails object`

    The Connector Request is already approved and no member is waiting on it, so it cannot be denied. Set a Connector Request Block if members should not be able to ask for the connector again.

    - `error_code: "connector_request_approved"`

  - `BetaBlockNotRecordedErrorDetails object`

    The members waiting on the connector were denied, but the Connector Request Block could not be recorded. Repeat the request to finish.

    - `error_code: "block_not_recorded"`

  - `BetaTagKeyNotListErrorDetails object`

    The tag key accepts any value, so this API does not list its values or add values to it. An owner can switch it to a list in claude.ai's settings.

    - `error_code: "tag_key_not_list"`

  - `BetaInvalidTagValueErrorDetails object`

    A tag value is not a string of 1 to 256 characters with no leading or trailing whitespace, no `anthropic:` prefix in any letter case, and no control, line-break, invisible or blank-looking characters. A project's tags also take `null`, which removes a key's value.

    - `error_code: "invalid_tag_value"`

  - `BetaTagKeyArchivedErrorDetails object`

    The tag key is archived. Values cannot be added to it, and a project's value for it can only be removed or sent back unchanged.

    - `error_code: "tag_key_archived"`

  - `BetaTooManyListedTagValuesErrorDetails object`

    The tag key already has the maximum number of active values on its list. Archive values in claude.ai's settings first.

    - `error_code: "too_many_listed_tag_values"`

  - `BetaTagValueArchivedErrorDetails object`

    The tag key accepts any value except the archived values on its list, and this is one of them, so only a project that already has it can keep it. Use another value.

    - `error_code: "tag_value_archived"`

  - `BetaTagValueNotOnListErrorDetails object`

    The tag key accepts only its active listed values, or the value the project already has. Add the value to the list first; an archived value must be made active again in claude.ai's settings.

    - `error_code: "tag_value_not_on_list"`

  - `BetaTooManyUnlistedTagValuesErrorDetails object`

    The tag key accepts any value and has reached its limit of different values that are not on its list. Use a value it has had before, use another tag key, or have an owner switch it to a list in claude.ai's settings and add the value to the list.

    - `error_code: "too_many_unlisted_tag_values"`

  - `BetaUnknownTagKeyErrorDetails object`

    A key in `tags` does not exactly match the name of one of the organization's tag keys (case-sensitive).

    - `error_code: "unknown_tag_key"`

  - `BetaRequestBodyTimeoutErrorDetails object`

    The request body did not finish arriving in time, so nothing was done. Send a smaller body, or send it over a faster connection.

    - `error_code: "request_body_timeout"`

  - `BetaSettingsDocumentLimitExceededErrorDetails object`

    The organization has reached its limit of settings documents, counting unused ones. An owner can remove unused documents in claude.ai. Deleting a group's settings or clearing the default settings also frees a document, if nothing else uses it. None of these works once the organization has also reached its settings history limit.

    - `error_code: "settings_document_limit_exceeded"`

  - `BetaSettingsHistoryLimitExceededErrorDetails object`

    The organization has reached its settings history limit, a cap on stored versions of its settings documents. Nothing in the API or claude.ai lowers the count, so contact support. Creating or deleting group settings, creating or clearing the default settings, and reordering are refused. Changing the mode still works, unless it would copy the organization settings into a new default.

    - `error_code: "settings_history_limit_exceeded"`

  - `BetaCMEKFeatureUnsupportedErrorDetails object`

    This stored settings document currently cannot be read or replaced. Contact support, or, if you no longer need these settings, delete the group's settings or clear the default.

    - `error_code: "cmek_feature_unsupported"`

  - `BetaRBACGroupManagedSettingsNotFoundErrorDetails object`

    This RBAC Group has no Claude Code managed settings.

    - `error_code: "rbac_group_managed_settings_not_found"`

  - `BetaRBACGroupOrderLimitExceededErrorDetails object`

    The RBAC Group order already has the most groups allowed. Delete another group's settings first.

    - `error_code: "rbac_group_order_limit_exceeded"`

  - `BetaRBACGroupNotFoundErrorDetails object`

    The RBAC Group is not one of the organization's groups.

    - `error_code: "rbac_group_not_found"`

  - `BetaSlackChannelSetUpSettingsRefusedErrorDetails object`

    The request set the channel up, and `settings` was then refused. The channel stays set up with every setting unset.

    - `error_code: "slack_channel_set_up_settings_refused"`

      A stable code that names the cause.

    - `slack_channel_id: string`

      The identifier of the channel the request set up, starting with `slch_`.

  - `BetaAPIKeyScopeMissingErrorDetails object`

    The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

    - `error_code: "api_key_scope_missing"`

  - `BetaClaudeTagWritesNotEnabledErrorDetails object`

    Changes through the Claude Tag API are not enabled for the organization.

    - `error_code: "claude_tag_writes_not_enabled"`

  - `BetaComplianceConfigurationRestrictedErrorDetails object`

    The organization's compliance configuration does not let Claude Tag store anything new.

    - `error_code: "compliance_configuration_restricted"`

  - `BetaOrganizationLevelScopedAPIKeyRequiredErrorDetails object`

    The credential is not a scoped API key that is bound at the organization level.

    - `error_code: "organization_level_scoped_api_key_required"`

  - `BetaEnvironmentNotFoundErrorDetails object`

    `settings.environment_id` names no Environment within the organization's reach.

    - `error_code: "environment_not_found"`

  - `BetaSlackChannelSetUpEnvironmentNotFoundErrorDetails object`

    `settings.environment_id` names no Environment within the organization's reach, and the request had set the channel up by then. The channel stays set up with every setting unset.

    - `error_code: "slack_channel_set_up_environment_not_found"`

    - `slack_channel_id: string`

      The identifier of the channel the request set up, starting with `slch_`.

  - `BetaSlackChannelSetUpSettingsConflictErrorDetails object`

    The request set the channel up, and something else then changed the channel or removed it. Nothing of `settings` was stored.

    - `error_code: "slack_channel_set_up_settings_conflict"`

      A stable code that names the cause.

    - `slack_channel_id: string`

      The identifier of the channel the request set up, starting with `slch_`.

  - `BetaBundleLimitExceededErrorDetails object`

    The organization has reached the limit on Bundles.

    - `error_code: "bundle_limit_exceeded"`

  - `BetaCMEKNotRuledOutErrorDetails object`

    The request is not supported for an organization that may use customer-managed encryption keys.

    - `error_code: "cmek_not_ruled_out"`

  - `BetaCMEKOperationUnsupportedErrorDetails object`

    The request is not supported for an organization that uses customer-managed encryption keys.

    - `error_code: "cmek_operation_unsupported"`

  - `BetaRemoteSessionsNotEnabledErrorDetails object`

    Remote sessions are not enabled for the organization.

    - `error_code: "remote_sessions_not_enabled"`

  - `BetaBundleAttachmentNotSupportedErrorDetails object`

    The Bundle has an attachment this API does not support editing, so the Bundle can be changed only in claude.ai.

    - `error_code: "bundle_attachment_not_supported"`

  - `BetaBundleOnCallErrorDetails object`

    This Bundle is managed in claude.ai and can't be changed through the API.

    - `error_code: "bundle_on_call"`

  - `BetaPluginLimitExceededErrorDetails object`

    The update adds an entry, and the list would hold more distinct entries than the limit.

    - `error_code: "plugin_limit_exceeded"`

  - `BetaPluginNotAvailableErrorDetails object`

    The update adds a Plugin that is not available to the organization.

    - `error_code: "plugin_not_available"`

    - `plugin_ids: array of string`

      Each identifier of the request that names no Plugin available to the organization, in the order sent.

  - `BetaRepositoryLimitExceededErrorDetails object`

    The update adds an entry, and the request or the Bundle would hold more than the limit.

    - `error_code: "repository_limit_exceeded"`

  - `BetaRepositoryNotAvailableErrorDetails object`

    An added entry names nothing available to the organization.

    - `error_code: "repository_not_available"`

    - `repositories: array of string`

      Each such entry as sent, in the order sent.

  - `BetaRepositoryReadOnlyErrorDetails object`

    An added entry of `repositories` would raise read-only access that the Bundle grants, and the request leaves `read_only_repositories` out.

    - `error_code: "repository_read_only"`

    - `repositories: array of string`

      Each such entry as sent, in the order sent.

  - `BetaRepositoryRenamedErrorDetails object`

    An added entry is a former name of a repository that is available to the organization.

    - `current_names: map[string]`

      Each such entry as sent, mapped to the repository's current entry.

    - `error_code: "repository_renamed"`

  - `BetaRepositoryWritableErrorDetails object`

    An added entry of `read_only_repositories` names a repository that the Bundle grants write access to, and the request leaves `repositories` out.

    - `error_code: "repository_writable"`

    - `repositories: array of string`

      Each such entry as sent, in the order sent.

  - `BetaCredentialAuthRequiredErrorDetails object`

    The update lets the credential match a request that it did not match before, or changes a setting in `auth`, and leaves the secret out.

    - `error_code: "credential_auth_required"`

  - `BetaCredentialHostNotAllowedErrorDetails object`

    The request includes a host that no credential may reach.

    - `error_code: "credential_host_not_allowed"`

  - `BetaCredentialHostRestrictedErrorDetails object`

    The organization has a network rule that blocks requests to a host in the request or requires approval for them.

    - `error_code: "credential_host_restricted"`

  - `BetaCredentialLimitExceededErrorDetails object`

    The Bundle holds as many credentials as it can. Only a create returns this.

    - `error_code: "credential_limit_exceeded"`

  - `BetaCredentialAlreadyExistsErrorDetails object`

    Another credential of the Bundle has the same `allowed_hosts` and `path_prefixes`.

    - `credential_id: string`

      That credential's identifier, starting with `apc_`.

    - `error_code: "credential_already_exists"`

  - `BetaCredentialHostInUseErrorDetails object`

    `allowed_hosts` covers a host that a read-only credential of the Bundle also covers.

    - `credential_id: string`

      That credential's identifier, starting with `apc_`.

    - `error_code: "credential_host_in_use"`

  - `BetaCredentialReadOnlyErrorDetails object`

    The credential is read-only: it is changed in claude.ai.

    - `error_code: "credential_read_only"`

  - `BetaClaudeTagCredentialsNotEnabledErrorDetails object`

    Bundle Credentials are not enabled for the organization. An organization owner can delete the credential in claude.ai.

    - `error_code: "claude_tag_credentials_not_enabled"`

  - `BetaDomainLimitExceededErrorDetails object`

    The Bundle holds as many Bundle Domains as it can. Only a create returns this.

    - `error_code: "domain_limit_exceeded"`

  - `BetaDomainAlreadyExistsErrorDetails object`

    Another Bundle Domain of the Bundle has the same `match` and `action`.

    - `domain_id: string`

      That Bundle Domain's identifier, starting with `apr_`.

    - `error_code: "domain_already_exists"`

  - `BetaDomainReadOnlyErrorDetails object`

    The Bundle Domain is read-only.

    - `error_code: "domain_read_only"`

### Error Object

- `ErrorObject = InvalidRequestErrorObject or AuthenticationErrorObject or BillingErrorObject or 6 more`

  - `InvalidRequestErrorObject object`

    - `type: "invalid_request_error"`

      The broad category of the error.

      default: invalid_request_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Invalid request

  - `AuthenticationErrorObject object`

    - `type: "authentication_error"`

      The broad category of the error.

      default: authentication_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Authentication error

  - `BillingErrorObject object`

    - `type: "billing_error"`

      The broad category of the error.

      default: billing_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Billing error

  - `PermissionErrorObject object`

    - `type: "permission_error"`

      The broad category of the error.

      default: permission_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Permission denied

  - `NotFoundErrorObject object`

    - `type: "not_found_error"`

      The broad category of the error.

      default: not_found_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Not found

  - `RateLimitErrorObject object`

    - `type: "rate_limit_error"`

      The broad category of the error.

      default: rate_limit_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Rate limited

  - `GatewayTimeoutErrorObject object`

    - `type: "timeout_error"`

      The broad category of the error.

      default: timeout_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Request timeout

  - `APIErrorObject object`

    - `type: "api_error"`

      The broad category of the error.

      default: api_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Internal server error

  - `OverloadedErrorObject object`

    - `type: "overloaded_error"`

      The broad category of the error.

      default: overloaded_error

    - `message: string`

      A human-readable explanation of the error. Its wording can change, so don't match on it.

      default: Overloaded

### Error Response

- `ErrorResponse object`

  - `type: "error"`

    default: error

  - `error: ErrorObject`

    - `InvalidRequestErrorObject object`

      - `type: "invalid_request_error"`

        The broad category of the error.

        default: invalid_request_error

      - `message: string`

        A human-readable explanation of the error. Its wording can change, so don't match on it.

        default: Invalid request

    - `AuthenticationErrorObject object`

      - `type: "authentication_error"`

        The broad category of the error.

        default: authentication_error

      - `message: string`

        A human-readable explanation of the error. Its wording can change, so don't match on it.

        default: Authentication error

    - `BillingErrorObject object`

      - `type: "billing_error"`

        The broad category of the error.

        default: billing_error

      - `message: string`

        A human-readable explanation of the error. Its wording can change, so don't match on it.

        default: Billing error

    - `PermissionErrorObject object`

      - `type: "permission_error"`

        The broad category of the error.

        default: permission_error

      - `message: string`

        A human-readable explanation of the error. Its wording can change, so don't match on it.

        default: Permission denied

    - `NotFoundErrorObject object`

      - `type: "not_found_error"`

        The broad category of the error.

        default: not_found_error

      - `message: string`

        A human-readable explanation of the error. Its wording can change, so don't match on it.

        default: Not found

    - `RateLimitErrorObject object`

      - `type: "rate_limit_error"`

        The broad category of the error.

        default: rate_limit_error

      - `message: string`

        A human-readable explanation of the error. Its wording can change, so don't match on it.

        default: Rate limited

    - `GatewayTimeoutErrorObject object`

      - `type: "timeout_error"`

        The broad category of the error.

        default: timeout_error

      - `message: string`

        A human-readable explanation of the error. Its wording can change, so don't match on it.

        default: Request timeout

    - `APIErrorObject object`

      - `type: "api_error"`

        The broad category of the error.

        default: api_error

      - `message: string`

        A human-readable explanation of the error. Its wording can change, so don't match on it.

        default: Internal server error

    - `OverloadedErrorObject object`

      - `type: "overloaded_error"`

        The broad category of the error.

        default: overloaded_error

      - `message: string`

        A human-readable explanation of the error. Its wording can change, so don't match on it.

        default: Overloaded

  - `request_id: string or null`

### Error Type

- `ErrorType = "invalid_request_error" or "authentication_error" or "billing_error" or 9 more`

  - `"invalid_request_error"`

  - `"authentication_error"`

  - `"billing_error"`

  - `"permission_error"`

  - `"not_found_error"`

  - `"rate_limit_error"`

  - `"timeout_error"`

  - `"api_error"`

  - `"overloaded_error"`

  - `"memory_precondition_failed_error"`

  - `"memory_path_conflict_error"`

  - `"conflict_error"`

### Gateway Timeout Error Object

- `GatewayTimeoutErrorObject object`

  - `type: "timeout_error"`

    The broad category of the error.

    default: timeout_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Request timeout

### Human Review Exemption Not Approved Error Details

- `HumanReviewExemptionNotApprovedErrorDetails object`

  - `error_code: "human_review_exemption_not_approved"`

### Inference Geo Required Error Details

- `InferenceGeoRequiredErrorDetails object`

  - `error_code: "inference_geo_required"`

### Invalid Request Error Object

- `InvalidRequestErrorObject object`

  - `type: "invalid_request_error"`

    The broad category of the error.

    default: invalid_request_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Invalid request

### Linked Billing Required Error Details

- `LinkedBillingRequiredErrorDetails object`

  - `error_code: "linked_billing_required"`

### Linked Organization Billing Unavailable Error Details

- `LinkedOrganizationBillingUnavailableErrorDetails object`

  - `error_code: "linked_organization_billing_unavailable"`

### Linked Organization Spend Limit Reached Error Details

- `LinkedOrganizationSpendLimitReachedErrorDetails object`

  - `error_code: "linked_organization_spend_limit_reached"`

### Not Found Error Object

- `NotFoundErrorObject object`

  - `type: "not_found_error"`

    The broad category of the error.

    default: not_found_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Not found

### Organization Media URLs Disabled Error Details

- `OrganizationMediaURLsDisabledErrorDetails object`

  - `error_code: "organization_media_urls_disabled"`

### Organization On Hold Error Details

- `OrganizationOnHoldErrorDetails object`

  - `error_code: "organization_on_hold"`

  - `appeal_url: optional string or null`

### Organization Type Not Supported Error Details

- `OrganizationTypeNotSupportedErrorDetails object`

  - `error_code: "organization_type_not_supported"`

### Organization URL Fetch Disabled Error Details

- `OrganizationURLFetchDisabledErrorDetails object`

  - `error_code: "organization_url_fetch_disabled"`

### Overloaded Error Object

- `OverloadedErrorObject object`

  - `type: "overloaded_error"`

    The broad category of the error.

    default: overloaded_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Overloaded

### Parent Organization Required Error Details

- `ParentOrganizationRequiredErrorDetails object`

  - `error_code: "parent_organization_required"`

### Permission Error Object

- `PermissionErrorObject object`

  - `type: "permission_error"`

    The broad category of the error.

    default: permission_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Permission denied

### Ramp Limit Exceeded Error Details

- `RampLimitExceededErrorDetails object`

  - `error_code: "ramp_limit_exceeded"`

### Rate Limit Error Object

- `RateLimitErrorObject object`

  - `type: "rate_limit_error"`

    The broad category of the error.

    default: rate_limit_error

  - `message: string`

    A human-readable explanation of the error. Its wording can change, so don't match on it.

    default: Rate limited

### Request Body Encoding Invalid Error Details

- `RequestBodyEncodingInvalidErrorDetails object`

  - `error_code: "request_body_encoding_invalid"`

### Request Body Encoding Unsupported Error Details

- `RequestBodyEncodingUnsupportedErrorDetails object`

  - `error_code: "request_body_encoding_unsupported"`

### Request Body Too Large After Decoding Error Details

- `RequestBodyTooLargeAfterDecodingErrorDetails object`

  - `error_code: "request_body_too_large_after_decoding"`

### Request JSON Values Limit Exceeded Error Details

- `RequestJSONValuesLimitExceededErrorDetails object`

  - `error_code: "request_json_values_limit_exceeded"`

### Sandbox Egress Restricted Error Details

- `SandboxEgressRestrictedErrorDetails object`

  - `error_code: "sandbox_egress_restricted"`

### Skill Name Taken Error Details

- `SkillNameTakenErrorDetails object`

  - `error_code: "skill_name_taken"`

  - `skill_name: string`

### Storage Not Approved Error Details

- `StorageNotApprovedErrorDetails object`

  - `error_code: "storage_not_approved"`

### Storage Not Ready Error Details

- `StorageNotReadyErrorDetails object`

  - `error_code: "storage_not_ready"`

### Unsupported Charset Error Details

- `UnsupportedCharsetErrorDetails object`

  - `error_code: "unsupported_charset"`

### Workspace Human Review Disabled Error Details

- `WorkspaceHumanReviewDisabledErrorDetails object`

  - `error_code: "workspace_human_review_disabled"`

## Errors

### access_transparency_not_approved

HTTP status 400

- `error_code: "access_transparency_not_approved"`

  Access Transparency applies to this request, and Anthropic has not approved Access Transparency for the request's user profile or, if there is none, for the organization. Use an approved user profile, use a workspace without Access Transparency if your organization has one, or contact Anthropic support.

  - `details: AccessTransparencyNotApprovedErrorDetails`

    - `error_code: "access_transparency_not_approved"`

### access_transparency_required

HTTP status 400

- `error_code: "access_transparency_required"`

  The request needs Access Transparency, which is off, and can't turn it on. The error's `message` says what to do next.

  - `details: AccessTransparencyRequiredErrorDetails`

    - `error_code: "access_transparency_required"`

### claude_code_key_creator_not_member

HTTP status 400

- `error_code: "claude_code_key_creator_not_member"`

  The API key belongs to the Claude Code workspace, and the user who created it is no longer a member of the organization or of that workspace.

  - `details: ClaudeCodeKeyCreatorNotMemberErrorDetails`

    - `error_code: "claude_code_key_creator_not_member"`

### claude_code_version_too_old

HTTP status 400

- `error_code: "claude_code_version_too_old"`

  The request comes from a Claude Code version older than the minimum that the requested model or the organization requires. Update Claude Code, then retry.

  - `details: ClaudeCodeVersionTooOldErrorDetails`

    - `error_code: "claude_code_version_too_old"`

### cmek_key_disabled

HTTP status 400

- `error_code: "cmek_key_disabled"`

  The workspace's customer-managed encryption key is disabled or revoked. Re-enable the key, then retry.

  - `details: CMEKKeyDisabledErrorDetails`

    - `error_code: "cmek_key_disabled"`

### cmek_key_network_blocked

HTTP status 400

- `error_code: "cmek_key_network_blocked"`

  The key management service's network access controls blocked the request to the workspace's customer-managed encryption key. The key itself may be healthy.

  - `details: CMEKKeyNetworkBlockedErrorDetails`

    - `error_code: "cmek_key_network_blocked"`

### cmek_not_approved

HTTP status 400

- `error_code: "cmek_not_approved"`

  Anthropic has not approved customer-managed encryption keys for the organization, project or user profile this request applies to, or has paused or withdrawn its approval. If you did not expect this, contact Anthropic.

  - `details: CMEKNotApprovedErrorDetails`

    - `error_code: "cmek_not_approved"`

### human_review_exemption_not_approved

HTTP status 400

- `error_code: "human_review_exemption_not_approved"`

  Human review is off for this request, and Anthropic has not approved that for the user profile the request names or, if none is named or attached to the workspace, for the organization. Name an approved user profile, use a workspace with human review on, or contact Anthropic support.

  - `details: HumanReviewExemptionNotApprovedErrorDetails`

    - `error_code: "human_review_exemption_not_approved"`

### inference_geo_required

HTTP status 400

- `error_code: "inference_geo_required"`

  The request sets no `inference_geo`, and its workspace has no default inference geo that the request can use. Set `inference_geo` on the request, or set the workspace's default.

  - `details: InferenceGeoRequiredErrorDetails`

    - `error_code: "inference_geo_required"`

### organization_on_hold

HTTP status 400

- `error_code: "organization_on_hold"`

  Anthropic has disabled the organization for trust and safety reasons. An organization disabled for any other reason, such as billing, does not get this code. `appeal_url`, when present, is where the organization can appeal.

  - `details: OrganizationOnHoldErrorDetails`

    - `error_code: "organization_on_hold"`

    - `appeal_url: optional string or null`

### organization_type_not_supported

HTTP status 400

- `error_code: "organization_type_not_supported"`

  The endpoint does not support the organization's type. Each endpoint's description says which organization types it supports.

  - `details: OrganizationTypeNotSupportedErrorDetails`

    - `error_code: "organization_type_not_supported"`

### organization_url_fetch_disabled

HTTP status 400

- `error_code: "organization_url_fetch_disabled"`

  Anthropic has turned off URL image and document sources, the `web_fetch` tool and `mcp_servers` for the organization, so the request cannot use them.

  - `details: OrganizationURLFetchDisabledErrorDetails`

    - `error_code: "organization_url_fetch_disabled"`

### parent_organization_required

HTTP status 400

- `error_code: "parent_organization_required"`

  The endpoint serves only organizations that belong to a parent organization, and this organization belongs to none.

  - `details: ParentOrganizationRequiredErrorDetails`

    - `error_code: "parent_organization_required"`

### request_body_encoding_invalid

HTTP status 400

- `error_code: "request_body_encoding_invalid"`

  The request body is not valid for its `Content-Encoding`.

  - `details: RequestBodyEncodingInvalidErrorDetails`

    - `error_code: "request_body_encoding_invalid"`

### request_body_encoding_unsupported

HTTP status 400

- `error_code: "request_body_encoding_unsupported"`

  The request's `Content-Encoding` is not supported.

  - `details: RequestBodyEncodingUnsupportedErrorDetails`

    - `error_code: "request_body_encoding_unsupported"`

### request_json_values_limit_exceeded

HTTP status 400

- `error_code: "request_json_values_limit_exceeded"`

  The request body holds more JSON values than the limit. Each string, number, boolean, null, array and object counts, at any depth; object keys do not. Send a request with fewer values.

  - `details: RequestJSONValuesLimitExceededErrorDetails`

    - `error_code: "request_json_values_limit_exceeded"`

### storage_not_approved

HTTP status 400

- `error_code: "storage_not_approved"`

  Anthropic has not approved keeping data in a customer-owned storage bucket for the organization, project or user profile this request applies to, or has paused or withdrawn its approval. If you did not expect this, contact Anthropic.

  - `details: StorageNotApprovedErrorDetails`

    - `error_code: "storage_not_approved"`

### unsupported_charset

HTTP status 400

- `error_code: "unsupported_charset"`

  The request's `Content-Type` header names a charset other than UTF-8, ISO-8859-1 or US-ASCII. Send the request with no charset, or with one of these.

  - `details: UnsupportedCharsetErrorDetails`

    - `error_code: "unsupported_charset"`

### workspace_human_review_disabled

HTTP status 400

- `error_code: "workspace_human_review_disabled"`

  The request's Workspace has Human Review turned off, and this operation is not available there. Use a Workspace with Human Review on.

  - `details: WorkspaceHumanReviewDisabledErrorDetails`

    - `error_code: "workspace_human_review_disabled"`

### linked_organization_billing_unavailable

HTTP status 402

- `error_code: "linked_organization_billing_unavailable"`

  Anthropic cannot currently bill the organization linked to the request's user profile, for a reason that lies with that organization's own account. The response does not say what the reason is.

  - `details: LinkedOrganizationBillingUnavailableErrorDetails`

    - `error_code: "linked_organization_billing_unavailable"`

### linked_organization_spend_limit_reached

HTTP status 402

- `error_code: "linked_organization_spend_limit_reached"`

  The organization linked to the request's user profile has reached a spend limit that it set, or lacks credit for the request. The response does not say which applies.

  - `details: LinkedOrganizationSpendLimitReachedErrorDetails`

    - `error_code: "linked_organization_spend_limit_reached"`

### linked_billing_required

HTTP status 403

- `error_code: "linked_billing_required"`

  The organization can only send requests that are billed to a customer through Linked billing. This request doesn't bill a user profile, or it bills one that's linked to the organization itself. Set `billing_policy.bill_to` to `"user_profile"` and name the customer's user profile in the `anthropic-user-profile-id` header.

  - `details: LinkedBillingRequiredErrorDetails`

    - `error_code: "linked_billing_required"`

### organization_media_urls_disabled

HTTP status 403

- `error_code: "organization_media_urls_disabled"`

  An admin of the organization has turned off URL sources in the Console, so the request cannot give an image or document by URL.

  - `details: OrganizationMediaURLsDisabledErrorDetails`

    - `error_code: "organization_media_urls_disabled"`

### sandbox_egress_restricted

HTTP status 403

- `error_code: "sandbox_egress_restricted"`

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

  - `details: SandboxEgressRestrictedErrorDetails`

    - `error_code: "sandbox_egress_restricted"`

### skill_name_taken

HTTP status 409

- `error_code: "skill_name_taken"`

  One of the Plugin's skills has the name of an organization skill that this API does not list. `skill_name` is that name.

  - `details: SkillNameTakenErrorDetails`

    - `error_code: "skill_name_taken"`

    - `skill_name: string`

### request_body_too_large_after_decoding

HTTP status 413

- `error_code: "request_body_too_large_after_decoding"`

  The compressed request body exceeds the request size limit once decoded.

  - `details: RequestBodyTooLargeAfterDecodingErrorDetails`

    - `error_code: "request_body_too_large_after_decoding"`

### contract_spend_limit_reached

HTTP status 429

- `error_code: "contract_spend_limit_reached"`

  The organization has reached the spend limit of its contract.

  - `details: ContractSpendLimitReachedErrorDetails`

    - `error_code: "contract_spend_limit_reached"`

### enforced_spend_limit_reached

HTTP status 429

- `error_code: "enforced_spend_limit_reached"`

  The organization has crossed the monthly API usage threshold of its API tier.

  - `details: EnforcedSpendLimitReachedErrorDetails`

    - `error_code: "enforced_spend_limit_reached"`

### ramp_limit_exceeded

HTTP status 429

- `error_code: "ramp_limit_exceeded"`

  The request would exceed a ramp limit, which caps how fast usage can grow. Retry after the time in the `retry-after` header.

  - `details: RampLimitExceededErrorDetails`

    - `error_code: "ramp_limit_exceeded"`

### authorization_check_inconclusive

HTTP status 503

- `error_code: "authorization_check_inconclusive"`

  A required authorization check could not be completed for this request, and retrying will not help. Contact Anthropic support.

  - `details: AuthorizationCheckInconclusiveErrorDetails`

    - `error_code: "authorization_check_inconclusive"`

### authorization_check_unavailable

HTTP status 503

- `error_code: "authorization_check_unavailable"`

  One of the organization's approvals from Anthropic could not be read right now, so nothing was done. Retry, after the `Retry-After` delay if the response gives one.

  - `details: AuthorizationCheckUnavailableErrorDetails`

    - `error_code: "authorization_check_unavailable"`

### cmek_context_unavailable

HTTP status 503

- `error_code: "cmek_context_unavailable"`

  The workspace's encryption settings could not be read, so the request was refused. Retry in a few minutes.

  - `details: CMEKContextUnavailableErrorDetails`

    - `error_code: "cmek_context_unavailable"`

### cmek_key_unreachable

HTTP status 503

- `error_code: "cmek_key_unreachable"`

  The workspace's customer-managed encryption key could not be reached. Retry the request; if this continues, check that the key is available in your key management service, or contact Anthropic support.

  - `details: CMEKKeyUnreachableErrorDetails`

    - `error_code: "cmek_key_unreachable"`

### storage_not_ready

HTTP status 503

- `error_code: "storage_not_ready"`

  This workspace's storage isn't ready. Try again in a minute. If it still isn't ready after 10 minutes, check its status under Storage destinations in the Claude Console, then contact your Anthropic account team.

  - `details: StorageNotReadyErrorDetails`

    - `error_code: "storage_not_ready"`
