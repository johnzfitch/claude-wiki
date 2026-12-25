---
title: "Changelog"
source_url: https://modelcontextprotocol.io/specification/draft/changelog
description: "Changes since the most recent release will accumulate here."
updated: 2026-12-25
---

# Changelog

Changes since the most recent release will accumulate here.

## Minor changes

1. Update the referenced version of [OAuth Client ID Metadata Document](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document-03) from `draft-ietf-oauth-client-id-metadata-document-00` to `draft-ietf-oauth-client-id-metadata-document-03`. MCP implementations that support Client ID Metadata Documents **MUST** follow this version.
2. Clarify that a tool's `outputSchema` does not apply to results with `isError: true` ([#569](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/569)).
3. Clarify that `notifications/resources/list_changed` and `resources.listChanged` also cover resource templates ([#3226](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3226)).

## Other schema changes

1. Restore the optional `_meta` field on `CreateMessageRequestParams`, `ElicitRequestFormParams`, `ElicitRequestURLParams`, `ElicitResult`, and `ListRootsResult`. It was unintentionally dropped in 2026-07-28 when these types stopped extending `TaskAugmentedRequestParams` and `Result`, leaving `ListRootsRequest` as the only input request that could carry `_meta` ([#3468](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3468)).
2. Fix `schema.json` to accept fractional numbers in `ElicitResult.content` and `JSONValue`, and `null` in `JSONValue`, matching `schema.ts` ([#3604](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3604), [#3623](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/3623)).
