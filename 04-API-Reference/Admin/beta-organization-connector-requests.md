---
title: "Connector Requests - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/connector_requests"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-09T06:23:02Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)

# Connector Requests

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Connector Requests](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/list)

GET/v1/organizations/connector_requests

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's Connector Requests, the most recently requested first.

##### [Get Connector Request](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/retrieve)

GET/v1/organizations/connector_requests/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the organization's Connector Request for one directory connector.

##### [Approve Connector Request](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/approve)

POST/v1/organizations/connector_requests/{directory_connector_id}/approve

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Approve the organization's Connector Request for one directory connector: enable the connector for the organization and approve every member waiting on it.

##### [Deny Connector Request](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/deny)

POST/v1/organizations/connector_requests/{directory_connector_id}/deny

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Deny the organization's Connector Request for one directory connector: every member waiting on it is denied, and with `block` the connector is also blocked, so that members can no longer ask for it.

##### Models



BetaConnectorRequest object{ type: "connector_request", blocked, connector_id, 7 more }



The requests the organization's current members made for one directory connector, gathered into one object. It has no ID of its own and is addressed by `directory_connector.id`.



BetaConnectorRequestApprovedErrorDetails object{ error_code }



error_code: "connector_request_approved"





BetaConnectorRequestDeniedErrorDetails object{ error_code }



error_code: "connector_request_denied"





BetaConnectorRequestResolvedBy = [BetaConnectorUserActor](https://platform.claude.com/docs/en/api/http/beta/organization/connectors#beta_connector_user_actor) or [BetaConnectorAPIActor](https://platform.claude.com/docs/en/api/http/beta/organization/connectors#beta_connector_api_actor)



One of the following:



BetaConnectorRequestStatus = "approved" or "denied" or "pending"



One of the following:

"approved"



"denied"



"pending"





BetaTooManyConnectorRequestsErrorDetails object{ error_code }



error_code: "too_many_connector_requests"



##### Errors



HTTP status 400error_code: "connector_request_approved"



The Connector Request is already approved and no member is waiting on it, so it cannot be denied. Set a Connector Request Block if members should not be able to ask for the connector again.



details: [BetaConnectorRequestApprovedErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests#beta_connector_request_approved_error_details) { error_code }



error_code: "connector_request_approved"





HTTP status 400error_code: "connector_request_denied"



The Connector Request was denied and no member is waiting on it, so it cannot be approved. Enable the connector in claude.ai's settings, or remove any Connector Request Block and approve after a member asks again.



details: [BetaConnectorRequestDeniedErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests#beta_connector_request_denied_error_details) { error_code }



error_code: "connector_request_denied"





HTTP status 400error_code: "too_many_connector_requests"



There are more connector requests than this endpoint can read in one call, and retrying will not help. The message says which filter, if any, narrows the call.



details: [BetaTooManyConnectorRequestsErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests#beta_too_many_connector_requests_error_details) { error_code }



error_code: "too_many_connector_requests"



#### Connector Requests[Requesters](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/requesters)

##### [List Connector Request Requesters](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/requesters/list)

GET/v1/organizations/connector_requests/{directory_connector_id}/requesters

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the members who asked for one directory connector, one entry per request, newest first.
