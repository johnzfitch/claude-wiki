---
title: "User Profiles (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/user_profiles
description: "Register the end customers that your platform serves, so each request can name who it's for."
updated: 2026-12-14
---

# User Profiles (Beta)

Register the end customers that your platform serves, so each request can name who it's for. To get started, see the [User profiles guide](../../api-guides/manage-claude/user-profiles.md).

## Create User Profile

**POST** `/v1/user_profiles`

Register one of your end customers and get the ID to send on the requests you make for them.

See the [User profiles guide](../../api-guides/manage-claude/user-profiles.md#create-a-profile-for-each-end-customer) for what to send.

[Parameters, response and examples](user-profiles/create.md)

## List User Profiles

**GET** `/v1/user_profiles`

List the user profiles in your organization, newest first by default.

See the [User profiles guide](../../api-guides/manage-claude/user-profiles.md) for how to set up and manage profiles.

[Parameters, response and examples](user-profiles/list.md)

## Get User Profile

**GET** `/v1/user_profiles/{user_profile_id}`

Get a user profile by ID to check the details stored for it.

See the [User profiles guide](../../api-guides/manage-claude/user-profiles.md) for how to set up and manage profiles.

[Parameters, response and examples](user-profiles/retrieve.md)

## Update User Profile

**POST** `/v1/user_profiles/{user_profile_id}`

Change the details of a user profile, leaving the fields that you don't send as they are.

See the [User profiles guide](../../api-guides/manage-claude/user-profiles.md#update-a-profile) for how each field is updated.

[Parameters, response and examples](user-profiles/update.md)

## Delete User Profile

**DELETE** `/v1/user_profiles/{user_profile_id}`

Delete a user profile, for example when the end customer closes their account.

Stop sending the profile's ID first. See the [User profiles guide](../../api-guides/manage-claude/user-profiles.md#delete-a-profile) for what happens after a delete.

[Parameters, response and examples](user-profiles/delete.md)

## Create Enrollment URL

**POST** `/v1/user_profiles/{user_profile_id}/enrollment_url`

Create a link that sends the profile's end customer to the Verification Portal from Claude Platform on AWS.

On the Claude API, create an action URL instead. See [Send an end customer a link to the Verification Portal](../../api-guides/manage-claude/user-profiles-verification-portal.md) for when to create the link and what the end customer sees.

[Parameters, response and examples](user-profiles/create-enrollment-url.md)

## Domain types

### Beta Deleted User Profile

- `BetaDeletedUserProfile object`
  - `type: "user_profile_deleted"`

    Object type. Always `user_profile_deleted`.

  - `user_profile_id: string`

    Identifier of the deleted user profile, prefixed `uprof_`.

  - `id: string`

    **Deprecated**: Use `user_profile_id` instead; `id` always has the same value.

    Identifier of the deleted user profile, prefixed `uprof_`.

### Beta User Profile

- `BetaUserProfile object`

  A record of an entity that the platform serves through the API, such as an end-user of the platform's product or a company that the platform resells Claude access to.

  A Messages, Message Batches or token counting request can send a profile's `id` in the `anthropic-user-profile-id` header to attribute the request to that entity.

  - `type: "user_profile"`

    Object type. Always `user_profile`.

  - `id: string`

    Unique identifier for this user profile, prefixed `uprof_`.

  - `access_type: "application" or "passthrough"`

    How the platform uses the API for this entity: `application` (default) or `passthrough`. Absent under the legacy `user-profiles-2026-03-24` beta header.

    - `"application"`

      The user profile represents an individual end-user of a product that the platform builds on the API. New profiles get this value by default.

    - `"passthrough"`

      The user profile represents a company that the platform resells Claude access to.

  - `created_at: string`

    When this user profile was created, in RFC 3339 format.

    format: date-time

  - `enforcement_actions: array of BetaUserProfileEnforcementAction`

    The enforcement actions open on this profile; empty when none is open. Absent under the `user-profiles-2026-09-04` and earlier beta headers.

    - `BetaUserProfileEnforcementActionRestriction object`

      Anthropic has limited how it serves the end user until the action is resolved. The end user may still be served in part.

      - `type: "restriction"`
      - `id: string`

        The action's ID (`enac_...`), stable while the action is open.

      - `action: BetaUserProfileEnforcementActionNextStep or null`

        The next step on the action: `verify` or `null`. `verify`: the end user can clear it now by passing an identity check. `null`: there is nothing the end user can do now to clear it, including while Anthropic reviews an identity check the end user submitted.

      - `expires_at: string or null`

        When the action ends on its own, in RFC 3339 format; it stops showing once this time has passed. `null` when it has no end date, and always `null` when `reason` is `account_compromise`.

        format: date-time

      - `opened_at: string`

        When Anthropic opened the action, in RFC 3339 format.

        format: date-time

      - `reason: BetaUserProfileEnforcementActionReason`

        Why Anthropic placed the limit: `unsupported_region`, `fraud_or_abuse`, `high_harm`, `usage_policy_violation`, `account_compromise` or `unspecified`.

        - `"unsupported_region"`
        - `"fraud_or_abuse"`
        - `"high_harm"`
        - `"usage_policy_violation"`
        - `"account_compromise"`
        - `"unspecified"`
    - `BetaUserProfileEnforcementActionBan object`

      Anthropic has stopped serving the end user where the ban applies and does not plan to serve them there again.

      - `type: "ban"`
      - `id: string`

        The action's ID (`enac_...`), stable while the action is open.

      - `action: BetaUserProfileEnforcementActionNextStep or null`

        Always `null`: the end user cannot clear a ban.

      - `expires_at: string or null`

        Always `null`: a ban has no end date.

        format: date-time

      - `opened_at: string`

        When Anthropic opened the action, in RFC 3339 format.

        format: date-time

      - `reason: BetaUserProfileEnforcementActionReason`

        Why Anthropic placed the limit: `unsupported_region`, `fraud_or_abuse`, `high_harm`, `usage_policy_violation`, `account_compromise` or `unspecified`.

  - `enforcement_status: BetaUserProfileEnforcementStatus`

    Anthropic's enforcement status of this profile, from its open enforcement actions and any identity check under review, by the first rule that applies: `banned` while any open action is a `ban`; `pending` while a restriction that an identity check can clear is open, the end user has submitted that check, Anthropic's review of it has not ended, and no open action's `reason` is `account_compromise`; `restricted` while any action is open; `unrestricted` while none is. Absent under the `user-profiles-2026-09-04` and earlier beta headers.

    - `"unrestricted"`
    - `"pending"`
    - `"restricted"`
    - `"banned"`
  - `external_user_details: BetaUserProfileExternalUserDetails`

    Details about the entity this profile represents, as the platform states them; not verified by Anthropic. Every field is present, `null` until the platform supplies a value. Absent under the legacy `user-profiles-2026-03-24` and `user-profiles-2026-08-18` beta headers, which serve `reference_id` as the top-level `external_id` and, under `user-profiles-2026-08-18`, `onboarded_at` as `external_user_onboarded_at`.

    - `account_status: "active" or "suspended" or "blocked" or null`

      The status of the entity's account on the platform: `active`, `suspended` or `blocked`. `null` until the platform supplies one.

      - `"active"`

        The platform has neither restricted nor barred the account of the entity that the user profile represents.

      - `"suspended"`

        The platform has restricted the account of the entity that the user profile represents and may restore it.

      - `"blocked"`

        The platform has barred the account of the entity that the user profile represents.

    - `country: string or null`

      The country the platform associates with the entity, as an ISO 3166-1 alpha-2 code. `null` until the platform supplies one.

    - `email_hash: string or null`

      The platform-computed hash of the entity's email address. `null` until the platform supplies one.

    - `entity_type: "individual" or "business" or "non_profit" or "government" or null`

      What kind of entity the profile represents: `individual`, `business`, `non_profit` or `government`. `null` until the platform supplies one.

      - `"individual"`
      - `"business"`
      - `"non_profit"`
      - `"government"`
    - `name_hash: string or null`

      The platform-computed hash of the entity's name. `null` until the platform supplies one.

    - `onboarded_at: string or null`

      When the entity opened its account with the platform, as stated by the platform, in RFC 3339 format (UTC). `null` until the platform supplies one.

      format: date-time

    - `reference_id: string or null`

      The platform's own reference for the entity. `null` until the platform supplies one.

  - `metadata: map[string]`

    Arbitrary key-value metadata. Maximum 16 pairs, keys up to 64 chars, values up to 512 chars.

  - `name: string or null`

    Real-world name of the entity this profile represents (company or individual). For a company the platform resells Claude access to (`access_type` `passthrough`) this is that company's name. `null` until the platform supplies one.

  - `policy_attestations: map[BetaUserProfilePolicyAttestation]`

    Policy attestations recorded on this profile, keyed by attestation key (for example `efs_edc_20261119`). Each value says how the platform established the attestation. Send the `platform-efs-attestation-2026-11-05` beta header to read these; without that header this can be `{}` whatever the profile holds.

    - `BetaUserProfilePolicyAttestationListMatch object`

      The platform found the end customer in a version of the attestation key's eligibility list.

      - `type: "list"`
      - `eligibility_list_id: string`

        ID of the version of the attestation key's eligibility list in which the platform found the end customer, prefixed `elst_`.

    - `BetaUserProfilePolicyAttestationDefinition object`

      The platform itself applied the definition in the attestation key's policy. Only platforms that Anthropic has approved to apply the definition themselves may use this type. Others use `list`.

      - `type: "policy"`
    - `BetaUserProfilePolicyAttestationUnspecified object`

      The attestation was recorded without saying how it was established.

      - `type: "unspecified"`
  - `programs: BetaUserProfilePrograms`

    The profile's standing in each Anthropic program, such as the Cyber Verification Program. Present when the request sends no user-profiles beta header; absent under the `user-profiles-2026-09-04` and earlier beta headers, which serve `trust_grants` instead.

    - `cyber: BetaUserProfileCyberProgram or null`

      The profile's standing in the Cyber Verification Program. `null` when the profile has no status in it. Only retrieving the profile gives the full answer: a list or update response can show `null`, or a status other than `active`, for a profile that reads `active` when retrieved.

      - `requirements: BetaUserProfileCyberRequirements or null`

        What a request that names the profile must allow to get the relaxed safeguards of every `active` tier. `null` when no tier is `active`, and wherever `tiers` is `{}`.

        - `data_retention: boolean`

          Whether Anthropic must be able to retain the request's inference data.

        - `human_review: boolean`

          Whether Anthropic personnel must be allowed to review the data retained from the request.

      - `status: BetaUserProfileProgramStatus`

        `active` when at least one tier is `active`, or when the profile has the program's access to earlier models. That access is not a tier: a profile that has it alone reads `active` with every tier `inactive`, or with `tiers` `{}` on a response that does not report tiers. When nothing is `active`, `pending` means that an application or enrollment is under review, or that what Anthropic approved does not yet apply to this profile, and `rejected` means that the application or enrollment was declined.

        - `"active"`

          The profile is in the program.

        - `"pending"`

          The profile is not in the program yet, and something is still awaited.

        - `"rejected"`

          The profile is not in the program and nothing is awaited: Anthropic has declined, or has withdrawn an earlier approval.

      - `tiers: map[BetaUserProfileCyberTier]`

        The program's tiers, keyed by tier: `a` (Specialized Access), `b` (Red Team Access) and `c` (Defense Access). A response reports either every tier or none. When it reports them, as retrieving the profile normally does, every tier has a key, whether or not it applies to the profile. When it does not, as in the list of user profiles, `tiers` is `{}`, which does not mean that the tiers are inactive. No tier implies another, so read the tier you need. Anthropic may add tiers; ignore a key you do not recognize.

        - `status: "active" or "inactive"`

          `active` when the tier applies to the profile, otherwise `inactive`. The response does not say why a tier is `inactive`: it can be in review, declined, withdrawn, never applied for, or approved but not applied to this profile.

          - `"active"`
          - `"inactive"`
    - `efs: BetaUserProfileEfsProgram or null`

      The profile's standing in Enterprise Frontier Safeguards. `null` unless the platform's attestation for the program is in place on this profile, or the entity it represents has applied to the program. A list of user profiles does not report this program: there it reads `null` for every profile, so retrieve the profile to read it.

      - `features: map[BetaUserProfileEfsFeature]`

        The program's features, keyed by feature: `data_retention_exemption` (use of models that normally require data retention, without the data being retained), `cmek` (customer-managed encryption keys) and `storage` (customer-owned storage). Every feature that the caller's organization may read has a key, whether or not it is approved; a missing key does not mean that the feature is inactive. Anthropic may add features; ignore a key you do not recognize.

        - `status: "active" or "inactive"`

          `active` when Anthropic has approved the entity the profile represents to use the feature, otherwise `inactive`. `active` does not mean that the feature is set up or switched on, which is a separate step.

          - `"active"`
          - `"inactive"`
      - `status: BetaUserProfileProgramStatus`

        Anthropic's decision on the entity the profile represents: `pending` while it is awaited, `active` once Anthropic has approved the entity for the program, or `rejected` once Anthropic has declined or has removed the entity from the program. `active` does not mean that any one feature is approved: read the feature you need in `features`.

  - `updated_at: string`

    When this user profile was last modified, in RFC 3339 format. It normally also updates shortly after Anthropic gives the profile an approval or withdraws one. Other changes to the statuses that Anthropic reports do not always update it, so read the status itself rather than watching this timestamp.

    format: date-time

### Beta User Profile Cyber Program

- `BetaUserProfileCyberProgram object`

  A user profile's standing in the Cyber Verification Program, which relaxes cyber safeguards for requests that name the profile.

  - `requirements: BetaUserProfileCyberRequirements or null`

    What a request that names the profile must allow to get the relaxed safeguards of every `active` tier. `null` when no tier is `active`, and wherever `tiers` is `{}`.

    - `data_retention: boolean`

      Whether Anthropic must be able to retain the request's inference data.

    - `human_review: boolean`

      Whether Anthropic personnel must be allowed to review the data retained from the request.

  - `status: BetaUserProfileProgramStatus`

    `active` when at least one tier is `active`, or when the profile has the program's access to earlier models. That access is not a tier: a profile that has it alone reads `active` with every tier `inactive`, or with `tiers` `{}` on a response that does not report tiers. When nothing is `active`, `pending` means that an application or enrollment is under review, or that what Anthropic approved does not yet apply to this profile, and `rejected` means that the application or enrollment was declined.

    - `"active"`

      The profile is in the program.

    - `"pending"`

      The profile is not in the program yet, and something is still awaited.

    - `"rejected"`

      The profile is not in the program and nothing is awaited: Anthropic has declined, or has withdrawn an earlier approval.

  - `tiers: map[BetaUserProfileCyberTier]`

    The program's tiers, keyed by tier: `a` (Specialized Access), `b` (Red Team Access) and `c` (Defense Access). A response reports either every tier or none. When it reports them, as retrieving the profile normally does, every tier has a key, whether or not it applies to the profile. When it does not, as in the list of user profiles, `tiers` is `{}`, which does not mean that the tiers are inactive. No tier implies another, so read the tier you need. Anthropic may add tiers; ignore a key you do not recognize.

    - `status: "active" or "inactive"`

      `active` when the tier applies to the profile, otherwise `inactive`. The response does not say why a tier is `inactive`: it can be in review, declined, withdrawn, never applied for, or approved but not applied to this profile.

      - `"active"`
      - `"inactive"`

### Beta User Profile Cyber Requirements

- `BetaUserProfileCyberRequirements object`

  What a request that names the profile must allow to get the relaxed safeguards of the profile's `active` tiers. A field reads `true` when at least one of those tiers has the requirement and Anthropic has not waived it on that tier for the profile. A request that does not meet a requirement is still served, without the relaxed safeguards of the tiers that have it. The values differ between profiles and can change, so read them rather than assuming them.

  - `data_retention: boolean`

    Whether Anthropic must be able to retain the request's inference data.

  - `human_review: boolean`

    Whether Anthropic personnel must be allowed to review the data retained from the request.

### Beta User Profile Cyber Tier

- `BetaUserProfileCyberTier object`

  One tier of the Cyber Verification Program.

  - `status: "active" or "inactive"`

    `active` when the tier applies to the profile, otherwise `inactive`. The response does not say why a tier is `inactive`: it can be in review, declined, withdrawn, never applied for, or approved but not applied to this profile.

    - `"active"`
    - `"inactive"`

### Beta User Profile Efs Feature

- `BetaUserProfileEfsFeature object`

  One feature of Enterprise Frontier Safeguards.

  - `status: "active" or "inactive"`

    `active` when Anthropic has approved the entity the profile represents to use the feature, otherwise `inactive`. `active` does not mean that the feature is set up or switched on, which is a separate step.

    - `"active"`
    - `"inactive"`

### Beta User Profile Efs Program

- `BetaUserProfileEfsProgram object`

  A user profile's standing in Enterprise Frontier Safeguards, a program under which Anthropic approves the entity the profile represents and may approve any of the program's features.

  - `features: map[BetaUserProfileEfsFeature]`

    The program's features, keyed by feature: `data_retention_exemption` (use of models that normally require data retention, without the data being retained), `cmek` (customer-managed encryption keys) and `storage` (customer-owned storage). Every feature that the caller's organization may read has a key, whether or not it is approved; a missing key does not mean that the feature is inactive. Anthropic may add features; ignore a key you do not recognize.

    - `status: "active" or "inactive"`

      `active` when Anthropic has approved the entity the profile represents to use the feature, otherwise `inactive`. `active` does not mean that the feature is set up or switched on, which is a separate step.

      - `"active"`
      - `"inactive"`
  - `status: BetaUserProfileProgramStatus`

    Anthropic's decision on the entity the profile represents: `pending` while it is awaited, `active` once Anthropic has approved the entity for the program, or `rejected` once Anthropic has declined or has removed the entity from the program. `active` does not mean that any one feature is approved: read the feature you need in `features`.

    - `"active"`

      The profile is in the program.

    - `"pending"`

      The profile is not in the program yet, and something is still awaited.

    - `"rejected"`

      The profile is not in the program and nothing is awaited: Anthropic has declined, or has withdrawn an earlier approval.

### Beta User Profile Enforcement Action

- `BetaUserProfileEnforcementAction = BetaUserProfileEnforcementActionRestriction or BetaUserProfileEnforcementActionBan`

  A limit Anthropic has placed on the entity this profile represents and not yet resolved, discriminated by `type`: `restriction` or `ban`. More types may be added; read a `type` you do not recognize as `restriction`.

  - `BetaUserProfileEnforcementActionRestriction object`, described above
  - `BetaUserProfileEnforcementActionBan object`, described above

### Beta User Profile Enforcement Action Ban

- `BetaUserProfileEnforcementActionBan object`

  Anthropic has stopped serving the end user where the ban applies and does not plan to serve them there again.

  - `type: "ban"`
  - `id: string`

    The action's ID (`enac_...`), stable while the action is open.

  - `action: BetaUserProfileEnforcementActionNextStep or null`

    Always `null`: the end user cannot clear a ban.

  - `expires_at: string or null`

    Always `null`: a ban has no end date.

    format: date-time

  - `opened_at: string`

    When Anthropic opened the action, in RFC 3339 format.

    format: date-time

  - `reason: BetaUserProfileEnforcementActionReason`

    Why Anthropic placed the limit: `unsupported_region`, `fraud_or_abuse`, `high_harm`, `usage_policy_violation`, `account_compromise` or `unspecified`.

    - `"unsupported_region"`
    - `"fraud_or_abuse"`
    - `"high_harm"`
    - `"usage_policy_violation"`
    - `"account_compromise"`
    - `"unspecified"`

### Beta User Profile Enforcement Action Next Step

- `BetaUserProfileEnforcementActionNextStep = "verify"`

  The next step on this enforcement action: `verify` means the end user can clear the action by passing an identity check. More values may be added; read a value you do not recognize as `null`.

### Beta User Profile Enforcement Action Reason

- `BetaUserProfileEnforcementActionReason = "unsupported_region" or "fraud_or_abuse" or "high_harm" or 3 more`

  Why Anthropic placed this enforcement action: `unsupported_region`, `fraud_or_abuse`, `high_harm`, `usage_policy_violation`, `account_compromise` or `unspecified`. More values may be added; read a value you do not recognize as `unspecified`.

  - `"unsupported_region"`
  - `"fraud_or_abuse"`
  - `"high_harm"`
  - `"usage_policy_violation"`
  - `"account_compromise"`
  - `"unspecified"`

### Beta User Profile Enforcement Action Restriction

- `BetaUserProfileEnforcementActionRestriction object`, described above

### Beta User Profile Enforcement Status

- `BetaUserProfileEnforcementStatus = "unrestricted" or "pending" or "restricted" or "banned"`

  Anthropic's enforcement status of this profile: `unrestricted`, `pending`, `restricted` or `banned`. More values may be added; read a value you do not recognize as `restricted`.

  - `"unrestricted"`
  - `"pending"`
  - `"restricted"`
  - `"banned"`

### Beta User Profile Enrollment URL

- `BetaUserProfileEnrollmentURL object`

  A URL to give to the entity that a user profile represents, so that the entity can enroll in a program.

  - `type: "enrollment_url"`

    Object type. Always `enrollment_url`.

  - `expires_at: string`

    When this enrollment URL expires, in RFC 3339 format.

    format: date-time

  - `url: string`

    Enrollment URL to send to the end user. Valid until `expires_at`.

### Beta User Profile External User Details

- `BetaUserProfileExternalUserDetails object`

  Details about the entity this profile represents, as the platform states them. Anthropic does not verify them. Every field is present, `null` until the platform supplies a value.

  - `account_status: "active" or "suspended" or "blocked" or null`

    The status of the entity's account on the platform: `active`, `suspended` or `blocked`. `null` until the platform supplies one.

    - `"active"`

      The platform has neither restricted nor barred the account of the entity that the user profile represents.

    - `"suspended"`

      The platform has restricted the account of the entity that the user profile represents and may restore it.

    - `"blocked"`

      The platform has barred the account of the entity that the user profile represents.

  - `country: string or null`

    The country the platform associates with the entity, as an ISO 3166-1 alpha-2 code. `null` until the platform supplies one.

  - `email_hash: string or null`

    The platform-computed hash of the entity's email address. `null` until the platform supplies one.

  - `entity_type: "individual" or "business" or "non_profit" or "government" or null`

    What kind of entity the profile represents: `individual`, `business`, `non_profit` or `government`. `null` until the platform supplies one.

    - `"individual"`
    - `"business"`
    - `"non_profit"`
    - `"government"`
  - `name_hash: string or null`

    The platform-computed hash of the entity's name. `null` until the platform supplies one.

  - `onboarded_at: string or null`

    When the entity opened its account with the platform, as stated by the platform, in RFC 3339 format (UTC). `null` until the platform supplies one.

    format: date-time

  - `reference_id: string or null`

    The platform's own reference for the entity. `null` until the platform supplies one.

### Beta User Profile External User Details Params

- `BetaUserProfileExternalUserDetailsParams object`
  - `account_status: optional "active" or "suspended" or "blocked" or null`

    The status of the entity's account on the platform: `active`, `suspended` or `blocked`.

    - `"active"`

      The platform has neither restricted nor barred the account of the entity that the user profile represents.

    - `"suspended"`

      The platform has restricted the account of the entity that the user profile represents and may restore it.

    - `"blocked"`

      The platform has barred the account of the entity that the user profile represents.

  - `country: optional string or null`

    The country of the entity (not of the platform), as the platform determines it: an ISO 3166-1 alpha-2 code in upper case, for example `US`. Only the form, two uppercase ASCII letters, is checked.

    pattern: `^[A-Z]{2}$`

  - `email_hash: optional string or null`

    A hash of the entity's email address, computed by the platform. Anthropic treats it as an opaque string and does not prescribe the hash function. 1 to 255 characters.

    minLength: 1, maxLength: 255

  - `entity_type: optional "individual" or "business" or "non_profit" or "government" or null`

    What kind of entity the profile represents: `individual`, `business`, `non_profit` or `government`.

    - `"individual"`
    - `"business"`
    - `"non_profit"`
    - `"government"`
  - `name_hash: optional string or null`

    A hash of the entity's name, computed by the platform. Anthropic treats it as an opaque string and does not prescribe the hash function. 1 to 255 characters.

    minLength: 1, maxLength: 255

  - `onboarded_at: optional string`

    When the entity opened its account with the platform, in RFC 3339 format: for an `application` profile, when the end-user signed up; for a `passthrough` profile, when the company became the platform's customer. Must be a complete timestamp no more than 1 minute in the future.

    format: date-time

  - `reference_id: optional string or null`

    The platform's own reference for the entity, for example the key of the end-user's row in the platform's database. Not interpreted by Anthropic and not enforced unique. 1 to 255 characters.

    minLength: 1, maxLength: 255

### Beta User Profile Policy Attestation

- `BetaUserProfilePolicyAttestation = BetaUserProfilePolicyAttestationListMatch or BetaUserProfilePolicyAttestationDefinition or BetaUserProfilePolicyAttestationUnspecified`

  A recorded policy attestation and how the platform established it, discriminated by `type`: `list`, `policy` or `unspecified`. Treat a `type` you do not recognize as `unspecified`; more may be added.

  - `BetaUserProfilePolicyAttestationListMatch object`

    The platform found the end customer in a version of the attestation key's eligibility list.

    - `type: "list"`
    - `eligibility_list_id: string`

      ID of the version of the attestation key's eligibility list in which the platform found the end customer, prefixed `elst_`.

  - `BetaUserProfilePolicyAttestationDefinition object`

    The platform itself applied the definition in the attestation key's policy. Only platforms that Anthropic has approved to apply the definition themselves may use this type. Others use `list`.

    - `type: "policy"`
  - `BetaUserProfilePolicyAttestationUnspecified object`

    The attestation was recorded without saying how it was established.

    - `type: "unspecified"`

### Beta User Profile Policy Attestation Definition

- `BetaUserProfilePolicyAttestationDefinition object`

  The platform itself applied the definition in the attestation key's policy. Only platforms that Anthropic has approved to apply the definition themselves may use this type. Others use `list`.

  - `type: "policy"`

### Beta User Profile Policy Attestation List Match

- `BetaUserProfilePolicyAttestationListMatch object`

  The platform found the end customer in a version of the attestation key's eligibility list.

  - `type: "list"`
  - `eligibility_list_id: string`

    ID of the version of the attestation key's eligibility list in which the platform found the end customer, prefixed `elst_`.

### Beta User Profile Policy Attestation Params

- `BetaUserProfilePolicyAttestationParams = BetaUserProfilePolicyAttestationListMatch or BetaUserProfilePolicyAttestationDefinition`

  A policy attestation to record and how the platform established it, discriminated by `type`: `list` or `policy`.

  - `BetaUserProfilePolicyAttestationListMatch object`

    The platform found the end customer in a version of the attestation key's eligibility list.

    - `type: "list"`
    - `eligibility_list_id: string`

      ID of the version of the attestation key's eligibility list in which the platform found the end customer, prefixed `elst_`.

  - `BetaUserProfilePolicyAttestationDefinition object`

    The platform itself applied the definition in the attestation key's policy. Only platforms that Anthropic has approved to apply the definition themselves may use this type. Others use `list`.

    - `type: "policy"`

### Beta User Profile Policy Attestation Unspecified

- `BetaUserProfilePolicyAttestationUnspecified object`

  The attestation was recorded without saying how it was established.

  - `type: "unspecified"`

### Beta User Profile Program Status

- `BetaUserProfileProgramStatus = "active" or "pending" or "rejected"`

  A user profile's status in a program. Each program's `status` field says what the values mean there.

  - `"active"`

    The profile is in the program.

  - `"pending"`

    The profile is not in the program yet, and something is still awaited.

  - `"rejected"`

    The profile is not in the program and nothing is awaited: Anthropic has declined, or has withdrawn an earlier approval.

### Beta User Profile Programs

- `BetaUserProfilePrograms object`

  A user profile's standing in each program. A program is a set of capabilities or exemptions that Anthropic approves for the entity the profile represents. A program reads `null` when the profile has no status in it, when the caller's organization is not entitled to read programs, or when the response does not report that program. Retrieving the profile reports every program. Anthropic may add programs; ignore a key you do not recognize.

  - `cyber: BetaUserProfileCyberProgram or null`

    The profile's standing in the Cyber Verification Program. `null` when the profile has no status in it. Only retrieving the profile gives the full answer: a list or update response can show `null`, or a status other than `active`, for a profile that reads `active` when retrieved.

    - `requirements: BetaUserProfileCyberRequirements or null`

      What a request that names the profile must allow to get the relaxed safeguards of every `active` tier. `null` when no tier is `active`, and wherever `tiers` is `{}`.

      - `data_retention: boolean`

        Whether Anthropic must be able to retain the request's inference data.

      - `human_review: boolean`

        Whether Anthropic personnel must be allowed to review the data retained from the request.

    - `status: BetaUserProfileProgramStatus`

      `active` when at least one tier is `active`, or when the profile has the program's access to earlier models. That access is not a tier: a profile that has it alone reads `active` with every tier `inactive`, or with `tiers` `{}` on a response that does not report tiers. When nothing is `active`, `pending` means that an application or enrollment is under review, or that what Anthropic approved does not yet apply to this profile, and `rejected` means that the application or enrollment was declined.

      - `"active"`

        The profile is in the program.

      - `"pending"`

        The profile is not in the program yet, and something is still awaited.

      - `"rejected"`

        The profile is not in the program and nothing is awaited: Anthropic has declined, or has withdrawn an earlier approval.

    - `tiers: map[BetaUserProfileCyberTier]`

      The program's tiers, keyed by tier: `a` (Specialized Access), `b` (Red Team Access) and `c` (Defense Access). A response reports either every tier or none. When it reports them, as retrieving the profile normally does, every tier has a key, whether or not it applies to the profile. When it does not, as in the list of user profiles, `tiers` is `{}`, which does not mean that the tiers are inactive. No tier implies another, so read the tier you need. Anthropic may add tiers; ignore a key you do not recognize.

      - `status: "active" or "inactive"`

        `active` when the tier applies to the profile, otherwise `inactive`. The response does not say why a tier is `inactive`: it can be in review, declined, withdrawn, never applied for, or approved but not applied to this profile.

        - `"active"`
        - `"inactive"`
  - `efs: BetaUserProfileEfsProgram or null`

    The profile's standing in Enterprise Frontier Safeguards. `null` unless the platform's attestation for the program is in place on this profile, or the entity it represents has applied to the program. A list of user profiles does not report this program: there it reads `null` for every profile, so retrieve the profile to read it.

    - `features: map[BetaUserProfileEfsFeature]`

      The program's features, keyed by feature: `data_retention_exemption` (use of models that normally require data retention, without the data being retained), `cmek` (customer-managed encryption keys) and `storage` (customer-owned storage). Every feature that the caller's organization may read has a key, whether or not it is approved; a missing key does not mean that the feature is inactive. Anthropic may add features; ignore a key you do not recognize.

      - `status: "active" or "inactive"`

        `active` when Anthropic has approved the entity the profile represents to use the feature, otherwise `inactive`. `active` does not mean that the feature is set up or switched on, which is a separate step.

        - `"active"`
        - `"inactive"`
    - `status: BetaUserProfileProgramStatus`

      Anthropic's decision on the entity the profile represents: `pending` while it is awaited, `active` once Anthropic has approved the entity for the program, or `rejected` once Anthropic has declined or has removed the entity from the program. `active` does not mean that any one feature is approved: read the feature you need in `features`.

## User Profiles › Action URLs

### Create Action URL

**POST** `/v1/user_profiles/{user_profile_id}/action_urls`

Create a link that sends the profile's end customer to the Verification Portal.

See [Send an end customer a link to the Verification Portal](../../api-guides/manage-claude/user-profiles-verification-portal.md) for when to create the link and what the end customer sees.

[Parameters, response and examples](user-profiles/action-urls/create.md)

## User Profiles › Eligibility Lists

### List Eligibility Lists

**GET** `/v1/user_profiles/eligibility_lists`

List the versions of the eligibility list that `policy` names, newest first. To learn whether the newest version has changed from the one you hold, send `limit=1` and compare the `id`. Only platforms that Anthropic has approved for this can call it.

[Parameters, response and examples](user-profiles/eligibility-lists/list.md)

### Get Eligibility List

**GET** `/v1/user_profiles/eligibility_lists/{eligibility_list_id}`

Read one version of an eligibility list. Only platforms that Anthropic has approved for this can call it.

[Parameters, response and examples](user-profiles/eligibility-lists/retrieve.md)

### Download Eligibility List

**GET** `/v1/user_profiles/eligibility_lists/{eligibility_list_id}/content`

Download the file of one version of an eligibility list. Compare the copy's length and SHA-256 with the version's `file.size_bytes` and `file.sha256`, and download again if either differs. Only platforms that Anthropic has approved for this can call it.

[Parameters, response and examples](user-profiles/eligibility-lists/download.md)

## User Profiles › Providers › Google › Data Controls

### Get Google-Managed Data Controls

**GET** `/v1/user_profiles/{user_profile_id}/providers/google/data_controls`

Get the profile's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

[Parameters, response and examples](user-profiles/providers/google/data-controls/retrieve.md)

### Update Google-Managed Data Controls

**POST** `/v1/user_profiles/{user_profile_id}/providers/google/data_controls`

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

[Parameters, response and examples](user-profiles/providers/google/data-controls/update.md)
