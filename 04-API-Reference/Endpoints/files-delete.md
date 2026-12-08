---
title: "Delete File - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/files/delete"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-08T06:25:40Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL



A beta version of this method exists and may have additional functionality. [View the beta version](platform-claude-com-http-beta-files-delete.md).

1.  [API reference](http.md)
2.  [Files](https://platform.claude.com/docs/en/api/http/files)

# Delete File

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

DELETE/v1/files/{file_id}

##### Path parameters

file_id: string



ID of the File.

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).



"anthropic-workspace-id": optional string



Optional header to select the Workspace for this request. The value is a Workspace ID (for example, `wrkspc_011CZkZaBF1tNoB5wlCeusgy`).

Only needed for credentials that can act on more than one Workspace. A credential that belongs to a specific Workspace may omit it; if sent, it must match that Workspace.

##### Returns



DeletedFile object{ type: "file_deleted", id }





type: optional "file_deleted"



Deleted object type.

For file deletion, this is always `"file_deleted"`.

defaultfile_deleted

id: string



ID of the deleted file.

##### Errors

Any method can also return the general [HTTP errors](errors.md).

Each code below is the value of `error.details.error_code` in the response body.



HTTP status 400error_code: "claude_code_key_creator_not_member"



The API key belongs to the Claude Code workspace, and the user who created it is no longer a member of the organization or of that workspace.



HTTP status 400error_code: "cmek_key_disabled"



The workspace's customer-managed encryption key is disabled or revoked. Re-enable the key, then retry.



HTTP status 400error_code: "cmek_key_network_blocked"



The key management service's network access controls blocked the request to the workspace's customer-managed encryption key. The key itself may be healthy.



HTTP status 400error_code: "organization_on_hold"



Anthropic has disabled the organization for trust and safety reasons. An organization disabled for any other reason, such as billing, does not get this code. `appeal_url`, when present, is where the organization can appeal.

Delete File

cURL



```python
curl https://api.anthropic.com/v1/files/$FILE_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

Response 200





```python
{
  "id": "file_011CNha8iCJcU1wXNR6q4V8w",
  "type": "file_deleted"
}
```

##### Response examples

Response 200





```python
{
  "id": "file_011CNha8iCJcU1wXNR6q4V8w",
