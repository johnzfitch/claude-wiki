---
title: "Connectors (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/connectors
description: "List Connectors, RBAC Roles, Get Connector"
updated: 2026-12-09
---

# Connectors (Beta)

## List Connectors

**GET** `/v1/organizations/connectors`

List the organization's Connectors, the most recently added first.

A Connector is a remote MCP server the organization has added for its members: from
the connector directory in claude.ai, as a custom connector by URL, by approving a
Connector Request, or added by Anthropic (see `created_by`). A removed connector is not
listed. `enabled` is the owner's on/off switch, and `tool_policies` are the most the
owner lets members allow for each tool, with `*` as the connector-wide default. What
each RBAC Role grants for a connector is on the List Connector RBAC Roles endpoint.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](connectors/list.md)

## Get Connector

**GET** `/v1/organizations/connectors/{connector_id}`

Retrieve one of the organization's Connectors by ID.

A connector the organization has removed returns `404`.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](connectors/retrieve.md)

## Domain types

### Beta Connector

- `BetaConnector object`

  A remote MCP server the organization has added. `enabled` is false exactly when
  `tool_policies` has a `*` entry of `blocked`, and `installation_source` is
  `directory` exactly when `directory_connector` is set.

  - `type: "connector"`

    Object type. Always `connector`.

    default: connector

  - `id: string`

    Tagged ID of the connector (`mcpsrv_` prefix).

  - `created_at: string`

    RFC 3339 datetime string: when the organization added the connector.

    format: date-time

  - `created_by: BetaConnectorUserActor or BetaConnectorAPIActor or BetaConnectorSystemActor or null`

    Who added the connector: a `user_actor` for a member, an `api_actor` for an Admin API key, or a `system_actor` for an automated Anthropic process (see its `service`). null when this is not known: a connector at the URL of one of the default connectors Anthropic adds to organizations, added before 2026-07-01 UTC, when either Anthropic or a member may have added it; or, rarely, one added by an account that no longer exists. A `user_actor`'s `name` and `email_address` are null once the person has left the organization or deleted their account.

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

    - `BetaConnectorSystemActor object`

      An automated Anthropic process, acting without a member or an API key.

      - `type: "system_actor"`

        Actor type. Always `system_actor`.

        default: system_actor

      - `service: string or null`

        Which Anthropic process acted: `default-connectors`, which adds an organization's default connectors, or `connector-migration`, which turned the organization's earlier Google integrations (Gmail, Google Calendar, Google Drive) into connectors. Always set on a Connector.

  - `directory_connector: BetaDirectoryConnector or null`

    The directory listing the connector was added from; null for a custom connector.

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

  - `enabled: boolean`

    The owner's on/off switch: false exactly when `tool_policies` has a `*` entry of `blocked`.

  - `installation_source: "custom" or "directory"`

    `directory` when added from a directory listing, otherwise `custom`.

    - `"custom"`
    - `"directory"`
  - `managed_auth: boolean`

    Whether managed sign-in through the organization's identity provider is on.

  - `name: string or null`

    Display name; null when it cannot currently be read.

  - `tool_policies: array of BetaConnectorToolPolicy`

    The most the owner lets members allow for each tool. A tool without an entry is unrestricted; `*` comes first, then entries by `tool_name`, each name once.

    - `max_permission: "allow" or "ask" or "blocked"`

      The most a member may choose for the tool: `allow` (Claude calls it without asking), `ask` (the member approves each call) or `blocked` (the tool cannot be used).

      - `"allow"`
      - `"ask"`
      - `"blocked"`
    - `tool_name: string`

      The tool's name, or `*` for the connector-wide default.

  - `updated_at: string`

    RFC 3339 datetime string: when the connector's name, URL or other settings last changed. Setting a tool restriction alone does not change it.

    format: date-time

  - `updated_by: BetaConnectorUserActor or BetaConnectorAPIActor or null`

    Who last changed the connector's own settings; null until someone has, or when the last change was Anthropic's. A `user_actor`'s `name` and `email_address` follow the same rule as on `created_by`.

    - `BetaConnectorUserActor object`

      A member of the organization, by identity only: their user ID, name and
      email address.

    - `BetaConnectorAPIActor object`

      The Admin API key that acted, identified by its ID.

  - `url: string or null`

    The origin (scheme://host[:port]) of the connector's URL, never its path or query; null when the stored URL has no publishable origin.

### Beta Connector API Actor

- `BetaConnectorAPIActor object`, described above

### Beta Connector Previously Removed Error Details

- `BetaConnectorPreviouslyRemovedErrorDetails object`
  - `error_code: "connector_previously_removed"`

### Beta Connector Requires Setup Error Details

- `BetaConnectorRequiresSetupErrorDetails object`
  - `error_code: "connector_requires_setup"`
  - `setup: "install_settings" or "oauth_client" or "organization_url" or 3 more`

    The input the connector needs: `url_choice`, a choice of URL; `organization_url`, an organization-specific URL; `oauth_client`, the organization's own OAuth client; `install_settings`, a choice of sign-in method or other install settings; `publisher_confirmation`, an owner's confirmation of its unverified publisher; `owner_account`, a signed-in owner's account. Values may be added, and any value means that an owner must enable the connector in claude.ai.

    - `"install_settings"`
    - `"oauth_client"`
    - `"organization_url"`
    - `"owner_account"`
    - `"publisher_confirmation"`
    - `"url_choice"`

### Beta Connector System Actor

- `BetaConnectorSystemActor object`, described above

### Beta Connector Tool Policy

- `BetaConnectorToolPolicy object`

  The most that members may allow for one tool, set by an owner. The `*` entry
  applies to tools without their own entry.

  - `max_permission: "allow" or "ask" or "blocked"`

    The most a member may choose for the tool: `allow` (Claude calls it without asking), `ask` (the member approves each call) or `blocked` (the tool cannot be used).

    - `"allow"`
    - `"ask"`
    - `"blocked"`
  - `tool_name: string`

    The tool's name, or `*` for the connector-wide default.

### Beta Connector Unavailable Error Details

- `BetaConnectorUnavailableErrorDetails object`
  - `error_code: "connector_unavailable"`

### Beta Connector User Actor

- `BetaConnectorUserActor object`, described above

### Beta Directory Connector

- `BetaDirectoryConnector object`

  A connector's listing in the connector directory, embedded to identify a
  Connector Request, a Connector Request Block or the listing a Connector was added
  from. Not a resource of this API.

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

### Beta Too Many Connectors Error Details

- `BetaTooManyConnectorsErrorDetails object`
  - `error_code: "too_many_connectors"`

## Errors

### connector_previously_removed

HTTP status 400

- `error_code: "connector_previously_removed"`

  The organization enabled this connector earlier and has since removed it, and only an owner in claude.ai can enable it again, which approves the Connector Request.

  - `details: BetaConnectorPreviouslyRemovedErrorDetails`
    - `error_code: "connector_previously_removed"`

### connector_requires_setup

HTTP status 400

- `error_code: "connector_requires_setup"`

  Enabling the connector needs input that only claude.ai's settings can take, so it cannot be enabled through this API. An owner who enables it in claude.ai approves the Connector Request.

  - `details: BetaConnectorRequiresSetupErrorDetails`
    - `error_code: "connector_requires_setup"`
    - `setup: "install_settings" or "oauth_client" or "organization_url" or 3 more`

      The input the connector needs: `url_choice`, a choice of URL; `organization_url`, an organization-specific URL; `oauth_client`, the organization's own OAuth client; `install_settings`, a choice of sign-in method or other install settings; `publisher_confirmation`, an owner's confirmation of its unverified publisher; `owner_account`, a signed-in owner's account. Values may be added, and any value means that an owner must enable the connector in claude.ai.

      - `"install_settings"`
      - `"oauth_client"`
      - `"organization_url"`
      - `"owner_account"`
      - `"publisher_confirmation"`
      - `"url_choice"`

### connector_unavailable

HTTP status 400

- `error_code: "connector_unavailable"`

  The connector cannot be enabled for the organization, through this API or in claude.ai: for example, the connector directory no longer lists it or does not offer it to the organization. Deny the Connector Request so that the members waiting on it are answered.

  - `details: BetaConnectorUnavailableErrorDetails`
    - `error_code: "connector_unavailable"`

### too_many_connectors

HTTP status 400

- `error_code: "too_many_connectors"`

  The organization has more connectors than this endpoint can list or, with the `enabled` filter, more connector tool restrictions than it can filter by, and retrying will not help. The message says whether listing without `enabled` will.

  - `details: BetaTooManyConnectorsErrorDetails`
    - `error_code: "too_many_connectors"`

## Connectors › RBAC Roles

### List Connector RBAC Roles

**GET** `/v1/organizations/connectors/{connector_id}/rbac_roles`

List what each of the organization's RBAC Roles grants for one Connector.

There is one entry per RBAC Role the organization has, whether or not the role grants
the connector, in the order the List RBAC Roles endpoint returns the roles. RBAC Roles
limit only members whose organization role is `managed`. Such a member may use the
connector when any RBAC Role they hold grants it, and the Connector's `enabled` switch
and `tool_policies` still apply. An organization with no RBAC Roles gets an empty
list. Read a role's `display_name` with the Get RBAC Role endpoint, which needs its
own scopes.

An entry's `permission` is `unknown` when this endpoint did not determine that role's
access, because the role holds more permissions than this endpoint reads or was no
longer found when its permissions were read. Do not read `unknown` as `blocked`. Read
the page again, and if the value persists, list that role's permissions with the List
RBAC Role Permissions endpoint, which needs one of its own scopes, such as
`read:org_audit`.

**Accepted credentials:** an Admin API key with the `read:connectors` or `read:org_audit` scope, or a Compliance Access Key with the `read:compliance_org_data` scope. That scope is accepted only while the Compliance API is enabled.

Every request must include the beta header `anthropic-beta: ce-connectors-2026-09-16`. A request without it returns `404`, exactly as if the endpoint did not exist. The Connectors API is in beta and is available to Claude Enterprise organizations only. It is not available to Claude Platform (Claude Console) organizations, or to organizations with HIPAA readiness enabled.

[Parameters, response and examples](connectors/rbac-roles/list.md)
