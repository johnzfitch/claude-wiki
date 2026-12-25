---
title: "Versions (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/skills/versions
description: "Create Skill Version, Delete Skill Version, Download Skill Version Content, List Skill Versions, Get Skill Version"
---

# Versions (Beta)

## Create Skill Version

**POST** `/v1/skills/{skill_id}/versions`

Create Skill Version

[Parameters, response and examples](versions/create.md)

## List Skill Versions

**GET** `/v1/skills/{skill_id}/versions`

List Skill Versions

[Parameters, response and examples](versions/list.md)

## Download Skill Version Content

**GET** `/v1/skills/{skill_id}/versions/{version}/content`

Download a skill version's content as a zip archive.

[Parameters, response and examples](versions/download.md)

## Get Skill Version

**GET** `/v1/skills/{skill_id}/versions/{version}`

Get Skill Version

[Parameters, response and examples](versions/retrieve.md)

## Delete Skill Version

**DELETE** `/v1/skills/{skill_id}/versions/{version}`

Delete Skill Version

[Parameters, response and examples](versions/delete.md)

## Domain types

### Beta Deleted Skill Version

- `BetaDeletedSkillVersion object`
  - `type: "skill_version_deleted"`

    Deleted object type.

    For Skill Versions, this is always `"skill_version_deleted"`.

    default: skill_version_deleted

  - `skill_version_id: string`

    ID of the deleted Skill Version.

  - `id: string`

    **Deprecated**: Use `skill_version_id` instead; `id` always has the same value.

    Unique identifier for this Skill Version. The id addresses the version in
    paths and pins it in references.

### Beta Skill Version

- `BetaSkillVersion object`
  - `type: "skill_version"`

    Object type.

    For Skill Versions, this is always `"skill_version"`.

    default: skill_version

  - `id: string`

    Unique identifier for this Skill Version. The id addresses the version in
    paths and pins it in references.

  - `created_at: string`

    ISO 8601 timestamp of when the skill was created.

    format: date-time

  - `description: string`

    Description of the skill version.

    This is extracted from the SKILL.md file in the skill upload.

  - `name: string`

    The Skill's immutable kebab-case slug, set at creation from the first
    upload's SKILL.md frontmatter `name` (or its enclosing directory). Every
    later upload must resolve to the same value. Also the top-level directory
    of the Skill's mounted files and the base name of a downloaded archive.

  - `skill_id: string`

    Unique identifier for the skill.

    The format and length of IDs may change over time.
