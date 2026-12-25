---
title: "Skills"
source_url: https://platform.claude.com/docs/en/api/skills
description: "Create Skill, Delete Skill, List Skills, Get Skill, Versions"
updated: 2026-12-16
---

# Skills

## Create Skill

**POST** `/v1/skills`

Create Skill

[Parameters, response and examples](skills/create.md)

## List Skills

**GET** `/v1/skills`

List Skills

[Parameters, response and examples](skills/list.md)

## Get Skill

**GET** `/v1/skills/{skill_id}`

Get Skill

[Parameters, response and examples](skills/retrieve.md)

## Delete Skill

**DELETE** `/v1/skills/{skill_id}`

Delete Skill

[Parameters, response and examples](skills/delete.md)

## Domain types

### Deleted Skill

- `DeletedSkill object`
  - `type: "skill_deleted"`

    Deleted object type.

    For Skills, this is always `"skill_deleted"`.

    default: skill_deleted

  - `skill_id: string`

    ID of the deleted Skill.

  - `id: string`

    **Deprecated**: Use `skill_id` instead; `id` always has the same value.

    Unique identifier for the skill.

    The format and length of IDs may change over time.

### Skill

- `Skill object`
  - `type: "skill"`

    Object type.

    For Skills, this is always `"skill"`.

    default: skill

  - `id: string`

    Unique identifier for the skill.

    The format and length of IDs may change over time.

  - `created_at: string`

    ISO 8601 timestamp of when the skill was created.

    format: date-time

  - `display_name: string`

    Human-readable, single-line label for the Skill. Maximum 255 characters.
    Always set: derived from the SKILL.md frontmatter `name` when omitted at
    creation. Not unique.

  - `latest_version_id: string`

    ID of the newest Skill Version — what `latest` references resolve to. Always set: a Skill holds at least one version.

  - `source: SkillSource`

    Where the Skill comes from.

    Possible values:

    * `"custom"`: authored by the platform user; private to their workspace
    * `"anthropic"`: published by Anthropic; shared and read-only
    * `"anthropic_example"`: Anthropic-published sample Skill
    * `"plugin"`: resolved from an installed plugin

    - `type: "custom" or "anthropic" or "anthropic_example" or "plugin"`

      Where the Skill comes from.

      Possible values:

      * `"custom"`: authored by the platform user; private to their workspace
      * `"anthropic"`: published by Anthropic; shared and read-only
      * `"anthropic_example"`: Anthropic-published sample Skill
      * `"plugin"`: resolved from an installed plugin

      - `"custom"`
      - `"anthropic"`
      - `"anthropic_example"`
      - `"plugin"`
  - `updated_at: string`

    ISO 8601 timestamp of when the skill was last updated.

    format: date-time

### Skill Read Blocked Undecryptable Error Details

- `SkillReadBlockedUndecryptableErrorDetails object`
  - `error_code: "skill_read_blocked_undecryptable"`

### Skill Source

- `SkillSource object`
  - `type: "custom" or "anthropic" or "anthropic_example" or "plugin"`

    Where the Skill comes from.

    Possible values:

    * `"custom"`: authored by the platform user; private to their workspace
    * `"anthropic"`: published by Anthropic; shared and read-only
    * `"anthropic_example"`: Anthropic-published sample Skill
    * `"plugin"`: resolved from an installed plugin

    - `"custom"`
    - `"anthropic"`
    - `"anthropic_example"`
    - `"plugin"`

## Errors

### skill_read_blocked_undecryptable

HTTP status 409

- `error_code: "skill_read_blocked_undecryptable"`

  A custom skill the request names is stored under an encryption key state the workspace cannot currently decrypt.

  - `details: SkillReadBlockedUndecryptableErrorDetails`
    - `error_code: "skill_read_blocked_undecryptable"`

## Skills › Versions

### Create Skill Version

**POST** `/v1/skills/{skill_id}/versions`

Create Skill Version

[Parameters, response and examples](skills/versions/create.md)

### List Skill Versions

**GET** `/v1/skills/{skill_id}/versions`

List Skill Versions

[Parameters, response and examples](skills/versions/list.md)

### Get Skill Version

**GET** `/v1/skills/{skill_id}/versions/{version}`

Get Skill Version

[Parameters, response and examples](skills/versions/retrieve.md)

### Delete Skill Version

**DELETE** `/v1/skills/{skill_id}/versions/{version}`

Delete Skill Version

[Parameters, response and examples](skills/versions/delete.md)
