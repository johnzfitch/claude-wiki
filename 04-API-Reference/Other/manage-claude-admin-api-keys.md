---
title: "Create an Admin API key - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/admin-api-keys"
category: "04-API-Reference/Other"
fetched_at: "2026-11-28T06:36:42Z"
tags: ["api", "enterprise"]
---

# Create an Admin API key

Copy page



Create an Admin API key for your Claude Console or Claude Enterprise organization.

Copy page



An Admin API key authenticates calls to the APIs that manage and report on your organization, such as the [Admin API](manage-claude-admin-api.md) and the [Compliance API](manage-claude-compliance-api.md). One key can work with several of these APIs.

## Which key do you need?

The key you need depends on which Claude product your organization uses: Claude Console (Claude Platform) or Claude Enterprise.

[TABLE]

On Claude Models on Google Cloud (Anthropic managed) or Claude Platform on AWS, use that platform’s credentials instead of an Admin API key. For the Admin API endpoints you can call on those platforms, see [Cloud platforms](manage-claude-admin-api.md#cloud-platforms) on the Admin API page. For the Activity Feed on those platforms, see [Set up the Compliance API](manage-claude-compliance-api-access.md#set-up-the-compliance-api).

Most keys reach only the organization you created them in. Some keys, such as those with Compliance API, group, or audit scopes, can reach further if your company links its organizations under a [parent organization](manage-claude-compliance-api-access.md#which-key-do-you-need). If your company uses both Claude Console and Claude Enterprise, create one key in each.

## Create a key for a Claude Console organization

An individual Claude Console account cannot create this key, so [set up an organization](manage-claude-admin-api.md#availability) first. To use the key with the Activity Feed, [enable the Compliance API](manage-claude-compliance-api-access.md#set-up-the-compliance-api) before you create it.

1.  1

    ### Open Admin keys settings

    Sign in to the Claude Console as an [organization admin](manage-claude-admin-api.md#organization-roles-and-permissions). Go to the [Admin keys](platform-claude-com-playground.md) page (`platform.claude.com/settings/admin-keys`).

2.  2

    ### Create the key

    
    A key that you create while the [Safety Cases API](manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#get-access) is available to your organization can also read that organization’s flagged messages and respond to its Safety Cases. You can’t leave this access out, so limit who can create and hold a key.

    Click **Create admin key**, give it a name, select a [key expiration](manage-claude-authentication.md#key-expiration), and click **Add**.

3.  3

    ### Copy and store the secret

    Copy the displayed secret (starting with `sk-ant-admin01-`) and store it in your secrets manager. The full secret is shown only once.

## Create a key for a Claude Enterprise organization

1.  1

    ### Open API settings

    Sign in to claude.ai as the [primary owner or an organization owner](manage-claude-user-management.md#organization-roles). Go to [claude.ai \> Organization settings \> API](https://claude.ai/admin-settings/api-access) and find the **Keys** section.

2.  2

    ### Create the key

    Click **Create key**, name the key, and select the scopes you need from the [scopes table](#choose-scopes-for-a-claude-enterprise-key). The primary owner can combine scopes from different APIs (for example, `read:analytics` and `read:spend_limits`) on a single key.

    If the **Key access** options appear when you select a Compliance API scope, **Only this organization** is selected by default. To reach every organization under your parent organization, choose **All organizations**. Such a key can hold only Compliance API, group, and audit scopes.

    Click **Create**. If the key has the `delete:compliance_user_data` scope, also click **Confirm and create key**.

3.  3

    ### Copy and store the secret

    Copy the displayed secret (starting with `sk-ant-api01-`) and store it in your secrets manager. The full secret is shown only once.

## Choose scopes for a Claude Enterprise key

When you create a Claude Enterprise key, select every scope that the APIs you plan to call require. Scopes are fixed at creation; to add a scope later, create a new key. A key that holds only Compliance API scopes is also called a Compliance Access Key. A key that holds only `read:analytics` is also called an Analytics API key.

| To call... | Select these scopes |
|----|----|
| Admin API [user management](manage-claude-user-management.md): list and look up members and invites; read custom roles and their permissions | `read:members` |
| Admin API [user management](manage-claude-user-management.md): change member roles, remove members, [sign members out everywhere](manage-claude-user-management.md#sign-a-member-out-everywhere) (beta), and create and withdraw invites (to assign the `managed` role on a role change or an invite, also select `write:rbac_groups`) | `write:members` |
| Admin API [user management](manage-claude-user-management.md): read groups and their members | `read:rbac_groups` |
| Admin API [user management](manage-claude-user-management.md): create, rename, and delete groups; add and remove group members; with `write:members`, assign the `managed` role (on an invite or a role change) or assign groups on an invite | `write:rbac_groups` |
| [Plugins API](manage-claude-plugins-api.md): read plugins, versions, installation settings, shares, and marketplaces; download plugin files, including the files of members’ personal plugins; validate a marketplace before you connect it | `read:plugins` |
| [Plugins API](manage-claude-plugins-api.md): upload plugins and versions; choose which version members are served; delete plugins, including members’ personal plugins; set and remove installation settings; set a marketplace’s default installation setting; validate a marketplace before you connect it (to read plugins, also select `read:plugins`) | `write:plugins` |
| [Claude Tag API](manage-claude-claude-tag-api.md): read Claude Tag’s settings on Slack channels and Slack workspaces; list Access bundles and where they are attached (no other scope grants read access to the Claude Tag API) | `read:claude_tag` |
| [Claude Tag API](manage-claude-claude-tag-api.md): set up and remove channels; change settings; attach and detach Access bundles (to read as well, also select `read:claude_tag`) | `write:claude_tag` |
| [Spend Limits API](manage-claude-spend-limits-api.md): read members’ effective spend limits and increase requests | `read:spend_limits` |
| [Spend Limits API](manage-claude-spend-limits-api.md): set or clear per-user spend limits; approve or deny increase requests | `write:spend_limits` |
| [Claude Enterprise Analytics API](manage-claude-analytics-api.md): engagement, adoption, cost, and usage reports; [Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md): token usage and cost reports | `read:analytics` |
| [Compliance API Activity Feed](manage-claude-compliance-activity-feed.md): organization-wide activity events | `read:compliance_activities` |
| [Compliance API chat, file, and project endpoints](manage-claude-compliance-content-data.md) and [Compliance API session endpoints](manage-claude-compliance-sessions.md): read chats, files, projects, session transcripts, and [organization users](manage-claude-compliance-org-data.md#list-organization-users); together with `read:compliance_org_data`, also who made a [Security posture attestation](manage-claude-compliance-security-posture-results-reference.md#who-attested-and-comments), where the endpoint returns it: a user ID | `read:compliance_user_data` |
| [Compliance API chat, file, and project endpoints](manage-claude-compliance-content-data.md): delete chats, files, and projects | `delete:compliance_user_data` |
| [Compliance API organization endpoints](manage-claude-compliance-org-data.md): read organization metadata and effective settings, and an organization’s [Security posture](manage-claude-compliance-security-posture-results-reference.md); [Plugins API](manage-claude-plugins-api.md): every `GET` endpoint, including file downloads | `read:compliance_org_data` |
| Admin API [user management](manage-claude-user-management.md) read endpoints, every Compliance API read endpoint, and every [Plugins API](manage-claude-plugins-api.md) `GET` endpoint, including file downloads, with a single read-only scope (for security-audit integrations; does not include the Spend Limits or Analytics APIs) | `read:org_audit` |

Compliance API scopes need the [Compliance API enabled](manage-claude-compliance-api-access.md#set-up-the-compliance-api) before you can create a key with them. The `read:analytics` scope needs [access to the Claude Enterprise Analytics API](manage-claude-analytics-api.md#get-access-to-the-claude-enterprise-analytics-api).

The `read:plugins` and `write:plugins` scopes need an organization that can use the [Plugins API](manage-claude-plugins-api.md), and they act only on the organization you created the key in. Keys with `read:org_audit` or `read:compliance_org_data` can read the Plugins API only in organizations that can use it. See [Plugins API scopes](manage-claude-plugins-api.md#scopes). To read another organization’s plugins, see [Reading another organization under the same parent](manage-claude-plugins-api.md#reading-another-organization-under-the-same-parent).

## Use the key

Pass the key in the `x-api-key` header on every request. See each API’s documentation for complete request examples.

A call to an endpoint outside the key’s scopes returns `403 Forbidden`. The error message names the scopes the endpoint accepts.

Neither a Claude Console key nor a Claude Enterprise key works with the Admin API’s service-account, federation-issuer, or federation-rule endpoints. Those endpoints accept only an OAuth bearer token with the `org:admin` scope. See [OAuth bearer token](manage-claude-admin-api.md#oauth-bearer-token).

## Next steps

[Admin API](manage-claude-admin-api.md)

Manage organization members, workspaces, and API keys.

[Spend Limits API](manage-claude-spend-limits-api.md)

Set per-member spend limits and review increase requests for your Claude Enterprise organization.

[Analytics APIs](manage-claude-analytics-api.md)

Report on Claude Code productivity or Claude Enterprise engagement and adoption.

[Compliance API](manage-claude-compliance-api.md)

Audit activity and retrieve or delete user content across your organization.
