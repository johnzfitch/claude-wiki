---
title: "Memory Versions (Amazon Bedrock) (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/bedrock/memory_stores/memory_versions
description: "List Memory Versions, Redact a Memory Version, Retrieve a Memory Version"
---

# Memory Versions (Amazon Bedrock) (Beta)

## List Memory Versions

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions`

List Memory Versions

[Parameters, response and examples](memory-versions/list.md)

## Retrieve a Memory Version

**GET** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}`

Retrieve a Memory Version

[Parameters, response and examples](memory-versions/retrieve.md)

## Redact a Memory Version

**POST** `/anthropic/v1/memory_stores/{memory_store_id}/memory_versions/{memory_version_id}/redact`

Redact a Memory Version

[Parameters, response and examples](memory-versions/redact.md)

## Domain types

### Beta Managed Agents Bedrock Memory Actor

- `BetaManagedAgentsBedrockMemoryActor = BetaManagedAgentsBedrockSessionActor or BetaManagedAgentsPersonActor or BetaManagedAgentsRoleActor or 2 more`

  Who wrote a memory version. A write through a memory tool is a `session_actor`. A write through the API is the caller, with the fields `created_by` has on a memory store. Treat a `type` you don't know as an unknown writer.

  - `BetaManagedAgentsBedrockSessionActor object`

    A write that an agent made through a memory tool.

    - `type: "session_actor"`
    - `session_id: string`

      ID of the session (`sesn_...`).

    - `session_thread_id: string`

      ID of the thread whose agent made the call (`sthr_...`).

      pattern: `^sthr_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

    - `tool_use_id: string`

      The `id` of the call's `agent.tool_use` event (`sevt_...`).

      pattern: `^sevt_(local_)?01[1-9A-HJ-NP-Za-km-z]{22}$`

  - `BetaManagedAgentsPersonActor object`

    A person who signed in through an identity provider.

    - `type: "person_actor"`
    - `issuer: string`

      The person's identity provider.

      maxLength: 512

    - `subject: string`

      The person's subject at that identity provider.

      maxLength: 1024

  - `BetaManagedAgentsRoleActor object`

    An IAM role.

    - `type: "role_actor"`
    - `arn: string`

      The IAM role's ARN.

      maxLength: 768

    - `role_id: string`

      The IAM role's unique ID.

      maxLength: 128

  - `BetaManagedAgentsIAMUserActor object`

    An IAM user.

    - `type: "iam_user_actor"`
    - `arn: string`

      The IAM user's ARN at the time of the request. Renaming the user changes its ARN and not its ID.

      maxLength: 768

    - `iam_user_id: string`

      The IAM user's unique ID.

      maxLength: 128

  - `BetaManagedAgentsRootUserActor object`

    The root user of an AWS account.

    - `type: "root_user_actor"`
    - `arn: string`

      The root user's ARN.

      maxLength: 768

### Beta Managed Agents Bedrock Memory Version

- `BetaManagedAgentsBedrockMemoryVersion object`

  One entry in a memory's history on Amazon Bedrock, recording a single change and who made it.

  Every change to a memory adds one version, whether it came through the API or through a memory tool. Retrieving a redacted version succeeds, with `content`, `path`, `content_size_bytes`, and `content_sha256` set to `null`. Check `redacted_at` to find out whether a version was redacted.

  - `type: "memory_version"`
  - `id: string`

    Unique identifier for this version (a `memver_...` value).

    pattern: `^memver_(local_)?[0-9A-Za-z]{24}$`

  - `content: string or null`

    The memory's UTF-8 text content as of this version. `null` when `view=basic`, when `operation` is `deleted`, or when redacted.

  - `content_sha256: string or null`

    Lowercase hex SHA-256 digest of `content` as of this version (64 characters). `null` when `operation` is `deleted` or when redacted.

  - `content_size_bytes: number or null`

    Size of `content` in bytes as of this version. `null` when `operation` is `deleted` or when redacted.

    format: int32

  - `created_at: string`

    When this version was written.

    format: date-time

  - `created_by: BetaManagedAgentsBedrockMemoryActor`

    Who made this change to the memory. Redacting the version doesn't change this field.

    - `BetaManagedAgentsBedrockSessionActor object`, described above
    - `BetaManagedAgentsPersonActor object`, described above
    - `BetaManagedAgentsRoleActor object`, described above
    - `BetaManagedAgentsIAMUserActor object`, described above
    - `BetaManagedAgentsRootUserActor object`, described above
  - `memory_id: string`

    The ID of the memory that this version belongs to (`mem_...`). It stays valid as a filter after the memory is deleted.

    pattern: `^mem_(local_)?[0-9A-Za-z]{24}$`

  - `memory_store_id: string`

    ID of the memory store this version belongs to (a `memstore_...` value).

    pattern: `^memstore_(local_)?[0-9A-Za-z]{24}$`

  - `operation: BetaManagedAgentsMemoryVersionOperation`

    The kind of change this version records: `created`, `modified`, or `deleted`.

    - `"created"`

      The memory was created. The first version in any memory's lineage.

    - `"modified"`

      The memory's `content`, `path`, or both were changed via update. Writes the agent makes through the filesystem mount also appear as `modified`.

    - `"deleted"`

      The memory was deleted. The `content`, `content_size_bytes`, and `content_sha256` fields are `null` on this version. The preceding version, while it is retained, records the deleted content's size and hash.

  - `path: string or null`

    The memory's path at the time of this write. `null` when redacted.

  - `redacted_at: string or null`

    When the version was redacted, or `null` if it hasn't been.

    format: date-time

  - `redacted_by: BetaManagedAgentsCallerIdentity or null`

    The caller that redacted this version, or `null` if it has not been redacted. Never a session: no memory tool redacts.

    - `BetaManagedAgentsPersonActor object`

      A person who signed in through an identity provider.

    - `BetaManagedAgentsRoleActor object`

      An IAM role.

    - `BetaManagedAgentsIAMUserActor object`

      An IAM user.

    - `BetaManagedAgentsRootUserActor object`

      The root user of an AWS account.

### Beta Managed Agents Bedrock Session Actor

- `BetaManagedAgentsBedrockSessionActor object`, described above
