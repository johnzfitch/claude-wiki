---
title: "Delete Admin API Key - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/organization/api_keys/delete"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-15T06:24:46Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



Looking for a key to call Claude? You might not need one: see [Choose your path](../Other/manage-claude-authentication.md#choose-your-path) on the Authentication page. To create a key, see [Get your Claude API key](../Other/get-api-key.md).



A beta version of this method exists and may have additional functionality. [View the beta version](https://platform.claude.com/docs/en/api/http/beta/organization/api_keys/delete).

1.  [API reference](http.md)
2.  [Organization](https://platform.claude.com/docs/en/api/http/organization)
3.  [API Keys](https://platform.claude.com/docs/en/api/http/organization/api_keys)

# Delete Admin API Key

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

DELETE/v1/organizations/api_keys/{api_key_id}

Only an Admin API key can be deleted. Archive any other API key instead.

Requires an API key that acts as a user or service account.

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

##### Returns



DeletedAPIKey object{ type: "api_key_deleted", api_key_id }



A deleted Admin API key.



type: "api_key_deleted"



Deleted object type. Always `"api_key_deleted"`.

defaultapi_key_deleted

api_key_id: string



ID of the deleted API key.

##### Errors

Any method can also return the general [HTTP errors](errors.md).

Each code below is the value of `error.details.error_code` in the response body.



HTTP status 403error_code: "sandbox_egress_restricted"



The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

Delete Admin API Key

cURL



```python
curl https://api.anthropic.com/v1/organizations/api_keys/$API_KEY_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200





```python
{
  "api_key_id": "admin_api_key_01BcDeFgHjKmNpQrStUvWxYz",
  "type": "api_key_deleted"
}
```

##### Response examples

Response 200





```python
{
  "api_key_id": "admin_api_key_01BcDeFgHjKmNpQrStUvWxYz",
