---
title: "Admin API keys and tokens"
source_url: https://platform.claude.com/docs/en/manage-claude/admin-api-keys
description: "Get the credential a program uses to manage your Claude Console or Claude Enterprise organization: an Admin API key or a token with the org:admin scope."
updated: 2026-12-14
---

# Admin API keys and tokens

**Is this the key you need?** Admin API keys and tokens manage an organization. To call Claude instead, for example to send a message, see [Authentication](authentication.md).

A program that holds an Admin API key or token can manage your organization. Depending on the credential, it can manage members, invites, and workspaces through the [Admin API](admin-api.md), read activity records through the [Compliance API](compliance-api.md), or report usage and cost through the [Usage and Cost Analytics API](usage-cost-analytics-api.md). This page helps you choose the credential and get it.

Which credential you use depends on where you manage your organization: in the Claude Console (`platform.claude.com`) or in Claude Enterprise (`claude.ai`).

| Organization | Use | What it reaches |
| --- | --- | --- |
| A Claude Console organization | A Console Admin API key or a token with the `org:admin` scope | The whole organization |
| A Claude Enterprise organization | An Enterprise Admin API key | What its scopes allow |

On Claude Models on Google Cloud (Anthropic managed) or Claude Platform on AWS, use that platform’s credentials instead of an Admin API key. For the Admin API endpoints you can call on those platforms, see [Cloud platforms](admin-api.md#cloud-platforms) on the Admin API page. For the Activity Feed on those platforms, see [Set up the Compliance API](compliance-api-access.md#set-up-the-compliance-api).

There are two kinds of API key, each named for its main job:

| Key | What it works with |
| --- | --- |
| **Developer API key** | The APIs that call Claude, such as Messages, Files, and Managed Agents |
| **Admin API key** | The APIs that manage and report on an organization, such as the [Admin API](admin-api.md) and the [Compliance API](compliance-api.md) |

An Admin API key can’t call Claude. The Claude Console calls a Developer API key an “API key” and lists these keys on its **API keys** page.

## Claude Console organizations

An individual Console account can’t create an Admin API key. To use the Admin API, set up an organization, as the Admin API page’s [Admin API availability](admin-api.md#availability) section describes. In an organization, use one of two credentials to manage the whole organization:

* **A Console Admin API key** fits either an automated job with no [identity provider](authentication.md#workload-identity-federation) or a tool that takes only a key. The key is a stored secret that belongs to the organization, not to a person. See [Create a key for a Claude Console organization](#create-a-key-for-a-claude-console-organization).
* **A token with the `org:admin` scope** fits either a person at a terminal or an automated job whose platform has an identity provider. The token is short-lived and acts as a person or a service account. With only this scope, it can’t call Claude. See [Get an access token with the `org:admin` scope](#get-an-access-token-with-the-orgadmin-scope).

The two differ in a few places:

* Only a Console Admin API key, not a token, reads the Compliance API’s Activity Feed. See [Query the Activity Feed](compliance-activity-feed.md).
* Only a token with the `org:admin` scope manages service accounts and federation.

## Create a key for a Claude Console organization

Before you start:

* You need the admin role in a Claude Console organization. See the Admin API page’s [Organization roles and permissions](admin-api.md#organization-roles-and-permissions) section.
* If the key needs to read the Activity Feed, enable the Compliance API before you create the key, as [Set up the Compliance API](compliance-api-access.md#set-up-the-compliance-api) describes. A key created before then can’t read the feed, so replace it with a new one.

**1. Open Admin keys settings**

Sign in to the Claude Console and go to the [Admin keys](https://platform.claude.com/keys/admin-keys) page (`platform.claude.com/keys/admin-keys`).

**2. Create the key**

> [!WARNING]
> A key that you create while the [Safety Cases API](enterprise-frontier-safeguards/safety-cases-api.md#get-access) is available to your organization can also read and respond to that organization’s Safety Cases. You can’t leave this access out, so limit who can create and hold a key.

Click **Create admin key**, name the key, select a [key expiration](api-keys.md#key-expiration), and click **Add**.

**3. Copy and store the secret**

Copy the displayed secret, which starts with `sk-ant-admin01-`, and store it in your secrets manager. The full secret is shown only once.

### What a Console Admin API key works with

A Console Admin API key manages the Claude Console organization it was created in. The key has no scopes to choose, so a program that holds it can call these APIs:

| API | Use it to |
| --- | --- |
| [Admin API](admin-api.md) | Manage members, invites, workspaces, and [Developer API keys](api-keys.md) |
| [Usage and Cost Analytics API](usage-cost-analytics-api.md) | Report token usage and cost |
| [Usage and Cost API](usage-cost-api.md) (legacy) | Report usage and cost |
| [Rate Limits API](rate-limits-api.md) | Read your organization’s rate limits and set workspace limits |
| [Claude Code Analytics API](claude-code-analytics-api.md) | Report on Claude Code productivity |
| [Compliance API Activity Feed](compliance-activity-feed.md) | Read organization-wide activity events |
| [Safety Cases API](enterprise-frontier-safeguards/safety-cases-api.md#get-access) | Read and respond to Safety Cases if you create the key while that API is available |

A Console Admin API key can also read and replace the IP allowlist through endpoints that are in beta. See [Manage the IP allowlist with the Admin API](ip-allowlist-api.md).

## Get an access token with the `org:admin` scope

How you get the token depends on who makes the calls:

* **A person at a terminal:** Sign in with the `ant` CLI and the `org:admin` scope, as the following commands show.
* **An automated job whose platform has an identity provider:** Use [Workload Identity Federation](workload-identity-federation.md). An admin creates a federation rule that grants the `org:admin` scope. See the Manage WIF with the Admin API page’s [Bootstrap a workload to manage WIF](wif-admin-api.md#bootstrap-a-workload-to-manage-wif) section.

A person needs the admin role to sign in with the `org:admin` scope. For the role a service account needs, see [Permission boundaries](wif-reference.md#permission-boundaries) on the WIF reference page.

You need the latest version of the `ant` CLI. To check yours, compare the output of `ant --version` with the newest release on the CLI’s [GitHub releases page](https://github.com/anthropics/anthropic-cli/releases). To install the latest version, use one of these methods:

**curl (macOS, Linux, WSL)**

```bash
curl -fsSL https://platform.claude.com/install/ant.sh | sh
```

**Homebrew (macOS)**

```bash
brew install anthropics/tap/ant
```

**go install**

You can also install the CLI from source with `go install`, which requires Go 1.26.11 or later.

```bash
go install github.com/anthropics/anthropic-cli/v2/cmd/ant@latest
```

`go install` places the binary in `$(go env GOPATH)/bin`. Add that directory to your `PATH` if it isn’t already there:

```bash
export PATH="$PATH:$(go env GOPATH)/bin"
```

On Windows, you can install the CLI inside [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install) with the curl command. If you sign in with the CLI inside WSL, also run your code there so that it finds your sign-in.

Unlike a usual sign-in, which works in one workspace, an admin sign-in can make changes across your organization.

The following commands change environment variables, so run them in a shell that you keep for administration. They list your profiles, unset `ANTHROPIC_API_KEY`, sign in under a separate profile with the `org:admin` scope, and export the token. The `--admin` flag in the `ant auth login` command adds the `org:admin` scope to the scopes that a sign-in already requests.

The sign-in also makes the `admin` profile the CLI’s active profile. Your other shells use it too. Until you switch back, clients in those shells that use the active profile, such as the `ant` CLI, can run as an admin.

**CLI**

```bash
# List your profiles. An asterisk marks the active one.
# Note it, so that you can switch back later:
ant profile list

# Unset the API key variable.
# While that variable is set, the SDK and the CLI use the key and not the token:
unset ANTHROPIC_API_KEY

ant auth login --profile admin --admin
export ANTHROPIC_AUTH_TOKEN=$(ant auth print-credentials \
  --profile admin --access-token)
```

In this shell, the SDK and the `ant` CLI send the exported token on every call, whichever profile is active.

For organization webhooks, sign in another way, as the [Sign in for organization webhooks](#sign-in-for-organization-webhooks) section describes.

### Renew the access token and clean up

The token in `ANTHROPIC_AUTH_TOKEN` is short-lived, and nothing renews it there. When requests start to return 401, follow these steps:

1. Rerun the `export` command, which gets a new token if the old one has expired.
2. If requests still return 401, sign in again with the same `ant auth login` command that you used, and rerun the `export` command.

When you finish your admin work, undo what the sign-in commands changed. What to run for the active profile depends on whether you have a profile other than the one you signed in under:

* **You have another profile:** Switch back to the profile that was active before you signed in. If it was `default`, run `ant profile activate default`.
* **You have no other profile:** `ant auth logout --all` revokes the tokens on the server and removes every profile and credential. Run it so that the profile you signed in under doesn’t stay the active one.

If you switched back, the profile you signed in under keeps its credential on disk. If you won’t need that credential for your next admin session, run `ant auth logout --profile` with the profile’s name, such as `admin`. That revokes its tokens on the server and deletes the credential.

The `unset` and `export` commands changed environment variables only in the shell where you ran them. To undo them, do one of these:

* Close that shell.
* To keep using the shell, unset `ANTHROPIC_AUTH_TOKEN`, and set `ANTHROPIC_API_KEY` again if you use it.

### Sign in for organization webhooks

The [organization webhooks](organization-webhooks.md) endpoints accept an `org:admin` token. The token must be scoped to the default workspace or to no workspace. See that page’s [Before you start](organization-webhooks.md#before-you-start) section. To get a token that isn’t scoped to a workspace, run the sign-in commands earlier on this page with two changes:

* In the `ant auth login` command, pass `--scope "org:admin"` in place of `--admin`.
* Use another profile name, such as `webhooks`, in both the `ant auth login` and `ant auth print-credentials` commands.

With only the `org:admin` scope, that profile can’t call Claude or run your usual commands.

## Claude Enterprise organizations

In a Claude Enterprise organization, the Admin API and the Compliance API take an Enterprise Admin API key. So does every other API listed on the [Enterprise Admin API key scopes](enterprise-admin-api-key-scopes.md) page.

## Create a key for a Claude Enterprise organization

A key that holds only Compliance API scopes is also called a Compliance Access Key. A key that holds only `read:analytics` is also called an Analytics API key.

Before you start:

* You need the primary owner or organization owner role in a Claude Enterprise organization. See the User management page’s [Organization roles](user-management.md#organization-roles) section.
* A primary owner can select any scope. An organization owner can select only Compliance API scopes and only on a key for their own organization. See [Who can select which scopes](enterprise-admin-api-key-scopes.md#who-can-select-which-scopes) on the Enterprise Admin API key scopes page.
* If the key needs Compliance API scopes, first enable the Compliance API, as [Set up the Compliance API](compliance-api-access.md#set-up-the-compliance-api) describes.
* If the key needs `read:analytics`, first get access to the Claude Enterprise Analytics API. See [Get access to the Claude Enterprise Analytics API](analytics-api.md#get-access-to-the-claude-enterprise-analytics-api).

### Key access

A key that you create in claude.ai is for your organization only. For a key that works across all organizations under your parent organization, see [Keys under Centralized Management](#keys-under-centralized-management).

### Create the key in claude.ai

**1. Choose the scopes**

List every scope your program needs. For what a scope allows, see [Enterprise Admin API key scopes](enterprise-admin-api-key-scopes.md). You can’t add a scope to the key later.

**2. Open API settings**

Sign in to claude.ai and open the [API settings](https://claude.ai/admin-settings/api-access) page (**API** under **Organization settings**). Find the **Keys** section.

**3. Name the key and select its scopes**

Click **Create key**, name the key, and select its scopes.

**4. Create the key**

Click **Create**. If the key has the `delete:compliance_user_data` scope, also click **Confirm and create key**.

**5. Copy and store the secret**

Copy the displayed secret, which starts with `sk-ant-api01-`, and store it in your secrets manager. The full secret is shown only once.

## Keys under Centralized Management

To create a key that works across all organizations under your parent organization, your parent organization must be enrolled in [Centralized Management](../../help/team-admin/get-started-with-centralized-management.md) and include a Claude Enterprise organization. Otherwise, create a key in each organization. Existing keys from claude.ai or the Claude Console that work across all organizations keep that access.

Create and delete these keys on the [API keys page of admin.claude.com](https://admin.claude.com/api-keys), under **Identity and access**. The role you need depends on the key’s scopes:

* **Compliance API scopes:** parent organization owner
* **Group scopes only:** parent organization owner or admin

If the key replaces one with the `read:org_audit` scope, select `read:compliance_activities`, `read:compliance_user_data`, `read:compliance_org_data`, and `read:rbac_groups` instead. To read members, invites, or custom roles, also create a `read:members` key in each organization.

## Create a key for a parent organization

A `read:analytics` key at the parent organization level is only available with Centralized Management. The parent organization also needs at least one organization on the Claude Enterprise plan.

A parent organization owner or admin creates the key under **Identity and access** on the [API keys](https://admin.claude.com/api-keys) page of admin.claude.com. Click **Create key**, name the key, and select the `read:analytics` scope to [report usage and cost across the parent organization](usage-cost-analytics-api.md#report-across-a-parent-organization).

## Use the key or access token

Send a key or a token in the `Authorization` header as `Bearer <credential>`. A key also works in the `x-api-key` header. Each API’s page has complete request examples.

If a key lacks a scope that an endpoint needs, the call fails with `403 Forbidden`. The error message names the scopes the endpoint accepts.

## Replace an Admin API key

An Enterprise Admin API key doesn’t expire. To replace a key of either kind, follow these steps:

1. **Create a new key.** Follow this page’s steps for your kind of organization. To replace a key that reads other organizations too, see [Keys under Centralized Management](#keys-under-centralized-management).

2. **Switch your program to the new key.** Check that its calls succeed.

3. **Delete the old key.** Where you delete it depends on its kind:

   * **Console Admin API key:** Delete it on the [Admin keys](https://platform.claude.com/keys/admin-keys) page in the Claude Console.
   * **Enterprise Admin API key:** Delete it on the [API settings](https://claude.ai/admin-settings/api-access) page in claude.ai (**API** under **Organization settings**).
