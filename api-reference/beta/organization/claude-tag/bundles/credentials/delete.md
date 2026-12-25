---
title: "Delete Bundle Credential (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/credentials/delete
description: "DELETE /v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}"
---

# Delete Bundle Credential (Beta)

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}`

Delete a credential and the access to hosts that it gave. Claude Tag stops sending it within about a minute. This does not revoke the secret at the service. You cannot undo a deletion.

## Path parameters

- `bundle_id: string`

  The Bundle's identifier, starting with `capp_`.

- `credential_id: string`

  The credential's identifier, starting with `apc_`.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `experimental-claude-tag-2026-10-21` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Returns

- `BetaClaudeTagDeletedBundleCredential object`

  Confirms that a credential was deleted.

  - `type: "bundle_credential_deleted"`
  - `bundle_credential_id: string`

    The identifier the credential had.

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `bundle_attachment_not_supported` (HTTP status 400)

  The Bundle has an attachment this API does not support editing, so the Bundle can be changed only in claude.ai.

- `bundle_on_call` (HTTP status 400)

  This Bundle is managed in claude.ai and can't be changed through the API.

- `credential_read_only` (HTTP status 400)

  The credential is read-only: it is changed in claude.ai.

- `api_key_scope_missing` (HTTP status 403)

  The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

- `claude_tag_credentials_not_enabled` (HTTP status 403)

  Bundle Credentials are not enabled for the organization. An organization owner can delete the credential in claude.ai.

- `claude_tag_writes_not_enabled` (HTTP status 403)

  Changes through the Claude Tag API are not enabled for the organization.

- `compliance_configuration_restricted` (HTTP status 403)

  The organization's compliance configuration does not let Claude Tag store anything new.

- `organization_level_scoped_api_key_required` (HTTP status 403)

  The credential is not a scoped API key that is bound at the organization level.

- `slack_channel_set_up_settings_conflict` (HTTP status 409)

  The request set the channel up, and something else then changed the channel or removed it. Nothing of `settings` was stored.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_tag/bundles/$BUNDLE_ID/credentials/$CREDENTIAL_ID \
    -X DELETE \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: experimental-claude-tag-2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "bundle_credential_id": "bundle_credential_id",
  "type": "bundle_credential_deleted"
}
```
