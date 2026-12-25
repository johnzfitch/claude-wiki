---
title: "Requesters (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/connector_requests/requesters
description: "List Connector Request Requesters"
updated: 2026-12-09
---

# Requesters (Beta)

## List Connector Request Requesters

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

[Parameters, response and examples](requesters/list.md)

## Domain types

### Beta Connector Request Requester

- `BetaConnectorRequestRequester object`

  One member's request for the connector, listed under its Connector Request. A
  member who asked again after a decision appears once per request. It has no ID.

  - `type: "connector_request_requester"`

    Object type. Always `connector_request_requester`.

    default: connector_request_requester

  - `actor: BetaConnectorUserActor or BetaConnectorAPIActor`

    The member who asked, as a `user_actor`.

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

  - `created_at: string`

    RFC 3339 datetime string: when the member asked.

    format: date-time

  - `directory_connector_id: string`

    The Connector Request this entry belongs to: the directory connector's ID (prefixed `mcpd_`).

  - `resolution_id: string or null`

    Identifies the decision that answered this request (prefixed `rsln_`), as on a Connector Request's `resolution_id`, and null in the same cases.

  - `resolved_at: string or null`

    RFC 3339 datetime string: when this request was decided; null while `pending`.

    format: date-time

  - `resolved_by: BetaConnectorRequestResolvedBy or null`

    Who decided this request, as on a Connector Request's `resolved_by`, and null in the same cases.

    - `BetaConnectorUserActor object`

      A member of the organization, by identity only: their user ID, name and
      email address.

    - `BetaConnectorAPIActor object`

      The Admin API key that acted, identified by its ID.

  - `status: BetaConnectorRequestStatus`

    `pending` until this request is decided, then `approved` or `denied`.

    - `"approved"`
    - `"denied"`
    - `"pending"`
