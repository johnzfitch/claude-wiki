---
title: "Federation (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/federation
description: "Issuers, Rules"
---

# Federation (Beta)

## Federation › Issuers

### Create Federation Issuer

**POST** `/v1/organizations/federation_issuers`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Register an OIDC issuer that Anthropic will trust for workload identity
federation in your organization.

The `jwks` field controls how the issuer's signing keys are obtained and
takes one of three shapes selected by `type`: `discovery` (resolve keys
through OIDC discovery), `explicit_url` (fetch keys from a fixed JWKS
URL), or `inline` (provide a static key set). When `jwks.type` is
`discovery` and no `discovery_base` is set, the issuer URL must be
publicly reachable over HTTPS so Anthropic can fetch the discovery
document; for `explicit_url` and `inline` modes the issuer URL is only
matched as the JWT's `iss` claim and is not fetched.

[Parameters, response and examples](federation/issuers/create.md)

### List Federation Issuers

**GET** `/v1/organizations/federation_issuers`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

List federation issuers in your organization.

Archived issuers are excluded unless `include_archived=true`.

[Parameters, response and examples](federation/issuers/list.md)

### Get Federation Issuer

**GET** `/v1/organizations/federation_issuers/{federation_issuer_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Retrieve a federation issuer by its ID (`fdis_...`).

[Parameters, response and examples](federation/issuers/retrieve.md)

### Update Federation Issuer

**POST** `/v1/organizations/federation_issuers/{federation_issuer_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Partially update a federation issuer.

Setting `jwks` replaces the full JWKS shape at once. Archived issuers
cannot be updated; this returns 400. Create a new issuer instead.

To update an issuer that backs a rule with a scope other than
`workspace:developer` or `workspace:inference`, you may need a Console
session. See [Permissions and
constraints](../../../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](federation/issuers/update.md)

### Archive Federation Issuer

**POST** `/v1/organizations/federation_issuers/{federation_issuer_id}/archive`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Archive a federation issuer.

Idempotent; re-archiving returns the issuer with its original
`archived_at`. Rejected with 400 if any live (non-archived) federation
rule still references the issuer; archive those rules first (a rule's
issuer cannot be changed), or recreate them against another issuer.

[Parameters, response and examples](federation/issuers/archive.md)

## Federation › Rules

### Create Federation Rule

**POST** `/v1/organizations/federation_rules`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Create a federation rule owned by your organization.

The referenced issuer and the target service account must already exist
in the same organization; invalid references are rejected with a 400
error. The workspace reference is validated. Membership is not checked
at rule creation: token exchange resolves a single enabled workspace per
call and is rejected unless the target service account is a member of
that workspace (it is implicitly a member of the default workspace).
Rules on well-known shared issuers (GitHub Actions, GitLab, Buildkite,
Terraform Cloud, Google) must constrain tenant identity via an
identity-bearing claim, a tenant-pinning subject prefix (such as
`repo:YOUR_ORG/...`), or a CEL condition referencing one of those
identity claims (e.g. `claims.repository_owner`). With an OAuth token, you can
manage rules whose `oauth_scope` is `workspace:developer` or
`workspace:inference`. For other scopes, you may need a Console session. See
[Permissions and
constraints](../../../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](federation/rules/create.md)

### List Federation Rules

**GET** `/v1/organizations/federation_rules`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

List federation rules in your organization.

Optionally filter by issuer with `issuer_id`. Archived rules are excluded
unless `include_archived=true`.

[Parameters, response and examples](federation/rules/list.md)

### Get Federation Rule

**GET** `/v1/organizations/federation_rules/{federation_rule_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Retrieve a federation rule by its ID (`fdrl_...`).

[Parameters, response and examples](federation/rules/retrieve.md)

### Update Federation Rule

**POST** `/v1/organizations/federation_rules/{federation_rule_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Partially update a federation rule.

`issuer_id` is immutable. `match` and `target` are replaced as whole
objects when set. Referenced service accounts and workspaces must exist
in your organization; invalid references are rejected with a 400 error.
Archived rules cannot be updated; this returns 400. Create a new rule
instead. Rules on well-known shared issuers (GitHub Actions, GitLab,
Buildkite, Terraform Cloud, Google) must constrain tenant identity via
an identity-bearing claim, a tenant-pinning subject prefix (such as
`repo:YOUR_ORG/...`), or a CEL condition referencing one of those
identity claims (e.g. `claims.repository_owner`). On these issuers the
requirement is re-checked on every update; if an existing rule's stored
match does not yet constrain tenant identity, any update (even a rename
or description change) must also supply a conforming `match` in the same
request. With an OAuth token, you can
manage rules whose `oauth_scope` is `workspace:developer` or
`workspace:inference`. For other scopes, you may need a Console session. See
[Permissions and
constraints](../../../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](federation/rules/update.md)

### Archive Federation Rule

**POST** `/v1/organizations/federation_rules/{federation_rule_id}/archive`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Archive a federation rule.

Token exchange through this rule stops immediately. Idempotent;
re-archiving returns the rule with its original `archived_at`. Archiving
clears the rule's workspace targeting (`workspace_id` and
`workspace_ids` are emptied). Tokens already minted before archive
remain valid until they expire. With an OAuth token, you can
manage rules whose `oauth_scope` is `workspace:developer` or
`workspace:inference`. For other scopes, you may need a Console session. See
[Permissions and
constraints](../../../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](federation/rules/archive.md)

## Federation › Rules › Workspaces

### Add Federation Rule Workspace

**POST** `/v1/organizations/federation_rules/{federation_rule_id}/workspaces`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Enable a federation rule for a workspace.

Idempotent; re-enabling returns the existing enablement. The rule and
workspace must both belong to your organization. Membership of the
rule's target service account in this workspace is not checked at
enablement: token exchange into this workspace is rejected unless the
target is a member (it is implicitly a member of the default workspace).
Archived rules are rejected with 400. With an OAuth token, you can
manage rules whose `oauth_scope` is `workspace:developer` or
`workspace:inference`. For other scopes, you may need a Console session. See
[Permissions and
constraints](../../../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](federation/rules/workspaces/add.md)

### List Federation Rule Workspaces

**GET** `/v1/organizations/federation_rules/{federation_rule_id}/workspaces`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

List workspaces where this federation rule is enabled.

Returns all workspace enablements in a single response; the `limit` and
`page` parameters are accepted but have no effect, and `next_page` is
always `null`. Returns explicit per-workspace enablements only; for
rules with `applies_to_all_workspaces` or a legacy single
`workspace_id`, check those fields on the rule itself.

[Parameters, response and examples](federation/rules/workspaces/list.md)

### Remove Federation Rule Workspace

**DELETE** `/v1/organizations/federation_rules/{federation_rule_id}/workspaces/{workspace_id}`

**Requires an OAuth access token with the `org:admin` scope**, from `ant auth login --scope org:admin` or a workload identity federation rule; Admin API keys are not accepted. See [Manage WIF with the Admin API](../../../api-guides/manage-claude/wif-admin-api.md).

Disable a federation rule for a workspace.

Idempotent; succeeds even if the enablement was already removed. With an
OAuth token, you can manage rules whose `oauth_scope` is
`workspace:developer` or `workspace:inference`. For other scopes, you may
need a Console session. See [Permissions and
constraints](../../../api-guides/manage-claude/wif-admin-api.md#permissions-and-constraints).

[Parameters, response and examples](federation/rules/workspaces/remove.md)
