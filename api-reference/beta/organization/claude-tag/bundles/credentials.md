---
title: "Credentials (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/credentials
description: "Create Bundle Credential, Delete Bundle Credential, List Bundle Credentials, Get Bundle Credential, Update Bundle Credential"
---

# Credentials (Beta)

## List Bundle Credentials

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials`

List the credentials a Bundle holds, newest first by `created_at`. No secret is returned.

[Parameters, response and examples](credentials/list.md)

## Create Bundle Credential

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials`

Add a credential to a Bundle. Sessions that use the Bundle can then reach the credential's hosts and paths with any HTTP method. Claude Tag adds the credential to those requests. In an Anthropic-hosted environment, this does not apply to Claude's fetch tool or to API requests and Git operations on GitHub. The secret is not tried against the service, and no response returns it. The request can be sent again after a timeout or a 5xx: it returns 409 if the credential was stored.

[Parameters, response and examples](credentials/create.md)

## Get Bundle Credential

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}`

Get one credential of a Bundle. No secret is returned.

[Parameters, response and examples](credentials/retrieve.md)

## Update Bundle Credential

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}`

Change a credential of a Bundle. It keeps its identifier. If any field is refused, no field is stored. A field left out is unchanged. You must include the secret if the update lets the credential match requests that it did not match before or changes a setting in `auth`. A credential whose `read_only` is true is changed in claude.ai.

[Parameters, response and examples](credentials/update.md)

## Delete Bundle Credential

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/credentials/{credential_id}`

Delete a credential and the access to hosts that it gave. Claude Tag stops sending it within about a minute. This does not revoke the secret at the service. You cannot undo a deletion.

[Parameters, response and examples](credentials/delete.md)

## Domain types

### Beta Claude Tag Bundle Credential

- `BetaClaudeTagBundleCredential object`

  A secret a Bundle holds for an outside service. Claude Tag adds it to the requests that a session sends to that service, and does not give it to the session.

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

### Beta Claude Tag Bundle Credential Anthropic OIDC Auth

- `BetaClaudeTagBundleCredentialAnthropicOIDCAuth object`

  A credential of the type `anthropic_oidc`, which is managed in claude.ai.

  - `type: "anthropic_oidc"`

### Beta Claude Tag Bundle Credential Auth

- `BetaClaudeTagBundleCredentialAuth = BetaClaudeTagBundleCredentialBearerAuth or BetaClaudeTagBundleCredentialBasicAuth or BetaClaudeTagBundleCredentialAnthropicOIDCAuth or 8 more`

  How a credential authenticates. A response can have a type that is not listed here.

  - `BetaClaudeTagBundleCredentialBearerAuth object`, described above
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
  - `BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuth object`, described above
  - `BetaClaudeTagBundleCredentialMCPOAuthAuth object`

    A credential of the type `mcp_oauth`, which is managed in claude.ai.

    - `type: "mcp_oauth"`
  - `BetaClaudeTagBundleCredentialOAuth2AuthorizationCodeAuth object`

    A credential of the type `oauth2_authorization_code`, which is managed in claude.ai.

    - `type: "oauth2_authorization_code"`
  - `BetaClaudeTagBundleCredentialOAuth2ClientCredentialsAuth object`

    A credential of the type `oauth2_client_credentials`, which is managed in claude.ai.

    - `type: "oauth2_client_credentials"`
  - `BetaClaudeTagBundleCredentialOAuth2JWTBearerAuth object`, described above
  - `BetaClaudeTagBundleCredentialGCPIAPAuth object`

    A credential of the type `gcp_iap`, which is managed in claude.ai.

    - `type: "gcp_iap"`

### Beta Claude Tag Bundle Credential Auth Param

- `BetaClaudeTagBundleCredentialAuthParam = BetaClaudeTagBundleCredentialBearerAuthParam or BetaClaudeTagBundleCredentialBasicAuthParam or BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuthParam or BetaClaudeTagBundleCredentialOAuth2JWTBearerAuthParam`

  How the credential authenticates, with its secret.

  - `BetaClaudeTagBundleCredentialBearerAuthParam object`

    Send fixed headers. Each replaces a header of the same name that the session sent.

    - `type: "bearer"`
    - `headers: array of BetaClaudeTagBundleCredentialHeaderParam`

      The headers to send, 1 to 16.

      - `name: string`

        An HTTP header name, up to 128 bytes.

      - `value: string`

        The header's whole value, with any scheme, as in `Bearer sk_...`. Up to 8,192 bytes. Never returned.

  - `BetaClaudeTagBundleCredentialBasicAuthParam object`

    Send a username and password by HTTP Basic authentication.

    - `type: "basic"`
    - `password: string`

      The password, up to 8,192 bytes. It can be empty. Never returned.

    - `username: string`

      The username, 1 to 512 bytes. Never returned.

  - `BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuthParam object`

    Send an access token that Claude Tag gets with a Google Cloud service-account key.

    - `type: "gcp_service_account_key"`
    - `key: string`

      The JSON key file of a Google Cloud service account. Never returned.

    - `scope: string`

      One or more OAuth scopes, separated by spaces.

    - `subject: optional string or null`

      The email address of the Google Workspace user to act as. Null acts as the service account.

  - `BetaClaudeTagBundleCredentialOAuth2JWTBearerAuthParam object`

    Send an access token that Claude Tag gets with a signed JWT (RFC 7523).

    - `type: "oauth2_jwt_bearer"`
    - `audience: string`

      The JWT's `aud` claim.

    - `issuer: string`

      The JWT's `iss` claim.

    - `private_key: string`

      An unencrypted RSA private key in PEM format. Never returned.

    - `token_endpoint: string`

      The HTTPS URL that exchanges the JWT for an access token.

    - `jwt_lifetime_seconds: optional number or null`

      How many seconds each JWT is valid, 1 to 3,600. Defaults to 300.

      format: int32

    - `scope: optional string or null`

      The JWT's `scope` claim. Null sends none.

    - `subject: optional string or null`

      The JWT's `sub` claim. Null sends none.

### Beta Claude Tag Bundle Credential Auth Update

- `BetaClaudeTagBundleCredentialAuthUpdate = BetaClaudeTagBundleCredentialBearerAuthParam or BetaClaudeTagBundleCredentialBasicAuthParam or BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuthUpdate or BetaClaudeTagBundleCredentialOAuth2JWTBearerAuthUpdate`

  How the credential authenticates.

  - `BetaClaudeTagBundleCredentialBearerAuthParam object`, described above
  - `BetaClaudeTagBundleCredentialBasicAuthParam object`, described above
  - `BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuthUpdate object`

    Send an access token that Claude Tag gets with a Google Cloud service-account key. A field left out is unchanged.

    - `type: "gcp_service_account_key"`
    - `key: optional string`

      The JSON key file of a Google Cloud service account. Required when the update changes another field of `auth` or lets the credential match requests that it did not match before. Never returned.

    - `scope: optional string`

      One or more OAuth scopes, separated by spaces.

    - `subject: optional string or null`

      The email address of the Google Workspace user to act as. Null acts as the service account.

  - `BetaClaudeTagBundleCredentialOAuth2JWTBearerAuthUpdate object`

    Send an access token that Claude Tag gets with a signed JWT (RFC 7523). A field left out is unchanged.

    - `type: "oauth2_jwt_bearer"`
    - `audience: optional string`

      The JWT's `aud` claim.

    - `issuer: optional string`

      The JWT's `iss` claim.

    - `jwt_lifetime_seconds: optional number or null`

      How many seconds each JWT is valid, 1 to 3,600. Null resets it to 300.

      format: int32

    - `private_key: optional string`

      An unencrypted RSA private key in PEM format. Required when the update changes another field of `auth` or lets the credential match requests that it did not match before. A new key sent alone keeps the current `token_endpoint`, so check that URL first. Never returned.

    - `scope: optional string or null`

      The JWT's `scope` claim. Null sends none.

    - `subject: optional string or null`

      The JWT's `sub` claim. Null sends none.

    - `token_endpoint: optional string`

      The HTTPS URL that exchanges the JWT for an access token.

### Beta Claude Tag Bundle Credential AWS SigV4 Auth

- `BetaClaudeTagBundleCredentialAWSSigV4Auth object`

  A credential of the type `aws_sigv4`, which is managed in claude.ai.

  - `type: "aws_sigv4"`

### Beta Claude Tag Bundle Credential Basic Auth

- `BetaClaudeTagBundleCredentialBasicAuth object`

  The credential sends a username and password by HTTP Basic authentication. Neither is returned.

  - `type: "basic"`

### Beta Claude Tag Bundle Credential Basic Auth Param

- `BetaClaudeTagBundleCredentialBasicAuthParam object`, described above

### Beta Claude Tag Bundle Credential Bearer Auth

- `BetaClaudeTagBundleCredentialBearerAuth object`, described above

### Beta Claude Tag Bundle Credential Bearer Auth Param

- `BetaClaudeTagBundleCredentialBearerAuthParam object`, described above

### Beta Claude Tag Bundle Credential Body Param Auth

- `BetaClaudeTagBundleCredentialBodyParamAuth object`

  A credential of the type `body_param`, which is managed in claude.ai.

  - `type: "body_param"`

### Beta Claude Tag Bundle Credential GCP IAP Auth

- `BetaClaudeTagBundleCredentialGCPIAPAuth object`

  A credential of the type `gcp_iap`, which is managed in claude.ai.

  - `type: "gcp_iap"`

### Beta Claude Tag Bundle Credential GCP Service Account Key Auth

- `BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuth object`, described above

### Beta Claude Tag Bundle Credential GCP Service Account Key Auth Param

- `BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuthParam object`, described above

### Beta Claude Tag Bundle Credential GCP Service Account Key Auth Update

- `BetaClaudeTagBundleCredentialGCPServiceAccountKeyAuthUpdate object`, described above

### Beta Claude Tag Bundle Credential Header

- `BetaClaudeTagBundleCredentialHeader object`

  A header a credential sends.

  - `name: string`

    The header's name.

### Beta Claude Tag Bundle Credential Header Param

- `BetaClaudeTagBundleCredentialHeaderParam object`

  A header for a credential to send.

  - `name: string`

    An HTTP header name, up to 128 bytes.

  - `value: string`

    The header's whole value, with any scheme, as in `Bearer sk_...`. Up to 8,192 bytes. Never returned.

### Beta Claude Tag Bundle Credential MCP OAuth Auth

- `BetaClaudeTagBundleCredentialMCPOAuthAuth object`

  A credential of the type `mcp_oauth`, which is managed in claude.ai.

  - `type: "mcp_oauth"`

### Beta Claude Tag Bundle Credential OAuth2 Authorization Code Auth

- `BetaClaudeTagBundleCredentialOAuth2AuthorizationCodeAuth object`

  A credential of the type `oauth2_authorization_code`, which is managed in claude.ai.

  - `type: "oauth2_authorization_code"`

### Beta Claude Tag Bundle Credential OAuth2 Client Credentials Auth

- `BetaClaudeTagBundleCredentialOAuth2ClientCredentialsAuth object`

  A credential of the type `oauth2_client_credentials`, which is managed in claude.ai.

  - `type: "oauth2_client_credentials"`

### Beta Claude Tag Bundle Credential OAuth2 JWT Bearer Auth

- `BetaClaudeTagBundleCredentialOAuth2JWTBearerAuth object`, described above

### Beta Claude Tag Bundle Credential OAuth2 JWT Bearer Auth Param

- `BetaClaudeTagBundleCredentialOAuth2JWTBearerAuthParam object`, described above

### Beta Claude Tag Bundle Credential OAuth2 JWT Bearer Auth Update

- `BetaClaudeTagBundleCredentialOAuth2JWTBearerAuthUpdate object`, described above

### Beta Claude Tag Deleted Bundle Credential

- `BetaClaudeTagDeletedBundleCredential object`

  Confirms that a credential was deleted.

  - `type: "bundle_credential_deleted"`
  - `bundle_credential_id: string`

    The identifier the credential had.
