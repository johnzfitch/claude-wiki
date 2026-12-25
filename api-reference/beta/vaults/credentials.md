---
title: "Credentials (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/vaults/credentials
description: "Archive a Credential, Create a Credential, Delete a Credential, List Credentials, Validate an MCP OAuth Credential, Retrieve a Credential, Update a Credential"
---

# Credentials (Beta)

## Create a Credential

**POST** `/v1/vaults/{vault_id}/credentials`

Create a Credential

[Parameters, response and examples](credentials/create.md)

## List Credentials

**GET** `/v1/vaults/{vault_id}/credentials`

List Credentials

[Parameters, response and examples](credentials/list.md)

## Retrieve a Credential

**GET** `/v1/vaults/{vault_id}/credentials/{credential_id}`

Retrieve a Credential

[Parameters, response and examples](credentials/retrieve.md)

## Update a Credential

**POST** `/v1/vaults/{vault_id}/credentials/{credential_id}`

Update a Credential

[Parameters, response and examples](credentials/update.md)

## Delete a Credential

**DELETE** `/v1/vaults/{vault_id}/credentials/{credential_id}`

Delete a Credential

[Parameters, response and examples](credentials/delete.md)

## Archive a Credential

**POST** `/v1/vaults/{vault_id}/credentials/{credential_id}/archive`

Archive a Credential

[Parameters, response and examples](credentials/archive.md)

## Validate an MCP OAuth Credential

**POST** `/v1/vaults/{vault_id}/credentials/{credential_id}/mcp_oauth_validate`

Validate an MCP OAuth Credential

[Parameters, response and examples](credentials/mcp-oauth-validate.md)

## Domain types

### Beta Managed Agents Credential

- `BetaManagedAgentsCredential object`

  A credential stored in a vault. Sensitive fields are never returned in responses.

  - `type: "vault_credential"`
  - `id: string`

    The unique ID of the credential (`vcrd_...`).

  - `archived_at: string or null`

    When the credential was archived. Null if not archived.

    format: date-time

  - `auth: BetaManagedAgentsMCPOAuthAuthResponse or BetaManagedAgentsStaticBearerAuthResponse or BetaManagedAgentsEnvironmentVariableAuthResponse`

    Authentication configuration for this credential.

    - `BetaManagedAgentsMCPOAuthAuthResponse object`

      OAuth credential details for an MCP server.

      - `type: "mcp_oauth"`
      - `mcp_server_url: string`

        URL of the MCP server this credential authenticates against.

      - `expires_at: optional string or null`

        When the credential's access token expires, in RFC 3339. Absent if the expiry isn't known.

        format: date-time

      - `refresh: optional BetaManagedAgentsMCPOAuthRefreshResponse or null`

        Refresh token configuration, if the credential supports token refresh.

        - `client_id: string`

          The OAuth client ID used when refreshing the access token.

        - `token_endpoint: string`

          Token endpoint URL used to refresh the access token.

        - `token_endpoint_auth: BetaManagedAgentsTokenEndpointAuthNoneResponse or BetaManagedAgentsTokenEndpointAuthBasicResponse or BetaManagedAgentsTokenEndpointAuthPostResponse`
          - `BetaManagedAgentsTokenEndpointAuthNoneResponse object`

            Token endpoint requires no client authentication.

            - `type: "none"`
          - `BetaManagedAgentsTokenEndpointAuthBasicResponse object`

            Token endpoint uses HTTP Basic authentication with client credentials.

            - `type: "client_secret_basic"`
          - `BetaManagedAgentsTokenEndpointAuthPostResponse object`

            Token endpoint uses POST body authentication with client credentials.

            - `type: "client_secret_post"`
        - `resource: optional string or null`

          OAuth resource indicator.

        - `scope: optional string or null`

          OAuth scope for the refresh request.

    - `BetaManagedAgentsStaticBearerAuthResponse object`

      Static bearer token credential details for an MCP server.

      - `type: "static_bearer"`
      - `mcp_server_url: string`

        URL of the MCP server this credential authenticates against.

    - `BetaManagedAgentsEnvironmentVariableAuthResponse object`

      Environment variable credential details. The secret value is never returned.

      - `type: "environment_variable"`
      - `injection_location: BetaManagedAgentsInjectionLocationResponse`

        Where in the outbound request the secret value is substituted.

        - `body: boolean`

          Whether the placeholder is substituted in the request body.

        - `header: boolean`

          Whether the placeholder is substituted in request header values.

      - `networking: BetaManagedAgentsUnrestrictedCredentialNetworkingResponse or BetaManagedAgentsLimitedCredentialNetworkingResponse`

        Outbound hosts the secret value is substituted on.

        - `BetaManagedAgentsUnrestrictedCredentialNetworkingResponse object`

          The secret is substituted on any host the session's Environment network policy permits egress to.

          - `type: "unrestricted"`
        - `BetaManagedAgentsLimitedCredentialNetworkingResponse object`

          The secret is substituted only on requests to the listed hosts.

          - `type: "limited"`
          - `allowed_hosts: array of string`

            The destination hosts of the outbound requests that the credential's secret is substituted into.

            An entry matches the request host exactly. An entry such as `*.example.com` matches any subdomain of `example.com` but not `example.com` itself.

      - `secret_name: string`

        Name of the environment variable.

  - `created_at: string`

    A timestamp in RFC 3339 format

    format: date-time

  - `metadata: map[string]`

    Arbitrary key-value metadata attached to the credential.

  - `updated_at: string`

    A timestamp in RFC 3339 format

    format: date-time

  - `vault_id: string`

    Identifier of the vault this credential belongs to.

  - `display_name: optional string or null`

    Human-readable name for the credential.

### Beta Managed Agents Credential Networking Params

- `BetaManagedAgentsCredentialNetworkingParams = BetaManagedAgentsUnrestrictedCredentialNetworkingParams or BetaManagedAgentsLimitedCredentialNetworkingParams`
  - `BetaManagedAgentsUnrestrictedCredentialNetworkingParams object`

    Substitute the secret on any host the session's Environment network policy permits egress to. The Environment's network policy is the only boundary on where the secret can reach.

    - `type: "unrestricted"`
  - `BetaManagedAgentsLimitedCredentialNetworkingParams object`

    Substitute the secret only on requests to the listed hosts.

    - `type: "limited"`
    - `allowed_hosts: array of string`

      The destination hosts of the outbound requests that the credential's secret is substituted into.

      Each entry is a bare hostname (`api.example.com`), an IPv4 address (`192.0.2.1`), or a `*.` wildcard (`*.example.com`). URLs, ports, paths, and IPv6 addresses aren't accepted. The list can have up to 16 entries.

### Beta Managed Agents Credential Validation

- `BetaManagedAgentsCredentialValidation object`

  Result of live-probing a credential against its configured MCP server.

  - `type: "vault_credential_validation"`
  - `credential_id: string`

    Unique identifier of the credential that was validated.

  - `has_refresh_token: boolean`

    Whether the credential has a refresh token configured.

  - `mcp_probe: BetaManagedAgentsMCPProbe or null`

    Details of the MCP probe step that failed, or `null` if the probe succeeded or there was no access token to test.

    - `http_response: BetaManagedAgentsRefreshHTTPResponse or null`

      The HTTP error response from the MCP server, or `null` if the MCP server didn't return one for the failing step, for example after a timeout or a DNS or TLS failure.

      - `body: string`

        Response body. May be truncated and has sensitive values scrubbed.

      - `body_truncated: boolean`

        Whether `body` was truncated.

      - `content_type: string`

        Value of the `Content-Type` response header.

      - `status_code: number`

        HTTP status code.

        format: int32

    - `method: string`

      The MCP method that failed (for example `initialize` or `tools/list`).

  - `refresh: BetaManagedAgentsRefreshObject or null`

    Details of the refresh-token exchange attempted on a 401. Null when no refresh was attempted.

    - `http_response: BetaManagedAgentsRefreshHTTPResponse or null`

      The captured HTTP error response from the token endpoint. Populated only when `status` is `failed`.

    - `status: "succeeded" or "failed" or "connect_error" or "no_refresh_token"`

      Outcome of the refresh attempt.

      - `"succeeded"`

        The token endpoint returned a new access token.

      - `"failed"`

        The token endpoint returned an error response. See `http_response` for detail.

      - `"connect_error"`

        The token endpoint could not be reached (DNS, TLS, or connection error).

      - `"no_refresh_token"`

        No refresh token is stored for the credential, so no exchange was attempted.

  - `status: BetaManagedAgentsCredentialValidationStatus`

    Overall verdict of the validation probe.

    - `"valid"`

      The credential successfully authenticated against its MCP server.

    - `"invalid"`

      The probe reached the MCP server and the server rejected the credential, or no access token is stored. A refresh, if one was tried, didn't recover it. Usually the end user needs to authorize again.

    - `"unknown"`

      The probe couldn't tell whether the credential works, for example because of a network error or because a refresh succeeded but the new access token wasn't tested. Validate the credential again to find out.

  - `validated_at: string`

    When the validation probe was performed.

    format: date-time

  - `vault_id: string`

    Identifier of the vault containing the credential.

### Beta Managed Agents Credential Validation Status

- `BetaManagedAgentsCredentialValidationStatus = "valid" or "invalid" or "unknown"`

  Overall verdict of a credential validation probe.

  - `"valid"`

    The credential successfully authenticated against its MCP server.

  - `"invalid"`

    The probe reached the MCP server and the server rejected the credential, or no access token is stored. A refresh, if one was tried, didn't recover it. Usually the end user needs to authorize again.

  - `"unknown"`

    The probe couldn't tell whether the credential works, for example because of a network error or because a refresh succeeded but the new access token wasn't tested. Validate the credential again to find out.

### Beta Managed Agents Deleted Credential

- `BetaManagedAgentsDeletedCredential object`

  Confirmation of a deleted credential.

  - `type: "vault_credential_deleted"`
  - `vault_credential_id: string`

    The unique ID of the deleted credential (`vcrd_...`).

  - `id: string`

    **Deprecated**: Use `vault_credential_id` instead; `id` always has the same value.

    The unique ID of the deleted credential (`vcrd_...`).

### Beta Managed Agents Environment Variable Auth Response

- `BetaManagedAgentsEnvironmentVariableAuthResponse object`, described above

### Beta Managed Agents Environment Variable Create Params

- `BetaManagedAgentsEnvironmentVariableCreateParams object`

  Parameters for creating an environment variable credential.

  - `type: "environment_variable"`
  - `networking: BetaManagedAgentsCredentialNetworkingParams`

    Outbound hosts the secret value is substituted on.

    - `BetaManagedAgentsUnrestrictedCredentialNetworkingParams object`

      Substitute the secret on any host the session's Environment network policy permits egress to. The Environment's network policy is the only boundary on where the secret can reach.

      - `type: "unrestricted"`
    - `BetaManagedAgentsLimitedCredentialNetworkingParams object`, described above
  - `secret_name: string`

    Name of the environment variable. Immutable after create.

    minLength: 1, maxLength: 255, pattern: `^[A-Z_][A-Z0-9_]*$`

  - `secret_value: string`

    The secret to substitute into the agent's outbound requests. It's write-only and never returned in responses.

    minLength: 1, maxLength: 4096, pattern: `^[^\x00-\x1f\x7f]*$`

  - `injection_location: optional BetaManagedAgentsInjectionLocationParams`

    Where in the outbound request the secret value may be substituted.

    - `body: optional boolean`

      Substitute when the placeholder appears in the request body.

    - `header: optional boolean`

      Substitute when the placeholder appears in a request header value.

### Beta Managed Agents Environment Variable Update Params

- `BetaManagedAgentsEnvironmentVariableUpdateParams object`

  Parameters for updating an environment variable credential. `secret_name` is immutable.

  - `type: "environment_variable"`
  - `injection_location: optional BetaManagedAgentsInjectionLocationUpdateParams`

    Updated injection location.

    - `body: optional boolean`

      Substitute when the placeholder appears in the request body.

    - `header: optional boolean`

      Substitute when the placeholder appears in a request header value.

  - `networking: optional BetaManagedAgentsCredentialNetworkingParams or null`

    The new networking scope, which replaces the stored one as a whole.

    - `BetaManagedAgentsUnrestrictedCredentialNetworkingParams object`

      Substitute the secret on any host the session's Environment network policy permits egress to. The Environment's network policy is the only boundary on where the secret can reach.

      - `type: "unrestricted"`
    - `BetaManagedAgentsLimitedCredentialNetworkingParams object`, described above
  - `secret_value: optional string or null`

    The new secret value to replace the stored one.

    minLength: 1, maxLength: 4096, pattern: `^[^\x00-\x1f\x7f]*$`

### Beta Managed Agents Injection Location Params

- `BetaManagedAgentsInjectionLocationParams object`

  Where in the outbound request the secret value may be substituted.

  - `body: optional boolean`

    Substitute when the placeholder appears in the request body.

  - `header: optional boolean`

    Substitute when the placeholder appears in a request header value.

### Beta Managed Agents Injection Location Response

- `BetaManagedAgentsInjectionLocationResponse object`

  Where in the outbound request the secret value is substituted.

  - `body: boolean`

    Whether the placeholder is substituted in the request body.

  - `header: boolean`

    Whether the placeholder is substituted in request header values.

### Beta Managed Agents Injection Location Update Params

- `BetaManagedAgentsInjectionLocationUpdateParams object`

  Changes which parts of an outbound request the secret is substituted into. A location you leave out keeps its current setting.

  After the change, at least one location must be enabled.

  See [Authenticate with vaults](../../../api-guides/managed-agents/vaults.md#add-a-credential) to learn more about injection locations.

  - `body: optional boolean`

    Substitute when the placeholder appears in the request body.

  - `header: optional boolean`

    Substitute when the placeholder appears in a request header value.

### Beta Managed Agents Limited Credential Networking Params

- `BetaManagedAgentsLimitedCredentialNetworkingParams object`, described above

### Beta Managed Agents Limited Credential Networking Response

- `BetaManagedAgentsLimitedCredentialNetworkingResponse object`, described above

### Beta Managed Agents MCP OAuth Auth Response

- `BetaManagedAgentsMCPOAuthAuthResponse object`, described above

### Beta Managed Agents MCP OAuth Create Params

- `BetaManagedAgentsMCPOAuthCreateParams object`

  Parameters for creating an MCP OAuth credential.

  - `type: "mcp_oauth"`
  - `access_token: string`

    The OAuth access token to send to the MCP server.

    minLength: 1, maxLength: 8192, pattern: `^[^\x00-\x1f\x7f]*$`

  - `mcp_server_url: string`

    URL of the MCP server this credential authenticates against.

    minLength: 1, maxLength: 2047

  - `expires_at: optional string or null`

    When `access_token` expires, in RFC 3339.

    Must be in the future.

    format: date-time

  - `refresh: optional BetaManagedAgentsMCPOAuthRefreshParams or null`

    Refresh token configuration, if the credential supports token refresh.

    - `client_id: string`

      The OAuth client ID to use when refreshing the access token. It can't be changed after the credential is created.

      minLength: 1, maxLength: 1024

    - `refresh_token: string`

      The OAuth refresh token that the API uses to get a new access token when the current one expires.

      minLength: 1, maxLength: 8192

    - `token_endpoint: string`

      Token endpoint URL used to refresh the access token.

      minLength: 1, maxLength: 2047

    - `token_endpoint_auth: BetaManagedAgentsTokenEndpointAuthNoneParam or BetaManagedAgentsTokenEndpointAuthBasicParam or BetaManagedAgentsTokenEndpointAuthPostParam`
      - `BetaManagedAgentsTokenEndpointAuthNoneParam object`

        Token endpoint requires no client authentication.

        - `type: "none"`
      - `BetaManagedAgentsTokenEndpointAuthBasicParam object`

        Token endpoint uses HTTP Basic authentication with client credentials.

        - `type: "client_secret_basic"`
        - `client_secret: string`

          The OAuth client secret, sent to `token_endpoint` with HTTP Basic authentication.

          minLength: 1, maxLength: 512

      - `BetaManagedAgentsTokenEndpointAuthPostParam object`

        Token endpoint uses POST body authentication with client credentials.

        - `type: "client_secret_post"`
        - `client_secret: string`

          The OAuth client secret, sent to `token_endpoint` in the POST body.

          minLength: 1, maxLength: 512

    - `resource: optional string or null`

      OAuth resource indicator.

      minLength: 1, maxLength: 2047

    - `scope: optional string or null`

      OAuth scope for the refresh request.

      minLength: 1, maxLength: 8192

### Beta Managed Agents MCP OAuth Refresh Params

- `BetaManagedAgentsMCPOAuthRefreshParams object`

  OAuth refresh token parameters for creating a credential with refresh support.

  - `client_id: string`

    The OAuth client ID to use when refreshing the access token. It can't be changed after the credential is created.

    minLength: 1, maxLength: 1024

  - `refresh_token: string`

    The OAuth refresh token that the API uses to get a new access token when the current one expires.

    minLength: 1, maxLength: 8192

  - `token_endpoint: string`

    Token endpoint URL used to refresh the access token.

    minLength: 1, maxLength: 2047

  - `token_endpoint_auth: BetaManagedAgentsTokenEndpointAuthNoneParam or BetaManagedAgentsTokenEndpointAuthBasicParam or BetaManagedAgentsTokenEndpointAuthPostParam`
    - `BetaManagedAgentsTokenEndpointAuthNoneParam object`

      Token endpoint requires no client authentication.

      - `type: "none"`
    - `BetaManagedAgentsTokenEndpointAuthBasicParam object`, described above
    - `BetaManagedAgentsTokenEndpointAuthPostParam object`, described above
  - `resource: optional string or null`

    OAuth resource indicator.

    minLength: 1, maxLength: 2047

  - `scope: optional string or null`

    OAuth scope for the refresh request.

    minLength: 1, maxLength: 8192

### Beta Managed Agents MCP OAuth Refresh Response

- `BetaManagedAgentsMCPOAuthRefreshResponse object`

  OAuth refresh token configuration returned in credential responses.

  - `client_id: string`

    The OAuth client ID used when refreshing the access token.

  - `token_endpoint: string`

    Token endpoint URL used to refresh the access token.

  - `token_endpoint_auth: BetaManagedAgentsTokenEndpointAuthNoneResponse or BetaManagedAgentsTokenEndpointAuthBasicResponse or BetaManagedAgentsTokenEndpointAuthPostResponse`
    - `BetaManagedAgentsTokenEndpointAuthNoneResponse object`

      Token endpoint requires no client authentication.

      - `type: "none"`
    - `BetaManagedAgentsTokenEndpointAuthBasicResponse object`

      Token endpoint uses HTTP Basic authentication with client credentials.

      - `type: "client_secret_basic"`
    - `BetaManagedAgentsTokenEndpointAuthPostResponse object`

      Token endpoint uses POST body authentication with client credentials.

      - `type: "client_secret_post"`
  - `resource: optional string or null`

    OAuth resource indicator.

  - `scope: optional string or null`

    OAuth scope for the refresh request.

### Beta Managed Agents MCP OAuth Refresh Update Params

- `BetaManagedAgentsMCPOAuthRefreshUpdateParams object`

  Parameters for updating OAuth refresh token configuration.

  - `refresh_token: optional string or null`

    The new OAuth refresh token to replace the stored one.

    minLength: 1, maxLength: 8192

  - `scope: optional string or null`

    The new OAuth scope for refresh requests. Send an empty string to clear the stored scope.

    maxLength: 8192

  - `token_endpoint_auth: optional BetaManagedAgentsTokenEndpointAuthBasicUpdateParam or BetaManagedAgentsTokenEndpointAuthPostUpdateParam`
    - `BetaManagedAgentsTokenEndpointAuthBasicUpdateParam object`

      Updated HTTP Basic authentication parameters for the token endpoint.

      - `type: "client_secret_basic"`
      - `client_secret: optional string or null`

        A new OAuth client secret to replace the stored one.

        The credential must already use `client_secret_basic` or `client_secret_post`. It keeps its current `token_endpoint_auth` type, even if the `type` sent with this secret is the other one.

        minLength: 1, maxLength: 512

    - `BetaManagedAgentsTokenEndpointAuthPostUpdateParam object`

      Updated POST body authentication parameters for the token endpoint.

      - `type: "client_secret_post"`
      - `client_secret: optional string or null`

        A new OAuth client secret to replace the stored one.

        The credential must already use `client_secret_basic` or `client_secret_post`. It keeps its current `token_endpoint_auth` type, even if the `type` sent with this secret is the other one.

        minLength: 1, maxLength: 512

### Beta Managed Agents MCP OAuth Update Params

- `BetaManagedAgentsMCPOAuthUpdateParams object`

  Parameters for updating an MCP OAuth credential. The `mcp_server_url` is immutable.

  - `type: "mcp_oauth"`
  - `access_token: optional string or null`

    The new OAuth access token to replace the stored one.

    minLength: 1, maxLength: 8192, pattern: `^[^\x00-\x1f\x7f]*$`

  - `expires_at: optional string or null`

    When the credential's access token expires, in RFC 3339. Leave it out to keep the stored expiry.

    If you send a new `access_token`, send its `expires_at` too, or the new token keeps the old expiry.

    Must be in the future.

    format: date-time

  - `refresh: optional BetaManagedAgentsMCPOAuthRefreshUpdateParams or null`

    Updated refresh token configuration.

    - `refresh_token: optional string or null`

      The new OAuth refresh token to replace the stored one.

      minLength: 1, maxLength: 8192

    - `scope: optional string or null`

      The new OAuth scope for refresh requests. Send an empty string to clear the stored scope.

      maxLength: 8192

    - `token_endpoint_auth: optional BetaManagedAgentsTokenEndpointAuthBasicUpdateParam or BetaManagedAgentsTokenEndpointAuthPostUpdateParam`
      - `BetaManagedAgentsTokenEndpointAuthBasicUpdateParam object`, described above
      - `BetaManagedAgentsTokenEndpointAuthPostUpdateParam object`, described above

### Beta Managed Agents MCP Probe

- `BetaManagedAgentsMCPProbe object`

  The failing step of an MCP validation probe.

  - `http_response: BetaManagedAgentsRefreshHTTPResponse or null`

    The HTTP error response from the MCP server, or `null` if the MCP server didn't return one for the failing step, for example after a timeout or a DNS or TLS failure.

    - `body: string`

      Response body. May be truncated and has sensitive values scrubbed.

    - `body_truncated: boolean`

      Whether `body` was truncated.

    - `content_type: string`

      Value of the `Content-Type` response header.

    - `status_code: number`

      HTTP status code.

      format: int32

  - `method: string`

    The MCP method that failed (for example `initialize` or `tools/list`).

### Beta Managed Agents Refresh HTTP Response

- `BetaManagedAgentsRefreshHTTPResponse object`

  An HTTP response captured during a credential validation probe.

  - `body: string`

    Response body. May be truncated and has sensitive values scrubbed.

  - `body_truncated: boolean`

    Whether `body` was truncated.

  - `content_type: string`

    Value of the `Content-Type` response header.

  - `status_code: number`

    HTTP status code.

    format: int32

### Beta Managed Agents Refresh Object

- `BetaManagedAgentsRefreshObject object`

  Outcome of a refresh-token exchange attempted during credential validation.

  - `http_response: BetaManagedAgentsRefreshHTTPResponse or null`

    The captured HTTP error response from the token endpoint. Populated only when `status` is `failed`.

    - `body: string`

      Response body. May be truncated and has sensitive values scrubbed.

    - `body_truncated: boolean`

      Whether `body` was truncated.

    - `content_type: string`

      Value of the `Content-Type` response header.

    - `status_code: number`

      HTTP status code.

      format: int32

  - `status: "succeeded" or "failed" or "connect_error" or "no_refresh_token"`

    Outcome of the refresh attempt.

    - `"succeeded"`

      The token endpoint returned a new access token.

    - `"failed"`

      The token endpoint returned an error response. See `http_response` for detail.

    - `"connect_error"`

      The token endpoint could not be reached (DNS, TLS, or connection error).

    - `"no_refresh_token"`

      No refresh token is stored for the credential, so no exchange was attempted.

### Beta Managed Agents Static Bearer Auth Response

- `BetaManagedAgentsStaticBearerAuthResponse object`

  Static bearer token credential details for an MCP server.

  - `type: "static_bearer"`
  - `mcp_server_url: string`

    URL of the MCP server this credential authenticates against.

### Beta Managed Agents Static Bearer Create Params

- `BetaManagedAgentsStaticBearerCreateParams object`

  Parameters for creating a static bearer token credential.

  - `type: "static_bearer"`
  - `token: string`

    The static bearer token to send to the MCP server, such as an API key or personal access token.

    minLength: 1, maxLength: 8192, pattern: `^[^\x00-\x1f\x7f]*$`

  - `mcp_server_url: string`

    URL of the MCP server this credential authenticates against.

    minLength: 1, maxLength: 2047

### Beta Managed Agents Static Bearer Update Params

- `BetaManagedAgentsStaticBearerUpdateParams object`

  Parameters for updating a static bearer token credential. The `mcp_server_url` is immutable.

  - `type: "static_bearer"`
  - `token: optional string or null`

    The new static bearer token to replace the stored one.

    minLength: 1, maxLength: 8192, pattern: `^[^\x00-\x1f\x7f]*$`

### Beta Managed Agents Token Endpoint Auth Basic Param

- `BetaManagedAgentsTokenEndpointAuthBasicParam object`, described above

### Beta Managed Agents Token Endpoint Auth Basic Response

- `BetaManagedAgentsTokenEndpointAuthBasicResponse object`

  Token endpoint uses HTTP Basic authentication with client credentials.

  - `type: "client_secret_basic"`

### Beta Managed Agents Token Endpoint Auth Basic Update Param

- `BetaManagedAgentsTokenEndpointAuthBasicUpdateParam object`, described above

### Beta Managed Agents Token Endpoint Auth None Param

- `BetaManagedAgentsTokenEndpointAuthNoneParam object`

  Token endpoint requires no client authentication.

  - `type: "none"`

### Beta Managed Agents Token Endpoint Auth None Response

- `BetaManagedAgentsTokenEndpointAuthNoneResponse object`

  Token endpoint requires no client authentication.

  - `type: "none"`

### Beta Managed Agents Token Endpoint Auth Post Param

- `BetaManagedAgentsTokenEndpointAuthPostParam object`, described above

### Beta Managed Agents Token Endpoint Auth Post Response

- `BetaManagedAgentsTokenEndpointAuthPostResponse object`

  Token endpoint uses POST body authentication with client credentials.

  - `type: "client_secret_post"`

### Beta Managed Agents Token Endpoint Auth Post Update Param

- `BetaManagedAgentsTokenEndpointAuthPostUpdateParam object`, described above

### Beta Managed Agents Unrestricted Credential Networking Params

- `BetaManagedAgentsUnrestrictedCredentialNetworkingParams object`

  Substitute the secret on any host the session's Environment network policy permits egress to. The Environment's network policy is the only boundary on where the secret can reach.

  - `type: "unrestricted"`

### Beta Managed Agents Unrestricted Credential Networking Response

- `BetaManagedAgentsUnrestrictedCredentialNetworkingResponse object`

  The secret is substituted on any host the session's Environment network policy permits egress to.

  - `type: "unrestricted"`
