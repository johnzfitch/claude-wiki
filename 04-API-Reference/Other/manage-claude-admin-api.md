---
title: "Admin API - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/admin-api"
category: "04-API-Reference/Other"
fetched_at: "2026-11-28T06:35:35Z"
tags: ["api", "authentication", "claude-code", "hooks"]
---

# Admin API

Copy page



Manage organization members, workspaces, invites, and API keys programmatically with the Admin API, using an Admin API key, an `org:admin` OAuth token, or a personal or service account key.

Copy page



The [Admin API](../Endpoints/organization.md) lets you manage your organization’s members, workspaces, invites, and API keys programmatically instead of by hand in the [Claude Console](platform-claude-com-playground.md).

## Availability

The Admin API is available to Claude Console and Claude Enterprise organizations. It isn’t available to organizations on the claude.ai Team plan or to individual Console accounts. An individual Console account must first set up an organization on the [Organization](platform-claude-com-playground.md) page (`platform.claude.com/settings/organization`) in the Claude Console. See [Create an Admin API key](manage-claude-admin-api-keys.md) for where each organization type creates its key.

Claude Enterprise (claude.ai) organizations call the Admin API with a scoped API key created in claude.ai. From this page, only the members, invites, and [organization info](#accessing-organization-info) endpoints apply to them. Outside this page, they can also call the following APIs and endpoints:

- The [Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md), which is in beta and takes a key with the `read:analytics` scope.
- Enterprise-only endpoints: groups, custom-role reads, and the [Spend Limits API](manage-claude-spend-limits-api.md).
- The [Plugins API](manage-claude-plugins-api.md) and the [Claude Tag API](manage-claude-claude-tag-api.md), which are Enterprise-only and in beta.

For members, invites, groups, and custom roles, see [User management](manage-claude-user-management.md).

[Cloud platforms](#cloud-platforms) lists the endpoints you can call on Claude Models on Google Cloud (Anthropic managed) and Claude Platform on AWS.

## Authentication

The Admin API accepts any of these three credentials:

- An **Admin API key** (starting with `sk-ant-admin...`) sent in the `x-api-key` header. Only organization members with the admin role can provision one. See [Create an Admin API key](manage-claude-admin-api-keys.md).
- An **OAuth bearer token** with the `org:admin` scope sent in the `authorization: Bearer` header. Only users and service accounts with the admin role can obtain one. See [Obtain an OAuth bearer token](#oauth-bearer-token).
- A **personal key** or **service account key** that isn’t scoped to a specific workspace, sent in the `x-api-key` header. The key has the same permissions as the linked account. See [Key types](manage-claude-authentication.md#key-types).

An Admin API key covers most endpoints. The service-account, federation-issuer, and federation-rule endpoints accept only an `org:admin` OAuth token. Send a personal key or service account key in the `x-api-key` header, as you would an Admin API key. The following examples call the [organization info endpoint](#accessing-organization-info) with an OAuth token and with an Admin API key.

The SDK exposes the endpoints on this page under `client.organization`, and the `ant` CLI under `ant organization`. The examples on this page use the default client, which reads an Admin API key from `ANTHROPIC_API_KEY` or an OAuth bearer token from `ANTHROPIC_AUTH_TOKEN`. The comments in each list example say whether it fetches more pages or reads only the first. For each endpoint’s parameters and responses, see the [Admin API reference](../Endpoints/organization.md).

### OAuth bearer token

Log in with the [`ant` CLI](cli-sdks-libraries-cli-quickstart.md) under a dedicated profile with the `org:admin` scope (see [Admin access](cli-sdks-libraries-cli-authentication.md#admin-access)), then export the bearer token. `--profile admin` stores the `org:admin` credential under its own profile and makes it the CLI’s active profile. The exported variable applies to every SDK and CLI call in that shell. Use a shell you reserve for administration, unset the variable when you’re done, and switch the CLI back with `ant profile activate default`:

CLI



```python
ant auth login --profile admin --scope "org:admin"
export ANTHROPIC_AUTH_TOKEN=$(ant auth print-credentials --profile admin --access-token)
```

Interactive tokens are short-lived. If requests start returning 401, rerun the `export` command to refresh the token.

The SDK and the `ant` CLI read `ANTHROPIC_AUTH_TOKEN` automatically. Leave `ANTHROPIC_API_KEY` unset in the same shell so they send the bearer token. Automated workloads skip the login: they authenticate through Workload Identity Federation, and the SDK and CLI perform the token exchange from the federation environment variables. See [Bootstrap a workload to manage WIF](manage-claude-wif-admin-api.md#bootstrap-a-workload-to-manage-wif).

Call the Admin API with the exported token:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

organization = client.organization.retrieve()

print(f"id: {organization.id}")
print(f"name: {organization.name}")
```

An `org:admin` token grants access to the whole organization, regardless of the workspace the underlying profile or [federation rule](#federation-rules) is bound to.

For CI and other non-interactive workloads, mint the token with Workload Identity Federation instead of logging in interactively. See [Manage WIF with the Admin API](manage-claude-wif-admin-api.md#workload-ci-and-automation).

### Admin API key

To create an Admin API key for your organization type, see [Create an Admin API key](manage-claude-admin-api-keys.md).

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

organization = client.organization.retrieve()

print(f"id: {organization.id}")
print(f"name: {organization.name}")
```

## How the Admin API works

Authenticate with any credential from [Authentication](#authentication), then manage the following resources:

- Organization members and their roles
- Organization invites
- Workspaces and their members
- API keys
- Service accounts, federation issuers, and federation rules (`org:admin` OAuth token only)

Common uses include automating onboarding and offboarding, managing workspace access, and auditing API keys.

## Organization roles and permissions

Claude Console organizations have five organization-level roles. For details, see [API Console roles and permissions](https://support.claude.com/en/articles/10186004-api-console-roles-and-permissions).

| Role | Permissions |
|----|----|
| user | Can use playground |
| claude_code_user | Can use playground and [Claude Code](../../02-Claude-Code-CLI/code-home.md) |
| developer | Can use playground and manage API keys |
| billing | Can use playground and manage billing details |
| admin | Can do all of the preceding, plus manage users |

Claude Enterprise organizations have a different set of roles, including owners and a primary owner. See [Organization roles](manage-claude-user-management.md#organization-roles).

## Key concepts

### Organization members

List [organization members](../Endpoints/organization-users-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return., update their roles, and remove them.

List the members of your organization:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

users = client.organization.users.list(limit=10)

# Automatically fetches more pages as needed, so `limit` sets the page size, not the total.
for user in users:
    print(f"{user.id}: {user.email} ({user.role})")
```

Update a member’s role:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

user = client.organization.users.update(
    "user_01WxYzAbCdEfGhJkMnPqRsTu", role="developer"
)

print(f"id: {user.id}")
print(f"role: {user.role}")
```

Remove a member from the organization:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

removed_user = client.organization.users.remove("user_01WxYzAbCdEfGhJkMnPqRsTu")

print(f"id: {removed_user.id}")
```

### Organization invites

Invite users to your organization and manage pending [invites](../Endpoints/organization-invites-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return..

Invite a user to your organization:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

invite = client.organization.invites.create(email="user@example.com", role="developer")

print(f"id: {invite.id}")
print(f"email: {invite.email}")
print(f"status: {invite.status}")
print(f"expires_at: {invite.expires_at}")
```

List pending, accepted, and expired invites:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

invites = client.organization.invites.list(limit=10)

# Automatically fetches more pages as needed, so `limit` sets the page size, not the total.
for invite in invites:
    print(f"{invite.id}: {invite.email} ({invite.status})")
```

Delete an invite:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

deleted_invite = client.organization.invites.delete("invite_015gWxHNr6h6TdRPZTmuCGnn")

print(f"id: {deleted_invite.id}")
```

### Workspaces

See [Workspaces](manage-claude-workspaces.md) for Console and API examples.

### Workspace members

Manage [user access to specific workspaces](../Endpoints/organization-workspaces-members-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return..

Add a member to a workspace:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

member = client.organization.workspaces.members.add(
    "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
    user_id="user_01WxYzAbCdEfGhJkMnPqRsTu",
    workspace_role="workspace_developer",
)

print(f"user_id: {member.user_id}")
print(f"workspace_role: {member.workspace_role}")
```

List the members of a workspace:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

members = client.organization.workspaces.members.list(
    "wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ", limit=10
)

# Automatically fetches more pages as needed, so `limit` sets the page size, not the total.
for member in members:
    print(f"{member.user_id}: {member.workspace_role}")
```

Update a workspace member’s role:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

member = client.organization.workspaces.members.update(
    "user_01WxYzAbCdEfGhJkMnPqRsTu",
    workspace_id="wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ",
    workspace_role="workspace_admin",
)

print(f"user_id: {member.user_id}")
print(f"workspace_role: {member.workspace_role}")
```

Remove a member from a workspace:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

removed_member = client.organization.workspaces.members.remove(
    "user_01WxYzAbCdEfGhJkMnPqRsTu", workspace_id="wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
)

print(f"user_id: {removed_member.user_id}")
```

### API keys

Monitor and manage [API keys](../Endpoints/organization-api-keys-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. Each key in the response includes its `expires_at` timestamp (`null` for keys without an [expiration](manage-claude-authentication.md#key-expiration)) and `principal`, the identity it acts as (see [Key types](manage-claude-authentication.md#key-types)). For a personal key, `principal` is `{"type": "user_actor", "user_id": "user_..."}`. For a service account key, it is `{"type": "service_account_actor", "service_account_id": "svac_..."}`. For a workspace key, it is `null`. Each key also has a `scope` object: `{"type": "workspace", "workspace_id": "wrkspc_..."}` for a key bound to one workspace, or `{"type": "organization"}` for a key that can work across any workspace the account has access to. Filtering the list by `workspace_id` with the Default Workspace’s ID returns only keys bound to the Default Workspace; keys without a workspace scope aren’t returned under any `workspace_id` filter.

List the active API keys in a workspace:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

api_keys = client.organization.api_keys.list(
    limit=10, status="active", workspace_id="wrkspc_01JwQvzr7rXLA5AGx3HKfFUJ"
)

# Automatically fetches more pages as needed, so `limit` sets the page size, not the total.
for api_key in api_keys:
    print(f"{api_key.id}: {api_key.name} ({api_key.status})")
```

Rename or deactivate an API key:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

api_key = client.organization.api_keys.update(
    "apikey_01Rj2N8SVvo6BePZj99NhmiT", status="inactive", name="New Key Name"
)

print(f"id: {api_key.id}")
print(f"name: {api_key.name}")
print(f"status: {api_key.status}")
```

### Service accounts

Create and manage service accounts (`svac_...`), the non-human identities that [service account keys](manage-claude-authentication.md#key-types) and [Workload Identity Federation](manage-claude-workload-identity-federation.md) tokens act as. These endpoints, like the federation-issuer and federation-rule endpoints, require an `org:admin` OAuth token. See [Service accounts in Manage WIF with the Admin API](manage-claude-wif-admin-api.md#service-accounts).

### Federation issuers

Register the OIDC identity providers (`fdis_...`) whose tokens may assert workload identity for your organization. See [Federation issuers in Manage WIF with the Admin API](manage-claude-wif-admin-api.md#federation-issuers).

### Federation rules

Manage the rules (`fdrl_...`) that map issuer tokens to service accounts and scopes. See [Federation rules in Manage WIF with the Admin API](manage-claude-wif-admin-api.md#federation-rules).

## Accessing organization info

The `/v1/organizations/me` endpoint returns the organization that your credential belongs to:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Python



```python
client = anthropic.Anthropic()

organization = client.organization.retrieve()

print(f"id: {organization.id}")
print(f"name: {organization.name}")
```

```python
{
  "id": "12345678-1234-5678-1234-567812345678",
  "type": "organization",
  "name": "Organization Name"
}
```



For parameter details and response schemas, see the [Organization Info API reference](../Endpoints/organization-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return..

## Usage and cost reports

Track your organization’s usage and costs with the [Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md). The [Usage and Cost API](manage-claude-usage-cost-api.md) is the legacy API for this data.

## Claude Code analytics

Monitor developer productivity and Claude Code adoption with the [Claude Code Analytics API](manage-claude-claude-code-analytics-api.md).

## Rate limits

Read the rate limits configured for your organization and its workspaces, and set workspace rate limits, with the [Rate Limits API](manage-claude-rate-limits-api.md).

## Compliance API

Retrieve audit and activity data for your organization with the [Compliance API](manage-claude-compliance-api.md). Admin API keys can read only the Activity Feed. The exception is the [Safety Cases API](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#get-access): an Admin API key that you create while that API is available to your organization also reaches it. Through that API, the key can read flagged messages and respond to Safety Cases. For full access, see [Set up the Compliance API](manage-claude-compliance-api-access.md).

## Organization webhooks

Register webhook endpoints for events about enforcement actions on your organization’s user profiles with [organization webhooks](manage-claude-organization-webhooks.md).

## Cloud platforms

On the following cloud platforms, send requests to the platform’s base URL. Use the platform’s credentials instead of the ones under [Authentication](#authentication).

On [Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md), only these Admin API endpoints are available:

- The workspace endpoints: create, get, list, update, and archive on `/v1/organizations/workspaces`.
- The external key endpoints, for [customer-managed encryption keys (CMEK)](manage-claude-cmek-claude-platform-on-aws.md): register, get, list, update, and delete on `/v1/organizations/external_keys`. Attaching a key to a workspace validates it.
- The [telemetry destination endpoints](../Endpoints/claude-platform-on-aws-iam-actions.md#telemetry-destinations).
- The compliance settings endpoints, to read and change the [Compliance API](manage-claude-compliance-api.md) setting: get and update on `/v1/organizations/compliance_settings`.
- The [Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md) endpoints, which are in beta: `/v1/organizations/analytics/usage` and `/v1/organizations/analytics/cost`.

For the base URL and credentials, see [Making requests on Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md#making-requests).

On [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md), use the organization-level base URL that [Making requests on Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#making-requests) describes. You can call these Admin API endpoints:

- The workspace endpoints: create, get, list, update, and archive on `/v1/organizations/workspaces`.
- The [external key endpoints](../Endpoints/claude-models-on-google-cloud-anthropic-managed-iam-permissions.md#encryption-keys), for CMEK: create, get, list, update, and delete on `/v1/organizations/external_keys`. To verify and attach a key, follow [Set up CMEK with Google Cloud KMS](manage-claude-cmek-google-cloud-kms.md#register-the-key-with-anthropic).
- The [Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md) endpoints, which are in beta: `/v1/organizations/analytics/usage` and `/v1/organizations/analytics/cost`.
- The usage endpoint of the legacy [Usage and Cost API](manage-claude-usage-cost-api.md): `/v1/organizations/usage_report/messages`.
- The [Rate Limits API](manage-claude-rate-limits-api.md) endpoints that read limits: `GET /v1/organizations/rate_limits` and `GET /v1/organizations/workspaces/{workspace_id}/rate_limits`.

## Best practices

- Use meaningful names and descriptions for workspaces and API keys
- Handle errors from failed operations
- Regularly audit member roles and permissions
- Archive unused workspaces and delete pending invites you no longer need
- Monitor API key usage, audit each key’s [`expires_at`](manage-claude-authentication.md#key-expiration), and rotate keys periodically

## FAQ

### What permissions are needed to use the Admin API?

The Admin API accepts an Admin API key (starting with `sk-ant-admin`), an OAuth bearer token with the `org:admin` scope, or a personal key or service account key that isn’t scoped to a specific workspace. Only organization members with the admin role can provision Admin API keys. Only users and service accounts with the admin role can obtain `org:admin` tokens. A personal key or service account key has the same permissions as the linked account. See [Authentication](#authentication).

### Can the Admin API create API keys?

No. You create API keys in the Claude Console. The Admin API can only read, rename, and change the status of existing keys.

### What happens to API keys when removing a user?

Behavior depends on the [key type](manage-claude-authentication.md#key-types).

Personal keys stop working when their user is removed from the organization. Service account keys stop working if their service account is archived, but continue to work even if the user that created them is removed. Workspace API keys continue to work. In the [Claude Code workspace](manage-claude-workspaces.md#claude-code-workspace), each key is bound to the member who created it and stops working when that member is removed.

### Can organization admins be removed through the API?

No. The API can’t remove members with the admin role.

### How long do organization invites last?

Invites expire after 21 days. The expiration period isn’t configurable.

For workspace-specific questions, see the [Workspaces FAQ](manage-claude-workspaces.md#faq).
