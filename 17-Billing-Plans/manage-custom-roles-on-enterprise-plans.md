---
title: "Manage custom roles on Enterprise plans | Claude Help Center"
source_url: "https://support.claude.com/en/articles/13930452-manage-custom-roles-on-enterprise-plans"
category: "17-Billing-Plans"
fetched_at: "2026-12-19T06:27:29Z"
tags: ["billing", "enterprise"]
---

# Manage custom roles on Enterprise plans

Updated today


Custom roles are available for Enterprise plan organizations. Owners, Primary Owners, and custom roles with the **Identity & Access** permission set to "Can manage" can go to **[Organization settings \> Roles](https://claude.ai/admin-settings/roles)** to manage custom roles.

## What are custom roles?

Custom roles let you define which features your members can access. Each custom role contains a set of permissions that grant or restrict access to specific capabilities like chat, Claude Cowork, unified Claude, Claude Code, and web search, plus the connectors your organization has added, such as Slack or Google Drive.

Custom roles can also grant admin permissions, which give members access to specific administrative areas like billing, identity, or privacy without making them Owners. A custom role can also grant all of an Owner's admin permissions with the **Owner access** permission.

Custom roles work alongside groups. The typical workflow is: create custom roles, assign them to groups, and then set members' roles to “Custom” so their access is governed entirely by the custom roles assigned to their groups.

**Note:** Custom roles only affect members whose role is set to “Custom.” Members with the User, Admin, or Owner roles get their permissions from those roles directly, not from custom roles.

**Note:** With SCIM directory sync and group mappings enabled, each member’s role is owned by the sync. A member whose role was set to “Custom” before group mappings were enabled reverts to their mapped role on the next full sync unless they’re in an IdP group mapped to “Custom.” See **[Manage groups and group spend limits on Enterprise plans](https://support.claude.com/en/articles/13799932-manage-groups-and-group-spend-limits-on-enterprise-plans#h_05cb172230)**.

------------------------------------------------------------------------

## How feature access works

Feature access is determined by a four-level precedence chain, where the most restrictive level wins:

1.  **Platform-level overrides**: Some features may be force-enabled or force-disabled for your organization by Anthropic as part of your contract. These can't be changed in organization settings.

2.  **Organization-level setting**: An Owner or Primary Owner can toggle a feature on or off for the entire organization. If a feature is disabled at the organization level, no custom role can grant access to it.

3.  **Custom role permissions**: If the feature is enabled at the organization level, the member's custom roles determine whether they can access it. If any of the member's custom roles grant the feature, they have it.

4.  **User-level setting**: If the feature is granted at the role level, it's available unless the member has disabled it in their own settings.

The key takeaway: the organization-level toggle is a main switch. Custom roles are the per-member switches underneath it. A feature must be enabled at the organization level before custom roles can control who gets access.

**Note:** This precedence chain applies to capabilities. Admin permissions aren't gated by an organization-level toggle or a member's own settings. If a member's custom role grants an admin permission, they have that access.

------------------------------------------------------------------------

## Available capabilities

Each custom role can grant or restrict access to the following capabilities:

[TABLE]

\*Claude Code dynamic workflows are on for your whole organization by default. Because a single run can last for hours and use more tokens than a typical session, decide which roles should have access. For members on custom roles, this capability follows the additive model like any other—a role must grant it for those members to use it. To restrict a specific group, leave this capability off in their role.

This can be disabled organization-wide via `managed-settings.json` by adding `"disableWorkflows": true` to your managed settings.

An owner can turn it off across your entire organization by going to **[Organization settings \> Claude Code](https://claude.ai/admin-settings/claude-code)** and toggling **Workflows** off.

**Note:** If your organization has a deprecation date for the separate chat and Cowork experience, **Cowork**, **Cowork in the cloud**, and **Chat and Cowork unified** will no longer be separate role capabilities after that date. Custom role members with **Chat** in any of their roles will have unified Claude, including its agentic capabilities, even if **Chat and Cowork unified** or **Code execution and file creation** was turned off. To keep a member off unified Claude after that date, remove **Chat** from all their custom roles, which removes their chat access entirely. You can still use custom roles to limit connectors, scheduled tasks, Computer access, and Claude in Chrome. Find your date in the email sent to your organization's admins.

Custom roles also govern admin permissions, connectors, and model access, which are configured on separate **Permissions**, **Connectors**, and **Models** tabs in the role editor. See **[Admin permissions](#h_536123d968)**, **[Connector permissions](#h_979e558d00)**, and **[Model access](#h_b54ed63680)** below.

**Note:** Chat is enabled by default for all custom roles, including ones created before this capability was added. If you want to restrict chat for a specific role, toggle it off when editing the role.

Custom roles that already granted Claude Code have Claude Code cloud sessions and Claude Code remote control turned on, so users' access doesn't change. To restrict either one, turn it off under **Claude Code** on the role's **Capabilities** tab.

If **Computer access** or **Routines** is on for your organization, custom roles that include Chat, Claude Code, Cowork, Chat and Cowork unified, or Claude in Chrome have that capability turned on, so users’ access doesn’t change. Roles set to “All capabilities” or “All generally available” include both automatically. To restrict either one, turn it off under **Remote sessions** on the role’s **Capabilities** tab.

### Grant all capabilities at once

Instead of toggling capabilities individually, you can grant a role every capability. When creating or editing a role, choose an option on the **Capabilities** tab for **Capability access**:

- **All capabilities:** Grants the role every capability, including capabilities in beta and research preview.

- **All generally available:** Grants the role every generally available capability.

Roles set to either option pick up new capabilities automatically as they launch. Roles set to “Only selected” only include the capabilities you select. Roles set to “All capabilities” include computer use. Roles set to “All generally available” don't include it, unless they're left selected when you turn computer use on.

------------------------------------------------------------------------

## Create a custom role

1.  Navigate to **[Organization settings \> Roles](https://claude.ai/admin-settings/roles)**.

2.  Click “Add role.”

3.  Enter a name for the role (for example, “Developer,” “Standard Access,” or “Restricted”).

4.  Select the groups you want to assign to the role.

5.  Toggle each capability on or off to define what this role grants, or choose "All capabilities" or "All generally available" to grant every capability at once.

6.  Configure permissions. You can choose No access, Can view, and Can manage for each admin setting.

7.  Configure connectors. You can choose Always allow, Always ask (previously Needs approval), or Blocked for all connectors, or customize per connector or connector tool.

8.  Configure models. Select which models this role can use, optionally set a maximum effort level per model, and optionally choose a default model and default effort level for the role.

9.  Click “Save role.”

## Edit a custom role

1.  Navigate to **[Organization settings \> Roles](https://claude.ai/admin-settings/roles)**.

2.  Click the role you want to edit.

3.  Update the name and groups, or toggle capabilities, permissions, connectors, and models as needed.

4.  Click “Save role” to save your changes.

Role changes may take up to 15 minutes to take effect, and members may need to refresh their browser. All members in groups assigned to this role are affected.

## Delete a custom role

Click the menu button on any custom role and select “Delete role.” Deleting a role removes its permissions from all groups it was assigned to. Members in those groups lose the permissions the role granted, unless another role in their chain also grants them.

------------------------------------------------------------------------

## Assign groups to custom roles

Custom roles are assigned to groups, not directly to individual members. To assign a group to a role:

1.  Navigate to **[Organization settings \> Roles](https://claude.ai/admin-settings/roles)**.

2.  Click the role you want to assign.

3.  In the groups selector, select one or more groups.

4.  Click "Save role."

You can also assign custom roles when creating or editing a group in **[Organization settings \> Groups](https://claude.ai/admin-settings/groups)**. See **[Manage groups and group spend limits on Enterprise plans](https://support.claude.com/en/articles/13799932-manage-groups-and-group-spend-limits-on-enterprise-plans)**.

------------------------------------------------------------------------

## How permissions combine across multiple roles

If a member belongs to multiple groups with different custom roles, their permissions are **additive**—they get the union of all permissions from all roles in their chain. If any role grants a feature, the member has access to it.

This means you can't use one role to remove a permission granted by another role. This is by design — it enables a layered approach where a base role covers common features and additional roles layer on specific capabilities and admin permissions. Mobile app restrictions work differently: if any of a member's custom roles restricts mobile apps, that restriction applies. Learn more about **[restricting access to Claude Mobile apps](../13-Enterprise-Admin/restrict-access-to-claude-mobile-apps.md)**.

**Example:** A member is in two groups. The "All Users" group is assigned a "Standard Access" role with web search and memory. The "Engineering" group is assigned a "Developer" role with Cowork and Claude Code. The member gets all four: web search, memory, Cowork, and Claude Code.

------------------------------------------------------------------------

## See a member or group's effective role

When a member belongs to several groups whose roles grant different capabilities, it can be hard to tell what they can actually do. The "View effective role" option shows the combined result: every capability, admin permission, and connector the member has, with the role that grants each one.

1.  Navigate to **[Organization settings \> Members](https://claude.ai/admin-settings/members)** (or **[Organization settings \> Groups](https://claude.ai/admin-settings/groups)**).

2.  Find the member or group and open the "⋮" menu on the right side of their row.

3.  Select "View effective role."

The modal lists the member's assigned roles and three tabs:

- **Capabilities:** each capability with a "Granted by *\[role name\]*" label showing which role turned it on.

- **Permissions:** each admin permission area with its effective level (No access, Can view, or Can manage) and which role grants it.

- **Connectors:** each connector's effective permission level and which role grants it.

This view is read-only. To change what a member can do, edit the roles assigned to their groups.

**Note:** "View effective role" appears only for members whose role is set to "Custom" and who have at least one custom role assigned through a group. Members with a built-in role (User, Admin, Owner, or Primary Owner) get their permissions from that role directly, so there's nothing to compute.

------------------------------------------------------------------------

## Admin permissions

Custom roles can grant admin permissions in addition to capabilities and connector permissions. Admin permissions give members access to specific administrative areas, like billing or privacy, without making them Owners. You can configure admin permissions in the **Permissions** tab of the role editor.

**Note:** Admin permissions only apply to members whose role is set to "Custom." Members with the User, Admin, Owner, or Primary Owner roles keep the access those roles grant.

### Admin permission levels

On the **Permissions** tab, you set each permission area to one of three levels:

- **No access:** The member doesn't see this area in their organization settings.

- **Can view:** View grants read-only access. The member sees the same pages and settings as someone who can manage that area, but every control is disabled or shown as read-only. Use this permission level for compliance reviewers, finance auditors, security teams, or anyone who needs to see the configuration without changing it.

  - Analytics is an exception: It has no "Can manage" level, and "Can view" isn't read-only.

  - Where surveys are available, the member can create, close, and delete surveys, and export responses with each respondent's email.

  - Where smart reports are turned on, the member can also create, share, and delete them.

  - Where Smart Reports MCP (beta) is turned on, the member can also ask Claude about usage and spend across the whole organization and, if an owner allows it, about individual sessions. To break down answers by group, the role also needs permission to view Identity & Access.

- **Can manage:** Manage grants full read and write access to the area and includes view access.

Within an area, you grant all of View or all of Manage. You can't grant or restrict individual pages or settings.

### Available admin permissions

There are eight admin permission areas:

[TABLE]

**Note:** A role with **Identity & Access** set to "Can manage" can create and edit groups and roles, including its own role definition, and can turn on Owner access. Members with this permission can expand their own access, so reserve it for trusted security and IT administrators.

### Owner access (beta)

The **Owner access** permission gives a custom role all the admin permissions of an Owner. Owners get their permissions from the Owner role directly and skip custom roles, so until now you had to choose between making someone an Owner and managing their access with custom roles. With Owner access, a user can have full admin access while their capabilities, connectors, and models are still governed by the custom roles assigned to their groups.

Owners, Primary Owners, and custom roles with **Identity & Access** set to "Can manage" can turn on Owner access. It matches the Owner role, not the Primary Owner role.

To give a role Owner access:

1.  Navigate to **[Organization settings \> Roles](https://claude.ai/admin-settings/roles)**.

2.  Open the role you want to edit, or click "Add role" to create one.

3.  On the **Permissions** tab, turn on **Owner access**.

4.  Click "Save role."

Owner access applies only to users whose role is set to "Custom" and who are in a group assigned to the role. Changing an Owner's role to "Custom" removes their built-in Owner access, so add them to the group before you change their role. If roles come from directory sync with group mappings, map the user's identity provider group to "Custom" rather than Owner.

### Available organization settings pages for each permission

[TABLE]

### What admin permissions don't cover

The following remain available only to Owners and Primary Owners, even for members with admin permissions, except where noted:

- **Managing Owners and Admins.** Admin permissions can't grant or revoke the Owner, Admin, or Primary Owner built-in roles. Owner access is an exception: it can grant or revoke the Owner and Admin roles. On the Members page, only Owners, Primary Owners, and members with Owner access can change another Owner's role or remove them.

- **API keys and workspaces.** API key management, workspace settings, and Claude Console administration aren't covered by admin permissions.

- **Compliance and security keys.** Compliance API settings and security-key administration remain Owner-only.

- **Sensitivity labels.** Connecting a Microsoft Entra tenant and choosing labels to block remain Owner-only. The Privacy permission doesn't cover them.

- **Organization-level capability settings.** Which capabilities are enabled at the organization level is governed separately and isn't part of admin permissions.

### What members see when admin permissions are restricted

If a member doesn’t have access to a specific admin permission, the section doesn't appear in their organization settings. Only sections their permissions cover are shown.

------------------------------------------------------------------------

## Connector permissions

Custom roles also control which connectors, and which tools on those connectors, a role can use. Where capabilities cover Claude’s built-in features, connector permissions cover the apps and services you’ve connected to your organization, such as Slack, Google Drive, or Jira. You set them on the **Connectors** tab of the role editor, next to the **Capabilities** and **Permissions** tabs.

**Note:** Connector permissions apply only to members whose role is set to “Custom.” Members with the User, Admin, or Owner roles see every connector enabled for your organization, subject to your organization-wide tool policies per connector. Owners and Admins always see every connector so they can configure it, regardless of any role’s connector permissions.

### Permission levels

On the **Connectors** tab, you set all connectors, each connector, or each tool on a connector, to one of three levels:

- **Always allow:** Every tool on the connector is available, and members can set their own approval to “Always allow” to skip the per-call confirmation.

- **Always ask:** Every tool is available, but members confirm each call. The "Always allow" option is removed from their personal approval menu for these tools. This level adds no confirmation in Claude Code sessions in Claude Desktop that run locally or over SSH. Unless your organization-wide tool policy is also "Always ask," Claude Code's own permission mode and saved rules decide, so a tool can run without asking. Scheduled tasks in the cloud may wait for approval or finish without tools on Always ask. Scheduled tasks on a member's computer, other than Claude Code routines, do the same once Claude Desktop is up to date.

- **Blocked:** The connector or tool is hidden. Claude can’t see it or call it.

A connector can also be set to **Custom**, which lets you set each of its tools individually. For the full setup, see **[Set up role-based permissions on Enterprise plans](https://support.claude.com/en/articles/13930458-)**.

### How connector access is determined

A connector or tool passes through several layers before a member can use it, evaluated in this order:

1.  **Role grant.** Each connector or tool on a role is set to “Always allow,” “Always ask,” or “Blocked.”

2.  **Across the member’s roles.** If a member’s groups give them more than one role, the most permissive grant for each tool applies. Connector permissions are additive across roles, the same as capabilities.

3.  **Organization-wide tool policy.** The per-tool policy you set under **[Organization settings \> Connectors](https://claude.ai/admin-settings/connectors)** per connector is the ceiling. For each tool, Claude compares the member’s role grant to this policy and applies the stricter of the two. Role grants narrow access within the policy; they can’t widen past it. Learn more about setting tool access in **[Use connectors to extend Claude’s capabilities](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)**.

4.  **The member’s own setting.** The result of the steps above is the member’s effective ceiling. It limits the options in their personal per-tool approval menu (“Always allow,” “Needs approval,” or “Blocked,” plus “Always ask” if that option is available). A ceiling of “Always ask” removes “Always allow” and that option. A ceiling of “Blocked” grays the tool out.

For members using Claude Code, one more layer applies: Managed Settings policies and connector permissions compose by most-restrictive. A tool is callable without a prompt only when both allow it. In Claude Code sessions in Claude Desktop that run locally or over SSH, a role's "Always ask" adds no confirmation, as described in **[Permission levels](#h_fb6a5a0907)**. For more information, see **[Claude Code settings](../02-Claude-Code-CLI/settings.md#settings-files)**.

For members using Claude Cowork, write-capable connector tools pass through one more gate. See **[Cowork approval setting for write tools](#h_85bd7c30e9)** below.

This table shows how the organization-wide tool policy and a member’s role grant combine:

[TABLE]

### Cowork approval setting for write tools

Claude Cowork has a separate organization setting, **Allow "Always allow" for connector tools**, that gates write-capable connector tools. It's off by default, and custom role grants can't override it: even when the organization-wide tool policy and every role grant are set to "Always allow," members approve these tools per task in Cowork until the setting is turned on. Learn more about **[connector tool approvals in Cowork](use-claude-cowork-on-team-and-enterprise-plans.md#h_1bd1fa754d)**.

### Where connector permissions apply

Connector permissions are enforced on Anthropic’s servers, so they apply across every Claude surface that routes connector traffic through Anthropic:

[TABLE]

Connector permissions govern connectors your organization has added under **[Organization settings \> Connectors](https://claude.ai/admin-settings/connectors)**. They don’t govern connectors a member runs locally on their own machine, and they don’t govern Claude Cowork when it’s deployed on a third-party platform. For third-party Cowork deployments, use MDM instead. See **[Cowork on 3P: MCP, plugins, skills, and hooks](https://claude.com/docs/cowork/3p/extensions).**

### What members see when a connector is restricted

[TABLE]

Members can’t tell which layer restricted a tool. The message is the same whether the limit comes from the organization-wide tool policy, a role grant, or both. To find the source, compare the organization-wide policy with the member’s role grants.

------------------------------------------------------------------------

## Model access

Custom roles also control which Claude models a role can use and the maximum effort level members can select on each one. You set these on the **Models** tab of the role editor, alongside the role's default model and default effort level.

The organization-level model setting is the ceiling. A role can't grant a model that's disabled at the organization level. Across a member's roles, model access is additive and effort limits take the highest cap any role allows. Haiku models are always available and can't be disabled. If you turn on the **[model router (beta)](https://support.claude.com/en/articles/18415222)**, it overrides model access and effort limits for Haiku 5.5, Sonnet 5.5, and Opus 5.5 in the unified Claude experience for members who have Auto.

For setup steps and what members see, see **[Manage model access for your organization](https://support.claude.com/en/articles/15694740)**. For default model behavior, see **[Set a default model for your organization](https://support.claude.com/en/articles/15330088)**.

------------------------------------------------------------------------

## What members see when capability access is restricted

When a capability is restricted, here’s what members see. For connector and tool restrictions, see **[Connector permissions](#h_979e558d00)** above.

[TABLE]
