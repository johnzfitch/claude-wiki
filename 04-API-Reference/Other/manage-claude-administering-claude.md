---
title: "Administering Claude - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/administering-claude"
category: "04-API-Reference/Other"
fetched_at: "2026-12-24T06:23:37Z"
tags: ["api", "enterprise"]
---

# Administering Claude

Find out which kind of Claude organization you have, how its parts fit together, and where to start managing it.

The admin pages are for people who manage Claude for a company or team. A Claude Console organization is for building with the Claude API, and a Claude Enterprise organization is for using Claude apps such as claude.ai. The pages cover who can use your organization, what each member can do, what the organization spends, and what happens to its data. This page shows how an organization is arranged and where to start. To write code that calls Claude instead, see [Get started with Claude](../../01-Getting-Started/get-started.md).

## Which organization you have

Which pages apply to you depends on which kind of organization you have:

- **Claude Console organization:** You manage it in the [Claude Console](spending-rate-limits.md).
- **Claude Enterprise organization:** You manage it from [Organization settings](https://claude.ai/admin-settings) in claude.ai.

A company with Claude Enterprise normally also has a **parent organization**. It holds linked organizations, which can be Claude Console or Claude Enterprise organizations. Single sign-on is set up on the parent for all of them. Some features, such as the Compliance API, are turned on once for the parent and apply to every linked organization. A Claude Console organization can also stand alone, with no parent.

On a cloud platform, your cloud account’s access controls, such as identity and access management (IAM), determine who can use Claude. See your platform’s page, listed under [Claude API versus cloud platforms](../Endpoints/overview.md#claude-api-vs-cloud-platforms) on the API overview page.

## In a Claude Console organization

- **Members and roles:** Each member has one organization role, such as admin or developer, and a role in each workspace they can use. See the Admin API page’s [Organization roles and permissions](manage-claude-admin-api.md#organization-roles-and-permissions) section and [Workspace roles and permissions](manage-claude-workspaces.md#workspace-roles-and-permissions).
- **Workspaces:** Every organization has a default workspace. You can add more, such as one for each team or environment. A workspace you add can have its own members and its own spend and rate limits. Each request to Claude runs in one workspace, and the files and batches the request creates stay there.
- **Keys:** [Developer API keys](manage-claude-api-keys.md) call Claude in one workspace or several. Console Admin API keys manage the whole organization, and only admins create them. See [Admin API keys and tokens](manage-claude-admin-api-keys.md).
- **Service accounts:** A service account is an identity for a program instead of a person. Code that uses Workload Identity Federation or a service account key acts as a service account. See the Workload Identity Federation page’s [Service accounts](manage-claude-workload-identity-federation.md#service-accounts) section.
- **Usage and cost:** The Claude Console’s [Usage page](platform-claude-com-playground.md) and [Cost page](platform-claude-com-playground.md) show what the organization uses and spends.
- **Compliance:** A Console Admin API key created after the [Compliance API](manage-claude-compliance-api.md) is turned on can read activity records through it. See [Query the Activity Feed](manage-claude-compliance-activity-feed.md).
- **Data:** [Data residency](manage-claude-data-residency.md) sets where inference runs and where data is stored. See [API and data retention](manage-claude-api-and-data-retention.md) for how long Anthropic keeps data, including zero data retention.

To set up a Claude Console organization by hand, start with [Workspaces](manage-claude-workspaces.md). To choose how your code calls Claude, see [Authentication](manage-claude-authentication.md).

## In a Claude Enterprise organization

- **Members and roles:** Each member has one Claude Enterprise organization role, such as primary owner, organization owner, or user. Groups, which connect members to custom roles, belong to the parent organization. See the User management page’s [Organization roles](manage-claude-user-management.md#organization-roles) and [Groups and roles](manage-claude-user-management.md#groups-and-roles) sections.
- **Usage:** The [Analytics dashboard](https://claude.ai/analytics) in claude.ai shows how people use Claude.
- **Compliance:** The [Compliance API](manage-claude-compliance-api.md) reads records for audits.
- **Keys:** An Enterprise Admin API key manages the organization through the APIs its scopes cover. See [Create a key for a Claude Enterprise organization](manage-claude-admin-api-keys.md#create-a-key-for-a-claude-enterprise-organization).

To set up a Claude Enterprise organization, start in its [Organization settings](https://claude.ai/admin-settings) in claude.ai.

## Manage your organization from code

First, get a credential, and then use the API for the job:



[Admin API keys and tokens](manage-claude-admin-api-keys.md)

Get the credential a program uses to manage either kind of organization.



[Usage and Cost Analytics API](manage-claude-usage-cost-analytics-api.md)

Report token usage and cost for either kind of organization.



[Admin API](manage-claude-admin-api.md)

Manage a Claude Console organization’s members, workspaces, and Developer API keys.



[User management](manage-claude-user-management.md)

Manage a Claude Enterprise organization’s members and groups with the Admin API.



[Analytics APIs](manage-claude-analytics-api.md)

Report either Claude Code use or how people use Claude in Claude Enterprise.



[Compliance API](manage-claude-compliance-api.md)

Read activity records. In Claude Enterprise, also read chats and files.

[NextConnect to the Admin API](manage-claude-admin-api-keys.md)
