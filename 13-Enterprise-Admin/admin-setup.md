---
title: "Set up Claude Code for your organization - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/admin-setup"
category: "13-Enterprise-Admin"
fetched_at: "2026-12-19T06:26:12Z"
last_modified: "Sat, 19 Dec 2026 04:40:59 GMT"
tags: ["api", "claude-code", "enterprise"]
---

## On this page

Back to top

- [Choose your API provider](#choose-your-api-provider)
- [Decide how settings reach devices](#decide-how-settings-reach-devices)
  - [WSL sessions in Claude Code Desktop](#wsl-sessions-in-claude-code-desktop)
- [Decide what to enforce](#decide-what-to-enforce)
  - [Connected GitHub accounts](#connected-github-accounts)
  - [Limit which GitHub accounts can be linked](#limit-which-github-accounts-can-be-linked)
- [Set up usage visibility](#set-up-usage-visibility)
- [Review data handling](#review-data-handling)
- [Verify and onboard](#verify-and-onboard)
- [Next steps](#next-steps)

Setup and access

# Set up Claude Code for your organization

Copy pageCopy page

A decision map for administrators deploying Claude Code, covering API providers, managed settings, policy enforcement, usage monitoring, and data handling.

Copy pageCopy page

Claude Code enforces organization policy through managed settings that take precedence over local developer configuration. You deliver those settings from the Claude admin console, your mobile device management (MDM) system, or a file on disk. The settings control which tools, commands, servers, and network destinations Claude can reach. This page walks through the deployment decisions in order. Each row links to the section below and to the reference page for that area.

SSO, SCIM provisioning, and seat assignment are configured at the Claude account level. See the [Claude Enterprise Administrator Guide](https://claude.com/resources/tutorials/claude-enterprise-administrator-guide) and [seat assignment](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan) for those steps.

| Decision | What you’re choosing | Reference |
|:---|:---|:---|
| [Choose your API provider](#choose-your-api-provider) | Where Claude Code authenticates and how it’s billed | [Authentication](../02-Claude-Code-CLI/authentication.md), [Amazon Bedrock](../02-Claude-Code-CLI/amazon-bedrock.md), [Google Cloud’s Agent Platform](../02-Claude-Code-CLI/google-vertex-ai.md), [Microsoft Foundry](../02-Claude-Code-CLI/microsoft-foundry.md) |
| [Decide how settings reach devices](#decide-how-settings-reach-devices) | How managed policy reaches developer machines | [Server-managed settings](server-managed-settings.md), [Delivery mechanisms](managed-settings.md#delivery-mechanisms) |
| [Decide what to enforce](#decide-what-to-enforce) | Which tools, commands, and integrations are allowed | [Permissions](../02-Claude-Code-CLI/permissions.md), [Sandboxing](../02-Claude-Code-CLI/sandboxing.md), [Sandbox policy](../02-Claude-Code-CLI/sandbox-admin-config.md) |
| [Set up usage visibility](#set-up-usage-visibility) | How you track spend and adoption | [Analytics](analytics.md), [Monitoring](monitoring-usage.md), [Costs](../17-Billing-Plans/costs.md) |
| [Review data handling](#review-data-handling) | Data retention and compliance posture | [Data usage](data-usage.md), [Security](security.md) |

## [](#choose-your-api-provider)Choose your API provider

Claude Code connects to Claude through one of several API providers. Your choice affects billing, authentication, which compliance posture you inherit, and which Claude Code features your developers can use.

| Provider | Choose this when |
|:---|:---|
| Claude for Teams / Enterprise | You want Claude Code and claude.ai under one subscription with no infrastructure to run. This is the default recommendation. |
| Claude Console | You’re API-first or want pay-as-you-go billing |
| Amazon Bedrock | You want to inherit existing AWS compliance controls and billing |
| Google Cloud’s Agent Platform | You want to inherit existing GCP compliance controls and billing |
| Microsoft Foundry | You want to inherit existing Azure compliance controls and billing |

Some Claude Code features require a claude.ai account. [Cloud sessions](../02-Claude-Code-CLI/claude-code-on-the-web.md), [cloud scheduled tasks](../02-Claude-Code-CLI/code-claude-com-web-scheduled-tasks.md), [Code Review](../02-Claude-Code-CLI/code-review.md), [Remote Control](../02-Claude-Code-CLI/remote-control.md), and the [Chrome extension](../03-IDE-Integrations/chrome.md) aren’t available through Console API keys or cloud-provider credentials alone. If you deploy through Amazon Bedrock, Google Cloud’s Agent Platform, or Microsoft Foundry, plan whether developers also need Claude for Teams or Enterprise seats. Each feature page lists its plan requirements. For the full provider comparison covering authentication, regions, and feature parity, see the [enterprise deployment overview](../02-Claude-Code-CLI/third-party-integrations.md). Each provider’s auth setup is in [Authentication](../02-Claude-Code-CLI/authentication.md). Proxy and firewall requirements in [Network configuration](network-config.md) apply regardless of provider. If you want a single endpoint in front of multiple providers or centralized request logging, see [LLM gateway](llm-gateway.md).

## [](#decide-how-settings-reach-devices)Decide how settings reach devices

Managed settings define organization policy. Claude Code checks the four sources in the table below in priority order. [How Claude Code combines managed sources](managed-settings.md#precedence-within-the-managed-tier) says which of them apply, what a policy helper changes, and how to compose every source. The table is the decision map.

[TABLE]

Claude Code fetches server-managed settings at startup and refreshes them hourly during the session, with no endpoint infrastructure to deploy. Delivery through the claude.ai admin console requires a Claude for Teams or Enterprise plan. Deployments on Amazon Bedrock, Google Cloud’s Agent Platform, or Microsoft Foundry can get the same remote delivery by running a [Claude apps gateway](claude-apps-gateway.md), or use one of the file-based or OS-level mechanisms instead. If you set your provider or gateway at claude.ai under [**Organization settings \> Desktop 3P**](https://claude.ai/admin-settings/desktop-deployment), see [which settings take priority](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code#which-settings-take-priority) in the Enterprise Admin Console guide. If your organization mixes providers, configure [server-managed settings](server-managed-settings.md) for claude.ai users plus a [file-based or plist/registry fallback](managed-settings.md#delivery-mechanisms) so other users still receive managed policy. The plist and HKLM registry locations work with any provider and resist tampering because they require admin privileges to write. The Windows user registry at HKCU is writable without elevation, so treat it as a convenience default rather than an enforcement channel. By default, WSL reads only the Linux file path at `/etc/claude-code`. To extend your Windows registry and `C:\Program Files\ClaudeCode` policy to WSL on the same machine, set [`wslInheritsWindowsSettings: true`](../02-Claude-Code-CLI/settings-reference.md#wslinheritswindowssettings) in either of those admin-only Windows sources. Whichever mechanism you choose, managed values take precedence over user and project settings, apart from a few security-sensitive [exceptions](../02-Claude-Code-CLI/settings.md#exceptions-to-managed-settings-precedence). Array settings such as `permissions.allow` and `permissions.deny` merge entries from [lower-precedence settings](../02-Claude-Code-CLI/settings.md#lists-merge-instead-of-overriding) into [the managed settings that apply](managed-settings.md#how-claude-code-combines-managed-sources), so developers can extend managed lists but not remove from them. For `fallbackModel`, `availableModels`, and [`modelPicker`](../02-Claude-Code-CLI/settings-reference.md#modelpicker), the managed value replaces lower layers rather than merging.

### [](#wsl-sessions-in-claude-code-desktop)WSL sessions in Claude Code Desktop

On Windows, [Claude Code Desktop can run Code sessions inside a WSL 2 distribution](../16-Mobile-Desktop/desktop-wsl.md). The session’s Claude Code process runs inside the distribution, so it resolves managed settings through the WSL discovery path above: Windows-only sources don’t reach it unless `wslInheritsWindowsSettings: true` is deployed. Claude Desktop turns off WSL sessions by default on devices it detects as organization-managed, for example when `C:\Program Files\ClaudeCode\managed-settings.json` exists. To turn them on, deploy a Windows registry policy, which requires Claude Desktop v1.19367.0 or later:

- Create a value named `disableWslSessions` under `HKLM\SOFTWARE\Policies\Claude` and set it to the `REG_SZ` string `false` or the `REG_DWORD` `0`. This value sits under the Claude Desktop policy key, separate from the `ClaudeCode` key that carries managed settings. Deploy the value under HKLM, which requires administrator privileges to write. A value under HKCU doesn’t enable WSL sessions.
- Leave `C:\Program Files\ClaudeCode\managed-settings.json` in place if you deploy it. Once `disableWslSessions` is `false` under HKLM, Desktop allows WSL sessions even though that file is present.

Desktop reads the policy each time a WSL session starts, so you don’t need to restart the app after deploying it. If a device still refuses WSL sessions, open **Help \> Troubleshooting \> Show Logs in File Explorer** in Claude Desktop on that device, which saves a copy of its log folder to Downloads. Search `main.log` in that copy for `[wslPolicyGate] denying WSL session`. The reason for the denial follows in parentheses, such as `(cli-file-present)`. After WSL sessions are enabled, extend your managed settings to them:

- Deploy `wslInheritsWindowsSettings: true` through the HKLM registry or the `C:\Program Files\ClaudeCode` file so WSL sessions inherit the same policy as host sessions.
- Verify by running `/status` inside a WSL session and reading the `Setting sources` line. To interpret what it lists, see [Read the source in /status](managed-settings.md#read-the-source-in-/status).

If a WSL session starts on a device with Claude Desktop’s [`allowedWorkspaceFolders`](https://claude.com/docs/third-party/claude-desktop/configuration#allowedworkspacefolders) list, a `~` entry means the home directory inside the distribution. Processes inside the WSL 2 utility VM aren’t visible to Windows-side endpoint detection sensors. To observe in-distro process and file activity, check your endpoint detection vendor’s WSL guidance for a Linux sensor you can run inside the distribution and the exclusions it needs. Claude Code’s [OpenTelemetry tool-execution telemetry](monitoring-usage.md) is emitted identically for WSL and native sessions.

## [](#decide-what-to-enforce)Decide what to enforce

Managed settings can lock down tools, turn on sandboxing, restrict MCP servers and plugin sources, and control which hooks run. Each row is a control surface with the setting keys that drive it.

| Control | What it does | Key settings |
|:---|:---|:---|
| [Permission rules](../02-Claude-Code-CLI/permissions.md) | Allow, ask, or deny specific tools and commands | `permissions.allow`, `permissions.deny` |
| [Permission lockdown](../02-Claude-Code-CLI/permissions.md#managed-only-settings) | Make managed settings the [only settings source of permission rules](../02-Claude-Code-CLI/settings-reference.md#allowmanagedpermissionrulesonly). Disable `--dangerously-skip-permissions` | `allowManagedPermissionRulesOnly`, `permissions.disableBypassPermissionsMode` |
| [Starting permission mode](../02-Claude-Code-CLI/permission-modes.md#which-mode-a-session-starts-in) | Choose the permission mode your developers’ terminal sessions start in instead of the built-in starting permission mode, or remove auto mode. [Switch permission modes](../02-Claude-Code-CLI/permission-modes.md#switch-permission-modes) lists when the VS Code extension reads a `defaultMode` you set | `permissions.defaultMode`, `permissions.disableAutoMode` |
| [Sandboxing](../02-Claude-Code-CLI/sandboxing.md) | OS-level filesystem and network isolation with domain allowlists | `sandbox.enabled`, `sandbox.network.allowedDomains` |
| [Managed policy CLAUDE.md](../02-Claude-Code-CLI/memory.md#deploy-organization-wide-claude-md) | Organization-wide behavioral guidance for Claude rather than a client-enforced rule | File at the managed policy path |
| [MCP server control](../06-MCP-Tools/General/managed-mcp.md) | Restrict which MCP servers users can add or connect to, deploy a fixed set, or provide remote servers to every user alongside their own | `allowedMcpServers`, `deniedMcpServers`, `allowManagedMcpServersOnly`, `managedMcpServers`, or a deployed `managed-mcp.json` file |
| [Plugin marketplace control](../08-Plugins-Skills/plugins-org.md#restrict-what-users-can-install) | Restrict which marketplace sources users can add and install from, and reject the CLI flags that sideload plugins, agents, and MCP servers for a single run. Block [`command` plugin sources](../08-Plugins-Skills/plugins-marketplace-reference.md#command-plugin-source), and allowlist which marketplaces’ plugins can be suggested in the terminal | `strictKnownMarketplaces`, `blockedMarketplaces`, `disableSideloadFlags`, `disableCommandPluginSources`, `pluginSuggestionMarketplaces` |
| [Customization lockdown](../02-Claude-Code-CLI/settings-reference.md#strictpluginonlycustomization) | Block skills, agents, hooks, and MCP servers from user and project sources. Locking skills also stops the [skills your developers enable on claude.ai](../08-Plugins-Skills/skills.md#where-synced-skills-load) from syncing | `strictPluginOnlyCustomization` |
| [Disable claude.ai sync](../02-Claude-Code-CLI/settings-reference.md#syncclaudeaiskills) | Stop terminal sessions from downloading the [skills](../08-Plugins-Skills/skills.md#how-synced-skills-behave) and [plugins](../08-Plugins-Skills/plugins-loading.md#synced-plugins) your developers enable on claude.ai. If you turn off the **Plugins and skills** setting for your organization on claude.ai, Claude Code stops syncing both. On v2.1.273 or later it also removes the ones it already synced. To stop either one and keep that setting on, set its key to `false` in managed settings | `syncClaudeAiSkills`, `syncClaudeAiPlugins` |
| [Hook restrictions](../02-Claude-Code-CLI/settings-reference.md#allowmanagedhooksonly) | Restrict which hooks run and restrict HTTP hook URLs; see [what runs under `allowManagedHooksOnly`](../02-Claude-Code-CLI/settings-reference.md#what-runs-under-allowmanagedhooksonly) for the full effect list | `allowManagedHooksOnly`, `allowedHttpHookUrls` |
| [Login method enforcement](../02-Claude-Code-CLI/settings-reference.md#forceloginmethod) | Restrict login to a specific method. The restriction applies across the VS Code extension, Agent SDK, `claude setup-token`, and `/install-github-app`. Don’t rely on a `claudeai` or `console` value to block other logins at the terminal’s interactive login screen, reached by `/login` or first-run onboarding. Before v2.1.212, only terminal logins applied this key or `forceLoginOrgUUID` | `forceLoginMethod` |
| [Login organization enforcement](../02-Claude-Code-CLI/settings-reference.md#forceloginorguuid) | Restrict claude.ai logins to your organization in the terminal, VS Code extension, and Agent SDK. Don’t rely on this key to restrict the organization for Claude Console logins. Claude Code doesn’t check it for [gateway](claude-apps-gateway.md) sign-in | `forceLoginOrgUUID` |
| [Credentials the login keys block](../02-Claude-Code-CLI/authentication.md#restrict-login-to-your-organization) | With either key set, sessions authenticated by `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, or `apiKeyHelper` are blocked at startup. Cloud provider sessions aren’t affected unless one of those credentials, or an API key saved by an earlier Claude Console login, is also present | `forceLoginMethod`, `forceLoginOrgUUID` |
| [Provider restrictions](../02-Claude-Code-CLI/settings-reference.md#allowedproviders) | Limit which API providers a machine may use. A session on a provider that isn’t listed is refused at startup, at login, and when it next contacts the API. Requires Claude Code v2.1.285 or later | `allowedProviders` |
| [Disable agent view](../09-Agents-Patterns/agent-view.md#how-background-sessions-are-hosted) | Turn off `claude agents`, `--bg`, `/background`, and the on-demand supervisor | `disableAgentView` |
| [Configure the corporate launcher](corporate-launcher.md) | Prefix the [background-agent supervisor](../09-Agents-Patterns/agent-view.md#how-background-sessions-are-hosted), its workers, and the [other covered background processes](corporate-launcher.md#what-the-launcher-covers) with a required corporate launcher instead of turning agent view off | `processWrapper` |
| [Model restrictions](../02-Claude-Code-CLI/model-config.md#restrict-model-selection) | `availableModels` filters which models appear in the picker. Adding `enforceAvailableModels` also constrains the auto-selected default model. See [surface coverage](../02-Claude-Code-CLI/model-config.md#surface-coverage) for how this setting reaches the CLI, web, and IDE | `availableModels`, `enforceAvailableModels` |
| [Effort cap](../02-Claude-Code-CLI/settings-reference.md#maxeffortlevel) | Cap the [effort level](../02-Claude-Code-CLI/model-config.md#adjust-effort-level) for every model or per model, on every provider | `maxEffortLevel` |
| [Version floor](../02-Claude-Code-CLI/settings-reference.md#minimumversion) | Prevent auto-update from installing below an org-wide minimum | `minimumVersion` |
| [Required version range](../02-Claude-Code-CLI/settings-reference.md#requiredminimumversion) | Refuse to start at all when the running version is outside an org-approved range. Stronger than `minimumVersion`, which only blocks downgrades | `requiredMinimumVersion`, `requiredMaximumVersion` |
| [Telemetry opt-out](data-usage.md#telemetry-services) | Turn off Anthropic-bound usage metrics, error reports, and surveys on every device | `env` with `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` set to `1`; the linked section lists the per-category variables |

If your members sign in through claude.ai or the Anthropic API and you’re on a Claude Enterprise plan, you can also govern models from your organization’s admin settings without deploying anything:

- [Organization model restrictions](../02-Claude-Code-CLI/model-config.md#organization-model-restrictions): disable individual models. Enforced server-side.
- [Organization default model](../02-Claude-Code-CLI/model-config.md#organization-default-model): set which model new sessions start on. Members can still switch models. To return them to your default, turn on the override that section describes. To limit which models they can pick, use [organization model restrictions](../02-Claude-Code-CLI/model-config.md#organization-model-restrictions).
- [Organization effort limits](../02-Claude-Code-CLI/model-config.md#organization-effort-limits): cap effort levels per role.

None of these controls reach sessions on Amazon Bedrock, Google Cloud’s Agent Platform, Microsoft Foundry, or [Claude Platform on AWS](../02-Claude-Code-CLI/claude-platform-on-aws.md). On those providers, use managed settings instead: `availableModels` for restrictions, `model` for a default, and [`maxEffortLevel`](../02-Claude-Code-CLI/settings-reference.md#maxeffortlevel) for an effort cap. [Cloud sessions](../02-Claude-Code-CLI/claude-code-on-the-web.md) have their own admin surfaces on claude.ai:

- **Cloud environments page**: Owners create [organization-shared environments](../02-Claude-Code-CLI/cloud-environments.md#organization-shared-environments) that set the [network access level](../02-Claude-Code-CLI/cloud-environments.md#network-access), environment variables, and setup script for members’ cloud sessions. Owners can also [turn off personal environments](../02-Claude-Code-CLI/cloud-environments.md#turn-off-personal-environments) there.
- **Default environment**: Owners choose the organization’s default environment separately, at [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code).
- **Git providers page**: see [Connected GitHub accounts](#connected-github-accounts) for the GitHub accounts linked to your organization.
- **Projects page**: Owners [turn Projects on or off](../02-Claude-Code-CLI/claude-projects.md#turn-projects-on-for-your-organization) for the organization.

Permission rules and sandboxing cover different layers. Denying WebFetch blocks Claude’s fetch tool, but if Bash is allowed, `curl` and `wget` can still reach any URL. Bash sandboxing can limit which hosts those commands reach, but it [isn’t a security boundary](../02-Claude-Code-CLI/sandboxing.md). For the threat model these controls defend against, see [Security](security.md).

### [](#connected-github-accounts)Connected GitHub accounts

On Team and Enterprise plans, the GitHub section of [**Organization settings \> Git providers**](https://claude.ai/admin-settings/source-control) lists the GitHub organizations and personal accounts linked to your Claude organization through the [Claude GitHub App](https://github.com/apps/claude). Claude Code, [Claude Tag](https://claude.com/docs/claude-tag/admins/configure-github), and Claude Security share the list. Opening the page requires an [Owner role](server-managed-settings.md#access-control) or the [Claude Ship Admin permission](../02-Claude-Code-CLI/claude-ship.md#delegate-claude-ship-administration) in your Claude organization. The built-in Admin role can’t open it. By default, someone can link an account from the Git providers page or by connecting GitHub to Claude:

- **Owner connection**: an Owner or [Claude Ship admin](../02-Claude-Code-CLI/claude-ship.md#delegate-claude-ship-administration) clicks **Connect** in that section, or **Add organization** once an account is connected, and installs the Claude GitHub App on a GitHub organization. To link an organization this way, they must also own the GitHub organization.
- **Member connection**: when a member connects their GitHub account to Claude, for example while [setting up cloud sessions](../02-Claude-Code-CLI/web-quickstart.md#connect-github), Claude links the GitHub accounts that member owns where the Claude GitHub App is already installed. That can include their personal account and GitHub organizations they own.

A row marked **Not linked** can come from your own GitHub sign-in. That’s an account you can see on GitHub where the Claude GitHub App is installed. To unlink an account as an [Owner](server-managed-settings.md#access-control), open the account’s menu and select **Unlink from this workspace**. The Claude GitHub App stays installed on GitHub. Unless you [limit which accounts can be linked](#limit-which-github-accounts-can-be-linked), the account is linked again the next time one of its owners connects GitHub to Claude. To keep it from being linked again, uninstall the Claude GitHub App from that account on GitHub.

To stop new links to accounts you haven’t approved, or to keep an account unlinked without uninstalling the app, [limit which accounts can be linked](#limit-which-github-accounts-can-be-linked).

On Enterprise plans, the [Compliance API](../04-API-Reference/Admin/compliance-activities-list.md) activity types for linking and unlinking are `github_app_installation_linked` and `github_app_installation_unlinked`.

#### [](#limit-which-github-accounts-can-be-linked)Limit which GitHub accounts can be linked

To restrict which github.com organizations and personal accounts can be linked to your Claude organization, allow the ones you approve and turn on **Only allowed accounts can be linked**. For example, if you allow only `example-corp`, neither members nor Owners can link a member’s personal account. Accounts that are already linked keep working until you unlink them, even if they aren’t allowed. When an account is linked, Claude can act on its repositories as the Claude GitHub App, for features such as [Code Review](../02-Claude-Code-CLI/code-review.md) and Claude Tag. Members can still connect GitHub to Claude while the setting is on. Their own cloud sessions use [each member’s GitHub access](../02-Claude-Code-CLI/claude-code-on-the-web.md#github-authentication-options), so don’t rely on this setting to limit which repositories those sessions reach.

1

Allow organizations

On a Team or Enterprise plan, an [Owner](server-managed-settings.md#access-control) can set this up. Open the GitHub section of [**Organization settings \> Git providers**](https://claude.ai/admin-settings/source-control) in your browser and click **Choose organizations**. Select the organizations you approve in the table and click **Allow**. Include ones that are already linked, because they aren’t allowed automatically.

2

Allow other accounts by name

To allow a personal account, or an organization that isn’t in the table, click **Allow by name** and enter its GitHub username or organization name. If prompted, connect your own GitHub account first. You don’t link any accounts by connecting from that prompt.

3

Turn on the setting

Above the table, turn on **Only allowed accounts can be linked**, which is off by default.

4

Unlink accounts you don't approve

When you unlink an account, features such as Code Review stop working on its repositories for your Claude organization. Scheduled tasks that a [Claude agent identity](https://claude.com/docs/claude-tag/concepts/agent-identity) runs on those repositories turn off. Members’ own [cloud scheduled tasks](../02-Claude-Code-CLI/code-claude-com-web-scheduled-tasks.md) stay on.If your organization runs [Claude Approvals](../02-Claude-Code-CLI/approvals.md) on the account’s repositories, [turn off Approvals](../02-Claude-Code-CLI/approvals-setup.md#turn-off-approvals) there before you unlink, or a required check can block merges.To see the accounts that aren’t allowed, expand **Not allowed** for organizations and **Linked personal accounts** for personal accounts. Select the linked accounts to remove and click **Unlink**, or click **Allow** for the ones to keep.

5

Get allowed accounts linked

If an allowed account shows **Not linked**, ask someone who owns it on GitHub to link it through an [Owner or member connection](#connected-github-accounts). For a member connection, have them [install the Claude GitHub App](https://github.com/apps/claude/installations/new) on the account first.

To take an account off the allowed list and keep its link, select it under **Allowed** and click **Disallow**. If you unlink an allowed account, it also comes off the allowed list.

## [](#set-up-usage-visibility)Set up usage visibility

Choose monitoring based on what you need to report on. The dashboards, APIs, and spend controls differ between Claude for Teams or Enterprise plans and Claude Console organizations. The following table shows what each monitoring capability gives you and where it’s available:

| Capability | What you get | Availability | Where to start |
|:---|:---|:---|:---|
| Usage monitoring | OpenTelemetry export of sessions, tools, and tokens | All providers | [Monitoring usage](monitoring-usage.md) |
| Analytics dashboard | Adoption and contribution metrics with a leaderboard on Teams / Enterprise; per-user usage and spend metrics on Console | Teams / Enterprise at [claude.ai/analytics](https://claude.ai/analytics/claude-code), Console at [platform.claude.com/claude-code](../04-API-Reference/Other/playground.md) | [Analytics](analytics.md) |
| Programmatic reporting | Per-user usage and cost data over an API | [Enterprise Analytics API](../04-API-Reference/Admin/platform-claude-com-http-beta-organization-analytics.md) for Enterprise, [Claude Code Analytics API](../04-API-Reference/Guides/build-with-claude-claude-code-analytics-api.md) for Console | [Costs](../17-Billing-Plans/costs.md#manage-costs-for-your-organization) |
| Spend controls | Spend limits and rate limits | [Organization settings](https://claude.ai/admin-settings/usage) for Teams / Enterprise, organization and workspace limits for Console; on third-party clouds, cloud budget controls or a [Claude apps gateway](claude-apps-gateway.md) with per-user [spend limits](claude-apps-gateway-spend-limits.md) | [Costs](../17-Billing-Plans/costs.md#manage-costs-for-your-organization) |

On Teams and Enterprise, per-user usage and spend numbers come from the [spend report](../17-Billing-Plans/view-usage-analytics-for-team-and-enterprise-plans.md) in your organization’s analytics settings. Cloud providers expose spend through AWS Cost Explorer, GCP Billing, or Azure Cost Management. For planning enterprise budgets across Claude chat, Claude Code, and Cowork, see the [Claude Enterprise consumption guide](claude-enterprise-consumption-guide.md).

## [](#review-data-handling)Review data handling

On Team, Enterprise, Claude API, and cloud provider plans, Anthropic doesn’t train models on your code or prompts. Your API provider determines retention and compliance posture.

| Topic | What to know | Where to start |
|:---|:---|:---|
| Data usage policy | What Anthropic collects, how long it’s retained, what’s never used for training | [Data usage](data-usage.md) |
| Zero Data Retention (ZDR) | Prompts and model responses generated during Claude Code sessions aren’t stored by Anthropic after the response is returned, except where needed to comply with law or combat misuse. Available to qualified accounts on Claude for Enterprise | [Zero data retention](../02-Claude-Code-CLI/zero-data-retention.md) |
| HIPAA configuration | For Claude for Enterprise organizations that have HIPAA enabled. Some Claude Code features are turned off and others are off by default | [Set up Claude Code for a HIPAA-ready organization](../02-Claude-Code-CLI/hipaa-setup.md) |
| Security architecture | Network model, encryption, authentication, audit trail | [Security](security.md) |

If you need request-level audit logging or to route traffic by data sensitivity, we recommend you place a gateway between developers and your provider: a self-hosted [Claude apps gateway](claude-apps-gateway.md) records a per-request audit log with IdP identity, or you can use another [LLM gateway](llm-gateway.md). Sessions that go through a gateway aren’t eligible for the HIPAA configuration. [Check how developers sign in and connect](../02-Claude-Code-CLI/hipaa-setup.md#check-how-developers-sign-in-and-connect) lists which sign-in and connection methods are. For regulatory requirements and certifications, see [Legal and compliance](legal-and-compliance.md).

## [](#verify-and-onboard)Verify and onboard

After configuring managed settings, have a developer run `/status` inside Claude Code. On the **Status** tab, the `Setting sources` line shows `Enterprise managed settings` followed by the source that won in parentheses; [Verify enforcement](managed-settings.md#verify-enforcement) lists the labels. Share these resources to help developers get started:

- [Quickstart](../01-Getting-Started/quickstart.md): first-session walkthrough from install to working with a project
- [Common workflows](../02-Claude-Code-CLI/common-workflows.md): patterns for everyday tasks like code review, refactoring, and debugging
- [Claude Code 101](https://academy.claude.com/courses/claude-code-101) and [Claude Code in Action](https://academy.claude.com/courses/claude-code-in-action): free self-paced courses on [Claude Academy](https://academy.claude.com/)

For login issues, point developers to [authentication troubleshooting](../02-Claude-Code-CLI/troubleshoot-install.md#login-and-authentication). The most common fixes are:

- Run `/logout` then `/login` to switch accounts
- Run `claude update` if the enterprise auth option is missing
- Restart the terminal after updating

If a developer sees “You haven’t been added to your organization yet,” confirm that you added them the way your [provisioning mode](https://support.claude.com/en/articles/13133195-set-up-jit-or-scim-provisioning) requires and that a seat is available.

## [](#next-steps)Next steps

With provider and delivery mechanism chosen, move on to detailed configuration:

- [Server-managed settings](server-managed-settings.md): deliver managed policy from the Claude admin console
- [All settings](../02-Claude-Code-CLI/settings-reference.md): every setting key, with where it goes and an example
- [Which value Claude Code uses](../02-Claude-Code-CLI/settings.md#which-value-claude-code-uses): the precedence rules across managed, project, local, and user settings
- [Manage plugins for your organization](../08-Plugins-Skills/plugins-org.md): install shared plugins on every machine through managed settings
- [Monorepos and large repos](../02-Claude-Code-CLI/large-codebases.md): per-directory configuration patterns for organizations deploying into a monorepo
- [Amazon Bedrock](../02-Claude-Code-CLI/amazon-bedrock.md), [Google Cloud’s Agent Platform](../02-Claude-Code-CLI/google-vertex-ai.md), [Microsoft Foundry](../02-Claude-Code-CLI/microsoft-foundry.md): provider-specific deployment
- [Claude Enterprise Administrator Guide](https://claude.com/resources/tutorials/claude-enterprise-administrator-guide): SSO, SCIM, seat management, and rollout playbook


Advanced setup
