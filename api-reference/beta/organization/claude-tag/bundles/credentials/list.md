---
title: "List Bundle Credentials (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/credentials/list
description: "GET /v1/organizations/claude_tag/bundles/{bundle_id}/credentials"
---

# List Bundle Credentials (Beta)

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials`

List the credentials a Bundle holds, newest first by `created_at`. No secret is returned.

## Path parameters

- `bundle_id: string`

  The Bundle's identifier, starting with `capp_`.

## Query parameters

- `limit: optional number`

  Number of items to return per page, between 1 and 100. Defaults to 20.

  format: int32

- `page: optional string`

  Opaque cursor from a previous response's `next_page`.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `experimental-claude-tag-2026-10-21` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaClaudeTagBundleCredential`

  Credentials on this page, newest first.

  - `type: "bundle_credential"`
  - `id: string`

    The credential's identifier. Starts with `apc_`.

  - `allowed_hosts: array of string`

    The hosts the credential is sent to. An entry is a hostname, or `*.` followed by a domain, which covers the hosts under that domain and not the domain itself. Never empty.

  - `auth: BetaClaudeTagBundleCredentialAuth`

    How the credential authenticates.

    - `BetaClaudeTagBundleCredentialBearerAuth object`

      The credential sends fixed headers.

      - `type: "bearer"`
      - `headers: array of BetaClaudeTagBundleCredentialHeader`

        The headers it sends. Their values are never returned.

        - `name: string`

          The header's name.

    - `BetaClaudeTagBundleCredentialBasicAuth object`

      The credential sends a username and password by HTTP Basic authentication. Neither is returned.

      - `type: "basic"`
    - `BetaClaudeTagBundleCredentialAnthropicOIDCAuth object`

      A credential of the type `anthropic_oidc`, which is managed in claude.ai.

      - `type: "anthropic_oidc"`
    - `BetaClaudeTagBundleCredentialAWSSigV4Auth object`

      A credential of the type `aws_sigv4`, which is managed in claude.ai.

      - `type: "aws_sigv4"`
    - `BetaClaudeTagBundleCredentialBodyParamAuth object`

      A credential of the type `body_param`, which is managed in claude.ai.

      - `type: "body_param"`
    - `BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuth object`

      An access token that Claude Tag gets with a Google Cloud service-account key.

      - `type: "gcp_service_account_key"`
      - `scope: string`

        The scope of its access tokens.

      - `subject: string or null`

        The email address of the Google Workspace user it acts as. Null when it acts as the service account.

    - `BetaClaudeTagBundleCredentialMCPOAuthAuth object`

      A credential of the type `mcp_oauth`, which is managed in claude.ai.

      - `type: "mcp_oauth"`
    - `BetaClaudeTagBundleCredentialOAuth2AuthorizationCodeAuth object`

      A credential of the type `oauth2_authorization_code`, which is managed in claude.ai.

      - `type: "oauth2_authorization_code"`
    - `BetaClaudeTagBundleCredentialOAuth2ClientCredentialsAuth object`

      A credential of the type `oauth2_client_credentials`, which is managed in claude.ai.

      - `type: "oauth2_client_credentials"`
    - `BetaClaudeTagBundleCredentialOAuth2JWTBearerAuth object`

      An access token that Claude Tag gets with a signed JWT (RFC 7523).

      - `type: "oauth2_jwt_bearer"`
      - `audience: string`

        The JWT's `aud` claim.

      - `issuer: string`

        The JWT's `iss` claim.

      - `jwt_lifetime_seconds: number`

        How many seconds each JWT is valid.

        format: int32

      - `scope: string or null`

        The JWT's `scope` claim. Null when it has none.

      - `subject: string or null`

        The JWT's `sub` claim. Null when it has none.

      - `token_endpoint: string`

        The URL that exchanges the JWT for an access token.

    - `BetaClaudeTagBundleCredentialGCPIAPAuth object`

      A credential of the type `gcp_iap`, which is managed in claude.ai.

      - `type: "gcp_iap"`
  - `bundle_id: string`

    The Bundle's identifier. Starts with `capp_`.

  - `created_at: string`

    Time the credential was created.

    format: date-time

  - `display_name: string`

    The credential's name. Always set.

  - `last_used_at: string or null`

    Time the credential was last sent. Null when it never was. It can trail the last use.

    format: date-time

  - `path_prefixes: array of string or null`

    The starts of the paths the credential is sent to. Empty when every path is allowed. Null when `read_only` is true.

  - `read_only: boolean`

    True when this API cannot update or delete the credential. A person changes it in claude.ai.

  - `updated_at: string`

    Time of the last change to the credential.

    format: date-time

- `next_page: string or null`

  Cursor for the next page. Null on the last page.

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `api_key_scope_missing` (HTTP status 403)

  The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

- `claude_tag_writes_not_enabled` (HTTP status 403)

  Changes through the Claude Tag API are not enabled for the organization.

- `compliance_configuration_restricted` (HTTP status 403)

  The organization's compliance configuration does not let Claude Tag store anything new.

- `organization_level_scoped_api_key_required` (HTTP status 403)

  The credential is not a scoped API key that is bound at the organization level.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_tag/bundles/$BUNDLE_ID/credentials \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: experimental-claude-tag-2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "data": [
    {
      "id": "apc_01SvpyRQK3nN6eH9uhRA7n1q",
      "allowed_hosts": [
        "api.example.com"
      ],
      "auth": {
        "headers": [
          {
            "name": "Authorization"
          }
        ],
        "type": "bearer"
      },
      "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
      "created_at": "2026-12-09T18:00:00Z",
      "display_name": "Internal billing API",
      "last_used_at": null,
      "path_prefixes": [
        "/api/v1/"
      ],
      "read_only": false,
      "type": "bundle_credential",
      "updated_at": "2026-12-09T18:00:00Z"
    }
  ],
  "next_page": "next_page"
}
```
