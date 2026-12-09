---
title: "Connectors - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/connectors"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-09T06:23:18Z"
tags: ["api", "connectors"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)

# Connectors

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Connectors](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/list)

GET/v1/organizations/connectors

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's Connectors, the most recently added first.

##### [Get Connector](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/retrieve)

GET/v1/organizations/connectors/{connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve one of the organization's Connectors by ID.

##### Models



BetaConnector object{ type: "connector", id, created_at, 10 more }



A remote MCP server the organization has added. `enabled` is false exactly when `tool_policies` has a `*` entry of `blocked`, and `installation_source` is `directory` exactly when `directory_connector` is set.



BetaConnectorAPIActor object{ type: "api_actor", api_key_id }



The Admin API key that acted, identified by its ID.



type: "api_actor"



Actor type. Always `api_actor`.

defaultapi_actor

api_key_id: string



Tagged ID of the API key (`apikey_` prefix).



BetaConnectorPreviouslyRemovedErrorDetails object{ error_code }



error_code: "connector_previously_removed"





BetaConnectorRequiresSetupErrorDetails object{ error_code, setup }



error_code: "connector_requires_setup"





setup: "install_settings" or "oauth_client" or "organization_url" or 3 more



The input the connector needs: `url_choice`, a choice of URL; `organization_url`, an organization-specific URL; `oauth_client`, the organization's own OAuth client; `install_settings`, a choice of sign-in method or other install settings; `publisher_confirmation`, an owner's confirmation of its unverified publisher; `owner_account`, a signed-in owner's account. Values may be added, and any value means that an owner must enable the connector in claude.ai.

One of the following:

"install_settings"



"oauth_client"



"organization_url"



"owner_account"



"publisher_confirmation"



"url_choice"





BetaConnectorSystemActor object{ type: "system_actor", service }



An automated Anthropic process, acting without a member or an API key.



type: "system_actor"



Actor type. Always `system_actor`.

defaultsystem_actor

service: string or null



Which Anthropic process acted: `default-connectors`, which adds an organization's default connectors, or `connector-migration`, which turned the organization's earlier Google integrations (Gmail, Google Calendar, Google Drive) into connectors. Always set on a Connector.



BetaConnectorToolPolicy object{ max_permission, tool_name }



The most that members may allow for one tool, set by an owner. The `*` entry applies to tools without their own entry.



max_permission: "allow" or "ask" or "blocked"



The most a member may choose for the tool: `allow` (Claude calls it without asking), `ask` (the member approves each call) or `blocked` (the tool cannot be used).

One of the following:

"allow"



"ask"



"blocked"



tool_name: string



The tool's name, or `*` for the connector-wide default.



BetaConnectorUnavailableErrorDetails object{ error_code }



error_code: "connector_unavailable"





BetaConnectorUserActor object{ type: "user_actor", email_address, name, user_id }



A member of the organization, by identity only: their user ID, name and email address.



type: "user_actor"



Actor type. Always `user_actor`.

defaultuser_actor

email_address: string or null



The member's email address; null if the account was deleted.

name: string or null



The member's full name; null if not set or the account was deleted.

user_id: string



Tagged ID of the user (`user_` prefix).



BetaDirectoryConnector object{ type: "directory_connector", id, description, 3 more }



A connector's listing in the connector directory, embedded to identify a Connector Request, a Connector Request Block or the listing a Connector was added from. Not a resource of this API.



type: "directory_connector"



Object type. Always `directory_connector`.

defaultdirectory_connector

id: string



Tagged ID of the directory listing (`mcpd_` prefix). The same for every organization; distinct from the `mcpsrv_` ID an organization's enabled connector has.

description: string or null



The listing's one-line description; null when the listing gives none, or once delisted.

directory_url: string or null



The listing's page in the connector directory on claude.ai; null when the listing has no page yet, or once delisted.

name: string or null



The listing's display name as members see it; when the directory no longer lists the connector, the name it last gave it, or null.

url: string or null



The origin (scheme://host\[:port\]) of the server's URL, never its path or query; null when the listing has no fixed URL (none, or one chosen at enable time), or once delisted.



BetaTooManyConnectorsErrorDetails object{ error_code }



error_code: "too_many_connectors"



##### Errors



HTTP status 400error_code: "connector_previously_removed"



The organization enabled this connector earlier and has since removed it, and only an owner in claude.ai can enable it again, which approves the Connector Request.



details: [BetaConnectorPreviouslyRemovedErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/connectors#beta_connector_previously_removed_error_details) { error_code }



error_code: "connector_previously_removed"





HTTP status 400error_code: "connector_requires_setup"



Enabling the connector needs input that only claude.ai's settings can take, so it cannot be enabled through this API. An owner who enables it in claude.ai approves the Connector Request.



details: [BetaConnectorRequiresSetupErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/connectors#beta_connector_requires_setup_error_details) { error_code, setup }



error_code: "connector_requires_setup"





setup: "install_settings" or "oauth_client" or "organization_url" or 3 more



The input the connector needs: `url_choice`, a choice of URL; `organization_url`, an organization-specific URL; `oauth_client`, the organization's own OAuth client; `install_settings`, a choice of sign-in method or other install settings; `publisher_confirmation`, an owner's confirmation of its unverified publisher; `owner_account`, a signed-in owner's account. Values may be added, and any value means that an owner must enable the connector in claude.ai.

One of the following:

"install_settings"



"oauth_client"



"organization_url"



"owner_account"



"publisher_confirmation"



"url_choice"





HTTP status 400error_code: "connector_unavailable"



The connector cannot be enabled for the organization, through this API or in claude.ai: for example, the connector directory no longer lists it or does not offer it to the organization. Deny the Connector Request so that the members waiting on it are answered.



details: [BetaConnectorUnavailableErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/connectors#beta_connector_unavailable_error_details) { error_code }



error_code: "connector_unavailable"





HTTP status 400error_code: "too_many_connectors"



The organization has more connectors than this endpoint can list or, with the `enabled` filter, more connector tool restrictions than it can filter by, and retrying will not help. The message says whether listing without `enabled` will.



details: [BetaTooManyConnectorsErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/connectors#beta_too_many_connectors_error_details) { error_code }



error_code: "too_many_connectors"



#### Connectors[RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/rbac_roles)

##### [List Connector RBAC Roles](https://platform.claude.com/docs/en/api/http/beta/organization/connectors/rbac_roles/list)

GET/v1/organizations/connectors/{connector_id}/rbac_roles

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List what each of the organization's RBAC Roles grants for one Connector.
