---
title: "Claude Enterprise Owner Guide"
source_url: https://academy.claude.com/tutorials/claude-enterprise-administrator-guide
description: "This guide shows Owners and administrators how to set up and launch Claude Enterprise in five steps."
---

# Claude Enterprise Owner Guide

*Last updated: December 2026*

## How to use this guide

This guide explains how to set up [Claude Enterprise](../../help/plans-team/what-is-the-enterprise-plan.md) and launch it to your teams in five steps. You'll make most changes as an Owner in [Organization settings](https://claude.ai/admin-settings). You can open those settings by clicking your initials at the lower left of claude.ai. Use the [search box](../../help/team-admin/find-way-around-organization-settings.md) in Organization settings if you can't find a setting.

**Set things up with your account advisor (beta)**: [Your account advisor](https://claude.ai/admin-settings/account-advisor?source=academy) is the AI assistant in Organization settings. Links marked "Set this up in your settings" or "Check this in your settings" open the advisor on that task. The advisor isn't available to some organizations, including those that use the HIPAA configuration. You can follow the written steps and help center links if you don't have the advisor.

**Find more admin resources**: The [admins page](https://academy.claude.com/collections/admins) on Claude Academy has more courses and guides for your rollout.

**Work through this guide with Claude**: Upload this guide to Claude and ask questions like "What do I need from my security team first?" as you go.

## Your setup checklist

Set up these ten things in order after you finish [Step 1](#step-1-gather-your-launch-team). The parentheses show where to start in Organization settings.

1. [Add a second Owner](#add-a-second-owner) so access doesn't depend on one person (Members).
2. [Verify your domain](#verify-your-domain) to prove your company owns it (Organization and access).
3. [Set up single sign-on](#set-up-single-sign-on-sso) so members use work accounts (Organization and access).
4. [Choose how members are added](#choose-how-members-are-added) to control who joins (Organization and access).
5. [Decide data and security settings](#decide-data-and-security-settings) to match company policy (Data and privacy).
6. [Set up roles and groups](#set-up-roles-and-groups) to control what each team can use (Groups).
7. [Choose features and models](#choose-features-and-models) that fit your teams' work (Capabilities).
8. [Set spend limits](#set-spend-limits) because usage is billed on top of seats (Usage).
9. [Set up connectors](#set-up-connectors) so Claude can reach your work apps (Connectors).
10. [Deploy the apps and open your network](#deploy-the-apps-and-open-your-network) with IT so Claude loads for everyone.

## How Claude Enterprise works

Your organization is the Claude account that holds your company's members and data. Sign-in settings like [SSO](#set-up-single-sign-on-sso), [SCIM](#choose-how-members-are-added), and domain verification sit in a [parent organization](../../help/identity-sso/before-enabling-sso-and-provisioning.md) one level above your child organization. The parent is created automatically and lets multiple child organizations share one connection to your identity provider (IdP). Your IdP is the system your company uses for employee sign-in.

*[Interactive exercise: The parent organization and the organizations under it]*

Every member needs a paid license called a [seat](../../help/team-admin/purchase-manage-seats-enterprise-plans.md). An Enterprise seat includes Claude for everyday work and Claude Code for writing software. [Unified Claude](../../help/team-admin/set-up-manage-unified-experience.md) lets members ask questions and hand off multi-step tasks in the same conversation. Some plans have [other seat types](../../help/team-admin/purchase-manage-seats-enterprise-plans.md) that may not include every product.

Every member also has one of five [roles](../../help/team-admin/roles-and-permissions.md) that control what they can do:

- The **Primary Owner** is the one account that has every permission.
- **Owners** manage members, roles, sign-in, billing, and features.
- **Admins** assign seats and can invite or remove anyone who isn't an Owner or Admin. They can view all analytics except spend.
- Users get every feature that's on for the organization but can't change Organization settings.
- Members set to **Custom** get access only through [custom roles](../../help/team-admin/manage-custom-roles-on-enterprise-plans.md). A custom role is a set of permissions that you create and assign to a group of members.

## Step 1: Gather your launch team

[Sign in](../../help/account/log-in-to-your-claude-account.md) at claude.ai with the email address Anthropic invited. If the invitation went to someone else, ask that person to make you an Owner. Plan on [one organization](https://academy.claude.com/courses/deploying-claude-enterprise-with-confidence/one-organization-or-many) unless part of your company must keep its contract, sign-in, or data separate. Splitting or combining organizations later means rebuilding them.

> Read [Setup for regulated companies](#setup-for-regulated-companies) now if your company will use Claude with protected health information or needs its own encryption keys. Turning on HIPAA or adding a key limits some features and can't be undone.

### Send your requests

Send these requests first because later steps depend on the answers. You can use the [rollout order chart](#rollout-order-chart) to see what to work on while you wait.

| Who | What to ask for |
| --- | --- |
| Security and legal | A [security review](#for-your-security-reviewers) and a decision on how long to keep data. Your CTO or a senior engineer can run the review if you have no security team. |
| IT | Help with your domain, sign-in, network access, and the desktop app |
| An executive sponsor | One goal for the rollout and a starting monthly budget |
| The administrator of each work app | Approval to connect Claude to apps like Microsoft 365 or Slack |

### Plan your launch

- **First group**: Choose the people who will get Claude at launch. A company with about 100 members or fewer can bring everyone on together. We suggest that larger companies start with 50 to 100 people from several departments. Include some skeptics so the feedback reflects the wider company.
- **Champions**: These people try Claude early and [help their teammates get started](scaling-workflows-cowork-organization.md). Name two per department and ask their managers to set aside time each week for that work.
- **Test member**: Pick one person in your first group to try your setup before launch. Choose someone who isn't an Owner or Admin so you see what a typical member will get.
- **First tasks**: Ask each team leader for two or three low-risk weekly tasks where a person reviews the result. Write down how long each task takes today so you can measure the time saved later.
- **Usage guidelines**: Work with legal and HR on guidelines that tell members what Claude is for and what information to keep out of it. The guidelines should also say [what member data your company can access](#for-your-security-reviewers).

**Done when**: You've sent your requests and chosen your first group and its tasks.

## Step 2: Set up sign-in

Work through this step with the people in IT who manage your DNS and your IdP. Companies enrolled in [Centralized Management](../../help/team-admin/get-started-with-centralized-management.md) control sign-in, groups, and the Compliance API at admin.claude.com instead of in Organization settings. You need a role in the parent organization to use that site.

### Add a second Owner

Add a second Owner before you change sign-in so access to settings doesn't depend on one person. You can [invite someone you trust](../../help/team-admin/manage-members-team-enterprise-plans.md) as an Owner in Organization settings > Members. Confirm on the same page that the right person is your [Primary Owner](../../help/team-admin/roles-and-permissions.md) because only that account can turn on settings like the [Compliance API](#decide-data-and-security-settings).

**Set this up in your settings**: [Add a second Owner](https://claude.ai/admin-settings/account-advisor?subject=topic.add_a_second_owner&else=admin-settings.members&source=academy).

### Verify your domain

You need a verified email domain before you can set up single sign-on. Verifying a domain doesn't change anyone's access. Skip the steps below if another Claude organization at your company already verified the domain. In that case you'll need help from Anthropic and that organization's Owner to [link your organization to the same parent](../../help/identity-sso/before-enabling-sso-and-provisioning.md).

**Set this up in your settings**: [Verify your email domains](https://claude.ai/admin-settings/account-advisor?subject=topic.verify_your_email_domains&else=admin-settings.organization&source=academy).

1. Open Organization settings > Organization and access. [Add each domain](../../help/identity-sso/set-up-single-sign-on-sso.md) your members use for email and click Verify.
2. Copy the verification value before you leave the screen. Claude shows the value only once.
3. Ask IT to add the value to your DNS. The domain can take up to 48 hours to show as verified.

### Set up single sign-on (SSO)

SSO lets members sign in to Claude through your IdP. Setting up SSO doesn't make SSO required. Leave the separate Require SSO for Claude setting off until [Step 5](#decide-whether-to-require-sso) because turning it on early can lock people out.

**Set this up in your settings**: [Set up single sign-on](https://claude.ai/admin-settings/account-advisor?subject=topic.set_up_single_sign_on&else=admin-settings.organization&source=academy).

1. Click Setup SSO in Organization settings > Organization and access. Keep the setup screen open so you can share its values with IT.
2. Ask IT to use those values to create the Claude application in [Okta](../../help/identity-sso/okta-sso-setup.md), [Microsoft Entra ID](../../help/identity-sso/microsoft-entra-id-sso-setup.md), [Google Workspace](../../help/identity-sso/google-workspace-sso-setup.md), or [another IdP](../../help/identity-sso/set-up-single-sign-on-sso.md). The Claude application is the entry in your IdP that controls who can sign in with SSO.
3. Have IT assign your test member and every Owner and Admin to the Claude application.
4. Return to the setup screen and finish the test sign-in.

### Choose how members are added

We suggest [SCIM directory sync](../../help/identity-sso/set-up-jit-or-scim-provisioning.md) because it updates your members and groups from your IdP automatically. Use just-in-time (JIT) provisioning if your IdP doesn't support SCIM. JIT adds people at their first SSO sign-in. The default method is Invite only and requires you to add each person yourself. You manage groups and remove members by hand unless you use SCIM.

> Turning on SCIM removes every member who isn't assigned to the Claude application or whose email isn't on a verified domain. Only the Primary Owner is exempt. Changing a member's email in your IdP later causes SCIM to remove that member and create a new one.

**Set this up in your settings**: [Check your seats](https://claude.ai/admin-settings/account-advisor?subject=topic.check_your_seats&else=admin-settings.organization&source=academy) and [check members before provisioning](https://claude.ai/admin-settings/account-advisor?subject=topic.check_members_before_provisioning&else=admin-settings.members&source=academy). You can then [set up SCIM directory sync](https://claude.ai/admin-settings/account-advisor?subject=topic.set_up_scim_directory_sync&else=admin-settings.organization&source=academy) if you chose SCIM.

1. Check Total seats in Organization settings > Organization and access. Current members and pending invitations each use a seat. Make sure enough seats are left for your first group and its managers.
2. Have IT assign every current member to the Claude application. Wait to assign the rest of your first group because SCIM adds everyone who is assigned and may email them.
3. If you chose SCIM, click Setup SCIM under User provisioning on the Organization and access page and finish the setup with IT. Sign-in can fail unless IT uses the same email attribute for SSO and SCIM.
4. Select your method for adding members under User provisioning and leave "Enable group mappings" off. Group mappings set each member's role from their IdP group and remove anyone who isn't in a mapped group.
5. Save your choice and read the sync preview if one appears. Cancel the sync if the preview shows changes you don't expect.

**Done when**: You've added a second Owner, passed the test sign-in, and chosen how members are added.

## Step 3: Decide who gets what

Make these choices before your first group arrives because a few are [hard to undo](#settings-that-are-hard-to-undo).

### Decide data and security settings

Work through these four decisions with security and legal. Write down who is responsible for each one so you know who agreed to what.

**Set this up in your settings**: [Prepare your security review](https://claude.ai/admin-settings/account-advisor?subject=topic.prepare_your_security_review&else=admin-settings.capabilities&source=academy) and [review your data settings](https://claude.ai/admin-settings/account-advisor?subject=topic.review_your_data_settings&else=admin-settings.data-privacy-controls&source=academy).

- **[Compliance API](../../help/team-security/access-the-compliance-api.md)**: This API lets your compliance tools read members' chats and a feed of their activity. The feed never includes activity from before the API was turned on. Turning on the API also means Anthropic [keeps transcripts of sessions that run on members' computers](../../api-guides/manage-claude/compliance-sessions.md). The Compliance API documentation explains [how long those transcripts are kept](../../api-guides/manage-claude/compliance-sessions.md#retention-and-deletion). The API turns on for every organization under the same parent. Get approval from legal before the Primary Owner turns on the API in Organization settings > API. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.decide_on_the_compliance_api&else=admin-settings.api-access&source=academy)
- **[Retention period](../../help/team-security/configure-custom-data-retention-controls.md)**: Chats, projects, and artifacts are kept indefinitely by default. Setting or shortening a retention period permanently deletes chats, [projects](../../help/features/what-are-projects.md), and [artifacts](../../help/team-features/artifacts-admin-team-enterprise-plans.md) that have been inactive for longer than the period you choose. Chats inside a project follow the project's retention period. [Exceptions](../../help/team-security/configure-custom-data-retention-controls.md) to deletion include artifacts published with a public link and content that Anthropic may keep for safety or legal reasons. Ask legal about your company's retention policy and any legal holds before you set a period in Organization settings > Data and privacy. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.decide_on_data_retention&else=admin-settings.data-privacy-controls&source=academy)
- **[Audit logs](../../help/team-security/access-audit-logs.md)**: These logs record actions in your organization without any chat content. An export can't go back more than 180 days. Choose an Owner to export the last 90 days each month from Organization settings > Data and privacy so you keep a longer record.
- **[External sharing](../../help/team-features/artifacts-admin-team-enterprise-plans.md)**: Artifacts are the documents, decks, and apps that Claude makes. Members can share artifacts outside your company if you turn on "External sharing" or "Email invitations outside your organization" in Organization settings > Artifacts. We suggest leaving both settings off while your first group is learning. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.decide_on_external_sharing&else=admin-settings.artifacts&source=academy)

### Set up roles and groups

[Role-based access control (RBAC)](../../help/team-admin/set-up-role-based-permissions-enterprise.md) lets you choose which features each group gets by giving the group a custom role. We suggest using RBAC because giving everyone higher-usage products like Claude Code at launch can lead to [unexpected spend](../../help/team-admin/claude-enterprise-consumption-guide.md). Start with four to six groups based on job functions like Engineering and Sales. Companies that give everyone every feature can leave members on the User role and create groups only for spend limits.

*[Interactive exercise: How custom roles, groups, and members fit together]*

> Keep Owners and Admins on their current roles because setting them to Custom removes their Owner or Admin access. A member set to Custom can't use Claude until one of their groups has a custom role.

**Set this up in your settings**: [Create your first groups](https://claude.ai/admin-settings/account-advisor?subject=topic.create_your_first_groups&else=admin-settings.groups&source=academy), [give each group a role](https://claude.ai/admin-settings/account-advisor?subject=topic.give_each_group_a_role&else=admin-settings.roles&source=academy), and [test a custom role](https://claude.ai/admin-settings/account-advisor?subject=topic.test_a_custom_role&else=admin-settings.members&source=academy).

1. [Create your groups](../../help/team-admin/manage-groups-group-spend-limits.md) in Organization settings > Groups or have IT sync new groups through SCIM. IT manages the members of a synced group in your IdP.
2. Invite your test member in Organization settings > Members if you use Invite only. Add your test member to one group after they sign in with SSO. Leave everyone else out of the groups for now.
3. Create a custom role for each group in Organization settings > Roles. Review every tab before you save because new roles start with All capabilities. Anyone who can manage Identity & Access can expand their own access. Give that permission only to trusted staff.
4. Assign each role to its group in Organization settings > Groups.
5. Set your test member to Custom in Organization settings > Members and select View effective role to confirm what they can use.

Custom roles work without [group mappings](../../help/identity-sso/set-up-jit-or-scim-provisioning.md). Turning on mappings later overrides each member's role (like User or Custom) and removes anyone who isn't in a mapped group. Don't turn on mappings until IT has put every member in an IdP group that you can map to their current role. Owners and Admins need a mapped group too.

### Choose features and models

- **[Unified Claude](../../help/team-admin/set-up-manage-unified-experience.md)**: This setting lets Claude take on multi-step tasks in any conversation. Look for "unified" in Organization settings > Capabilities. The setting is on by default for most organizations and for new custom roles. Members set to Custom also need the setting in their role. Read [what changes for saved memories and your reports](../../help/team-admin/set-up-manage-unified-experience.md) before you turn the setting on for existing members. We suggest using Unified Claude once security agrees. [Check this in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.check_chat_and_cowork_unified&else=admin-settings.capabilities&source=academy)
- **Other features**: Compare your settings with [Recommended feature settings](#recommended-feature-settings) because some defaults differ from what we suggest. The [security center](../../help/team-security/review-organization-security-posture.md) in Organization settings > Security posture checks more of your settings against Anthropic's recommendations. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.choose_which_features_are_on&else=admin-settings.capabilities&source=academy)
- **Models**: Claude comes in several models that differ in capability and price. Choose [which models members can use](../../help/team-admin/manage-model-access-organization.md) and the [default model](../../help/team-admin/set-default-model-organization.md) in Organization settings > Models. We suggest Anthropic's recommended default because it updates automatically when new models are released. Companies that review each model change should choose a specific model instead and opt out of each update the Models page announces. By default Claude remembers a member's choice if they switch models. You can turn on [Efficient mode](../../help/team-admin/set-up-manage-unified-experience.md) on the same page to keep Unified Claude on the lower-priced Sonnet and Haiku models. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.set_a_default_model&else=admin-settings.models&source=academy)

### Set spend limits

[Anthropic bills usage on top of seats](../../help/plans-team/how-am-i-billed-for-my-enterprise-plan.md). Nothing caps that spending until you set a limit or run out of prepaid credits on a self-serve plan. Spending can go slightly over a limit before usage pauses. Limits on older seat-based plans cover only the usage beyond what a seat includes.

Set your monthly limits in Organization settings > Usage and decide who approves requests for a higher limit. We suggest [starting low](../../help/team-admin/claude-enterprise-consumption-guide.md) and raising limits once you see what members spend. Claude Code [averages $150 to $250 per developer per month](../../claude-code/costs.md) as of December 2026.

*[Interactive exercise: How the three spend limits relate]*

- **Default limit**: The default covers members who don't have their own limit or a group limit. Set an amount for any seat type that shows "Unlimited" or "Not set." [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.set_a_default_spend_limit&else=admin-settings.usage&source=academy)
- **[Group limit](../../help/team-admin/manage-groups-group-spend-limits.md)**: Set a limit for each group on the By group/tier tab. Enter the amount each member can spend in the field called "Individual limit" or "Member monthly limit." Clear any suggested [pooled budget](../../help/team-admin/manage-pooled-group-budgets-enterprise.md) unless you also want one shared limit for the whole group. We suggest choosing Highest limit under Spending defaults so a member of several groups gets the largest amount. Keep your default limit at or below your lowest group limit because [a higher default can override a group's limit](../../help/team-admin/claude-enterprise-consumption-guide.md). [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.set_group_spend_limits&else=admin-settings.usage&source=academy)
- **Organization limit**: This optional limit blocks every member once your organization reaches it. Set the amount well above what you expect to spend.

**Done when**: You've recorded your data decisions and confirmed that your test member has the right features and spend limit.

## Step 4: Connect your tools

You'll need help from IT and your champions for this step.

> Organizations that use the HIPAA configuration need to keep protected health information out of [connectors](#set-up-connectors), [plugins](#add-skills-and-plugins), and desktop extensions. The same rule applies to skill names and any actions that [skills](#add-skills-and-plugins) take. [Your business associate agreement doesn't cover those features](../../help/team-security/unified-claude-coverage-hipaa-customers.md).

### Set up connectors

Connectors are one of the most important parts of your rollout. A connector lets Claude search or act in another app with each member's own permissions. A member can ask Claude to prepare for a meeting from their email and documents without pasting anything in. Set up connectors before launch because they [help drive early adoption](https://academy.claude.com/courses/deploying-claude-enterprise-with-confidence/connectors).

**Use auto-connect wherever you can**: [Auto-connect](../../help/connectors/auto-connect-organization-apps-claude.md) (also called enterprise-managed auth) lets you authorize a connector once so members are already connected the first time they need it. More than 30 apps like Slack and Notion support auto-connect as of December 2026. Members connect Microsoft 365 and Google Workspace themselves. Auto-connect has two sign-in methods:

- **IdP-managed**: Your IdP signs members in to the app. This method needs SSO through a supported IdP like Okta. Some apps support only this method.
- **Claude-issued**: Claude signs members in by matching their email address and needs no IdP setup. Check with security first because this method doesn't enforce SSO or multi-factor authentication. Remove departing members from both Claude and the app.

Start with the apps your first group uses every day. A new connector appears right away for every member unless their custom roles block it. Anthropic doesn't verify [custom connectors](../../help/connectors/get-started-custom-connectors-remote-mcp.md). Add one only if you trust it. A custom connector with a shared credential uses that credential's access instead of each member's own permissions.

**Set this up in your settings**: [Set up a connector](https://claude.ai/admin-settings/account-advisor?subject=topic.set_up_a_connector&else=admin-settings.connectors&source=academy) and [turn on auto-connect](https://claude.ai/admin-settings/account-advisor?subject=topic.auto_connect_for_your_teams&else=admin-settings.connectors&source=academy).

1. Check which connectors are already on in Organization settings > Connectors and [add any others you need](../../help/connectors/connectors-extend-claude-capabilities.md).
2. Ask each app's administrator to review and approve the [Microsoft 365](../../help/connectors/set-up-the-microsoft-365-connector.md), [Google](../../help/connectors/use-google-workspace-connectors.md), or [Slack](../../claude-apps/connectors/slack.md) connector. Read about [Claude Tag](#features-to-add-later) before you request the Slack connector because the two features use the same Slack app. Tools that send email or edit files can be on by default. Check each connector's tools as soon as the connector is approved.
3. Select each connector on the Connectors page and open the Tools tab shown below. Connect your own account to the app if no tools are listed. We suggest setting the Write/delete tools to Blocked at first so Claude can look things up without changing anything. Check the tab regularly and block any Write/delete tools the connector adds later.
4. Open the Configuration tab of each supported connector and click Set up next to Auto-connect. Finish the setup with the app's administrator and choose which roles get the connector.
5. Have your test member open Plugins or Customize in their sidebar and connect any remaining apps. Then have them ask Claude to find a document.
6. Turn on [Let members request connectors](../../help/connectors/connectors-extend-claude-capabilities.md) on the Connectors page so you learn which apps to add next.

*[Interactive exercise: A connector's Tools tab (illustration)]*

Members can always choose a stricter setting for a tool than the one you set. Your settings on the Tools tab don't apply to:

- Connectors (MCP servers) that members run on their own computers or add directly to Claude Code
- Desktop extensions
- The separate Microsoft 365 connector that IT can turn on in the desktop app
- The Claude API

### Add skills and plugins

Give champions and managers early access so they can help prepare the four items below. Have IT assign those people to the Claude application in your IdP. You also need to invite them if you use Invite only. Add each person to a group after they sign in with SSO. Keep any Owners and Admins on their current roles. Find the other people whose group has a custom role and set them to Custom in Organization settings > Members. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.add_people_for_launch&else=admin-settings.members&source=academy)

- **[Skills](../../help/team-features/provision-manage-skills-organization.md)**: A skill is a set of instructions and files that teaches Claude a task your team repeats. Turn on plugins and skills in Organization settings > Library > Policy. Library is called "Plugins" or "Plugins & skills" in some organizations. Set Publishing to "Requires review" on the Policy page so you approve what members publish. Any skill you add is on for everyone by default. Have champions write and test two or three skills before you add them. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.set_up_skills_and_plugins&else=admin-settings.skills&source=academy)
- **[Plugins](../../help/team-admin/manage-plugins-for-your-organization.md)**: A plugin bundles skills and connectors into one package. Review each plugin first because plugins can run commands on members' computers. You can then give the plugin to the groups that need it in Organization settings > Library > Plugins. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.give_each_group_its_plugins&else=admin-settings.plugins&source=academy)
- **[Organization instructions](../../help/team-admin/set-organization-instructions.md)**: Claude follows these instructions in chats and in Claude Code so members don't have to repeat the same context. Describe your company and its usage guidelines in Organization settings > Organization and access. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.write_organization_instructions&else=admin-settings.organization&source=academy)
- **[Projects](../../help/features/what-are-projects.md)**: A project is a workspace that holds related chats and files. Ask each team leader to share one that contains the team's reference files. Have team leaders choose a classic project if you've turned on the [new version of projects](../../help/team-features/turn-on-new-projects-team-enterprise.md) (beta). Projects on the new version can't be shared.

### Deploy the apps and open your network

Ask IT to allow the [required hosts](../../claude-code/desktop.md#network-access-requirements) on your network so members don't see a blank page. IT should also allow [the hosts for Claude Code](../../claude-code/network-config.md#network-access-requirements) and sign-in emails from @mail.anthropic.com. Members can use claude.ai with nothing installed but need the desktop app to work with files on their computer.

Desktop extensions are add-ons that give the desktop app access to a member's computer. Members can install any extension until you turn on the [allowlist](../../claude-apps/connectors/custom/desktop-extensions-admin.md#limit-which-extensions-members-can-install) in Organization settings > Connectors. Turning on the allowlist disables any extension that isn't on your list or was installed from a file. Add your approved extensions and turn on the allowlist before IT deploys the desktop app for [Windows](../../help/desktop/deploy-claude-desktop-for-windows.md) or [macOS](../../help/desktop/deploy-claude-desktop-for-macos.md). IT can also [stop the app from signing in to other organizations](../../help/desktop/enterprise-configuration-claude-desktop.md).

**Set this up in your settings**: [Choose allowed desktop extensions](https://claude.ai/admin-settings/account-advisor?subject=topic.choose_allowed_desktop_extensions&else=admin-settings.connectors&source=academy).

### Prepare Claude Code for developers

This section applies if your developers will use Claude Code. Go through the [deployment wizard](https://academy.claude.com/products/code/setup/wizard) with your engineering lead and make these decisions before anyone [installs Claude Code](../../claude-code/setup.md):

- **[Managed settings](../../claude-code/admin-setup.md)**: These are company rules that control things like how developers sign in and which commands Claude can run. Sessions that use an API key are blocked once you [lock sign-in](../../claude-code/authentication.md#restrict-login-to-your-organization). Ask your engineering lead whether any pipelines use a key before you add that rule. You enter the rules in Organization settings > Claude Code > Managed settings. Have IT deploy the same settings to company devices because a developer on an unmanaged device [can get around those rules](../../claude-code/server-managed-settings.md#security-considerations).
- **[Cloud sessions](../../claude-code/claude-code-on-the-web.md)**: These sessions run Claude Code in Anthropic's cloud instead of on a developer's computer. The Compliance API doesn't capture most of them. We suggest turning off cloud sessions in Organization settings > Claude Code until security has reviewed them.
- **[Dynamic workflows](../../help/claude-code/claude-code-faq.md)**: These workflows are on by default and let Claude Code work on one large task for hours. One run can cost more than a typical session. We suggest using Organization settings > Roles to allow workflows only for groups with a higher spend limit. That restriction applies only to members set to Custom. You can turn workflows off for everyone in Organization settings > Claude Code.

**Done when**: You've added your first skills and seen Claude find a document through a connector.

## Step 5: Test and launch

Start this step once your test member and champions have tried the setup.

### Run a readiness check

Go through this list with your sponsor to catch gaps before members do. Delay the launch until the first four items are done.

1. Security has signed off or agreed that a small group can start during the review. [Regulated companies](#setup-for-regulated-companies) should wait for sign-off.
2. The Compliance API and [Require SSO for Claude](#decide-whether-to-require-sso) are on if your company needs them at launch. Read [who gets locked out](#decide-whether-to-require-sso) before you require SSO.
3. You have enough seats and have given each group its role and spend limit.
4. Your test member has signed in and finished a real task with a connector.
5. You've opened a help channel where members can ask questions.
6. You've listed your help desk as the [internal help contact](../../help/team-admin/set-internal-help-contact-organization.md) for members. You've also selected your help desk's group under [Message the Anthropic team](../../help/team-admin/designate-support-contacts-human-support.md) so that group can reach a person at Anthropic Support. Both settings are in Organization settings > Organization and access.

### Announce and launch

Pick a launch day early in the week so help is available in the days that follow.

1. Tell managers first so they can try Claude before their teams do.
2. Have your sponsor announce why your company chose Claude and how to sign in. The announcement should link to your usage guidelines.
3. Ask IT to assign your first group to the Claude application in your IdP early on launch day. SCIM adds those people automatically and JIT adds them at their first sign-in. The Invite only method requires you to add them yourself in Organization settings > Members.
4. Check that each new member is in a group in Organization settings > Groups. Keep any Owners and Admins on their current roles. Find the other new members whose group has a custom role and set them to Custom in Organization settings > Members. Those members can use every enabled feature until you make that change. Repeat this check as more people join. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.add_people_for_launch&else=admin-settings.members&source=academy)
5. Confirm that one new member can sign in before you tell everyone that Claude is ready.

### Decide whether to require SSO

Members can sign in by email until an Owner turns on [Require SSO for Claude](../../help/identity-sso/before-enabling-sso-and-provisioning.md). We suggest leaving that setting off until IT has assigned everyone to the Claude application. You can turn the setting on sooner if your company's policy requires SSO.

> Requiring SSO locks out anyone on your domains who isn't assigned to the Claude application. The lockout includes personal and Team plan accounts on those domains. An expired IdP certificate or client secret locks out everyone while SSO is required. Work with IT to renew yours early and [update it in Claude](../../help/identity-sso/set-up-single-sign-on-sso.md).

**Set this up in your settings**: [Decide whether to require SSO](https://claude.ai/admin-settings/account-advisor?subject=topic.decide_whether_to_require_sso&else=admin-settings.organization&source=academy).

When you're ready to require SSO:

1. Confirm that every Owner has signed in with SSO.
2. Ask anyone who won't be assigned to the Claude application to [export their chats](../../help/account/export-your-claude-data.md).
3. Turn on Require SSO for Claude in Organization settings > Organization and access.

### Train your teams

Build your training around [AI fluency](https://academy.claude.com/courses/ai-fluency-framework-foundations) so members learn which work to hand Claude and how to describe that work clearly. Members also need practice checking the result and taking responsibility for it.

1. Announce each session well ahead so people can make time for it.
2. Ask your sponsor to open the first session so people know that leaders support the rollout.
3. Have each person connect their apps and give Claude one of the team's first tasks so their a-ha moment comes from their own work. End the session by having everyone check the result against a source they trust.
4. Have champions run a follow-up session for each department with examples from its work.
5. Send attendees a recording of each session along with [Claude 101](https://academy.claude.com/courses/claude-101) or [Claude Code 101](https://academy.claude.com/courses/claude-code-101). Claude Academy lists [upcoming online sessions](https://academy.claude.com/webinars) for anyone who wants more.

### Measure your rollout with Analytics

[Analytics](../../help/team-analytics/view-usage-analytics-team-enterprise.md) shows who is using Claude and what that usage costs. Smart reports and surveys show what members are getting done. Use all three to find teams that need help and to show your sponsor the results.

> Don't use this data to judge anyone's performance or make employment decisions. Smart reports and surveys aren't available with the HIPAA configuration. Smart reports are also unavailable if you use your own encryption keys or a hybrid deployment that runs Claude on your own cloud provider.

### Find the right report

[Open Analytics](https://claude.ai/analytics/overview) from the menu under your initials to see these reports:

| Report | What it shows |
| --- | --- |
| Overview > Who's using Claude? | Active members and assigned seats with a view by group |
| Overview > How are they using Claude? | Adoption level and which skills and connectors get used. "Top skills" and "Top connectors" don't count Unified Claude activity as of December 2026. |
| Overview > What are the results? | Estimated time saved and counts of work like conversations and pull requests |
| Overview > How much is Claude costing? | Total spend and spend by model |
| Claude Chat | Use of chats, projects, and artifacts |
| Unified Claude (look for "unified" under Apps) | Daily active users. Members who have Unified Claude are counted here instead of under Claude Chat. |
| [Claude Code](../../help/claude-code/usage-analytics.md) | Developer adoption and estimated productivity gains. Pull request numbers are in beta and aren't available with zero data retention, your own encryption keys, or the HIPAA configuration. Some HIPAA configurations also turn off Claude Code usage analytics. |
| [Analytics Chat](../../help/team-analytics/analytics-chat-ask-claude-usage.md) | Answers to requests like "Show me spend by group" |

### Run a smart report

Claude builds a [smart report](../../help/team-analytics/get-started-with-smart-reports.md) by reading a sample of a team's conversations from the last 28 days or less. The report shows what the team uses Claude for and what that work costs at list price. You'll also see where members get stuck and which repeated tasks could become skills. Your organization can run up to 10 reports a month at no charge.

1. Check with legal and HR first because report viewers can read summaries of individual conversations. Reports show "User" instead of a member's name unless an Owner turns on "Allow attribution to individual org members." Even with that setting off, a name can still appear in a report.
2. Turn on Smart reports in Organization settings > Capabilities. The setting is off by default.
3. Click New report in [Analytics > Smart reports](https://claude.ai/analytics/insights) and choose one team so the findings are specific to its work. A report usually takes a few hours.
4. Share the report with the team leader and pick one recommendation to act on. You can also [let team leaders run their own reports](../../help/team-analytics/let-team-members-run-smart-reports.md) if those leaders are set to Custom.

### Survey your members

A [survey](../../help/team-admin/create-surveys-for-your-organization.md) appears once for each member as a small card in Claude and takes about 90 seconds to answer. We suggest running your first survey a month after launch so members have real examples to share. Don't promise anonymity because exports include each member's email address.

1. Click New survey in [Analytics > Surveys](https://claude.ai/analytics/surveys). Choose the dates and groups along with where the survey appears.
2. Keep the four default questions or write your own. The defaults cover topics like a member's most valuable task and whether Claude saved them time.
3. Schedule the survey and return to the same page to export the responses.

### Record your results

Agree with your sponsor on a goal you can check. One example is having every group use Claude weekly within eight weeks. Record these measures in a spreadsheet from week one:

| Measure | What to record | Where to get it | How often |
| --- | --- | --- | --- |
| Adoption | Weekly active members divided by assigned seats | Analytics > Overview | Weekly |
| Spend | This month's spend against your budget | Analytics > Overview | Weekly |
| Depth of use | Total messages in the "See all members" table divided by active members | Analytics > Overview | Monthly |
| Time saved | Minutes saved on each task from [Step 1](#step-1-gather-your-launch-team) multiplied by how often the team does that task | Team leaders | Monthly |
| Wins and blockers | One result worth sharing and the top problem for each team | Smart reports and surveys | Monthly |

Send your sponsor a monthly summary of what changed and what you'll do next. Talk to the team leader if a group is slow to start because [the fix is usually training](https://academy.claude.com/courses/deploying-claude-enterprise-with-confidence/adoption-signals).

Click Export spend report in Analytics > Overview each month because the export goes back only 90 days. The Primary Owner can turn on the [Analytics API](../../api-guides/manage-claude/analytics-api.md) in Organization settings > API if you want usage data in your own dashboards.

**Done when**: Most of your first group has finished one task and checked the result.

## Build the habit

Keep supporting your first group while you prepare the next one. You can see who is using Claude by opening [Analytics](../../help/team-analytics/view-usage-analytics-team-enterprise.md) from the menu under your initials.

- **Reach people who haven't started**: Open the Analytics Chat tab in Analytics and ask which seats haven't been used in 30 days. Each answer lists up to 20 people. Ask their managers to help them try one task. [Open Analytics](https://claude.ai/analytics/overview)
- **Keep Claude visible**: Share short tips and recognize your champions in channels people already read. Include colleagues' results so members have something new to try. Ask your learning team to add Claude to new-hire onboarding and your learning management system.
- **Measure results**: Review usage and spend in Analytics each week during the rollout to see which teams need help. Don't use [those numbers](https://academy.claude.com/courses/deploying-claude-enterprise-with-confidence/adoption-signals) to judge anyone's performance. Have the team leaders time their first tasks each month so you can show your sponsor the time saved. [Open Analytics](https://claude.ai/analytics/overview)
- **Build team routines**: Help your most active teams add Claude to an existing routine such as a weekly pipeline review. [Open Analytics](https://claude.ai/analytics/overview)
- **Share what works**: Ask champions to turn successful tasks into skills that the whole team can install as a plugin. Set this up in your settings: [decide who can publish skills](https://claude.ai/admin-settings/account-advisor?subject=topic.decide_who_can_publish_skills&else=admin-settings.skills&source=academy) and [bundle skills into a plugin](https://claude.ai/admin-settings/account-advisor?subject=topic.bundle_skills_into_a_plugin&else=admin-settings.plugins&source=academy).
- **Add the next group**: You're ready to expand once your first teams use Claude every week. Check your seats and give the next group a role and a spend limit before you repeat [Step 5](#step-5-test-and-launch). Don't set Owners or Admins to Custom. [Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.add_your_next_group&else=admin-settings.groups&source=academy)

Your launch team can step back once champions handle most questions. Check your settings against the [Claude changelog](https://claude.com/changelog) each quarter because defaults can change. You can [add more features](#features-to-add-later) whenever a team has a task that needs them.

## Get help

Send how-to questions to your champions and access problems to your help desk.

- **A feature is missing**: Check that the feature is on in Organization settings > Capabilities or on its own settings page. Members set to Custom also need the feature in their role. Select View effective role in Organization settings > Members to see what their roles allow. Check this in your settings: [troubleshoot a missing feature](https://claude.ai/admin-settings/account-advisor?subject=topic.troubleshoot_a_missing_feature&else=admin-settings.capabilities&source=academy) or [check member access](https://claude.ai/admin-settings/account-advisor?subject=topic.check_member_access&else=admin-settings.members&source=academy).
- **A member reached a spend limit**: Open Organization settings > Usage and look under "Blocked by a spend limit" to see who is affected. [Check this in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.check_who_spend_limits_block&else=admin-settings.usage&source=academy)
- **You need help from Anthropic**: Click your initials and select Help > Get help to reach [Support](../../help/account/get-support.md). If you can't sign in, open the messenger on any help center page and select "I can't login."

## Appendix

### Recommended feature settings

An Owner can change each of these settings in Organization settings > Capabilities. Decide on [Unified Claude](#choose-features-and-models) first because turning on "Cloud code execution and file creation" can also turn on Unified Claude.

| Feature | Default | What we suggest |
| --- | --- | --- |
| [Cloud code execution and file creation](../../help/features/create-and-edit-files-with-claude.md) is required for skills, Unified Claude, and creating artifacts in chat. | On for new organizations | On<br>[Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.review_code_execution_settings&else=admin-settings.capabilities&source=academy) |
| [Web search](../../help/features/enable-and-use-web-search.md) lets Claude look things up online and is required for [Research](../../help/features/use-research-on-claude.md). | On in most new organizations | On<br>[Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.decide_on_web_search&else=admin-settings.capabilities&source=academy) |
| [Memory](../../help/conversations/chat-search-and-memory.md) lets Claude use details from earlier conversations. | On in most new organizations | On<br>[Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.decide_on_memory&else=admin-settings.capabilities&source=academy) |
| [Allow network egress](../../help/features/create-and-edit-files-with-claude.md) gives network access to the code Claude runs. | Off for new organizations | Off<br>[Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.review_code_execution_settings&else=admin-settings.capabilities&source=academy) |
| [Allow "Skip all approvals" mode](../../help/team-admin/set-up-manage-unified-experience.md) lets members have Claude act without asking first. | Check your setting | Off<br>[Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.decide_on_skipping_approvals&else=admin-settings.capabilities&source=academy) |
| [Allow Auto mode](../../help/team-admin/set-up-manage-unified-experience.md) (also called "Automatically approve") lets members have Claude work without asking about each step. [Automated safety checks](../../claude-apps/cowork/safety.md) run before most actions. | On in most organizations | Decide with security |
| [Claude in Chrome](../../help/chrome/claude-in-chrome-admin-controls.md) and the [built-in browser](../../help/cowork/set-up-browser-cowork-team-enterprise.md) let Claude act on websites. | On unless you use HIPAA | Decide with security<br>[Set this up in your settings](https://claude.ai/admin-settings/account-advisor?subject=topic.decide_on_claude_in_chrome&else=admin-settings.browser-extension&source=academy) |
| [Computer access](../../help/team-admin/set-up-manage-unified-experience.md) lets Claude use a member's linked computer for scheduled tasks and for tasks on web or mobile. | Check your setting | Off until security reviews it |
| [Scheduled tasks](../../help/cowork/schedule-recurring-tasks-claude-cowork.md) let Claude run work in the cloud at set times. | Check your setting | Off unless a first task needs them |

**Why we suggest keeping network egress off**: A prompt injection attack hides malicious instructions in content that Claude reads. That kind of attack could trick Claude into sending your data to an outside server while network egress is on. Turning off network egress doesn't limit features like the ones below. Work with security to [review them](../../help/cowork/use-claude-cowork-safely.md) for prompt injection risk:

- Web search and web fetch
- Connectors and desktop extensions
- Artifacts
- Claude in Chrome and the built-in browser

We also suggest turning on [Restrict organization creation](../../help/identity-sso/before-enabling-sso-and-provisioning.md) in Organization settings > Organization and access. The setting stops people from creating new personal accounts or organizations on your verified domains.

### Settings that are hard to undo

Review this table with your sponsor and name who makes each decision.

| Setting or decision | Why it's hard to undo |
| --- | --- |
| [HIPAA or your own encryption keys](#setup-for-regulated-companies) | Both limit some features and can't be reversed. |
| [Turning on SCIM or group mappings](#choose-how-members-are-added) | SCIM removes members who aren't assigned to the Claude application or aren't on a verified domain. Group mappings remove members who aren't in a mapped group. |
| [Setting or shortening retention](#decide-data-and-security-settings) | Claude permanently deletes most content that has been inactive for longer than your retention period. |
| [Compliance API start date](#decide-data-and-security-settings) | The activity feed never includes earlier activity. |
| [Requiring SSO](#decide-whether-to-require-sso) | People who aren't assigned to the Claude application can't sign in while the setting is on. |
| [Turning off project sharing](../../help/team-admin/control-project-sharing-organization.md) | Organization-wide projects become private and stay private. |
| [Domain claim](#features-to-add-later) | You can't reverse a claim after you start it. |

### For your security reviewers

- **Documents**: Send your reviewers the [Trust Center](https://trust.anthropic.com) and its [security best practices](https://trust.anthropic.com/resources?s=3puokpm2aa1nn24nbcp0l&name=unified-claude-security-best-practices). Reviewers should also read the [Unified Claude article](../../help/team-admin/set-up-manage-unified-experience.md) and the [data processing addendum](../../help/privacy-legal/view-sign-data-processing-addendum-dpa.md).
- **Model training**: By default, Anthropic [doesn't train on what members share](../../help/privacy-center/data-used-for-training-commercial.md) in Claude conversations or Claude Code. Exceptions include feedback that members choose to send and the optional [Development Partner Program](../../help/api-console/about-the-development-partner-program.md).
- **Member data your company can access**: Your company can see each member's usage in Analytics and their actions in audit logs. Conversations are available through the Compliance API or a [data export](../../help/team-security/export-your-organization-data.md). You can run an export if you're the Primary Owner or have a custom role that can manage Privacy settings. Claude can also read a sample of conversations if an Owner turns on [smart reports](../../help/team-analytics/get-started-with-smart-reports.md). An Owner can separately turn on [Smart Reports MCP](../../help/team-analytics/get-started-with-smart-reports-mcp.md) (beta) so administrators can ask Claude about usage. The Owner can also allow questions about individual conversations. Don't use it to judge anyone's performance. It isn't available with the HIPAA configuration or your own encryption keys.
- **Monitoring**: Your endpoint detection tools can't observe tasks that run in Anthropic's cloud. Those tools need [an approved sensor](../../help/team-security/run-endpoint-detection-response-edr.md) (beta) to see inside the virtual machine that Claude uses on a member's computer. Your security team can use [OpenTelemetry](../../help/cowork/monitor-cowork-activity-opentelemetry.md) and the Compliance API to see what Claude did.

The table below shows where the Compliance API and your retention period apply. Some answers differ if you use the HIPAA configuration or zero data retention. The [Compliance API FAQ](../../api-guides/manage-claude/compliance-faq.md) and the [Unified Claude article](../../help/team-admin/set-up-manage-unified-experience.md) have the full details.

| Where Claude runs | Compliance API covers it | Your retention period applies |
| --- | --- | --- |
| Claude conversations and Unified Claude tasks | Yes | Yes |
| Claude Code sessions and Claude tasks stored on a member's computer | Only while the API is on | Yes for transcripts the API captures, no for copies on the computer |
| [Claude cloud tasks a member starts outside a conversation](../../help/team-admin/set-up-manage-unified-experience.md) | Yes | No |
| Scheduled tasks in the cloud (except Claude Code) | Yes for each run | Yes for most runs but not for the scheduled task itself |
| Claude Code cloud sessions | Not for most sessions | No |

### Setup for regulated companies

Decide on these controls with security before you start Step 3 or set a launch date. Use only test accounts and sample files until security signs off. The first three controls can restrict Unified Claude and other features that this guide suggests.

- **[HIPAA](../../help/team-security/hipaa-ready-enterprise-plans.md)**: Turning on HIPAA resets certain settings and can't be reversed from Organization settings. Members can permanently lose some cloud tasks and the inactive sessions on their computers. Ask members to [back up their work](../../help/team-security/unified-claude-coverage-hipaa-customers.md) before any HIPAA change. The chat-only HIPAA configuration doesn't cover Unified Claude, Claude Code, or tasks that run outside chat. Moving to a broader configuration can't be undone, and it ends zero data retention for Claude Code if you have it. No configuration covers every feature. Check [what yours covers](../../help/team-security/unified-claude-coverage-hipaa-customers.md) before anyone uses protected health information. Only the Primary Owner can accept the business associate agreement and turn on HIPAA in Organization settings > Data and privacy.
- **[Customer-managed encryption keys](../../api-guides/manage-claude/cmek.md)**: This option encrypts certain stored data with a key your company controls. You can't remove or replace the key once you add it. Anthropic can't recover the data if your company deletes the key. Ask your Anthropic account team or [Sales](https://claude.com/contact-sales) to turn on the option.
- **Zero data retention**: This option means Anthropic doesn't store Claude Code prompts or responses except where needed to comply with law or combat misuse. The option is available only on qualified accounts and doesn't cover conversations or tasks outside Claude Code. Unified Claude isn't available with zero data retention. Ask your Anthropic account team which models you can use because [some models](../../claude-code/zero-data-retention.md#model-availability-under-zdr) require data retention by default.
- **[IP allowlisting](../../help/team-security/restrict-access-claude-ip-allowlisting.md)**: An IP allowlist (beta) blocks access to your organization from outside your company's IP ranges. [Some features](../../api-guides/manage-claude/ip-allowlist.md#limitations) aren't covered. A missing range can lock out both members and Owners. Collect every office and VPN range from IT before you set up the list in Organization settings > Organization and access.
- **Other controls**: Security may also ask for [tenant restrictions](../../help/team-security/enforce-network-level-access-control.md), [inference hooks](../../help/team-security/inference-hooks-overview.md), or [limits on verified-domain connectors](../../help/team-admin/restrict-verified-domain-connectors.md). [US-only inference](../../help/team-security/enable-us-only-inference-organization.md) is another option and is billed at a higher rate.

Security may want a stricter setup at launch. You can start with read-only connectors (or none) and turn off these settings in Organization settings > Capabilities:

- Memory
- [Allow Auto mode](../../help/team-admin/set-up-manage-unified-experience.md) (also called "Automatically approve")
- Computer access
- Claude in Chrome and the built-in browser

### Features to add later

**More products**: You can add [Claude for Microsoft 365](../../claude-apps/office-agents/overview.md), [Claude for Google Workspace](../../help/features/claude-google-docs-sheets-slides.md) (beta), [Claude for Intune](../../help/team-admin/set-up-claude-for-intune.md), and [enterprise search](../../help/team-features/use-enterprise-search.md) after launch. Check with legal before you add Claude for Microsoft 365 or Claude for Google Workspace because both can keep data outside your retention period. Developers may also want [Code Review](../../blog/2026/code-review-is-now-generally-available.md) and [Claude Security](../../help/team-security/use-claude-security.md) (beta).

**[Claude Tag](../../claude-apps/claude-tag/admins/setup-overview.md)**: This feature lets people hand work to @Claude in Slack channels. Launching Claude Tag with its defaults sends a message to your whole Slack workspace and lets anyone there use Claude on your bill. Those people can also have Claude use any account connected to their channel. [Claude Tag's data](../../claude-apps/claude-tag/concepts/data-lifecycle.md) can fall outside your retention period and the Compliance API. Look for a separate retention setting for Claude Tag sessions in Organization settings > Data and privacy. Plan to [restrict access](../../claude-apps/claude-tag/admins/restrict-access.md) and [set a spend limit](../../claude-apps/claude-tag/admins/set-spend-limit.md) when you set up the feature in Organization settings > Claude Tag.

**[Domain claim](../../help/team-admin/claim-migrate-accounts-domain.md)**: A claim closes the personal Claude accounts on your verified domains so those people use your organization instead. You can't reverse a claim. People have 30 days from the start of the claim to move their chats and projects into your organization. They can't move that content if you use HIPAA or your own encryption keys. Closed accounts and any data left in them are deleted under Anthropic's [data retention practices](../../help/privacy-center/how-long-we-store-data-consumer.md). Tell the account holders first and have IT assign them to the Claude application. Finish the five items below before you turn on "Migrate accounts using your domain" in Organization settings > Organization and access.

*[Interactive exercise: What to finish before you claim accounts]*

### Rollout order chart

Each row in this chart shows one team's work from left to right. Each column is one stage of the rollout.

*[Interactive exercise: Rollout order by team and stage]*
