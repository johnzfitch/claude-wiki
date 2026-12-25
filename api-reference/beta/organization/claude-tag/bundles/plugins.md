---
title: "Plugins (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/claude_tag/bundles/plugins
description: "Get Bundle Plugins, Update Bundle Plugins"
---

# Plugins (Beta)

## Get Bundle Plugins

**GET** `/v1/organizations/claude_tag/bundles/{bundle_id}/plugins`

Get the identifiers of the Plugins a Bundle holds.

[Parameters, response and examples](plugins/retrieve.md)

## Update Bundle Plugins

**POST** `/v1/organizations/claude_tag/bundles/{bundle_id}/plugins`

Replace the Plugins a Bundle holds. `plugin_ids` replaces the whole list, null or an empty list clears it, and leaving it out changes nothing. Each Plugin the update adds must be available to the organization; one the Bundle already holds can always be kept. The later of two updates wins. Some Bundles are managed in claude.ai, and an update of one returns 400.

[Parameters, response and examples](plugins/update.md)

## Domain types

### Beta Claude Tag Bundle Plugins

- `BetaClaudeTagBundlePlugins object`

  The Plugins a Bundle holds, which load in the sessions that can use the Bundle.

  - `type: "bundle_plugins"`
  - `bundle_id: string`

    The Bundle's identifier. Starts with `capp_`.

  - `plugin_ids: array of string`

    The Plugins' identifiers, in the order the Bundle holds them. Each starts with `plugin_`, except that an entry added in claude.ai can have another form. Empty when it holds none.
