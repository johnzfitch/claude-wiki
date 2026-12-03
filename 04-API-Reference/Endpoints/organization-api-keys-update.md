---
title: "Update API Key - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/api_keys/update"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-03T06:30:24Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



Looking for a key to call Claude? You might not need one: see [Choose your path](../Other/manage-claude-authentication.md#choose-your-path) on the Authentication page. To create a key, see [Get your Claude API key](../Other/get-api-key.md).



A beta version of this method exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys/update).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [API Keys](https://platform.claude.com/docs/en/api/http/organization/api_keys)

# Update API Key

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

POST/v1/organizations/api_keys/{api_key_id}

Update API Key

##### Path parameters

api_key_id: string



ID of the API key.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).

##### Body



name: optional string or null



Name of the API key.

minLength1

maxLength500



status: optional "active" or "archived" or "inactive" or null



Status of the API key.

One of the following:

"active"



"archived"



"inactive"



##### Returns



APIKey object{ type: "api_key", id, created_at, 7 more }



##### Errors

Any method can also return the general [HTTP errors](errors.md).

Each code below is the value of `error.details.error_code` in the response body.

error code [org_api_key_limit_exceeded](https://platform.claude.com/docs/en/api/http/organization/api_keys#org_api_key_limit_exceeded)HTTP status 400

The organization has reached its limit of active API keys.

error code [workspace_api_key_limit_exceeded](https://platform.claude.com/docs/en/api/http/organization/api_keys#workspace_api_key_limit_exceeded)HTTP status 400

The workspace has reached its limit of active API keys.

error code [api_key_requester_unconfirmed](https://platform.claude.com/docs/en/api/http/organization#api_key_requester_unconfirmed)HTTP status 403

The API could not confirm that this request came from your organization, so it refused a change to an API key. If you were updating an API key, the key did not change. If you were archiving a service account, it is archived, but some of its API keys are not. If you were removing a user, they are still a member, but they may be signed out and some of their API keys may be turned off. It is safe to send the same request again. If the error continues, contact Anthropic support and give them the `request_id` from this response.

error code [sandbox_egress_restricted](https://platform.claude.com/docs/en/api/http/$shared#sandbox_egress_restricted)HTTP status 403

The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

Update API Key

cURL



```python
curl https://api.anthropic.com/v1/organizations/api_keys/$API_KEY_ID \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{}'
```

Response 200







```python
{
  "id": "apikey_01BcDeFgHjKmNpQrStUvWxYz",
  "created_at": "2024-10-30T23:58:27.427722Z",
  "created_by": {
    "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
    "type": "user"
  },
  "expires_at": "2024-10-30T23:58:27.427722Z",
  "name": "Developer Key",
  "partial_key_hint": "sk-ant-api03-R2D...igAA",
  "principal": {
    "type": "user_actor",
    "user_id": "user_01WxYzAbCdEfGhJkMnPqRsTu"
  },
  "scope": {
    "type": "workspace",
    "workspace_id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"
  },
  "status": "active",
  "type": "api_key"
}
```

##### Returns Examples

Response 200







```python
{
  "id": "apikey_01BcDeFgHjKmNpQrStUvWxYz",
  "created_at": "2024-10-30T23:58:27.427722Z",
  "created_by": {
    "id": "user_01WxYzAbCdEfGhJkMnPqRsTu",
    "type": "user"
  },
  "expires_at": "2024-10-30T23:58:27.427722Z",
  "name": "Developer Key",
  "partial_key_hint": "sk-ant-api03-R2D...igAA",
  "principal": {
    "type": "user_actor",
    "user_id": "user_01WxYzAbCdEfGhJkMnPqRsTu"
  },
  "scope": {
    "type": "workspace",
    "workspace_id": "wrkspc_01AbCdEfGhJkLmNpQrStUvWx"
