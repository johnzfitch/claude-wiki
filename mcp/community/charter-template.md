---
title: "Group Charter Template"
source_url: https://modelcontextprotocol.io/community/charter-template
description: "How to submit a charter for an MCP working group or interest group, with a link to the template."
updated: 2026-12-26
---

# Group Charter Template

This page links to the charter template that every working group and interest group must follow and explains how to submit a charter. The template was adopted by [SEP-2149](../seps/2149-working-group-charter-template.md), a Specification Enhancement Proposal (SEP), and is changed, together with the rules in [Working Groups and Interest Groups](working-interest-groups.md), by a Process SEP. Each charter lives at `docs/community/working-groups/<name>.mdx` or `docs/community/interest-groups/<name>.mdx` in the [modelcontextprotocol repository](https://github.com/modelcontextprotocol/modelcontextprotocol), records only the group's mission, scope, leadership, membership and operations, and does not restate those rules, which apply to every group. Sections marked **(WG only)** are required for working groups and optional for interest groups. To start a group, see [Forming a group](working-interest-groups.md#forming-a-group).

## Submitting a charter

* The group must already be sponsored under [Forming a group](working-interest-groups.md#forming-a-group).
* Copy [`.github/CHARTER_TEMPLATE.mdx`](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/.github/CHARTER_TEMPLATE.mdx) into the charter file and replace the placeholders. Delete the `{/* */}` guidance comments or leave them as written: HTML comments break the MDX build, and `npm run format` corrupts a `{/* */}` comment that spans lines.
* Run `npm run prep`, then push.
* Open a pull request that adds the charter file, a navigation entry under Working Groups or Interest Groups in `docs/docs.json`, and a line under [Current groups](working-interest-groups.md#current-groups).
* A Core Maintainer will review the pull request, as outlined in the [Amending or retiring a group](working-interest-groups.md#amending-or-retiring-a-group) requirements.
* Later changes follow [Amending or retiring a group](working-interest-groups.md#amending-or-retiring-a-group) and add a row to the charter's Changelog.

> [!NOTE]
> [Transports](working-groups/transports.md) and
> [Security](interest-groups/security.md) are filled-in examples, for a
> working group and an interest group respectively.
