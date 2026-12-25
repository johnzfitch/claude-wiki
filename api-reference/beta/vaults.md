---
title: "Vaults (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/vaults
description: "Archive a Vault, Create a Vault, Credentials, Delete a Vault, List Vaults, Retrieve a Vault, Update a Vault"
---

# Vaults (Beta)

## Create a Vault

**POST** `/v1/vaults`

Create a Vault

[Parameters, response and examples](vaults/create.md)

## List Vaults

**GET** `/v1/vaults`

List Vaults

[Parameters, response and examples](vaults/list.md)

## Retrieve a Vault

**GET** `/v1/vaults/{vault_id}`

Retrieve a Vault

[Parameters, response and examples](vaults/retrieve.md)

## Update a Vault

**POST** `/v1/vaults/{vault_id}`

Update a Vault

[Parameters, response and examples](vaults/update.md)

## Delete a Vault

**DELETE** `/v1/vaults/{vault_id}`

Delete a Vault

[Parameters, response and examples](vaults/delete.md)

## Archive a Vault

**POST** `/v1/vaults/{vault_id}/archive`

Archive a Vault

[Parameters, response and examples](vaults/archive.md)

## Domain types

### Beta Managed Agents Deleted Vault

- `BetaManagedAgentsDeletedVault object`

  Confirmation of a deleted vault.

  - `type: "vault_deleted"`
  - `vault_id: string`

    The unique ID of the deleted vault (`vlt_...`).

  - `id: string`

    **Deprecated**: Use `vault_id` instead; `id` always has the same value.

    The unique ID of the deleted vault (`vlt_...`).

### Beta Managed Agents Vault

- `BetaManagedAgentsVault object`

  A vault that stores credentials for use by agents during sessions.

  - `type: "vault"`
  - `id: string`

    The unique ID of the vault (`vlt_...`).

  - `archived_at: string or null`

    When the vault was archived. Null if not archived.

    format: date-time

  - `created_at: string`

    A timestamp in RFC 3339 format

    format: date-time

  - `display_name: string`

    Human-readable name for the vault.

  - `metadata: map[string]`

    Arbitrary key-value metadata attached to the vault.

  - `updated_at: string`

    A timestamp in RFC 3339 format

    format: date-time

## Vaults › Credentials

### Create a Credential

**POST** `/v1/vaults/{vault_id}/credentials`

Create a Credential

[Parameters, response and examples](vaults/credentials/create.md)

### List Credentials

**GET** `/v1/vaults/{vault_id}/credentials`

List Credentials

[Parameters, response and examples](vaults/credentials/list.md)

### Retrieve a Credential

**GET** `/v1/vaults/{vault_id}/credentials/{credential_id}`

Retrieve a Credential

[Parameters, response and examples](vaults/credentials/retrieve.md)

### Update a Credential

**POST** `/v1/vaults/{vault_id}/credentials/{credential_id}`

Update a Credential

[Parameters, response and examples](vaults/credentials/update.md)

### Delete a Credential

**DELETE** `/v1/vaults/{vault_id}/credentials/{credential_id}`

Delete a Credential

[Parameters, response and examples](vaults/credentials/delete.md)

### Archive a Credential

**POST** `/v1/vaults/{vault_id}/credentials/{credential_id}/archive`

Archive a Credential

[Parameters, response and examples](vaults/credentials/archive.md)

### Validate an MCP OAuth Credential

**POST** `/v1/vaults/{vault_id}/credentials/{credential_id}/mcp_oauth_validate`

Validate an MCP OAuth Credential

[Parameters, response and examples](vaults/credentials/mcp-oauth-validate.md)
