---
title: "Move from Claude Enterprise to Claude Desktop on a cloud provider"
source_url: https://support.claude.com/en/articles/18426225-move-from-claude-enterprise-to-claude-desktop-on-a-cloud-provider
description: "This guide explains how to move, or migrate, from Claude Enterprise to Claude Desktop on your own cloud provider."
updated: 2026-12-22
---

# Move from Claude Enterprise to Claude Desktop on a cloud provider

This guide explains how to move, or migrate, from Claude Enterprise to Claude Desktop on your own cloud provider. It covers what moves, what changes for users and admins, and the steps to take for Chat, Claude Cowork, and Claude Code.

> This guide is for admins of organizations on Claude Enterprise plans.

This guide doesn't cover contracts, pricing, procurement, API workloads, or how to interpret compliance statements.

With Claude Enterprise, Anthropic hosts the models and stores your conversation history. The alternative is Claude Desktop on a third-party provider, which our docs call **Claude Desktop on 3P**. The desktop app **[routes all model inference through a provider you configure](../../claude-apps/third-party/claude-desktop/overview.md)**, so prompts and responses go through that provider. It can be Amazon Bedrock, Google Cloud's Agent Platform (formerly Vertex AI), Microsoft Foundry, or your own LLM gateway.

The move has two parts. You deploy Claude Desktop on 3P, and each user copies their own history into it.

## Before you begin

You'll need:

- An Owner or Primary Owner of your Claude Enterprise organization. Only the Primary Owner can run an **[organization export](../team-security/export-your-organization-data.md)**.
- An admin for the cloud account, project, or subscription that will run inference.
- A way to deliver settings to devices: the **[Enterprise Admin Console](../../claude-apps/third-party/claude-desktop/admin-console.md)**, an **[MDM profile](../../claude-apps/third-party/claude-desktop/mdm.md)**, or a **[bootstrap server](../../claude-apps/third-party/claude-desktop/bootstrap.md)**.
- The latest Claude Desktop release on each device. A device that moves from an earlier third-party configuration to the console should be on 5.11492.0 or later before its user signs in, because earlier releases migrate fewer items. Session export needs 4.23118.0 or later on both devices.

## What to expect

- **Each user moves their own history.** Each user runs a one-time import on their own computer. Chats and projects come over, but uploaded files don't. See **[Import history from claude.ai](../../claude-apps/third-party/claude-desktop/import.md)**.
- **Work is stored on the device.** Conversation history, projects, and memory are stored on the user's computer. Prompts, responses, files, and tool outputs **[still go to your inference provider](../../claude-apps/third-party/claude-desktop/overview.md)**. There's no mobile app and no claude.ai web app. Claude runs only in the desktop app, on **[macOS and Windows](../../claude-apps/third-party/claude-desktop/installation.md) (Linux is in beta)**. Users can't share chats or projects with each other. See **[the feature comparison](../../claude-apps/third-party/claude-desktop/feature-matrix.md)**.
- **Your cloud provider bills you.** You pay for the tokens you use, and there are no seat licenses. See **[the feature comparison](../../claude-apps/third-party/claude-desktop/feature-matrix.md)**.
- **Your provider determines who processes your data.** On Amazon Bedrock and Google Cloud's Agent Platform, the cloud provider processes conversation data in the region or routing option you choose, and the app doesn't send prompts or completions to Anthropic. On Microsoft Foundry, **[Anthropic operates the Claude models](../../claude-apps/third-party/claude-desktop/foundry.md)** as an independent processor for Microsoft. On **[Claude Platform on AWS](../../claude-apps/third-party/claude-desktop/claude-platform-on-aws.md)** and **[Claude Models on Google Cloud (Anthropic managed)](../../claude-apps/third-party/claude-desktop/google-cloud-anthropic-managed.md)**, your users' conversations are sent to Anthropic and governed by Anthropic's **[Commercial Terms of Service](../../company/legal/commercial-terms.md)**. Anthropic's BAA doesn't cover Claude Desktop on these two providers, even with HIPAA readiness enabled, so keep PHI out of those sessions. This guide's provider-specific details, including who to contact about the inference service, don't cover these two providers. Some models add their own data retention and data sharing requirements. See **[Compare cloud providers](compare-cloud-providers.md)**.

You can run Claude Enterprise and Claude Desktop on 3P side by side during the move. Claude Desktop on 3P keeps its application data in a separate directory, **[so the two can coexist on one computer](../../claude-apps/third-party/claude-desktop/data-storage.md)**. They share a few folders, such as `~/Claude/` and `~/.claude/`. If you need to go back later, see **[Migrate Claude Desktop from a cloud provider to Claude Enterprise](../../claude-apps/third-party/claude-desktop/move-to-claude-enterprise.md)**.

Most of this guide applies to every provider. For details specific to Amazon Bedrock, Google Cloud, or Microsoft Foundry, see **[Compare cloud providers](compare-cloud-providers.md)**.

> **Note:** Settings and version requirements change between releases. Check the linked page before you change a setting.

## What moves and what doesn't

The import brings over each user's own chats and projects, plus any Cowork and Code sessions already on their computer. Plan to move everything else by hand before your **cutoff date**, which is the last day users can access work in claude.ai. You set this date.

The import is a one-time copy. It doesn't stay in sync with claude.ai, but you can run it again to pick up newer chats **[without creating duplicates](../../claude-apps/third-party/claude-desktop/import.md)**.

| Item | Does the import bring it over? | What to do |
| --- | --- | --- |
| Each user's own chats | Yes | Run the import. Run it again on your cutoff date to pick up newer chats. |
| Each user's own projects and project instructions | Yes. The user **[reviews and accepts](../../claude-apps/third-party/claude-desktop/import.md)** the instructions before they take effect. | Check each project after the import. If a project with the same name already exists, choose "Merge into existing" or "Keep separate." |
| Project knowledge files and chat attachments | No. A user's export **[never includes file contents](../../claude-apps/third-party/claude-desktop/import.md)**. Chats keep the messages that mention a file, but not the file itself. | Gather the original files and add them back to the project in Claude Desktop. The Primary Owner's **[organization export](../team-security/export-your-organization-data.md)** is the only export that includes any text from uploaded files. It has only the text that Claude extracted from some of them, not the original files. It also doesn't include Word, Excel, PowerPoint, or PDF files that Claude created. Keep it as an archive. |
| Cowork and Claude Code sessions already on the computer | Yes, in the **Cowork & Code** step. Sessions are copied, not moved. | Choose how far back to go. This step isn't available if you limit import to specific organizations. |
| Cowork and Code sessions in the cloud | No. The wizard imports only sessions on the computer. | Finish or download the work before your cutoff date. |
| Other users' content | No. The import brings over **[the user's own data only](../../claude-apps/third-party/claude-desktop/import.md)**. Other users' content isn't included. | If users rely on a project that someone else created, ask its creator to import it. See **Replace shared projects**. |
| Memory | An export contains the user's memory, but the import brings over chats and projects. | Copy it by hand. See **Move memory by hand**. |
| Personal instructions | Plan to move these by hand. | Copy the text from **Instructions for Claude** (called Instructions in the newer Settings layout) in claude.ai **[settings](../personalization/use-claude-personalization-features.md)**. |
| Artifacts | Partly. The final version of artifacts Claude created in a conversation comes over as an output file. Earlier versions don't, and a size limit applies. | **[Export or download](../features/what-are-artifacts-and-how-do-i-use-them.md)** the ones you need. |
| Files Claude created | Partly. The final version of files written with Claude's file-creation tool comes over as an output file. Word, Excel, PowerPoint, and PDF files aren't in exports. | **[Download them](../features/create-and-edit-files-with-claude.md)** from the conversation. |
| Skills users built | Plan to move these by hand. | Download them from **[your skills list](https://claude.ai/customize/skills/yours)**. Admins can share skills with everyone through a **[plugin marketplace](../../claude-apps/third-party/claude-desktop/extensions.md)**. |
| Connectors | No. They're part of the new configuration. | Admins set them up as **[managed MCP servers](../../claude-apps/third-party/claude-desktop/extensions.md)**. |
| Audit logs | No | An Owner or Primary Owner can **[export the past 180 days](../team-security/access-audit-logs.md)** before you close the organization. If you use customer-managed encryption keys and export isn't available yet for your key setup, use the Compliance API instead. |
| Claude Code CLI settings, memory, and local sessions | No need. Each developer's own settings, memory, and local sessions **[already live on the computer](../../claude-code/claude-directory.md)**. Organization-managed settings and skills synced from claude.ai work differently. | Leave them in place. See **[Move Claude Code CLI users](move-claude-code-cli-users.md)**. |
| Custom roles and model access settings | No. They're **[set in your Claude Enterprise organization](manage-model-access-organization.md)**. | Set them up again at your provider and in the new configuration. See **[Plan for restricted models and access programs](plan-restricted-models-access-programs.md)**. |

> **Note:** Primary Owners **[don't see the personal "Export data" button](../account/export-your-claude-data.md)**. Use your pilot to test how the Primary Owner's own history will move.

> **Important:** Content that a user has deleted, or that your retention settings have removed, **[isn't included in any export](../team-security/export-your-organization-data.md)**. Check your retention period before you set your timeline.

### Replace shared projects

In Claude Desktop on 3P, **[projects live on each user's computer and aren't shared with other users](../../claude-apps/cowork/guide/projects.md)**. To give a team the same starting point, we recommend the following:

- **Shared instructions and reference material:** Package them as a skill or plugin and distribute it to everyone. See **Distribute skills and plugins**.
- **Shared files:** Keep them in the file sharing or repository tools you already use. Claude writes artifacts and scheduled-task results to **[`~/Claude/`](../../claude-apps/third-party/claude-desktop/data-storage.md)** in the user's home directory. In Cowork sessions, files that Claude creates in a project are saved in the project's folders.

### Move memory by hand

In claude.ai, each user can **[ask Claude to write out their memories](../conversations/import-export-memory-claude.md)** and copy the text. They then paste what they want to keep into one of these places in Claude Desktop:

- **Global instructions:** Go to **[Settings > Cowork](../../claude-apps/third-party/claude-desktop/data-storage.md)** and click "Edit" next to Global instructions. They're included in every session.
- **Project instructions:** Add the text to a project's **[instructions](../../claude-apps/cowork/guide/projects.md)**. They apply to every session in that project.

## Set up the import tools

Claude Desktop includes tools for this move, and most are off until an admin turns them on. We recommend the latest Claude Desktop release.

### Turn on import

Both of these settings must be on before users can import history from your Claude Enterprise organization. Both are off by default.

1. **In claude.ai:** Have an Owner or Primary Owner go to **Organization settings > Data and privacy** and turn on **[Allow members to export their own data](../team-security/export-your-organization-data.md)**.
2. **In Claude Desktop:** Turn on the import wizard. In the Enterprise Admin Console, go to **Capabilities > Claude.ai data import** and turn on **[Enable import](../../claude-apps/third-party/claude-desktop/admin-console.md)**. With MDM or a bootstrap server, set `enabled` to `true` under **[`claudeAiImport`](../../claude-apps/third-party/claude-desktop/configuration.md#claudeaiimport)**.

Users then go to **Settings > Import & export** and click "Import…" to open the **[import wizard](../../claude-apps/third-party/claude-desktop/import.md)**.

## Optional settings and tools

| Tool | What it does | How to use it |
| --- | --- | --- |
| Import prompt | Prompts users to import **[when they start a new chat or task](../../claude-apps/third-party/claude-desktop/configuration.md#claudeaiimport)**, so they don't have to find the setting. | Set **[`bannerBehavior`](../../claude-apps/third-party/claude-desktop/configuration-changelog.md)** under `claudeAiImport` to `off` (the default), `detect`, or `show`. |
| Organization allowlist | Limits import to the claude.ai organizations you list, by sign-in only. Personal accounts are refused. Import from a file or from earlier local sessions is turned off. Automatic import of earlier third-party sessions isn't affected. | Set **[`allowedOrganizationUuids`](../../claude-apps/third-party/claude-desktop/configuration-changelog.md)** under `claudeAiImport`. Requires 2.26454.0 or later. |
| Rollout by group | Turns on Claude.ai data import for one group at a time. If a user is in several groups, only the highest-ranked policy that sets it applies. | Use **[permission policies](../../claude-apps/third-party/claude-desktop/admin-console.md)** in the console. |
| **[Automatic import of earlier third-party sessions](../../claude-apps/third-party/claude-desktop/import.md)** | For computers that already ran Claude Desktop on 3P under an earlier configuration, such as a pilot on MDM that moves to the console. It runs once per computer, in the background, and **[brings over](../../claude-apps/third-party/claude-desktop/admin-console.md)** local data such as sessions, projects, and memory. It doesn't bring over claude.ai history, which still needs the wizard. | On by default in Enterprise Admin Console organizations, under **Capabilities > Claude.ai data import > Automatically import earlier third-party sessions**. Elsewhere, it runs only if an organization ID is configured and an admin sets `automatic3pImport`. |
| Session export | Saves a user's Claude Desktop data, such as sessions, projects, memory, scheduled tasks, skills, and uploaded plugins, to an unencrypted zip file. The wizard on another device with the same operating system and organization can import it, unless you limit import to specific organizations. Both devices need 4.23118.0 or later. It doesn't include Claude Code CLI sessions. | Set **[`exportEnabled`](../../claude-apps/third-party/claude-desktop/import.md)** under `claudeAiImport`. It has no effect unless `enabled` is also `true`. |
| Import event in your telemetry | Logs **[`desktop_claude_ai_import`](../../claude-apps/cowork/changelog.md)** for each claude.ai history import. For sign-in imports, it names the source organization. Use it to count who has imported. | Requires **[OpenTelemetry export](../../claude-apps/third-party/claude-desktop/telemetry.md)** to your collector with `otlpDesktopLogLevel` set to `info`, on 2.26454.0 or later. |

> **Note:** While a user signs in and fetches an export, the wizard **[needs access to](../../claude-apps/third-party/claude-desktop/telemetry.md)** `claude.ai`, `hcaptcha.com`, `*.hcaptcha.com`, `api.anthropic.com`, and `storage.googleapis.com`. Importing a downloaded export file needs none of them. Keep these hosts open until your cutoff date. If you use the console, all but `storage.googleapis.com` stay required for it.
>
> With MDM or a bootstrap server, auto-updates and other features can also use `claude.ai` and `api.anthropic.com`, so check **[Telemetry and egress](../../claude-apps/third-party/claude-desktop/telemetry.md#hosts-to-allow-on-your-firewall)** before you close them.

> **Important:** In a HIPAA-ready organization, **[member data export can't be turned on](../../claude-apps/third-party/claude-desktop/import.md#enable-member-data-export-admins)**, so users can't import claude.ai chats or projects. If you don't limit import to specific organizations, they can still import Cowork and Claude Code sessions already on their computer.

## Checklist for users

Share this checklist with each wave of users before they move. For the full walkthrough, see **[Import history from claude.ai](../../claude-apps/third-party/claude-desktop/import.md)**.

**Before you move, in claude.ai**

- Download any Word, Excel, PowerPoint, and PDF files Claude created for you, and export any artifacts you need in another format.
- Gather the original files you uploaded to projects and chats. They don't come over.
- Copy your memory and your **Instructions for Claude** (called Instructions in the newer Settings layout) into a local file.
- Download the skills you built from **[your skills list](https://claude.ai/customize/skills/yours)**.
- Make a note of the connectors you use, so you can ask for any that are missing.

**On the day you move, in Claude Desktop**

1. Open Claude Desktop and sign in the way your IT team described.
2. Go to **Settings > Import & export** and click "Import…" to open the wizard.
3. Click "Sign in to claude.ai…" and, in the browser, choose your work organization and click "Authorize."
4. Return to Claude Desktop and click "Fetch export," then "Continue."
5. Choose how far back to include local sessions in the **Cowork & Code** step, or skip the step.
6. Click "Import" in the **Review** step.
7. If a **Duplicates** step appears, choose "Merge into existing" or "Keep separate" for each project.

**After the import**

- Open each imported project. Review and accept its instructions, then add your files back. To use a project's folder in Chat, add the folder to the project again.
- Open an imported chat and send a message. Click "Trust and resume" when asked.
- Paste your saved memory and instructions into Claude Desktop.
- Reconnect the connectors you use.
- Run the import once more on your organization's cutoff date to pick up newer chats. It won't create duplicates.

## What changes for users

Most day-to-day work stays the same. Chat, Cowork, projects, artifacts, memory, scheduled tasks, file upload, skills, plugins, connectors, and Code are all **[features of Claude Desktop on 3P](../../claude-apps/third-party/claude-desktop/feature-matrix.md)**. The main differences are where work is stored and what admins control. Voice mode, Claude Security, and Claude Tag aren't available, and Claude in Chrome works only with the Enterprise Admin Console.

| Area | What changes | What to tell users |
| --- | --- | --- |
| Where users work | **[There's no mobile or claude.ai web access](../../claude-apps/third-party/claude-desktop/feature-matrix.md)**. Claude runs in the desktop app only. Cowork needs **[macOS 14 or later, or Windows 10 build 19041 or later](../../claude-apps/third-party/claude-desktop/installation.md)**. | Use Claude Desktop on your work computer. After your cutoff date, you won't have the Claude mobile apps or claude.ai. |
| Sign-in | With per-user sign-in, users sign in inside the app through AWS **[IAM Identity Center](../../claude-apps/third-party/claude-desktop/bedrock.md)**, Google or Workforce Identity, or Microsoft Entra ID. With the Enterprise Admin Console, users **[sign in with their work email, restart, then sign in to the provider](../../claude-apps/third-party/claude-desktop/admin-console.md)**. | Expect a new sign-in screen, and expect to sign in again occasionally. |
| History | It's stored on the device. Except for SSH remote sessions and any export or copy that was made, it **[exists only on that device, so deleted history can't be recovered](../../claude-apps/third-party/claude-desktop/data-storage.md)**. | Your history doesn't follow you to another computer. Talk to IT before you change devices. |
| Sharing | **[Sharing between users isn't available](../../claude-apps/third-party/claude-desktop/feature-matrix.md)**. | Share the output file instead of a link to the chat or project. |
| Long tasks and scheduled tasks | Sessions are local. **[The device must be awake](../../claude-apps/third-party/claude-desktop/feature-matrix.md)** to run long processes and scheduled tasks. | Keep your computer on and awake while a task runs. |
| Memory and search | Memory is stored on the device. **[Chat-history search and nightly summaries aren't available](../../claude-apps/third-party/claude-desktop/feature-matrix.md)** in Chat. | In Chat, Claude won't search your past chats. |
| Imported chats | When a user sends the first message in an imported chat, the app asks them to confirm. **[The reply then comes from your configured provider](../../claude-apps/third-party/claude-desktop/import.md)**, not from claude.ai. | Click "Trust and resume" to continue. |
| Web search and fetch | Google Cloud and Microsoft Foundry offer native search. Amazon Bedrock doesn't, so you **[add a search provider](../../claude-apps/third-party/claude-desktop/web-tools.md)**. In Chat and Cowork, fetch reaches only the hosts you allow. | Search may look different, and Claude may only be able to open approved sites. |

> **Note:** **[Unified Claude](../../claude-apps/third-party/claude-desktop/unified-claude.md)** combines Chat and Cowork into one experience. It's on by default in current versions of Claude Desktop, even if you turned Cowork off earlier. Turning it off turns off both Chat and Cowork. Code isn't affected. To keep only Code on, set `desktopHome` to off. If your Enterprise Admin Console settings left only Code on, the console does this for you. Base your screenshots and training on the Unified Claude layout.

## What changes for admins

You take on more after the move. You're now responsible for the cloud account, the device configuration, cost controls, and monitoring.

| Task | How it works in Claude Desktop on 3P |
| --- | --- |
| Where you manage settings | Choose the web-based **[Enterprise Admin Console](../../claude-apps/third-party/claude-desktop/admin-console.md)**, an **[MDM profile](../../claude-apps/third-party/claude-desktop/mdm.md)**, or a **[bootstrap server](../../claude-apps/third-party/claude-desktop/bootstrap.md)**. |
| Identity and groups | In the console, you add users and groups, connect SSO and SCIM, and set permission policies for each group. With MDM or a bootstrap server, you manage access through those tools and your cloud provider's identity tools. See **[Plan identity and sign-in](plan-identity-and-sign-in.md)**. |
| Model access | Model settings and custom roles in your Claude Enterprise organization stay there, so you set model access again in the new configuration. The model picker comes from **[`inferenceModels`](../../claude-apps/third-party/claude-desktop/models.md)**, and **[a console policy can narrow it](../../claude-apps/third-party/claude-desktop/admin-console.md)** for each group. See **[Plan for restricted models and access programs](plan-restricted-models-access-programs.md)**. |
| Cost control | There are no seats and no claude.ai spend limits. In the app, **[`inferenceMaxTokensPerWindow`](../../claude-apps/third-party/claude-desktop/configuration.md#inferencemaxtokensperwindow)** limits each user's tokens per window on each device. It has no effect unless inferenceTokenWindowHours is also set. Cached tokens don't count, so it doesn't cap your provider's bill. Budgets, alerts, and quotas come from your cloud provider. |
| Usage reporting by user or team | Per-user sign-in gives each user an identity at the provider. Shared keys don't. Cost attribution tools differ by provider. The console has optional **[usage analytics](../../claude-apps/third-party/claude-desktop/admin-console.md)**, which is off by default. |
| Monitoring and audit | **[OpenTelemetry export](../../claude-apps/third-party/claude-desktop/telemetry.md)** to your own collector **[covers many capabilities of the Compliance API and Analytics API](../../claude-apps/third-party/claude-desktop/feature-matrix.md)**. It sends metadata only by default. Metadata includes the user's identity and the paths of connected folders. If you turn on skill scanning, a scan summary can quote the skill. You can opt in to prompt and tool content, which goes only to your collector. With the console, you can also turn on the Compliance API to record administrator activity. It starts recording in every organization under the same parent organization, so check what it captures first.<br>Decide what to capture before rollout. An LLM gateway sees model requests and responses, but not session events recorded on the device, such as permission decisions. To include the shell commands Claude runs in the export, **[add `toolDetails`](../../claude-apps/cowork/monitoring.md#security-and-privacy)** to `otlpContentCapture`. Long commands are shortened. Your receiver must **[accept OTLP over HTTP](../../claude-apps/third-party/claude-desktop/telemetry.md#telemetry-for-your-own-collector)** in both protobuf and JSON. If your monitoring platform accepts only its own format, run an OpenTelemetry Collector that forwards to it. |
| Claude Code CLI policy | **[Server-managed settings don't apply](../../claude-code/server-managed-settings.md)** on a cloud provider. Deliver policy by file, macOS profile, or Windows registry. See **[Move Claude Code CLI users](move-claude-code-cli-users.md)**. |

For network hosts, updates, retention on devices, and what the app sends to Anthropic, see **[Installation and setup](../../claude-apps/third-party/claude-desktop/installation.md)**, **[Telemetry and egress](../../claude-apps/third-party/claude-desktop/telemetry.md)**, and **[User identity and local data](../../claude-apps/third-party/claude-desktop/data-storage.md)**.

### Distribute skills and plugins

In Claude Desktop on 3P, you distribute skills and plugins through your configuration. For full details, see **[MCP, plugins, skills, and hooks](../../claude-apps/third-party/claude-desktop/extensions.md)**.

**Use a plugin marketplace (recommended):** Host a marketplace in git or over HTTPS and point to it with `allowedPluginMarketplaces`. You roll out updates by changing one configuration value instead of pushing files to every device. You can also **[set this in the console](../../claude-apps/third-party/claude-desktop/admin-console.md)**.

### Review web search and web fetch

Google Cloud and Microsoft Foundry support native search. On Google Cloud, an organization policy turns it off by default, so allow it there first. Amazon Bedrock doesn't, so you add a search provider. In Cowork and Chat, web fetch reaches only the hosts you list in **[`coworkEgressAllowedHosts`](../../claude-apps/third-party/claude-desktop/configuration.md#allowedegresshosts)**. In Code, that list doesn't block fetches to other hosts. For who sees search queries, and how to limit, log, or turn off search, see **[Web search and web fetch](../../claude-apps/third-party/claude-desktop/web-tools.md)**.

Test web search before rollout on each operating system and each network your users work from, such as the office and home. If you add a search provider, its host **[must be reachable through your firewall and proxy](../../claude-apps/third-party/claude-desktop/web-tools.md#web-search)**. The app **[can't prompt for a proxy username and password](../../claude-apps/third-party/claude-desktop/network-proxy.md#default-behavior)**. If your proxy requires sign-in, such as with NTLM, plan extra testing. You may need a local forwarding proxy on each device that signs in to yours. Another option is a **[remote MCP search server](../../claude-apps/third-party/claude-desktop/web-tools.md#remote-search-mcp)** that you host.

To learn how we approach prompt injection, see **[Mitigating the risk of prompt injections in browser use](../../research/2025/prompt-injection-defenses.md)**, **[How we contain Claude across products](../../engineering/how-we-contain-claude.md)**, and the **[Security](../../claude-code/security.md)** page in the Claude Code docs. For security documents in the Trust Center, see the Security posture section of the **[overview](../../claude-apps/third-party/claude-desktop/overview.md)**.

Read these if they apply to you:

- **[Move Claude Code CLI users](move-claude-code-cli-users.md):** For organizations whose developers use the Claude Code CLI. It covers how policy reaches each device, what carries over, and a checklist for developers.
- **[Plan identity and sign-in](plan-identity-and-sign-in.md):** Every sign-in your users will see, and what to do if you're also changing identity providers (IdPs).
- **[Plan for restricted models and access programs](plan-restricted-models-access-programs.md):** For organizations in the Cyber Verification Program or another access program, or that use custom roles to limit models.
- **[Compare cloud providers](compare-cloud-providers.md):** How Amazon Bedrock, Google Cloud, and Microsoft Foundry differ on data handling, sign-in, web search, and public sector needs.

## Decisions to make before your pilot

These choices set your configuration and what users experience. Start with these four, because they affect the pilot most.

| Decision | Options | What to consider |
| --- | --- | --- |
| 1. Which provider to use | Amazon Bedrock, Google Cloud's Agent Platform, Microsoft Foundry, or your own LLM gateway | Your existing cloud agreements and identity setup, who processes conversation data, native web search, data residency options, and public sector needs. Compare them in **[Compare cloud providers](compare-cloud-providers.md)**. |
| 2. How configuration reaches devices | **[Enterprise Admin Console](../../claude-apps/third-party/claude-desktop/admin-console.md)**, **[MDM](../../claude-apps/third-party/claude-desktop/mdm.md)**, or a **[bootstrap server](../../claude-apps/third-party/claude-desktop/bootstrap.md)** | Choose this early, and evaluate the console first. You don't run a server or push a profile for each change.<br>**Console:** It gives you SSO, SCIM, policies for each group, and **[Claude in Chrome](../../claude-apps/third-party/claude-desktop/feature-matrix.md)**. It needs `api.anthropic.com` at every launch, and users hold an Anthropic account for sign-in. Sign-in also needs `claude.ai`, `hcaptcha.com`, and `*.hcaptcha.com`. If a device **[can't reach `api.anthropic.com` at launch](../../claude-apps/third-party/claude-desktop/admin-console.md#limitations)**, the app can't connect to your provider until it can. The inference connection applies to the whole organization.<br>**MDM:** It doesn't need `api.anthropic.com` to get its configuration, or an Anthropic account to sign in, though **[other features can use that host](../../claude-apps/third-party/claude-desktop/telemetry.md#hosts-to-allow-on-your-firewall)**. Settings for different groups mean separate profiles. Each change means pushing an updated profile. If another team runs your MDM, agree on how quickly it can deploy one.<br>**Bootstrap server:** You host and run it. If it's **[unreachable when the app launches](../../claude-apps/third-party/claude-desktop/bootstrap.md#availability)**, the app has no inference provider until it recovers, so run it across multiple replicas or regions.<br>**Your own tool:** If you build a tool to deliver settings, you also maintain and version it. If it writes to the **[local configuration file](../../claude-apps/third-party/claude-desktop/configuration-format.md#which-configuration-source-applies-on-a-device)**, users can edit those settings.<br>**In all cases:** Deliver your main configuration one way per device. On Claude Desktop 2.37337.0 or later, a user who signs in to any organization that uses the console can **[move a device off a managed profile](../../claude-apps/third-party/claude-desktop/admin-console.md#manage-your-deployment)**. To prevent that, set `deploymentMode` to `3p` in the profile (devices before 4.16336.0 also need `disableDeploymentModeChooser`). To allow only your organization, set `forceLoginOrgUUID`, which can be used alongside the console. |
| 3. How users authenticate to the provider | Per-user sign-in inside the app, a credential helper, your own authenticating proxy or gateway, or a shared key | Per-user sign-in gives each user an identity at the provider. Shared keys (bearer token, service account key, API key) are for a proof of concept with a single team. See the setup guide for **[Bedrock](../../claude-apps/third-party/claude-desktop/bedrock.md)**, **[Google Cloud](../../claude-apps/third-party/claude-desktop/vertex.md)**, or **[Foundry](../../claude-apps/third-party/claude-desktop/foundry.md)**. The console **[doesn't offer static keys or bearer tokens](../../claude-apps/third-party/claude-desktop/admin-console.md)**. |
| 4. What users can import | Open import, or **[`allowedOrganizationUuids`](../../claude-apps/third-party/claude-desktop/configuration-changelog.md)** set to your organization's ID | With the list set, users import by sign-in only, and only from the organizations you list. Personal accounts are refused. Import from a file and from earlier sessions on the computer is turned off. The list needs Claude Desktop 2.26454.0 or later, and earlier releases ignore it. Decide whether users who used personal accounts for work should bring that history in. |

Then settle the rest:

- Which parts of the app each group gets: **[Unified Claude](../../claude-apps/third-party/claude-desktop/unified-claude.md)**, which combines Chat and Cowork, and Code.
- Which permission modes users get. Agree on this with your security team before rollout. If users must approve every action, they may start to approve without reading, so decide which actions need a prompt. Decide on **[Auto mode](../../claude-apps/third-party/claude-desktop/configuration.md#automodeenabled)**, which new Code sessions normally start in unless you turn it off, **[bypass permissions mode](../../claude-apps/third-party/claude-desktop/configuration.md#disablebypasspermissionsmode)**, and **[which tools always ask](../../claude-apps/third-party/claude-desktop/configuration.md#builtintoolpolicy)**.
- How web search works. See **Review web search and web fetch**.
- How to control cost: the in-app **[token cap](../../claude-apps/third-party/claude-desktop/configuration.md#inferencemaxtokensperwindow)**, plus your provider's budgets, alerts, and quotas.
- What **[telemetry](../../claude-apps/third-party/claude-desktop/telemetry.md)** to send to Anthropic and to your own collector.
- How to handle data on devices: **[retention and legal hold](../../claude-apps/third-party/claude-desktop/data-storage.md)**, and session export for device changes. For a legal hold, set the chat, Cowork, and Code retention periods to 3650 days for the users on hold. The `sessionRetentionHold` setting no longer works. If you relied on it, set these periods now, because Claude Desktop can permanently delete those users' idle sessions.
- How to **configure Claude Code CLI users**.
- When to **make any IdP change**: before the first wave moves, between waves, or after the last import.
- What to do about **restricted models and access programs**: turn them on for the cloud account, keep some Claude Enterprise seats for that work, or stop using them.

## Plan your move

We recommend moving in **waves**, one set of users at a time, with an **overlap period** when both Claude Enterprise and Claude Desktop on 3P are running. Set a clear cutoff date, and give each user a short checklist to finish before they move. Keep claude.ai available until the last wave has imported.

### Phase 1: Plan for migration

**Who's involved:** AI program lead, IT, and your Anthropic account team

- Make the choices listed in **Decisions to make before your pilot**.
- Name one owner each for the cloud account, device management, identity, network, and communications and training.
- List what's in your Claude Enterprise organization: users, shared projects, skills your organization provides, and connectors in use.
- List the users who rely on the Claude mobile apps or on claude.ai in a browser, such as executives who work from a phone or tablet. Claude Desktop on 3P **[has neither](../../claude-apps/third-party/claude-desktop/feature-matrix.md)**, so decide whether those users keep Claude Enterprise seats.
- Agree on how you'll measure success, the order of your waves, and your cutoff date for claude.ai.
- Count who uses the Claude Code CLI. Note the server-managed settings, cloud sessions, and claude.ai connectors they depend on.
- List every sign-in your users will see, and note any IdP change planned for the same period. See **[Plan identity and sign-in](plan-identity-and-sign-in.md)**.
- List the access programs, restricted models, and custom roles you use today. See **[Plan for restricted models and access programs](plan-restricted-models-access-programs.md)**.

### Phase 2: Set up the new environment

**Who's involved:** cloud, device management, network, and identity admins

- Enable or deploy the models with your provider, grant the inference role, and request enough quota for your users. Follow your provider's setup guide, linked in **[Compare cloud providers](compare-cloud-providers.md)**.
- Connect your IdP to the cloud provider and test sign-in with a small group.
- Run the **[Cowork readiness check](../../claude-apps/third-party/claude-desktop/installation.md)** on each hardware model. Cowork needs hardware virtualization and, on Windows, the Virtual Machine Platform feature.
- Package the app and test automated deployment with the team that manages your devices. Allow time for this work. On Windows, use the `.msix` package, which Cowork requires. **[Installing it needs administrator rights](../../claude-apps/third-party/claude-desktop/installation.md#install-the-app)**.
- Build the configuration in the console, or build it in the app and export it for MDM. Plan for the latest Claude Desktop release on every device.
- Decide which settings users shouldn't change, and set each one before the first user signs in. For example, Code offers Auto mode unless you set **[`autoModeEnabled`](../../claude-apps/third-party/claude-desktop/configuration.md#automodeenabled)** to `false`. Deliver these settings from the console, an MDM profile, or a bootstrap server, because **[users can edit the local configuration file](../../claude-apps/third-party/claude-desktop/configuration-format.md#which-configuration-source-applies-on-a-device)**. The console alone doesn't keep a device on your settings. To enforce them, also **[deploy `forceLoginOrgUUID`](../../claude-apps/third-party/claude-desktop/admin-console.md#manage-your-deployment)** in a machine-level managed profile. The key limits which organizations users can sign in to in Claude Desktop, so list your Enterprise Admin Console organization and every other organization they still need during the overlap period. Then check on a test device which settings users can still change. With MDM, confirm that the in-app configuration window **[opens read-only](../../claude-apps/third-party/claude-desktop/installation.md#verifying-the-deployment)**. On Windows, a misspelled value also locks the window, so compare each value in the diagnostic report's `managed-config.txt` with the value you set.
- Open the **[required network hosts](../../claude-apps/third-party/claude-desktop/telemetry.md)**, and allow the app in your endpoint security tools by its **[signing identity](../../claude-apps/third-party/claude-desktop/installation.md)**.
- Configure connectors, the plugin marketplace, web search, the banner, the token cap, and OpenTelemetry export.
- Set up model access rules at the provider and in the app's model list.
- Set budget alerts with your provider, and turn on cost attribution before the first user signs in.
- For CLI users, deploy Claude Code managed settings with the provider variables, pinned models, model limits, and `allowedProviders`. See **[Move Claude Code CLI users](move-claude-code-cli-users.md)**.
- If you hold an access program grant, link the cloud account in the Verification Portal and turn on access. Allow for the lead time.

### Phase 3: Prepare your existing users

**Who's involved:** Owner, Primary Owner, and communications lead

- Turn on member data export and the import wizard. See **Turn on import**.
- Choose any optional import settings, such as the import prompt, the organization allowlist, and rollout by group.
- Confirm that devices can reach the **[hosts that sign-in import needs](../../claude-apps/third-party/claude-desktop/telemetry.md)**.
- Have the Primary Owner run an **[organization export](../team-security/export-your-organization-data.md)** for your records. The download link expires after 24 hours and may work only once, so download the file right away.
- Send each wave the **Checklist for users**, along with your cutoff date.
- Send developers the **Checklist for developers**, so they pull down cloud sessions before the cutoff date.
- Postpone any changes to the claude.ai SSO connection and SCIM directory until the last import, or schedule the switch between waves.

### Phase 4: Run a pilot, then move in waves

**Who's involved:** device management, your champions, and your Anthropic account team

- **[With MDM or a bootstrap server,](../../claude-apps/third-party/claude-desktop/mdm.md) [deploy the configuration first, then the app](../../claude-apps/third-party/claude-desktop/mdm.md)**, so users open the app directly into Claude Desktop on 3P. With the console, **[save the configuration first, then have users install the app and sign in](../../claude-apps/third-party/claude-desktop/installation.md)**.
- Check a device with **Help > Troubleshooting > Generate Diagnostic Report**. In the exported file, **[`deployment-mode.txt`](../../claude-apps/third-party/claude-desktop/installation.md)** shows whether the app is in third-party mode.
- Pilot with a mix of roles. Where they apply, include a CLI developer, a user of each restricted model, and a user from each identity group.
- Test the import, each connector, web search on each network users work from, the Primary Owner's history, and what users see when a request is flagged. Also test resuming a CLI session, cost reporting by user, and how spend appears in your provider's billing console.
- Fix what the pilot finds and update your user guide. Then move each wave, with launch training and office hours.
- For each wave, track how many users have installed the app, signed in, imported, and are still active in week two. The **[`desktop_claude_ai_import`](../../claude-apps/cowork/changelog.md)** event in your telemetry is logged for each claude.ai history import. Users can import more than once, so count distinct users. It's an info-level event, so set `otlpDesktopLogLevel` to `info` to receive it.

### Phase 5: Wind down Claude Enterprise

**Who's involved:** Primary Owner, identity admins, and network admins

- On the cutoff date, have users finish their work in claude.ai and run the import one last time. Do this before you block claude.ai on your network, because sign-in import needs it. If you use the console, **[don't block `claude.ai`, `api.anthropic.com`, or the `hcaptcha.com` hosts](../../claude-apps/third-party/claude-desktop/admin-console.md#deploy-with-enterprise-admin-console)**. Limit `claude.ai` and `api.anthropic.com` to your organizations with Tenant Restrictions instead. With MDM or a bootstrap server, the app also **[reads its update feed](../../claude-apps/third-party/claude-desktop/telemetry.md#hosts-to-allow-on-your-firewall)** from `claude.ai` and `api.anthropic.com` by default. Before you block them, set `updateViaUpdatesHost` to `true` and allow `releases.claude.com`, or turn off auto-update and distribute new versions yourself. In Code sessions, Web Fetch checks each domain with `api.anthropic.com` and refuses the fetch if it can't, so also set `skipWebFetchPreflight` to true before you block that host. Keep admin access after the cutoff date, so you can run final exports and remove users.
- Keep users in the new deployment. With MDM or a bootstrap server, set **[`deploymentMode`](../../claude-apps/third-party/claude-desktop/mdm.md#restrict-a-device-to-one-deployment-mode)** to `3p` in the managed profile that sets your provider or bootstrap keys (Claude Desktop 4.16336.0 or later). Until every device has updated, also set `disableDeploymentModeChooser` to `true` in the profile and, with a bootstrap server, in its response. Don't set either key on devices that use the console. With the console, turn on **[Require this organization in Claude Desktop](../../claude-apps/third-party/claude-desktop/admin-console.md#manage-your-deployment)** so members of both organizations must switch. That setting doesn't enforce sign-in. To enforce it, remove your Claude Enterprise organization's ID from `forceLoginOrgUUID` after the last wave has moved, except for users who keep Claude Enterprise.
- For CLI users, narrow `allowedProviders` to the new provider, except on computers where users stay signed in to claude.ai in Claude Desktop, and retire your server-managed settings.
- Control personal accounts on your domain and network with **[Restrict organization creation](../identity-sso/set-up-single-sign-on-sso.md)** and **[Tenant Restrictions](../team-security/enforce-network-level-access-control.md)**. If you use the console, include the new organization's ID in the allowed list.
- Run a final organization export and **[audit log export](../team-security/access-audit-logs.md)**. A removed user's data **[is still included in the Primary Owner's exports](../team-security/data-of-removed-members.md)**.
- Some work may have to stay on Claude Enterprise, for example under an access program your cloud provider doesn't support yet, or for users who need the mobile apps. If so, keep those seats and reduce the size of the organization instead of closing it.
- Remove users. With SCIM, users you remove from your IdP app **[are removed automatically](../identity-sso/set-up-jit-or-scim-provisioning.md)**. With JIT, they stay in your member list until an admin removes them. A user you remove only in Claude is added again the next time they log in with SSO. If your Enterprise Admin Console organization shares the SCIM directory, check how removing users from the IdP app affects it first. Removed users **[lose access immediately](manage-members-team-enterprise-plans.md)**, but removal **[doesn't delete their account or data](../team-security/data-of-removed-members.md)**.
- To clear stored data sooner, you can shorten your **[custom data retention period](../team-security/configure-custom-data-retention-controls.md)**. Anything outside the new period is scheduled for permanent deletion as soon as you save, so finish your exports first. The minimum period is 30 days, and it doesn't cover the memory of users you've already removed. Chats in projects follow the project retention period instead, and artifacts published with a public link aren't deleted.
- Before you close anything, confirm with your Anthropic account team which domain and SSO settings the new deployment still relies on. Then talk to them about ending the plan. To delete the organization, the Primary Owner **[sends a request to Support](../team-security/data-of-removed-members.md)**.

## Get help

After the move, contact your cloud provider about the inference service, and contact us about the desktop app and your rollout.

| Topic | Who to contact |
| --- | --- |
| Inference service, model access, quotas, and cloud billing | Your cloud provider: **[AWS Support or your AWS account manager](../amazon-bedrock/amazon-bedrock-contact-customer-support.md)**, **[Google Cloud support](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/support/getting-support)**, or **[Microsoft Support](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/claude-models-hosting-comparison)** |
| Installing or configuring Claude Desktop | Your Anthropic account team. **[Generate a diagnostic report](../../claude-apps/third-party/claude-desktop/installation.md)** first and send the file. Conversations aren't included, but log lines can quote text from a file, a message, or a tool's output, so review the files before you send them. |
| Setting up an Enterprise Admin Console organization | **[Your Anthropic account team](../../claude-apps/third-party/claude-desktop/admin-console.md)** |
| Deleting a removed user's data, or deleting the organization | **[Anthropic Support](../team-security/data-of-removed-members.md)**. The Primary Owner must request organization deletion. |
| Claude Code CLI problems on a cloud provider | Your Anthropic account team. Run `/feedback` first. On a cloud provider, it **[writes a local archive](../../claude-code/data-usage.md)**, and nothing leaves the computer until you send that file. |
| Nobody can sign in to claude.ai after an IdP change | **[Anthropic Support](../identity-sso/set-up-single-sign-on-sso.md)**, from an Owner's or Primary Owner's email address |
| Access programs and restricted models | The **[Verification Portal](../safeguards/cyber-verification-program.md)** for applications and linked cloud accounts. **[Your Anthropic account team](../privacy-legal/covered-models.md)** for limited-availability models and grants. |
| Planning your rollout | **[Your Anthropic account team](../../blog/2026/claude-desktop-aws-google-cloud-foundry.md)** |

## Related resources

- **[Claude Desktop on 3P overview](../../claude-apps/third-party/claude-desktop/overview.md)**
- **[Feature comparison](../../claude-apps/third-party/claude-desktop/feature-matrix.md)**
- **[Import history from claude.ai](../../claude-apps/third-party/claude-desktop/import.md)**
- **[Installation and setup](../../claude-apps/third-party/claude-desktop/installation.md)**
- **[Deploy with Enterprise Admin Console](../../claude-apps/third-party/claude-desktop/admin-console.md)**
- **[Configuration reference](../../claude-apps/third-party/claude-desktop/configuration.md)**
- **[Enterprise deployment overview for Claude Code](../../claude-code/third-party-integrations.md)**
- **[Export your organization's data](../team-security/export-your-organization-data.md)**
- **[Switching to a different Identity Provider (IdP)](../identity-sso/switch-different-identity-provider-idp.md)**
- **[Cyber Verification Program](../safeguards/cyber-verification-program.md)**
- **[Covered Models](../privacy-legal/covered-models.md)**
- **[Migrate Claude Desktop from a cloud provider to Claude Enterprise](../../claude-apps/third-party/claude-desktop/move-to-claude-enterprise.md)**
