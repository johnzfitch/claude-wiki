---
title: "Connector Requests (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/connector_requests
description: "Approve Connector Request, Deny Connector Request, List Connector Requests, Requesters, Get Connector Request"
updated: 2026-12-09
---

# Connector Requests (Beta)

## List Connector Requests

**GET** `/v1/organizations/connector_requests`

List the organization's Connector Requests, the most recently requested first.

A Connector Request gathers the requests that the organization's members make, in
claude.ai's connector directory, for one connector. There is one per directory connector
that a current member has asked for, identified by `directory_connector.id`, with no ID
of its own. Its `status` is `pending` while any member is waiting for a decision, and
otherwise reports the most recent decision, made through this API or by an owner in
claude.ai. When a member asks again after a decision, the same Connector Request
returns to `pending`. Only current members' requests count: when a member leaves,
their requests stop counting, and a Connector Request with no requester left is no
longer returned.

Filters combine, and apply again on every page, so a Connector Request decided while
you page through `status[]=pending` drops out of later pages, and one asked for again
while you page can appear twice or be skipped. A recent decision or block change,
made through this API or in claude.ai, may not show in reads right away.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](connector-requests/list.md)

## Get Connector Request

**GET** `/v1/organizations/connector_requests/{directory_connector_id}`

Retrieve the organization's Connector Request for one directory connector.

Returns `404` when no current member of the organization has asked for the connector.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](connector-requests/retrieve.md)

## Approve Connector Request

**POST** `/v1/organizations/connector_requests/{directory_connector_id}/approve`

Approve the organization's Connector Request for one directory connector: enable the
connector for the organization and approve every member waiting on it.

The connector is enabled exactly as when an owner enables it in claude.ai with no
options: under the listing's name and URL, without managed sign-in, and with no RBAC
Role assignment, so members whose role grants all connectors can use it at once. Every
waiting member is approved, with this key as `resolved_by` and one new `resolution_id`,
any Connector Request Block on the connector is removed, and the returned Connector
Request's `connector_id` is the enabled Connector's ID. If the organization already has
a Connector for the listing, nothing is created and the members are approved against it.

The call is accepted while the Connector Request is `pending` or `approved`. While it is
`approved` and the organization still has the Connector, the call enables nothing and
only removes any block. While it is `denied`, the call returns a `400` with error code
`connector_request_denied`, because enabling a connector with nobody waiting would
leave the status `denied`. Enable the connector in claude.ai's settings instead, or
remove any Connector Request Block and approve after a member asks again.

Some connectors cannot be enabled through this API while the organization has no
Connector for the listing, and return a `400`: one that needs input at enable time that
only claude.ai's settings can take (`connector_requires_setup`, whose `details.setup`
says which input), one the organization enabled earlier and has since removed
(`connector_previously_removed`), any connector while the organization must accept
legal terms each time it enables one (`legal_attestation_required`), and one that
cannot be enabled in claude.ai either (`connector_unavailable`). In the first three
cases an owner can enable the connector in claude.ai, which approves this request; in
the last, deny the request so that the members waiting on it are answered. Approvals
that enable a connector are also rate limited for each organization, beyond the Admin
API's request limits, and a `429` means nothing changed.

Approving is done in steps that each take effect on their own. A `503` means the call
may have stopped part of the way: a Connector it enabled stays enabled, members it
approved stay approved, and repeating the call finishes it. A `503` with error code
`block_not_removed` means that everything but removing the block was done. Repeat the
call, or delete the Connector Request Block, to finish.

**Accepted credentials:** an Admin API key with the `write:connector_requests` scope.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](connector-requests/approve.md)

## Deny Connector Request

**POST** `/v1/organizations/connector_requests/{directory_connector_id}/deny`

Deny the organization's Connector Request for one directory connector: every member
waiting on it is denied, and with `block` the connector is also blocked, so that
members can no longer ask for it.

The denial uses this key as `resolved_by` and one new `resolution_id`. Members are not
emailed, and claude.ai shows them the outcome. The call is also accepted as a retry
while the Connector Request is `denied`, and then sets the block if `block` is true
and no block is set yet. While the Connector Request is `approved`, the call returns a `400`
with error code `connector_request_approved`. Set a Connector Request Block instead if
members should not be able to ask for the connector again.

Denying is done in steps that each take effect on their own. A `503` means the call may
have stopped part of the way: members it denied stay denied, and repeating the call
finishes it. A `503` with error code `block_not_recorded` means that the members were
denied but the block was not recorded. Repeat the call to finish.

**Accepted credentials:** an Admin API key with the `write:connector_requests` scope.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](connector-requests/deny.md)

## Domain types

### Beta Connector Request

- `BetaConnectorRequest object`

  The requests the organization's current members made for one directory connector,
  gathered into one object. It has no ID of its own and is addressed by
  `directory_connector.id`.

  - `type: "connector_request"`

    Object type. Always `connector_request`.

    default: connector_request

  - `blocked: boolean`

    Whether a Connector Request Block is set on the connector, so that members cannot ask for it.

  - `connector_id: string or null`

    ID of the organization's Connector for this listing (prefixed `mcpsrv_`), however it was added. null while the organization has none, including after it removed one.

  - `created_at: string`

    RFC 3339 datetime string: when the earliest of its current requesters asked.

    format: date-time

  - `directory_connector: BetaDirectoryConnector`

    The directory connector the members asked for.

    - `type: "directory_connector"`

      Object type. Always `directory_connector`.

      default: directory_connector

    - `id: string`

      Tagged ID of the directory listing (`mcpd_` prefix). The same for every organization; distinct from the `mcpsrv_` ID an organization's enabled connector has.

    - `description: string or null`

      The listing's one-line description; null when the listing gives none, or once delisted.

    - `directory_url: string or null`

      The listing's page in the connector directory on claude.ai; null when the listing has no page yet, or once delisted.

    - `name: string or null`

      The listing's display name as members see it; when the directory no longer lists the connector, the name it last gave it, or null.

    - `url: string or null`

      The origin (scheme://host[:port]) of the server's URL, never its path or query; null when the listing has no fixed URL (none, or one chosen at enable time), or once delisted.

  - `latest_requested_at: string`

    RFC 3339 datetime string: when a member most recently asked.

    format: date-time

  - `resolution_id: string or null`

    Identifies the decision that `status` reports (prefixed `rsln_`); the same on every requester that decision answered. null while `pending`, or when that decision was made before decisions had identifiers.

  - `resolved_at: string or null`

    RFC 3339 datetime string: when the decision that `status` reports was made; null while `pending`.

    format: date-time

  - `resolved_by: BetaConnectorRequestResolvedBy or null`

    Who made the decision that `status` reports: an `api_actor` for an Admin API key, named even after the key is deleted, or a `user_actor` for an owner in claude.ai. null while `pending`, when the deciding owner has left the organization or deleted their account, or when Anthropic enabled the connector.

    - `BetaConnectorUserActor object`

      A member of the organization, by identity only: their user ID, name and
      email address.

      - `type: "user_actor"`

        Actor type. Always `user_actor`.

        default: user_actor

      - `email_address: string or null`

        The member's email address; null if the account was deleted.

      - `name: string or null`

        The member's full name; null if not set or the account was deleted.

      - `user_id: string`

        Tagged ID of the user (`user_` prefix).

    - `BetaConnectorAPIActor object`

      The Admin API key that acted, identified by its ID.

      - `type: "api_actor"`

        Actor type. Always `api_actor`.

        default: api_actor

      - `api_key_id: string`

        Tagged ID of the API key (`apikey_` prefix).

  - `status: BetaConnectorRequestStatus`

    `pending` while any member is waiting for a decision; otherwise the most recent decision, `approved` or `denied`, whether made through this API or in claude.ai. It reports the requests, not whether the connector is enabled now.

    - `"approved"`
    - `"denied"`
    - `"pending"`

### Beta Connector Request Approved Error Details

- `BetaConnectorRequestApprovedErrorDetails object`
  - `error_code: "connector_request_approved"`

### Beta Connector Request Denied Error Details

- `BetaConnectorRequestDeniedErrorDetails object`
  - `error_code: "connector_request_denied"`

### Beta Connector Request Resolved By

- `BetaConnectorRequestResolvedBy = BetaConnectorUserActor or BetaConnectorAPIActor`
  - `BetaConnectorUserActor object`, described above
  - `BetaConnectorAPIActor object`, described above

### Beta Connector Request Status

- `BetaConnectorRequestStatus = "approved" or "denied" or "pending"`
  - `"approved"`
  - `"denied"`
  - `"pending"`

### Beta Too Many Connector Requests Error Details

- `BetaTooManyConnectorRequestsErrorDetails object`
  - `error_code: "too_many_connector_requests"`

## Errors

### connector_request_approved

HTTP status 400

- `error_code: "connector_request_approved"`

  The Connector Request is already approved and no member is waiting on it, so it cannot be denied. Set a Connector Request Block if members should not be able to ask for the connector again.

  - `details: BetaConnectorRequestApprovedErrorDetails`
    - `error_code: "connector_request_approved"`

### connector_request_denied

HTTP status 400

- `error_code: "connector_request_denied"`

  The Connector Request was denied and no member is waiting on it, so it cannot be approved. Enable the connector in claude.ai's settings, or remove any Connector Request Block and approve after a member asks again.

  - `details: BetaConnectorRequestDeniedErrorDetails`
    - `error_code: "connector_request_denied"`

### too_many_connector_requests

HTTP status 400

- `error_code: "too_many_connector_requests"`

  There are more connector requests than this endpoint can read in one call, and retrying will not help. The message says which filter, if any, narrows the call.

  - `details: BetaTooManyConnectorRequestsErrorDetails`
    - `error_code: "too_many_connector_requests"`

## Connector Requests › Requesters

### List Connector Request Requesters

**GET** `/v1/organizations/connector_requests/{directory_connector_id}/requesters`

List the members who asked for one directory connector, one entry per request, newest
first.

A member who asked again after a decision has one entry per request, and only current
members' requests are listed. The entries that one decision answered share its
`resolution_id`, so filter by `resolution_ids[]` to list the members one decision
answered. Returns `404` when no current member of the organization has asked for the
connector.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](connector-requests/requesters/list.md)
