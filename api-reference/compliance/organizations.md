---
title: "Organizations"
source_url: https://platform.claude.com/docs/en/api/compliance/organizations
description: "List organizations, Roles, Security Posture, Settings, User Preferences, Users"
---

# Organizations

## List organizations

**GET** `/v1/compliance/organizations`

List organizations under the parent organization.

Returns organizations sorted by creation date in ascending order. Use
`limit` and `page` to paginate: each response includes `has_more` and a
`next_page` token to pass on the next request.

[Parameters, response and examples](organizations/list.md)

## Domain types

### Organization List Response

- `OrganizationListResponse object`

  Information about an organization.

  Fields: see [List organizations](organizations/list.md).

## Organizations › Users

### List organization users

**GET** `/v1/compliance/organizations/{org_uuid}/users`

List current user members of an organization.

[Parameters, response and examples](organizations/users/list.md)

## Organizations › User Preferences

### List organization members' personal preferences

**GET** `/v1/compliance/organizations/{org_uuid}/user_preferences`

This endpoint is in beta.

List the personal preferences of an organization's current members.

Returns each member's "Instructions for Claude" and Cowork "Global
instructions" text. Both are account-level settings: the same text is
returned under every Enterprise organization the member belongs to.
Any other organization, such as a Console organization or one on the
Team plan, returns a 404. Members are
listed in the order they joined the organization, oldest first; use
`limit` and `page` to paginate. A page may hold fewer than `limit`
rows, or none at all, without being the last page: the server bounds
the work it does per request. Follow `next_page` until it is `null`.

[Parameters, response and examples](organizations/user-preferences/list.md)

## Organizations › Roles

### List Compliance Roles

**GET** `/v1/compliance/organizations/{org_uuid}/roles`

List Compliance Roles

[Parameters, response and examples](organizations/roles/list.md)

### Get Compliance Role

**GET** `/v1/compliance/organizations/{org_uuid}/roles/{role_id}`

Get Compliance Role

[Parameters, response and examples](organizations/roles/retrieve.md)

## Organizations › Roles › Permissions

### List Compliance Role Permissions

**GET** `/v1/compliance/organizations/{org_uuid}/roles/{role_id}/permissions`

List Compliance Role Permissions

[Parameters, response and examples](organizations/roles/permissions/list.md)

## Organizations › Settings

### Get effective organization settings

**GET** `/v1/compliance/organizations/{organization_id}/settings`

Retrieve the effective settings for an organization.

Returns the settings currently in force for the given organization — the
enforced state after all policies are applied, which may differ from what
is configured in the admin console. Limits from a member's role are not
reflected. Settings an organization's
administrators cannot change (for example, ones controlled by Anthropic
policy or not available to the organization) are omitted from the list.
Settings that report a compliance arrangement with Anthropic are the
exception. The HIPAA compliance and Access Transparency settings are always
included. The API zero data retention setting is reported for Claude Console
organizations. The Claude Code zero data retention, customer-managed
encryption keys (CMEK) and US-only inference settings are reported for
Claude Enterprise organizations, as is the HIPAA configuration for Claude
Code and Cowork. Each reports whether the arrangement is in place at the
organization level; a retention setting on an individual workspace is not
reflected.

The organization must belong to the API key's organization hierarchy;
unknown organizations and organizations outside the hierarchy return 404.
The verified_domains, identity_providers, organization_creation_blocked,
connector_domain_guard_enabled and centralized_management_enabled settings
describe the whole parent organization and are returned only to API keys
that are not restricted to a single organization. The
organization_creation_blocked and connector_domain_guard_enabled settings are
true only while the parent organization has a verified domain. The
compliance_api_logging_enabled setting reports whether compliance logging is
on for this organization, and is omitted on plans without the Compliance API.

[Parameters, response and examples](organizations/settings/retrieve.md)

## Organizations › Security Posture

### Get an organization's security posture

**GET** `/v1/compliance/organizations/{organization_id}/security_posture`

Get an organization's security controls and their current results.

Returns the organization's security controls, evaluated at the time of the
request, each with its attestation when this endpoint returns one. The controls come
in one `controls` list, which is not paginated. A control can have no entry, for
example when it is about a feature that the organization cannot have, so a missing
control is not a pass.

The `anthropic-version` header is required: a request without it, or with a value
that is not an available version, returns 400.
The endpoint takes no query parameters, so there is no filter, and a request with
any query parameter also returns 400. A request also returns 400 when the Compliance
API is not enabled for the API key's parent organization.
The request returns 404 when `organization_id` names no organization, names one
that the API key cannot read, or names one whose security controls are not
available. A request over a rate limit returns 429.

One error has an `error_code` in `error.details`. A 503 with
`posture_evaluation_failed` means that the evaluation could not be completed.
Wait for the time in the `Retry-After` header before trying again. A 504 means
that the evaluation did not finish in time, and the request can be tried again.

[Parameters, response and examples](organizations/security-posture/retrieve.md)
