---
title: "Retrieve API Key (Admin API) - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/api_keys/retrieve"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-08T06:25:41Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



Looking for a key to call Claude? You might not need one: see [Choose your path](../Other/manage-claude-authentication.md#choose-your-path) on the Authentication page. To create a key, see [Get your Claude API key](../Other/get-api-key.md).

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [API Keys](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys)

# Retrieve API Key (Admin API)

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

GET/v1/organizations/api_keys/{api_key_id}

Retrieve information about a single API key in your organization, looked up by its ID. This Admin API endpoint requires an Admin API key, is intended for programmatic key management, and never returns the key's secret value. To view or create your own API keys, go to [API keys](../Other/platform-claude-com-spending-rate-limits.md) in the Claude Console.

##### Path parameters

api_key_id: string



ID of the API key.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](../Endpoints/versioning.md).

##### Returns



BetaAPIKey object{ type: "api_key", id, created_at, 7 more }



Retrieve API Key (Admin API)

cURL



```python
curl https://api.anthropic.com/v1/organizations/api_keys/$API_KEY_ID \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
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

##### Response examples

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
