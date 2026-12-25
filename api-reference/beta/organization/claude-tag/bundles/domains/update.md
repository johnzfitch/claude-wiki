---
title: "Update Bundle Domain (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/domains/update
description: "POST /v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}"
---

# Update Bundle Domain (Beta)

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}`

Change a Bundle Domain. It keeps its identifier. A field left out is unchanged, also inside `match`. A change of `action` must also send `ports`, `methods`, and `path_patterns`.

## Path parameters

- `bundle_id: string`

  The Bundle's identifier, starting with `capp_`.

- `domain_id: string`

  The Bundle Domain's identifier, starting with `apr_`.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  This endpoint is in beta: requests must send `experimental-claude-tag-2026-10-21` in this header.

  All values: [Anthropic Beta](../../../../../beta.md#anthropic-beta)

## Body parameters

- `action: optional BetaClaudeTagBundleDomainAction`

  What happens to those requests.

  - `BetaClaudeTagBundleDomainAllow object`

    Let the requests through.

    - `type: "allow"`
  - `BetaClaudeTagBundleDomainBlock object`

    Refuse the requests.

    - `type: "block"`
- `match: optional BetaClaudeTagBundleDomainMatchUpdate`

  The requests to cover.

  - `hosts: optional array of string`

    The hosts, as the whole list. An entry is a hostname, or `*.` followed by a domain. `*.example.com` does not cover `example.com` itself. To allow every host, send `["*"]`. You cannot use `*` in a block or with other hosts.

  - `methods: optional array of BetaClaudeTagBundleDomainMethod or null`

    The HTTP methods, as the whole list. Null covers every method, including `POST` and `DELETE`.

    - `"GET"`
    - `"HEAD"`
    - `"POST"`
    - `"PUT"`
    - `"PATCH"`
    - `"DELETE"`
    - `"OPTIONS"`
  - `path_patterns: optional array of string or null`

    RE2 regular expressions for the paths, as the whole list. A pattern can match anywhere in the path. Null covers every path.

  - `ports: optional array of number or null`

    The port numbers, as the whole list. Null covers every port. It cannot be null for an allow.

## Returns

- `BetaClaudeTagBundleDomain object`

  A network rule of a Bundle. It allows or blocks requests in the sessions that can use the Bundle.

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

## Errors

Any method can also return the general [HTTP errors](../../../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `bundle_attachment_not_supported` (HTTP status 400)

  The Bundle has an attachment this API does not support editing, so the Bundle can be changed only in claude.ai.

- `bundle_on_call` (HTTP status 400)

  This Bundle is managed in claude.ai and can't be changed through the API.

- `cmek_not_ruled_out` (HTTP status 400)

  The request is not supported for an organization that may use customer-managed encryption keys.

- `cmek_operation_unsupported` (HTTP status 400)

  The request is not supported for an organization that uses customer-managed encryption keys.

- `credential_host_restricted` (HTTP status 400)

  The organization has a network rule that blocks requests to a host in the request or requires approval for them.

- `domain_limit_exceeded` (HTTP status 400)

  The Bundle holds as many Bundle Domains as it can. Only a create returns this.

- `domain_read_only` (HTTP status 400)

  The Bundle Domain is read-only.

- `api_key_scope_missing` (HTTP status 403)

  The API key lacks the scope the request needs: `read:claude_tag` for a read, `write:claude_tag` for a change.

- `claude_tag_writes_not_enabled` (HTTP status 403)

  Changes through the Claude Tag API are not enabled for the organization.

- `compliance_configuration_restricted` (HTTP status 403)

  The organization's compliance configuration does not let Claude Tag store anything new.

- `organization_level_scoped_api_key_required` (HTTP status 403)

  The credential is not a scoped API key that is bound at the organization level.

- `remote_sessions_not_enabled` (HTTP status 403)

  Remote sessions are not enabled for the organization.

- `domain_already_exists` (HTTP status 409)

  Another Bundle Domain of the Bundle has the same `match` and `action`.

- `slack_channel_set_up_settings_conflict` (HTTP status 409)

  The request set the channel up, and something else then changed the channel or removed it. Nothing of `settings` was stored.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/claude_tag/bundles/$BUNDLE_ID/domains/$DOMAIN_ID \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H 'anthropic-beta: experimental-claude-tag-2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "match": {
            "hosts": [
              "example.com",
              "*.example.com"
            ]
          }
        }'
```

### Response (200)

```json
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
```
