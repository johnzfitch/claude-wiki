---
title: "Connector Request Blocks - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/connector_request_blocks"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-09T06:23:16Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)

# Connector Request Blocks

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Connector Request Blocks](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/list)

GET/v1/organizations/connector_request_blocks

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

List the organization's Connector Request Blocks, the most recently set first.

##### [Get Connector Request Block](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/retrieve)

GET/v1/organizations/connector_request_blocks/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Retrieve the organization's Connector Request Block for one directory connector.

##### [Set Connector Request Block](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/set)

POST/v1/organizations/connector_request_blocks/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Block one directory connector for the organization, whether or not any member asked for it.

##### [Delete Connector Request Block](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks/delete)

DELETE/v1/organizations/connector_request_blocks/{directory_connector_id}

Requires `anthropic-beta: ``ce-connectors-2026-09-16`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Remove the organization's Connector Request Block for one directory connector, so that members can ask for the connector again.

##### Models



BetaBlockNotRecordedErrorDetails object{ error_code }



error_code: "block_not_recorded"





BetaBlockNotRemovedErrorDetails object{ error_code }



error_code: "block_not_removed"





BetaConnectorRequestBlock object{ type: "connector_request_block", created_at, directory_connector }



Stops the organization's members from asking for one directory connector. It has no ID of its own and is addressed by `directory_connector.id`.



BetaDeletedConnectorRequestBlock object{ type: "connector_request_block_deleted", directory_connector_id }





type: "connector_request_block_deleted"



Object type. Always `connector_request_block_deleted`.

defaultconnector_request_block_deleted

directory_connector_id: string



The directory connector whose block was removed (prefixed `mcpd_`).

##### Errors



HTTP status 503error_code: "block_not_recorded"



The members waiting on the connector were denied, but the Connector Request Block could not be recorded. Repeat the request to finish.



details: [BetaBlockNotRecordedErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks#beta_block_not_recorded_error_details) { error_code }



error_code: "block_not_recorded"





HTTP status 503error_code: "block_not_removed"



The connector was enabled and the Connector Request approved, but its Connector Request Block could not be removed. Repeat the request, or delete the block, to finish.



details: [BetaBlockNotRemovedErrorDetails](https://platform.claude.com/docs/en/api/http/beta/organization/connector_request_blocks#beta_block_not_removed_error_details) { error_code }



error_code: "block_not_removed"
