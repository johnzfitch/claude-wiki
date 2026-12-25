---
title: "API Keys"
source_url: https://platform.claude.com/docs/en/api/organization/api_keys
description: "List API Keys, Retrieve API Key (Admin API), Update API Key"
updated: 2026-12-11
---

# API Keys

## List API Keys

**GET** `/v1/organizations/api_keys`

List API Keys

[Parameters, response and examples](api-keys/list.md)

## Retrieve API Key (Admin API)

**GET** `/v1/organizations/api_keys/{api_key_id}`

Retrieve information about a single API key in your organization, looked up by its ID. This Admin API endpoint requires an Admin API key, is intended for programmatic key management, and never returns the key's secret value. To view or create your own API keys, go to [API keys](https://platform.claude.com/keys/api-keys) in the Claude Console.

[Parameters, response and examples](api-keys/retrieve.md)

## Update API Key

**POST** `/v1/organizations/api_keys/{api_key_id}`

Update API Key

[Parameters, response and examples](api-keys/update.md)

## Domain types

### API Key

- `APIKey object`
  - `type: "api_key"`

    Object type.

    For API Keys, this is always `"api_key"`.

    default: api_key

  - `id: string`

    ID of the API key.

  - `created_at: string`

    RFC 3339 datetime string indicating when the API Key was created.

    format: date-time

  - `created_by: APIKeyCreatedBy or null`

    The ID and type of the actor that created the API key, or `null` when the
    creator is not recorded (legacy, workload-identity-federated, or
    system-created keys).

    - `type: "service_account" or "user"`

      Type of the actor that created the object.

      - `"service_account"`
      - `"user"`
    - `id: string`

      ID of the actor that created the object.

  - `expires_at: string or null`

    RFC 3339 datetime string indicating when the API Key expires, or `null` if it never expires.

    format: date-time

  - `key_type: APIKeyType`

    Type of the API key.

    - `"user"` or `"service_account"`: acts as the user or service account in `principal`.
    - `"legacy_workspace"`: has a Workspace and no `principal`.
    - `"legacy_admin"`: an Admin API key, which has no Workspace and no `principal`.

    No type will ever need more data, because `principal` and `scope` hold it.

    - `"legacy_admin"`
    - `"legacy_workspace"`
    - `"service_account"`
    - `"user"`
  - `name: string`

    Name of the API key.

  - `partial_key_hint: string or null`

    Partially redacted hint for the API key.

  - `principal: APIKeyUserActor or APIKeyServiceAccountActor or null`

    The principal the API key acts as (a User or a Service Account), or `null` if the API key is not bound to a principal.

    - `APIKeyUserActor object`
      - `type: "user_actor"`

        Principal type. Always `"user_actor"` for a User.

        default: user_actor

      - `user_id: string`

        ID of the User the API key acts as.

    - `APIKeyServiceAccountActor object`
      - `type: "service_account_actor"`

        Principal type. Always `"service_account_actor"` for a Service Account.

        default: service_account_actor

      - `service_account_id: string`

        ID of the Service Account the API key acts as.

  - `scope: APIKeyOrganizationScope or APIKeyWorkspaceScope`

    Where the API key belongs: its Workspace (`{"type": "workspace", "workspace_id": "wrkspc_..."}`, with the Workspace's real ID even when it is the organization's default Workspace), or the organization (`{"type": "organization"}`) for an Admin API key or a principal-bound API key that has no Workspace.

    - `APIKeyOrganizationScope object`
      - `type: "organization"`

        Scope type. Always `"organization"`: the API key has no Workspace. Only a principal-bound API key or an Admin API key can have this scope.

        default: organization

    - `APIKeyWorkspaceScope object`
      - `type: "workspace"`

        Scope type. Always `"workspace"`: the API key belongs to one Workspace.

        default: workspace

      - `workspace_id: string`

        ID of the Workspace the API key belongs to, including when it is the organization's default Workspace.

  - `status: "active" or "archived" or "expired" or "inactive"`

    Status of the API key.

    - `"active"`
    - `"archived"`
    - `"expired"`
    - `"inactive"`

### API Key Created By

- `APIKeyCreatedBy object`
  - `type: "service_account" or "user"`

    Type of the actor that created the object.

    - `"service_account"`
    - `"user"`
  - `id: string`

    ID of the actor that created the object.

### API Key Organization Scope

- `APIKeyOrganizationScope object`
  - `type: "organization"`

    Scope type. Always `"organization"`: the API key has no Workspace. Only a principal-bound API key or an Admin API key can have this scope.

    default: organization

### API Key Service Account Actor

- `APIKeyServiceAccountActor object`, described above

### API Key Type

- `APIKeyType = "legacy_admin" or "legacy_workspace" or "service_account" or "user"`

  Type of an API key.

  - `"legacy_admin"`
  - `"legacy_workspace"`
  - `"service_account"`
  - `"user"`

### API Key User Actor

- `APIKeyUserActor object`, described above

### API Key Workspace Scope

- `APIKeyWorkspaceScope object`, described above

### Org API Key Limit Exceeded Error Details

- `OrgAPIKeyLimitExceededErrorDetails object`
  - `error_code: "org_api_key_limit_exceeded"`

### Workspace API Key Limit Exceeded Error Details

- `WorkspaceAPIKeyLimitExceededErrorDetails object`
  - `error_code: "workspace_api_key_limit_exceeded"`

## Errors

### org_api_key_limit_exceeded

HTTP status 400

- `error_code: "org_api_key_limit_exceeded"`

  The organization has reached its limit of active API keys.

  - `details: OrgAPIKeyLimitExceededErrorDetails`
    - `error_code: "org_api_key_limit_exceeded"`

### workspace_api_key_limit_exceeded

HTTP status 400

- `error_code: "workspace_api_key_limit_exceeded"`

  The workspace has reached its limit of active API keys.

  - `details: WorkspaceAPIKeyLimitExceededErrorDetails`
    - `error_code: "workspace_api_key_limit_exceeded"`
