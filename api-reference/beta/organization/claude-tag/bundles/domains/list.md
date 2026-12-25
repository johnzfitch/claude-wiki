---
title: "List Bundle Domains (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/domains/list
description: "GET /v1/organizations/claude_tag/bundles/{bundle_id}/domains"
---

# List Bundle Domains (Beta)

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains`

List the hosts that a Bundle allows or blocks, newest first by `created_at`.

## Path parameters

- `bundle_id: string`

  The Bundle's identifier, starting with `capp_`.

## Query parameters

- `limit: optional number`

  Number of items to return per page, between 1 and 100. Defaults to 20.

  format: int32

- `page: optional string`

  Opaque cursor from a previous response's `next_page`.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `experimental-claude-tag-2026-10-21` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Returns

- `data: array of BetaClaudeTagBundleDomain`

  Bundle Domains on this page, newest first.

  - `type: "bundle_domain"`
  - `id: string`

    The Bundle Domain's identifier. Starts with `apr_`.

  - `action: BetaClaudeTagBundleDomainAction`

    What happens to those requests.

    - `BetaClaudeTagBundleDomainAllow object`

      Let the requests through.

      - `type: "allow"`
    - `BetaClaudeTagBundleDomainBlock object`

      Refuse the requests.

      - `type: "block"`
  - `bundle_id: string`

    The Bundle's identifier. Starts with `capp_`.

  - `created_at: string`

    Time the Bundle Domain was created.

    format: date-time

  - `match: BetaClaudeTagBundleDomainMatch`

    The requests it covers.

    - `condition: string or null`

      A CEL expression that the requests also fit. Null when there is none. This API cannot set it.

    - `hosts: array of string`

      The hosts. An entry is a hostname, or `*.` followed by a domain, which covers the hosts under that domain and not the domain itself. `["*"]` covers every host. Never empty.

    - `methods: array of BetaClaudeTagBundleDomainMethod or null`

      The HTTP methods. Null for every method.

      - `"GET"`
      - `"HEAD"`
      - `"POST"`
      - `"PUT"`
      - `"PATCH"`
      - `"DELETE"`
      - `"OPTIONS"`
    - `path_patterns: array of string or null`

      RE2 regular expressions for the paths. Null for every path.

    - `ports: array of number or null`

      The ports. Null for every port.

  - `read_only: boolean`

    True when this API cannot update or delete the Bundle Domain.

  - `updated_at: string`

    Time of the last change to the Bundle Domain.

    format: date-time

- `next_page: string or null`

  Cursor for the next page. Null on the last page.

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `api_key_scope_missing` (HTTP status 403)

  The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

- `claude_tag_writes_not_enabled` (HTTP status 403)

  Changes through the Claude Tag API are not enabled for the organization.

- `compliance_configuration_restricted` (HTTP status 403)

  The organization's compliance configuration does not let Claude Tag store anything new.

- `organization_level_scoped_api_key_required` (HTTP status 403)

  The credential is not a scoped API key that is bound at the organization level.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_tag/bundles/$BUNDLE_ID/domains \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: experimental-claude-tag-2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "data": [
    {
      "id": "apr_01SvpyRQK3nN6eH9uhRA7n1q",
      "action": {
        "type": "allow"
      },
      "bundle_id": "capp_011CZkZjLP1cWxj5EtMmdgbq",
      "created_at": "2026-12-01T17:00:00Z",
      "match": {
        "condition": null,
        "hosts": [
          "example.com"
        ],
        "methods": [
          "GET",
          "HEAD",
          "OPTIONS"
        ],
        "path_patterns": [
          "^/docs(/|$)"
        ],
        "ports": [
          443
        ]
      },
      "read_only": false,
      "type": "bundle_domain",
      "updated_at": "2026-12-01T17:00:00Z"
    }
  ],
  "next_page": "next_page"
}
```
