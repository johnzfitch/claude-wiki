---
title: "User Profiles - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/user_profiles"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-14T06:31:04Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)
2.  [Beta](platform-claude-com-http-beta.md)

# User Profiles

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

Register the end customers that your platform serves, so each request can name who it's for. To get started, see the [User profiles guide](../Other/manage-claude-user-profiles.md).

##### [Create User Profile](platform-claude-com-http-beta-user-profiles-create.md)

POST/v1/user_profiles

Register one of your end customers and get the ID to send on the requests you make for them.

##### [List User Profiles](platform-claude-com-http-beta-user-profiles-list.md)

GET/v1/user_profiles

List the user profiles in your organization, newest first by default.

##### [Get User Profile](platform-claude-com-http-beta-user-profiles-retrieve.md)

GET/v1/user_profiles/{user_profile_id}

Get a user profile by ID to check the details stored for it.

##### [Update User Profile](platform-claude-com-http-beta-user-profiles-update.md)

POST/v1/user_profiles/{user_profile_id}

Change the details of a user profile, leaving the fields that you don't send as they are.

##### [Delete User Profile](https://platform.claude.com/docs/en/api/http/beta/user_profiles/delete)

DELETE/v1/user_profiles/{user_profile_id}

Delete a user profile, for example when the end customer closes their account.

##### [Create Enrollment URL](platform-claude-com-http-beta-user-profiles-create-enrollment-url.md)

POST/v1/user_profiles/{user_profile_id}/enrollment_url

Create a link that sends the profile's end customer to the Verification Portal from Claude Platform on AWS.

##### Models



BetaDeletedUserProfile object{ type: "user_profile_deleted", id }



type: "user_profile_deleted"



Object type. Always `user_profile_deleted`.

id: string



Identifier of the deleted user profile, prefixed `uprof_`.



BetaUserProfile object{ type: "user_profile", id, access_type, 9 more }



A record of an entity that the platform serves through the API, such as an end-user of the platform's product or a company that the platform resells Claude access to.

A Messages, Message Batches or token counting request can send a profile's `id` in the `anthropic-user-profile-id` header to attribute the request to that entity.



BetaUserProfileCyberProgram object{ requirements, status, tiers }



A user profile's standing in the Cyber Verification Program, which relaxes cyber safeguards for requests that name the profile.



BetaUserProfileCyberRequirements object{ data_retention, human_review }



What a request that names the profile must allow to get the relaxed safeguards of the profile's `active` tiers. A field reads `true` when at least one of those tiers has the requirement and Anthropic has not waived it on that tier for the profile. A request that does not meet a requirement is still served, without the relaxed safeguards of the tiers that have it. The values differ between profiles and can change, so read them rather than assuming them.

data_retention: boolean



Whether Anthropic must be able to retain the request's inference data.

human_review: boolean



Whether Anthropic personnel must be allowed to review the data retained from the request.



BetaUserProfileCyberTier object{ status }



One tier of the Cyber Verification Program.



status: "active" or "inactive"



`active` when the tier applies to the profile, otherwise `inactive`. The response does not say why a tier is `inactive`: it can be in review, declined, withdrawn, never applied for, or approved but not applied to this profile.

One of the following:

"active"



"inactive"





BetaUserProfileEfsFeature object{ status }



One feature of Enterprise Frontier Safeguards.



status: "active" or "inactive"



`active` when Anthropic has approved the entity the profile represents to use the feature, otherwise `inactive`. `active` does not mean that the feature is set up or switched on, which is a separate step.

One of the following:

"active"



"inactive"





BetaUserProfileEfsProgram object{ features, status }



A user profile's standing in Enterprise Frontier Safeguards, a program under which Anthropic approves the entity the profile represents and may approve any of the program's features.



features: map\[[BetaUserProfileEfsFeature](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_efs_feature) { status }\]



The program's features, keyed by feature: `data_retention_exemption` (use of models that normally require data retention, without the data being retained), `cmek` (customer-managed encryption keys) and `storage` (customer-owned storage). Every feature that the caller's organization may read has a key, whether or not it is approved; a missing key does not mean that the feature is inactive. Anthropic may add features; ignore a key you do not recognize.



status: "active" or "inactive"



`active` when Anthropic has approved the entity the profile represents to use the feature, otherwise `inactive`. `active` does not mean that the feature is set up or switched on, which is a separate step.

One of the following:

"active"



"inactive"





status: [BetaUserProfileProgramStatus](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_program_status)



Anthropic's decision on the entity the profile represents: `pending` while it is awaited, `active` once Anthropic has approved the entity for the program, or `rejected` once Anthropic has declined or has removed the entity from the program. `active` does not mean that any one feature is approved: read the feature you need in `features`.

One of the following:

"active"



The profile is in the program.

"pending"



The profile is not in the program yet, and something is still awaited.

"rejected"



The profile is not in the program and nothing is awaited: Anthropic has declined, or has withdrawn an earlier approval.



BetaUserProfileEnforcementAction = [BetaUserProfileEnforcementActionRestriction](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_enforcement_action_restriction) or [BetaUserProfileEnforcementActionBan](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_enforcement_action_ban)



A limit Anthropic has placed on the entity this profile represents and not yet resolved, discriminated by `type`: `restriction` or `ban`. More types may be added; read a `type` you do not recognize as `restriction`.

One of the following:



BetaUserProfileEnforcementActionBan object{ type: "ban", id, action, 3 more }



Anthropic has stopped serving the end user where the ban applies and does not plan to serve them there again.

type: "ban"



id: string



The action's ID (`enac_...`), stable while the action is open.

action: [BetaUserProfileEnforcementActionNextStep](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_enforcement_action_next_step) or null



Always `null`: the end user cannot clear a ban.



expires_at: string or null



Always `null`: a ban has no end date.

formatdate-time



opened_at: string



When Anthropic opened the action, in RFC 3339 format.

formatdate-time



reason: [BetaUserProfileEnforcementActionReason](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_enforcement_action_reason)



Why Anthropic placed the limit: `unsupported_region`, `fraud_or_abuse`, `high_harm`, `usage_policy_violation`, `account_compromise` or `unspecified`.

One of the following:

"unsupported_region"



"fraud_or_abuse"



"high_harm"



"usage_policy_violation"



"account_compromise"



"unspecified"



BetaUserProfileEnforcementActionNextStep = "verify"



The next step on this enforcement action: `verify` means the end user can clear the action by passing an identity check. More values may be added; read a value you do not recognize as `null`.



BetaUserProfileEnforcementActionReason = "unsupported_region" or "fraud_or_abuse" or "high_harm" or 3 more



Why Anthropic placed this enforcement action: `unsupported_region`, `fraud_or_abuse`, `high_harm`, `usage_policy_violation`, `account_compromise` or `unspecified`. More values may be added; read a value you do not recognize as `unspecified`.

One of the following:

"unsupported_region"



"fraud_or_abuse"



"high_harm"



"usage_policy_violation"



"account_compromise"



"unspecified"





BetaUserProfileEnforcementActionRestriction object{ type: "restriction", id, action, 3 more }



Anthropic has limited how it serves the end user until the action is resolved. The end user may still be served in part.



BetaUserProfileEnforcementStatus = "unrestricted" or "pending" or "restricted" or "banned"



Anthropic's enforcement status of this profile: `unrestricted`, `pending`, `restricted` or `banned`. More values may be added; read a value you do not recognize as `restricted`.

One of the following:

"unrestricted"



"pending"



"restricted"



"banned"





BetaUserProfileEnrollmentURL object{ type: "enrollment_url", expires_at, url }



A URL to give to the entity that a user profile represents, so that the entity can enroll in a program.

type: "enrollment_url"



Object type. Always `enrollment_url`.



expires_at: string



When this enrollment URL expires, in RFC 3339 format.

formatdate-time

url: string



Enrollment URL to send to the end user. Valid until `expires_at`.



BetaUserProfileExternalUserDetails object{ account_status, country, email_hash, 4 more }



Details about the entity this profile represents, as the platform states them. Anthropic does not verify them. Every field is present, `null` until the platform supplies a value.



BetaUserProfileExternalUserDetailsParams object{ account_status, country, email_hash, 4 more }





BetaUserProfilePolicyAttestation = [BetaUserProfilePolicyAttestationListMatch](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_policy_attestation_list_match) or [BetaUserProfilePolicyAttestationDefinition](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_policy_attestation_definition) or [BetaUserProfilePolicyAttestationUnspecified](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_policy_attestation_unspecified)



A recorded policy attestation and how the platform established it, discriminated by `type`: `list`, `policy` or `unspecified`. Treat a `type` you do not recognize as `unspecified`; more may be added.

One of the following:



BetaUserProfilePolicyAttestationDefinition object{ type: "policy" }



The platform itself applied the definition in the attestation key's policy. Only platforms that Anthropic has approved to apply the definition themselves may use this type. Others use `list`.

type: "policy"





BetaUserProfilePolicyAttestationListMatch object{ type: "list", eligibility_list_id }



The platform found the end customer in a version of the attestation key's eligibility list.

type: "list"



eligibility_list_id: string



ID of the version of the attestation key's eligibility list in which the platform found the end customer, prefixed `elst_`.



BetaUserProfilePolicyAttestationParams = [BetaUserProfilePolicyAttestationListMatch](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_policy_attestation_list_match) or [BetaUserProfilePolicyAttestationDefinition](platform-claude-com-http-beta-user-profiles.md#beta_user_profile_policy_attestation_definition)



A policy attestation to record and how the platform established it, discriminated by `type`: `list` or `policy`.

One of the following:



BetaUserProfilePolicyAttestationListMatch object{ type: "list", eligibility_list_id }



The platform found the end customer in a version of the attestation key's eligibility list.

type: "list"



eligibility_list_id: string



ID of the version of the attestation key's eligibility list in which the platform found the end customer, prefixed `elst_`.



BetaUserProfilePolicyAttestationDefinition object{ type: "policy" }



The platform itself applied the definition in the attestation key's policy. Only platforms that Anthropic has approved to apply the definition themselves may use this type. Others use `list`.

type: "policy"





BetaUserProfilePolicyAttestationUnspecified object{ type: "unspecified" }



The attestation was recorded without saying how it was established.

type: "unspecified"





BetaUserProfileProgramStatus = "active" or "pending" or "rejected"



A user profile's status in a program. Each program's `status` field says what the values mean there.

One of the following:

"active"



The profile is in the program.

"pending"



The profile is not in the program yet, and something is still awaited.

"rejected"



The profile is not in the program and nothing is awaited: Anthropic has declined, or has withdrawn an earlier approval.



BetaUserProfilePrograms object{ cyber, efs }



A user profile's standing in each program. A program is a set of capabilities or exemptions that Anthropic approves for the entity the profile represents. A program reads `null` when the profile has no status in it, when the caller's organization is not entitled to read programs, or when the response does not report that program. Retrieving the profile reports every program. Anthropic may add programs; ignore a key you do not recognize.

#### User Profiles[Action URLs](https://platform.claude.com/docs/en/api/http/beta/user_profiles/action_urls)

##### [Create Action URL](https://platform.claude.com/docs/en/api/http/beta/user_profiles/action_urls/create)

POST/v1/user_profiles/{user_profile_id}/action_urls

Create a link that sends the profile's end customer to the Verification Portal.

#### User Profiles[Eligibility Lists](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists)

##### [List Eligibility Lists](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists/list)

GET/v1/user_profiles/eligibility_lists

Requires `anthropic-beta: ``platform-efs-attestation-2026-11-05`. Learn [how to send beta headers](beta-headers.md).

List the versions of the eligibility list that `policy` names, newest first. To learn whether the newest version has changed from the one you hold, send `limit=1` and compare the `id`. Only platforms that Anthropic has approved for this can call it.

##### [Get Eligibility List](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists/retrieve)

GET/v1/user_profiles/eligibility_lists/{eligibility_list_id}

Requires `anthropic-beta: ``platform-efs-attestation-2026-11-05`. Learn [how to send beta headers](beta-headers.md).

Read one version of an eligibility list. Only platforms that Anthropic has approved for this can call it.

##### [Download Eligibility List](https://platform.claude.com/docs/en/api/http/beta/user_profiles/eligibility_lists/download)

GET/v1/user_profiles/eligibility_lists/{eligibility_list_id}/content

Requires `anthropic-beta: ``platform-efs-attestation-2026-11-05`. Learn [how to send beta headers](beta-headers.md).

Download the file of one version of an eligibility list. Compare the copy's length and SHA-256 with the version's `file.size_bytes` and `file.sha256`, and download again if either differs. Only platforms that Anthropic has approved for this can call it.

#### User ProfilesProvidersGoogle[Data Controls](https://platform.claude.com/docs/en/api/http/beta/user_profiles/providers/google/data_controls)

##### [Get Google-Managed Data Controls](https://platform.claude.com/docs/en/api/http/beta/user_profiles/providers/google/data_controls/retrieve)

GET/v1/user_profiles/{user_profile_id}/providers/google/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Get the profile's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

##### [Update Google-Managed Data Controls](https://platform.claude.com/docs/en/api/http/beta/user_profiles/providers/google/data_controls/update)

POST/v1/user_profiles/{user_profile_id}/providers/google/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.
