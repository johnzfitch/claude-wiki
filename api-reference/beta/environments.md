---
title: "Environments (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/environments
description: "Archive Environment, Create Environment, Delete Environment, List Environments, Get Environment, Update Environment, Work"
updated: 2026-12-06
---

# Environments (Beta)

## Create Environment

**POST** `/v1/environments`

Create a new environment with the specified configuration.

[Parameters, response and examples](environments/create.md)

## List Environments

**GET** `/v1/environments`

List environments with pagination support.

[Parameters, response and examples](environments/list.md)

## Get Environment

**GET** `/v1/environments/{environment_id}`

Retrieve a specific environment by ID.

[Parameters, response and examples](environments/retrieve.md)

## Update Environment

**POST** `/v1/environments/{environment_id}`

Update an existing environment's configuration.

[Parameters, response and examples](environments/update.md)

## Delete Environment

**DELETE** `/v1/environments/{environment_id}`

Delete an environment by ID. Returns a confirmation of the deletion.

[Parameters, response and examples](environments/delete.md)

## Archive Environment

**POST** `/v1/environments/{environment_id}/archive`

Archive an environment by ID. Archived environments cannot be used to create new sessions.

[Parameters, response and examples](environments/archive.md)

## Domain types

### Beta Cloud Config

- `BetaCloudConfig object`

  `cloud` environment configuration.

  - `type: "cloud"`

    Environment type

  - `networking: BetaUnrestrictedNetwork or BetaLimitedNetwork`

    Network configuration policy.

    - `BetaUnrestrictedNetwork object`

      Unrestricted network access.

      - `type: "unrestricted"`

        Network policy type

    - `BetaLimitedNetwork object`

      Limited network access.

      - `type: "limited"`

        Network policy type

      - `allow_mcp_servers: boolean`

        Permits outbound access to MCP server endpoints configured on the agent, beyond those listed in the `allowed_hosts` array.

      - `allow_package_managers: boolean`

        Permits outbound access to public package registries (PyPI, npm, etc.) beyond those listed in the `allowed_hosts` array.

      - `allowed_hosts: array of string`

        Specifies domains the container can reach.

  - `packages: BetaPackages`

    Package manager configuration.

    - `type: optional "packages"`

      Package configuration type

      default: packages

    - `apt: array of string`

      Ubuntu/Debian packages to install

    - `cargo: array of string`

      Rust packages to install

    - `gem: array of string`

      Ruby packages to install

    - `go: array of string`

      Go packages to install

    - `npm: array of string`

      Node.js packages to install

    - `pip: array of string`

      Python packages to install

### Beta Cloud Config Params

- `BetaCloudConfigParams object`

  Request params for `cloud` environment configuration.

  Fields default to null; on update, omitted fields preserve the
  existing value.

  - `type: "cloud"`

    Environment type

  - `networking: optional BetaUnrestrictedNetwork or BetaLimitedNetworkParams or null`

    Network configuration policy. Omit on update to preserve the existing value.

    - `BetaUnrestrictedNetwork object`

      Unrestricted network access.

      - `type: "unrestricted"`

        Network policy type

    - `BetaLimitedNetworkParams object`

      Limited network request params.

      Fields default to null; on update, omitted fields preserve the
      existing value.

      - `type: "limited"`

        Network policy type

      - `allow_mcp_servers: optional boolean or null`

        Permits outbound access to MCP server endpoints configured on the agent, beyond those listed in the `allowed_hosts` array. Defaults to `false`.

      - `allow_package_managers: optional boolean or null`

        Permits outbound access to public package registries (PyPI, npm, etc.) beyond those listed in the `allowed_hosts` array. Defaults to `false` on creation. Must be `true` when `packages` are specified.

      - `allowed_hosts: optional array of string or null`

        Specifies domains the container can reach.

  - `packages: optional BetaPackagesParams or null`

    Package manager configuration. Under `limited` networking, requires `networking.allow_package_managers` to be `true`. Omit on update to preserve the existing value.

    - `type: optional "packages"`

      Package configuration type

      default: packages

    - `apt: optional array of string or null`

      Ubuntu/Debian packages to install

    - `cargo: optional array of string or null`

      Rust packages to install

    - `gem: optional array of string or null`

      Ruby packages to install

    - `go: optional array of string or null`

      Go packages to install

    - `npm: optional array of string or null`

      Node.js packages to install

    - `pip: optional array of string or null`

      Python packages to install

### Beta Environment

- `BetaEnvironment object`

  Unified Environment resource for both cloud and self-hosted environments.

  - `type: "environment"`

    The type of object (always 'environment')

    default: environment

  - `id: string`

    Environment identifier (e.g., 'env_...')

  - `archived_at: string or null`

    RFC 3339 timestamp when environment was archived, or null if not archived

  - `config: BetaCloudConfig or BetaSelfHostedConfig`

    Environment configuration (either Anthropic Cloud or self-hosted)

    - `BetaCloudConfig object`, described above
    - `BetaSelfHostedConfig object`

      Configuration for self-hosted environments.

      - `type: "self_hosted"`

        Environment type

  - `created_at: string`

    RFC 3339 timestamp when environment was created

  - `description: string or null`

    User-provided description for the environment; null when unset

  - `metadata: map[string]`

    User-provided metadata key-value pairs

  - `name: string`

    Human-readable name for the environment

  - `updated_at: string`

    RFC 3339 timestamp when environment was last updated

  - `scope: optional "organization" or "account"`

    The visibility scope for this environment. 'organization' means visible to all accounts. 'account' means visible only to the owning account.

    - `"organization"`
    - `"account"`

### Beta Environment Archived Error Details

- `BetaEnvironmentArchivedErrorDetails object`
  - `error_code: "environment_archived"`

### Beta Environment Create Disabled Error Details

- `BetaEnvironmentCreateDisabledErrorDetails object`
  - `error_code: "environment_create_disabled"`

### Beta Environment Delete Response

- `BetaEnvironmentDeleteResponse object`

  Response after deleting an environment.

  Fields: see [Delete Environment (Beta)](environments/delete.md).

### Beta Environment Not Found Error Details

- `BetaEnvironmentNotFoundErrorDetails object`
  - `error_code: "environment_not_found"`

### Beta Environment Update Disabled Error Details

- `BetaEnvironmentUpdateDisabledErrorDetails object`
  - `error_code: "environment_update_disabled"`

### Beta Invalid Config Type Change Error Details

- `BetaInvalidConfigTypeChangeErrorDetails object`
  - `error_code: "invalid_config_type_change"`

### Beta Invalid Metadata Error Details

- `BetaInvalidMetadataErrorDetails object`
  - `error_code: "invalid_metadata"`

### Beta Limited Network

- `BetaLimitedNetwork object`, described above

### Beta Limited Network Params

- `BetaLimitedNetworkParams object`, described above

### Beta Packages

- `BetaPackages object`

  Packages (and their versions) available in this environment.

  - `type: optional "packages"`

    Package configuration type

    default: packages

  - `apt: array of string`

    Ubuntu/Debian packages to install

  - `cargo: array of string`

    Rust packages to install

  - `gem: array of string`

    Ruby packages to install

  - `go: array of string`

    Go packages to install

  - `npm: array of string`

    Node.js packages to install

  - `pip: array of string`

    Python packages to install

### Beta Packages Params

- `BetaPackagesParams object`

  Specify packages (and optionally their versions) available in this environment.

  When versioning, use the version semantics relevant for the package manager, e.g. for `pip` use `package==1.0.0`. You are responsible for validating the package and version exist. Unversioned installs the latest.

  Under `limited` networking, requires `networking.allow_package_managers` to be `true`.

  - `type: optional "packages"`

    Package configuration type

    default: packages

  - `apt: optional array of string or null`

    Ubuntu/Debian packages to install

  - `cargo: optional array of string or null`

    Rust packages to install

  - `gem: optional array of string or null`

    Ruby packages to install

  - `go: optional array of string or null`

    Go packages to install

  - `npm: optional array of string or null`

    Node.js packages to install

  - `pip: optional array of string or null`

    Python packages to install

### Beta Self Hosted Config

- `BetaSelfHostedConfig object`

  Configuration for self-hosted environments.

  - `type: "self_hosted"`

    Environment type

### Beta Self Hosted Config Params

- `BetaSelfHostedConfigParams object`

  Request params for `self_hosted` environment configuration.

  - `type: "self_hosted"`

    Environment type

### Beta Unrestricted Network

- `BetaUnrestrictedNetwork object`

  Unrestricted network access.

  - `type: "unrestricted"`

    Network policy type

## Errors

### environment_archived

HTTP status 400

- `error_code: "environment_archived"`

  The environment is archived, so it cannot be updated.

  - `details: BetaEnvironmentArchivedErrorDetails`
    - `error_code: "environment_archived"`

### invalid_config_type_change

HTTP status 400

- `error_code: "invalid_config_type_change"`

  `config.type` differs from the environment's stored type, which cannot change after creation.

  - `details: BetaInvalidConfigTypeChangeErrorDetails`
    - `error_code: "invalid_config_type_change"`

### invalid_metadata

HTTP status 400

- `error_code: "invalid_metadata"`

  `metadata` has too many keys, a key or value that is too long, or a reserved key. The message names each problem.

  - `details: BetaInvalidMetadataErrorDetails`
    - `error_code: "invalid_metadata"`

### environment_create_disabled

HTTP status 403

- `error_code: "environment_create_disabled"`

  Anthropic has turned off creating environments for this organization. Existing environments still work.

  - `details: BetaEnvironmentCreateDisabledErrorDetails`
    - `error_code: "environment_create_disabled"`

### environment_update_disabled

HTTP status 403

- `error_code: "environment_update_disabled"`

  Anthropic has turned off updating environments for this organization. Existing environments still work as they are.

  - `details: BetaEnvironmentUpdateDisabledErrorDetails`
    - `error_code: "environment_update_disabled"`

### environment_not_found

HTTP status 404

- `error_code: "environment_not_found"`

  `settings.environment_id` names no Environment within the organization's reach.

  - `details: BetaEnvironmentNotFoundErrorDetails`
    - `error_code: "environment_not_found"`

## Environments › Work

### Get Work Item

**GET** `/v1/environments/{environment_id}/work/{work_id}`

Retrieve detailed information about a specific work item.

This endpoint accepts a Claude API key. It rejects the environment key and the work item's `secret`. On [Claude Platform on AWS](../../api-guides/build-with-claude/claude-platform-on-aws.md) or [Claude Models on Google Cloud (Anthropic managed)](../../api-guides/build-with-claude/google-cloud/anthropic-managed.md), use that platform's credentials instead.

[Parameters, response and examples](environments/work/retrieve.md)

### Poll for Work

**GET** `/v1/environments/{environment_id}/work/poll`

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

Long poll for work items in the queue.

[Parameters, response and examples](environments/work/poll.md)

### Acknowledge Work

**POST** `/v1/environments/{environment_id}/work/{work_id}/ack`

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

Acknowledge receipt of a work item, transitioning it from 'queued' to 'starting' and removing it from the queue.

[Parameters, response and examples](environments/work/ack.md)

### Record Heartbeat

**POST** `/v1/environments/{environment_id}/work/{work_id}/heartbeat`

Note: these endpoints are called automatically by the pre-built environment worker provided in the SDKs and CLI, for orchestrating sessions with self-hosted sandbox environments. They are included here as a reference; you do not need to invoke them directly.

Record a heartbeat for a work item to maintain the lease.

[Parameters, response and examples](environments/work/heartbeat.md)

### Stop Work

**POST** `/v1/environments/{environment_id}/work/{work_id}/stop`

Stop a work item, initiating graceful or forced shutdown.

[Parameters, response and examples](environments/work/stop.md)

### List Work Items

**GET** `/v1/environments/{environment_id}/work`

List work items in an environment.

This endpoint accepts the environment key as a bearer token. It rejects a Claude API key. On [Claude Platform on AWS](../../api-guides/build-with-claude/claude-platform-on-aws.md) or [Claude Models on Google Cloud (Anthropic managed)](../../api-guides/build-with-claude/google-cloud/anthropic-managed.md), use that platform's credentials instead.

[Parameters, response and examples](environments/work/list.md)

### Update Work Item

**POST** `/v1/environments/{environment_id}/work/{work_id}`

Update work item metadata with merge semantics.

This endpoint accepts a Claude API key. It rejects the environment key and the work item's `secret`. On [Claude Platform on AWS](../../api-guides/build-with-claude/claude-platform-on-aws.md) or [Claude Models on Google Cloud (Anthropic managed)](../../api-guides/build-with-claude/google-cloud/anthropic-managed.md), use that platform's credentials instead.

[Parameters, response and examples](environments/work/update.md)

### Get Queue Statistics

**GET** `/v1/environments/{environment_id}/work/stats`

Get statistics about the work queue for an environment.

[Parameters, response and examples](environments/work/stats.md)
