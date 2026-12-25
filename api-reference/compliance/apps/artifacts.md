---
title: "Artifacts"
source_url: https://platform.claude.com/docs/en/api/compliance/apps/artifacts
description: "Download artifact content, Get artifact metadata"
---

# Artifacts

## Get artifact metadata

**GET** `/v1/compliance/apps/artifacts/{artifact_version_id}`

Returns metadata for an artifact version, without the content body.

Use the sibling `/content` endpoint to fetch the artifact text. The
`md5` and `size_bytes` fields here are computed over the UTF-8
encoding of that text, so a DLP consumer can dedupe or match hashes
without downloading every artifact.

[Parameters, response and examples](artifacts/retrieve.md)

## Download artifact content

**GET** `/v1/compliance/apps/artifacts/{artifact_version_id}/content`

Download the content of an artifact version for compliance purposes.

Returns the full text content of the artifact version.

[Parameters, response and examples](artifacts/download.md)

## Domain types

### Artifact Retrieve Response

- `ArtifactRetrieveResponse object`

  Artifact version metadata for GET /v1/compliance/apps/artifacts/{artifact_version_id}.

  Returns metadata only. Use the sibling `/content` endpoint to fetch the
  artifact body.

  Fields: see [Get artifact metadata](artifacts/retrieve.md).
