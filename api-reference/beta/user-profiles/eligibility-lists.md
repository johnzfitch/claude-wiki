---
title: "Eligibility Lists (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/user_profiles/eligibility_lists
description: "Download Eligibility List, List Eligibility Lists, Get Eligibility List"
updated: 2026-12-09
---

# Eligibility Lists (Beta)

## List Eligibility Lists

**GET** `/v1/user_profiles/eligibility_lists`

List the versions of the eligibility list that `policy` names, newest first. To learn whether the newest version has changed from the one you hold, send `limit=1` and compare the `id`. Only platforms that Anthropic has approved for this can call it.

[Parameters, response and examples](eligibility-lists/list.md)

## Get Eligibility List

**GET** `/v1/user_profiles/eligibility_lists/{eligibility_list_id}`

Read one version of an eligibility list. Only platforms that Anthropic has approved for this can call it.

[Parameters, response and examples](eligibility-lists/retrieve.md)

## Download Eligibility List

**GET** `/v1/user_profiles/eligibility_lists/{eligibility_list_id}/content`

Download the file of one version of an eligibility list. Compare the copy's length and SHA-256 with the version's `file.size_bytes` and `file.sha256`, and download again if either differs. Only platforms that Anthropic has approved for this can call it.

[Parameters, response and examples](eligibility-lists/download.md)

## Domain types

### Beta Eligibility List

- `BetaEligibilityList object`

  One version of an eligibility list: the organizations that Anthropic has determined meet the definition in one of its policies. Each version is complete, is one file, and never changes.

  - `type: "eligibility_list"`

    Object type. Always `eligibility_list`.

  - `id: string`

    Unique identifier for this version, prefixed `elst_`. Each version of a list has a new one.

  - `created_at: string`

    When Anthropic published this version, in RFC 3339 format.

    format: date-time

  - `file: BetaEligibilityListFile`

    The length and hash of this version's file, for checking a downloaded copy.

    - `sha256: string`

      The SHA-256 of the file's bytes, as 64 lowercase hexadecimal characters.

    - `size_bytes: number`

      The file's length in bytes.

      format: int32

  - `policy: string`

    The policy attestation key that names this version's list.

### Beta Eligibility List File

- `BetaEligibilityListFile object`

  The length and hash of a version's file: of the file itself, not of a compressed transfer.

  - `sha256: string`

    The SHA-256 of the file's bytes, as 64 lowercase hexadecimal characters.

  - `size_bytes: number`

    The file's length in bytes.

    format: int32

### Beta Eligibility List File Retired Error Details

- `BetaEligibilityListFileRetiredErrorDetails object`
  - `error_code: "eligibility_list_file_retired"`

### Beta Eligibility List Not Found Error Details

- `BetaEligibilityListNotFoundErrorDetails object`
  - `error_code: "eligibility_list_not_found"`

## Errors

### eligibility_list_file_retired

HTTP status 404

- `error_code: "eligibility_list_file_retired"`

  The version's file has been retired. List the versions again and download the newest.

  - `details: BetaEligibilityListFileRetiredErrorDetails`
    - `error_code: "eligibility_list_file_retired"`

### eligibility_list_not_found

HTTP status 404

- `error_code: "eligibility_list_not_found"`

  No version of an eligibility list that the organization can read has this ID.

  - `details: BetaEligibilityListNotFoundErrorDetails`
    - `error_code: "eligibility_list_not_found"`
