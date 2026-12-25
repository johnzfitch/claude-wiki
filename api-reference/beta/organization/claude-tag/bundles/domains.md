---
title: "Domains (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/domains
description: "Create Bundle Domain, Delete Bundle Domain, List Bundle Domains, Get Bundle Domain, Update Bundle Domain"
---

# Domains (Beta)

## List Bundle Domains

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains`

List the hosts that a Bundle allows or blocks, newest first by `created_at`.

[Parameters, response and examples](domains/list.md)

## Create Bundle Domain

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains`

Allow or block requests in the sessions that can use a Bundle. In an Anthropic-hosted environment, this does not apply to Claude's fetch tool or to API requests and Git operations on GitHub. A Bundle attached closer to the channel can override a block. Allowing a named host covers only `GET`, `HEAD`, and `OPTIONS` by default and stops other methods that only the environment allowed. The request can be sent again after a timeout or a 5xx: it returns 409 if the Bundle Domain was stored.

[Parameters, response and examples](domains/create.md)

## Get Bundle Domain

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}`

Get one Bundle Domain.

[Parameters, response and examples](domains/retrieve.md)

## Update Bundle Domain

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}`

Change a Bundle Domain. It keeps its identifier. A field left out is unchanged, also inside `match`. A change of `action` must also send `ports`, `methods`, and `path_patterns`.

[Parameters, response and examples](domains/update.md)

## Delete Bundle Domain

**DELETE** `/v1/organizations/claude_tag/bundles/{bundle_id}/domains/{domain_id}`

Delete a Bundle Domain. Requests that it allowed or blocked are then decided by what else covers them.

[Parameters, response and examples](domains/delete.md)

## Domain types

### Beta Claude Tag Bundle Domain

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

### Beta Claude Tag Bundle Domain Action

- `BetaClaudeTagBundleDomainAction = BetaClaudeTagBundleDomainAllow or BetaClaudeTagBundleDomainBlock`

  What happens to the requests. More types can be added.

  - `BetaClaudeTagBundleDomainAllow object`

    Let the requests through.

    - `type: "allow"`
  - `BetaClaudeTagBundleDomainBlock object`

    Refuse the requests.

    - `type: "block"`

### Beta Claude Tag Bundle Domain Allow

- `BetaClaudeTagBundleDomainAllow object`

  Let the requests through.

  - `type: "allow"`

### Beta Claude Tag Bundle Domain Block

- `BetaClaudeTagBundleDomainBlock object`

  Refuse the requests.

  - `type: "block"`

### Beta Claude Tag Bundle Domain Match

- `BetaClaudeTagBundleDomainMatch object`

  The requests that a Bundle Domain covers: those that fit every field.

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

### Beta Claude Tag Bundle Domain Match Param

- `BetaClaudeTagBundleDomainMatchParam object`

  The requests to cover.

  - `hosts: array of string`

    The hosts. An entry is a hostname, or `*.` followed by a domain. `*.example.com` does not cover `example.com` itself. To allow every host, send `["*"]`. You cannot use `*` in a block or with other hosts.

  - `methods: optional array of BetaClaudeTagBundleDomainMethod or null`

    The HTTP methods. Null covers every method, including `POST` and `DELETE`. Defaults to `GET`, `HEAD`, and `OPTIONS` for an allow and to every method for a block.

    - `"GET"`
    - `"HEAD"`
    - `"POST"`
    - `"PUT"`
    - `"PATCH"`
    - `"DELETE"`
    - `"OPTIONS"`
  - `path_patterns: optional array of string or null`

    RE2 regular expressions for the paths. A pattern can match anywhere in the path. Null, the default, covers every path.

  - `ports: optional array of number or null`

    The port numbers. Defaults to `[443]` for an allow, and to null, which covers every port, for a block. It cannot be null for an allow.

### Beta Claude Tag Bundle Domain Match Update

- `BetaClaudeTagBundleDomainMatchUpdate object`

  The requests to cover. A field left out is unchanged.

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

### Beta Claude Tag Bundle Domain Method

- `BetaClaudeTagBundleDomainMethod = "GET" or "HEAD" or "POST" or 4 more`

  An HTTP method.

  - `"GET"`
  - `"HEAD"`
  - `"POST"`
  - `"PUT"`
  - `"PATCH"`
  - `"DELETE"`
  - `"OPTIONS"`

### Beta Claude Tag Deleted Bundle Domain

- `BetaClaudeTagDeletedBundleDomain object`

  Confirms that a Bundle Domain was deleted.

  - `type: "bundle_domain_deleted"`
  - `bundle_domain_id: string`

    The identifier the Bundle Domain had.
