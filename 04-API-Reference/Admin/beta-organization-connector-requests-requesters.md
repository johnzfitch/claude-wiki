---
title: "Requesters - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/connector_requests/requesters"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-09T06:23:03Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Connector Requests](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests)

# Requesters

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Connector Request Requesters](https://platform.claude.com/docs/en/api/http/beta/organization/connector_requests/requesters/list)

GET/v1/organizations/connector_requests/{directory_connector_id}/requesters

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the members who asked for one directory connector, one entry per request, newest first.

##### Models



BetaConnectorRequestRequester object{ type: "connector_request_requester", actor, created_at, 5 more }



One member's request for the connector, listed under its Connector Request. A member who asked again after a decision appears once per request. It has no ID.
