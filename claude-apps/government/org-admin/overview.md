---
title: "Organization administration"
source_url: https://claude.com/docs/government/org-admin/overview
description: "Manage the people, seats, and settings for a single organization within your agency: users, roles, seat tiers, usage, billing, and Config."
updated: 2026-11-16
---

# Organization administration

> **Who this portal is for:** Organization owners. If you manage multiple organizations across your agency, see the [Tenant administration](../tenant-admin/overview.md) guide instead.

The organization admin portal is where you manage the people, seats, and settings for a single organization in Claude for Government.

*[Video: Video walkthrough: Organization owners: users, seat tiers, and Readiness]*

Video: Organization owners: users, seat tiers, and Readiness (1 min 48 s). Narrated with an AI-generated voice, with on-screen captions.

[Transcript](../video-walkthroughs.md#users-seat-tiers-and-readiness-for-organization-owners)

## Key concepts

In an organization, a member's [role](users.md#understanding-roles) decides what they can manage, and their [seat tier](seat-tiers.md) decides which models they can use and how much. For how organizations fit into your agency's tenant, see [How your deployment is organized](../overview.md#how-your-deployment-is-organized).

## Who can access it

You can reach the organization admin portal if your role in the organization is **Owner** or **Primary Owner**. Users who hold the standard **User** role are redirected to their personal account page instead.

> **For tenant administrators:** You can also open this portal for any organization in your tenant. When the tenant has more than one organization, an organization switcher appears at the top of the admin view so you can choose which one you're managing. All the changes you make while acting as an organization apply to that organization, and the audit trail records your own identity as the actor.

## Getting around

You can reach the [user view](../account/overview.md) from the **Switch to user view** link in the page footer. If you are also a tenant administrator, the footer additionally offers **Switch to tenant view**.

## Pages in this portal

* **[Setup wizard](setup-wizard.md)**: finish setting up a new organization
* **[Users](users.md)**: find users, change their role or seat tier, and check their usage
* **[Seats](seats.md)**: see how many seats of each tier your organization has and how many are currently in use
* **[Tiers](seat-tiers.md)**: review the Anthropic-managed seat tiers and create your own tiers with custom model access and spend limits
* **[Group mappings](provisioning.md)**: map directory groups to seat tiers and roles so that users added through your directory land in the right place automatically
* **[Analytics](analytics.md)**: review requests, tokens, and top users over time across your organization
* **[Billing](billing.md)**: see the billing account that funds your organization and any spend caps
* **[Readiness](readiness.md)**: see what is blocking users from using Claude and where each item is resolved
* **[Config](configuration.md)**: adjust product settings, such as which products members get, for everyone in your organization
* **[Admin API keys](admin-api-keys.md)**: create and manage the read-only keys your tools use with the [Compliance API](compliance-api.md) and the [Analytics API](analytics-api.md)

The **Billing** and **Group mappings** tabs appear in the navigation only when they apply to your organization, and each of those pages says when.

> [!NOTE]
> Single sign-on and the SCIM provisioning connection are configured at the tenant level, so they are managed on the [tenant portal's Identity and access page](../tenant-admin/identity-and-access.md) rather than here. The routing rules that place people in your organization are managed there too, by tenant administrators.

## How changes take effect

Most changes you make in this portal take effect immediately. Changing a user's seat tier, updating a spend limit, or resetting a user's rate limits applies to their very next request. For when settings on the **Config** page reach your users' Claude applications, see [When changes take effect](../config/overview.md#when-changes-take-effect).
