---
title: "Deploy managed settings - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/managed-settings"
category: "13-Enterprise-Admin"
fetched_at: "2026-12-24T06:23:54Z"
last_modified: "Thu, 24 Dec 2026 06:09:10 GMT"
tags: ["claude-code", "enterprise"]
---

## On this page

Back to top

- [Deploy a managed settings file](#deploy-a-managed-settings-file)
- [Choose a delivery mechanism](#choose-a-delivery-mechanism)
  - [Where and when a policy applies](#where-and-when-a-policy-applies)
  - [Where each mechanism stores the policy](#where-each-mechanism-stores-the-policy)
  - [Split a file-based policy across teams](#split-a-file-based-policy-across-teams)
- [How Claude Code combines managed sources](#how-claude-code-combines-managed-sources)
  - [When an admin document counts as present](#present-admin-documents)
  - [Keys read from every admin source](#keys-read-from-every-admin-source)
  - [Which managed source supplies login keys](#which-managed-source-supplies-login-keys)
  - [Compose every managed source](#compose-every-managed-source)
  - [Compute the policy with a helper program](#compute-the-policy-with-a-helper-program)
  - [Let an embedding host add policy](#let-an-embedding-host-add-policy)
  - [Keep Cowork folder access when only managed rules apply](#keep-cowork-folder-access-when-only-managed-rules-apply)
  - [What a developer can change](#what-a-developer-can-change)
- [Check that a policy is in force](#check-that-a-policy-is-in-force)
  - [Read the source in /status](#read-the-source-in-%2Fstatus)
  - [Find entries Claude Code dropped](#find-entries-claude-code-dropped)
  - [Keys that fail closed](#keys-that-fail-closed)
  - [Invalid values inside sandbox](#invalid-values-inside-sandbox)
- [Keys only a managed source can set](#keys-only-a-managed-source-can-set)
- [Turn telemetry off for your organization](#turn-telemetry-off-for-your-organization)
- [See also](#see-also)

Setup and access

# Deploy managed settings

Copy pageCopy page

Deploy managed settings to every developer’s machine: delivery mechanisms per OS, how Claude Code combines managed sources, and how to verify enforcement.

Copy pageCopy page

Managed settings are the settings your organization deploys to every developer’s machine. Claude Code applies them above every other level, so no user, project, local, or `--settings` value overrides them, apart from a few [security-sensitive exceptions](../02-Claude-Code-CLI/settings.md#exceptions-to-managed-settings-precedence) where a stricter value from a lower level still counts. This page is for the administrator who deploys managed settings or debugs why one isn’t applying. To decide what to enforce, start with the [Decide what to enforce](admin-setup.md#decide-what-to-enforce) table. For the claude.ai console path, see [Server-managed settings](server-managed-settings.md). For which file a developer’s own values go in, see [Settings](../02-Claude-Code-CLI/settings.md).

## [](#deploy-a-managed-settings-file)Deploy a managed settings file

This is the quickest way to put a policy on each machine: a `managed-settings.json` file. If you haven’t picked how to deliver managed settings yet, or your devices are under MDM or developers run cloud sessions, read [Choose a delivery mechanism](#choose-a-delivery-mechanism) first.

1

Write managed-settings.json

Write a `managed-settings.json` file that contains the keys you’ve decided to enforce, in the same JSON shape as `settings.json`. The [Decide what to enforce](admin-setup.md#decide-what-to-enforce) table lists the keys behind each control, and each entry in the [settings reference](../02-Claude-Code-CLI/settings-reference.md) says whether a managed source can set it.This file adds two [`Read` deny rules](../02-Claude-Code-CLI/permissions.md#read-and-edit) and turns off `bypassPermissions` mode. It also limits which [permission rules](../02-Claude-Code-CLI/settings-reference.md#allowmanagedpermissionrulesonly) from user, project, and local files and from `--allowedTools` apply:

managed-settings.json

```python
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./secrets/**)"
    ],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedPermissionRulesOnly": true
}
```

For a fuller example that shows the shape of more managed keys, including the login method, models, MCP servers, and marketplaces, see [An organization’s managed settings](../02-Claude-Code-CLI/settings-example.md#an-organizations-managed-settings).

2

Place the file on each machine

Save the file as `managed-settings.json` in the system directory for the operating system, using whatever tooling already places files on your fleet:

- **macOS**: `/Library/Application Support/ClaudeCode/managed-settings.json`
- **Linux and WSL**: `/etc/claude-code/managed-settings.json`
- **Windows**: `C:\Program Files\ClaudeCode\managed-settings.json`

3

Confirm the policy applied

On one machine, run `/status` inside Claude Code. The `Setting sources` line shows `Enterprise managed settings (file)`. Roll out to the rest of the fleet after that. [Check that a policy is in force](#check-that-a-policy-is-in-force) covers what to look at when the line doesn’t show `Enterprise managed settings (file)`.

## [](#choose-a-delivery-mechanism)Choose a delivery mechanism

The file in the steps above is one of four ways to get managed settings onto a machine. Every mechanism carries the same policy keys as a `settings.json` file, so the [settings reference](../02-Claude-Code-CLI/settings-reference.md) applies to all of them. A few keys are tied to particular sources, and each entry’s Scope line says which:

- **Delivery controls**: [`policyHelper`](../02-Claude-Code-CLI/settings-reference.md#policyhelper), [`wslInheritsWindowsSettings`](../02-Claude-Code-CLI/settings-reference.md#wslinheritswindowssettings), and [`managedSourcesBehavior`](../02-Claude-Code-CLI/settings-reference.md#managedsourcesbehavior)
- **Gateway login keys**: [`forceLoginGatewayUrl`](../02-Claude-Code-CLI/settings-reference.md#forcelogingatewayurl), [`gatewayInternalNetworks`](../02-Claude-Code-CLI/settings-reference.md#gatewayinternalnetworks), [`inferenceIdpOidc`](../02-Claude-Code-CLI/settings-reference.md#inferenceidpoidc), and the `"gateway"` value of [`forceLoginMethod`](../02-Claude-Code-CLI/settings-reference.md#forceloginmethod)
- **Sign-in keys**: [`enforceAnthropicSignIn`](../02-Claude-Code-CLI/settings-reference.md#enforceanthropicsignin) and [`allowedAdminConsoleOrgUUIDs`](../02-Claude-Code-CLI/settings-reference.md#allowedadminconsoleorguuids)

With a managed settings file or an MDM profile, everyone it reaches gets one policy. To give one group of developers a different policy, deploy a different file or profile to that group. On an Enterprise plan, you can also [give each group its own configuration](server-managed-settings.md#give-groups-different-settings) in server-managed settings. A self-hosted [Claude apps gateway](claude-apps-gateway.md) delivers managed settings per IdP group. When more than one mechanism delivers a policy to the same machine, Claude Code by default uses one and ignores the others. [How Claude Code combines managed sources](#how-claude-code-combines-managed-sources) gives the order and the opt-in that applies every source. The MDM and file rows are together called endpoint-managed settings, because the policy is stored on the developer’s device, as opposed to the server-managed row, where Claude Code fetches it. The following table compares the mechanisms by how you deliver them, when Claude Code reads them, and when each one fits:

| Mechanism | How you deliver it | When Claude Code reads it | Use it when |
|:---|:---|:---|:---|
| [Server-managed settings](server-managed-settings.md) | In the claude.ai admin console, or on a self-hosted [Claude apps gateway](claude-apps-gateway.md) | Fetched at startup and polled hourly; see [changes that need approval](#where-and-when-a-policy-applies) | You want one place to change policy for a claude.ai organization without touching each machine |
| MDM or OS-level policy | As a macOS configuration profile or a Windows `HKLM` registry value, through Jamf, Intune, Group Policy, or a similar tool; see [where each mechanism stores the policy](#where-each-mechanism-stores-the-policy) | Read at startup and checked for changes every 30 minutes | You already manage devices with MDM or Group Policy |
| File-based | As `managed-settings.json` in a system directory on each machine; see [where each mechanism stores the policy](#where-each-mechanism-stores-the-policy) | Read at startup and reloaded when a file changes | Machines without MDM, Linux hosts, or images you build yourself |
| HKCU registry | As a Windows `HKCU` registry value; see [where each mechanism stores the policy](#where-each-mechanism-stores-the-policy) | Read at startup and checked for changes every 30 minutes; see [when Claude Code selects it](#how-claude-code-combines-managed-sources) | You can’t write the machine-level `HKLM` key |

Starter templates for Jamf, Iru, Intune, and Group Policy are in the [MDM examples repository](https://github.com/anthropics/claude-code/tree/main/examples/mdm). If your organization has the [HIPAA configuration](../02-Claude-Code-CLI/hipaa-setup.md#deploy-managed-settings) applied, see `settings-hipaa.json` and `README-hipaa.md` in the [settings examples repository](https://github.com/anthropics/claude-code/tree/main/examples/settings) for a fuller `managed-settings.json` with sandboxing, a network allowlist, credential protections, and local data retention. For managed MCP servers, which you deploy alongside any of these through `managed-mcp.json` or provide through the [`managedMcpServers`](../02-Claude-Code-CLI/settings-reference.md#managedmcpservers) key, see [Managed MCP configuration](../06-MCP-Tools/General/managed-mcp.md).

### [](#where-and-when-a-policy-applies)Where and when a policy applies

A deployed policy reaches the developer’s sessions as follows:

- **Surfaces**: on the developer’s machine, the terminal, the VS Code and JetBrains extensions, the desktop app’s Code tab, and [Agent SDK](../05-Agent-SDK/agent-sdk-typescript.md) sessions read all of these sources. Agent SDK sessions load managed settings even when `settingSources` excludes the user, project, and local files.
- **Cloud sessions**: a session in an Anthropic-hosted environment doesn’t read a device’s MDM profile or file, so policy for it has to come from server-managed settings. A session in a [self-hosted environment](self-hosted-environments.md) also reads the managed settings file in its runner image, by default only when server-managed settings deliver no policy key, apart from the [keys Claude Code reads from every admin source](#keys-read-from-every-admin-source). [How Claude Code combines managed sources](#how-claude-code-combines-managed-sources) covers the opt-in that applies both.
- **Claude Tag sessions**: [Claude Tag](https://claude.com/docs/claude-tag/overview) sessions run in cloud environments but don’t receive server-managed settings. In a [self-hosted environment](self-hosted-environments.md), they still read the managed settings file in the runner image. Configure Claude Tag itself in the [Claude Tag admin settings](https://claude.com/docs/claude-tag/admins/customize).
- **Cowork sessions**: [Cowork](https://claude.com/docs/cowork/overview) in the Claude Desktop app runs its sessions on Claude Code. In a Cowork session, Claude Code never fetches server-managed settings from the claude.ai admin console, even when the user signs in with a Team or Enterprise account, so which policy applies depends on where the session runs:
  - **On the user’s machine**: by default, Claude Code in a Cowork session reads the MDM or OS-level policy and the managed settings file on that device, so deploy policy there.
  - **In a full VM sandbox**: when your Claude Desktop managed configuration sets [`requireCoworkFullVmSandbox`](https://claude.com/docs/third-party/claude-desktop/configuration#requirecoworkfullvmsandbox), Claude Code runs inside a virtual machine where the device’s MDM policy and managed settings file aren’t present.
  - **Remote Cowork sessions**: these run on Anthropic-managed VMs, where Claude Code has no device policy to read.

  In each case, claude.ai applies the admin console’s [`strictKnownMarketplaces`](../02-Claude-Code-CLI/settings-reference.md#strictknownmarketplaces) and [`blockedMarketplaces`](../02-Claude-Code-CLI/settings-reference.md#blockedmarketplaces) lists when anyone adds a marketplace from a git repository on claude.ai or from Cowork’s **Customize** or **Plugins** page. [How restrictions work](../08-Plugins-Skills/plugins-org.md#restrict-what-users-can-install) describes that check. The [surface coverage](../02-Claude-Code-CLI/model-config.md#surface-coverage) table compares Cowork with the other surfaces. If you set [`browserExternalPageTools`](../02-Claude-Code-CLI/settings-reference.md#browserexternalpagetools) or [`disableBrowserExternalNavigation`](../02-Claude-Code-CLI/settings-reference.md#disablebrowserexternalnavigation), you also [restrict the desktop app’s built-in browser](../16-Mobile-Desktop/desktop.md#external-browsing-settings-also-apply-to-cowork-and-chat) in chat and in local, full VM sandbox, and remote Cowork sessions. The desktop app reads these two keys itself, separately from Claude Code, from the admin console or the device’s MDM policy or managed settings file.
- **Running sessions**: most changes reach a running session on the schedule in the [delivery mechanism table](#choose-a-delivery-mechanism), without a restart.
  - Changes to [`forceRemoteSettingsRefresh`](../02-Claude-Code-CLI/settings-reference.md#forceremotesettingsrefresh), [`requiredMinimumVersion`](../02-Claude-Code-CLI/settings-reference.md#requiredminimumversion), [some server-managed settings](server-managed-settings.md#fetch-and-caching-behavior), and [some user-editable keys](../02-Claude-Code-CLI/settings.md#when-edits-take-effect) take effect at the next session start.
  - A new or changed [`policyHelper`](../02-Claude-Code-CLI/settings-reference.md#policyhelper) entry takes effect at the next launch. If server-managed settings shadow the helper at that launch, the helper runs as soon as a fetch reports those settings removed.
- **Changes that need approval**: a server-managed change that [needs approval](server-managed-settings.md#security-approval-dialogs), such as a hook or an `env` variable, waits for the developer’s approval when Claude Code asks for it. [Security approval dialogs](server-managed-settings.md#security-approval-dialogs) lists sessions that apply the change without asking.

### [](#where-each-mechanism-stores-the-policy)Where each mechanism stores the policy

The keys are the same everywhere, but each mechanism stores them in a different place and shape:

- **Server-managed**: Anthropic’s servers, or your gateway, hold the policy. Claude Code keeps a local cache that it [can apply at startup](server-managed-settings.md#fetch-and-caching-behavior).
- **macOS configuration profile**: the `com.anthropic.claudecode` managed preferences domain. Use the same top-level keys as `managed-settings.json`, with nested settings as dictionaries and lists as plist arrays.
- **Windows HKLM registry**: the JSON as a `REG_SZ` or `REG_EXPAND_SZ` value named `Settings` under `HKLM\SOFTWARE\Policies\ClaudeCode`.
- **File-based**: `managed-settings.json`, an optional `managed-settings.d/` directory, and `managed-mcp.json` in the system directory: `/Library/Application Support/ClaudeCode/` on macOS, `/etc/claude-code/` on Linux and WSL, and `C:\Program Files\ClaudeCode\` on Windows. Claude Code doesn’t read the legacy Windows path `C:\ProgramData\ClaudeCode\managed-settings.json`. You can deploy any of these files as a symbolic link, and Claude Code reads the file the link leads to. The policy still applies when the link leads outside the system directory or Claude Code can’t confirm that it stays inside. A warning naming the file then appears in `/status` and `claude doctor`. To clear the warning, point the link at a target inside the system directory.
- **Windows HKCU registry**: the same `Settings` value under `HKCU\SOFTWARE\Policies\ClaudeCode`.

### [](#split-a-file-based-policy-across-teams)Split a file-based policy across teams

If several teams own parts of one policy, put each part in its own file in `managed-settings.d/`, next to `managed-settings.json` in the same system directory, instead of editing one shared file. Claude Code merges `managed-settings.json` first, then every `*.json` file in the directory in alphabetical order. Name the files with numeric prefixes to control the order, such as `10-telemetry.json` and `20-security.json`. Claude Code ignores hidden files and files that don’t end in `.json`. When two files set the same key, Claude Code combines them by these rules:

- **Single values**, such as `"model": "opus"` or `"cleanupPeriodDays": 7`: the later file’s value replaces the earlier one
- **Lists**, such as `permissions.deny` or `sandbox.network.allowedDomains`: the two lists combine, with duplicates removed
- **Nested blocks**, such as `env` or `sandbox`: the two blocks merge key by key, and each key inside follows these same rules
- **`fallbackModel`**: the later chain replaces the earlier one whole
- **[`extraKnownMarketplaces`](../02-Claude-Code-CLI/settings-reference.md#extraknownmarketplaces) and [`managedMcpServers`](../02-Claude-Code-CLI/settings-reference.md#managedmcpservers)**: a later entry with the same name replaces the earlier one whole
- **[`modelPicker`](../02-Claude-Code-CLI/settings-reference.md#modelpicker)**: the later lineup replaces the earlier one whole

## [](#how-claude-code-combines-managed-sources)How Claude Code combines managed sources

If you set your provider or gateway at claude.ai under [**Organization settings \> Desktop 3P**](https://claude.ai/admin-settings/desktop-deployment), first read [which settings take priority](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code#which-settings-take-priority) in the Enterprise Admin Console guide. When your organization delivers more than one managed source to the same machine, the [`managedSourcesBehavior`](../02-Claude-Code-CLI/settings-reference.md#managedsourcesbehavior) key decides what Claude Code does with the others:

- **`"first-wins"`, the default**: Claude Code uses the highest-ranked source that delivers at least one policy key and ignores the rest rather than merging them, apart from the keys in [Keys read from every admin source](#keys-read-from-every-admin-source). Claude Code shows no warning for the sources it skips; `/status` [names the source it used and the ones it skipped](#read-the-source-in-/status).
- **`"merge"`**: Claude Code applies every admin source that delivers a policy key and combines them by kind of key: on most keys the higher-ranked source’s value applies, lists union, and locks take the strictest value. [Compose every managed source](#compose-every-managed-source) says where to set the key and how each kind of key combines. Requires Claude Code v2.1.242 or later.

Both settings rank the sources the same way. These terms recur in this section:

- **Policy key**: any settings key other than the two control keys, [`wslInheritsWindowsSettings`](../02-Claude-Code-CLI/settings-reference.md#wslinheritswindowssettings) and [`managedSourcesBehavior`](../02-Claude-Code-CLI/settings-reference.md#managedsourcesbehavior). A managed settings file or MDM policy that contains only those doesn’t count, and Claude Code moves on to the next source.
- **Admin source**: one of the first three sources below. The HKCU registry is user-writable and isn’t one.

Claude Code checks the sources in this order, highest priority first:

1.  Remote settings, delivered from claude.ai as [server-managed settings](server-managed-settings.md) or by a [Claude apps gateway](claude-apps-gateway.md). Claude Code can fetch this source when the session meets one of these conditions:
    - It has an [eligible credential](server-managed-settings.md#platform-availability)
    - It signs in to a Claude apps gateway with `/login`
    - It runs in Claude Desktop’s Code tab behind a gateway that [serves that session settings](claude-apps-gateway-config.md#apply-code-settings-in-the-code-tab)

    If you set a provider or `ANTHROPIC_BASE_URL`, [check the fetch outcome on a machine](server-managed-settings.md#verify-settings-delivery) to see whether Claude Code skips this source
2.  MDM or OS-level policies: the macOS plist or the HKLM registry key
3.  Managed settings files, `managed-settings.d/*.json` and `managed-settings.json` merged together
4.  The HKCU registry, on Windows, and on WSL once the HKLM registry or the Windows managed settings file turns [`wslInheritsWindowsSettings`](../02-Claude-Code-CLI/settings-reference.md#wslinheritswindowssettings) on and the HKCU value also sets it. Claude Code selects it only when [no admin document is present above it](#present-admin-documents) and no [host-supplied parent settings](#let-an-embedding-host-add-policy) supply a restrictive key

This diagram shows the ranking, with examples of the cross-source keys Claude Code reads from the first three sources under either setting:

### [](#present-admin-documents)When an admin document counts as present

In the [ranking of managed sources](#how-claude-code-combines-managed-sources), Claude Code doesn’t select the user-writable HKCU registry while an admin document is present above it. A document is present when:

- It sets any policy key to a value other than `null`, even a value Claude Code can’t read
- It is a managed settings file or `managed-settings.d` directory that exists but can’t be read
- It is an HKLM value that is too large to read
- Outside WSL, it is an HKLM value that Windows denies access to

On WSL, `/etc/claude-code` is user-writable as well, and the [`wslInheritsWindowsSettings`](../02-Claude-Code-CLI/settings-reference.md#wslinheritswindowssettings) entry says when the Windows documents stand above it.

### [](#keys-read-from-every-admin-source)Keys read from every admin source

Under the default `"first-wins"` setting, Claude Code reads most keys only from the [source it selected](#how-claude-code-combines-managed-sources), and ignores a value in a lower-ranked source even when the selected source leaves that key unset. A few keys work differently. Claude Code reads them from every admin source, so a lower-ranked MDM policy or managed settings file can still set them when the selected source doesn’t. Claude Code leaves the user-writable HKCU registry out of that scan; when HKCU is the only source and no host supplies parent settings, HKCU applies like any selected source. The cross-source keys include:

- `sandbox.network.allowManagedDomainsOnly` and `sandbox.filesystem.allowManagedReadPathsOnly`: a `true` in any admin source turns the lock on. While a lock is on, Claude Code unions the allowlist it locks, `sandbox.network.allowedDomains` together with `WebFetch(domain:...)` allow rules, or `sandbox.filesystem.allowRead`, across every admin source. Without the lock, Claude Code treats the allowlist like any other key, so under `"first-wins"` an unselected admin source’s allowlist is ignored
- `allowAllClaudeAiMcps`
- `allowManagedMcpServersOnly`: a `true` in any admin source turns the MCP allowlist lock on. While the lock is on, the managed `allowedMcpServers` list comes from the highest-ranked admin source that sets one. A server-managed list replaces a lower source’s list rather than combining with it. The lock blocks servers only when a managed source or [parent settings](#let-an-embedding-host-add-policy) supply an `allowedMcpServers` list. Without the lock, Claude Code reads `allowedMcpServers` from the managed source it applies, so under `"first-wins"` an unselected admin source’s list is ignored. Requires Claude Code v2.1.273 or later
- `deniedMcpServers` and [`disableClaudeAiConnectors`](../02-Claude-Code-CLI/settings-reference.md#disableclaudeaiconnectors): an entry or a `true` in any admin source applies. Requires Claude Code v2.1.273 or later
- [`disableDirectMcpSkills`](../02-Claude-Code-CLI/settings-reference.md#disabledirectmcpskills): a `true` in any admin source turns off skills from MCP servers other than claude.ai connectors. To turn them on, set `false` in the highest-ranked admin source you use. Claude Code ignores a `false` in the HKCU registry. Skills from MCP servers require Claude Code v2.1.331 or later
- The sandbox binary paths `sandbox.bwrapPath` and `sandbox.socatPath`
- The sandbox `ripgrep` binary, [`sandbox.ripgrep`](../02-Claude-Code-CLI/settings-reference.md#sandbox-ripgrep)
- `sandbox.filesystem.disabled` and `sandbox.network.strictAllowlist`
- [`useAutoModeDuringPlan`](../02-Claude-Code-CLI/settings-reference.md#useautomodeduringplan), [`syncClaudeAiSkills`](../02-Claude-Code-CLI/settings-reference.md#syncclaudeaiskills), and [`syncClaudeAiPlugins`](../02-Claude-Code-CLI/settings-reference.md#syncclaudeaiplugins), where a `false` from any admin source turns the behavior off. Each key can only deny:
  - A `false` in the developer’s [user or local settings](../02-Claude-Code-CLI/settings.md#exceptions-to-managed-settings-precedence) can turn the behavior off on their own machine too
  - For `useAutoModeDuringPlan`, a `false` in a user or local file the developer leaves out with an option such as [`--setting-sources`](../02-Claude-Code-CLI/cli-reference.md#cli-flags) doesn’t count. Ignoring a left-out file requires Claude Code v2.1.314 or later
- [`enableArtifact`](../02-Claude-Code-CLI/settings-reference.md#enableartifact), where a `false` from any admin source turns the [Artifact tool](../02-Claude-Code-CLI/artifacts.md) off. A `false` in the developer’s user, project, or local settings turns it off too, and no source turns it back on; see [which lower-level values still count](../02-Claude-Code-CLI/settings.md#exceptions-to-managed-settings-precedence). Requires Claude Code v2.1.242 or later
- [`maxEffortLevel`](../02-Claude-Code-CLI/settings-reference.md#maxeffortlevel), where the lowest cap in any admin source applies. If a developer sets a lower cap in their own settings or with `--settings`, Claude Code applies that one; no source can raise the cap. Requires Claude Code v2.1.267 or later
- A commit-trailer opt-out in `attribution`, or in the deprecated `includeCoAuthoredBy`, from any tier
- [`forceRemoteSettingsRefresh`](server-managed-settings.md)
- `env`, merged per variable across the admin sources: each variable comes from the highest-priority source that defines it, so lower sources fill in variables the higher ones leave unset. A few variables follow their own rules; [Per-key exceptions across managed sources](server-managed-settings.md#per-key-exceptions-across-managed-sources) names each one. Requires Claude Code v2.1.223 or later. Before v2.1.223, Claude Code applied the selected source’s whole `env` block only

[`allowedProviders`](../02-Claude-Code-CLI/settings-reference.md#allowedproviders) has its own rule: its entry’s Scope note says how a list set on the machine combines with a server-managed one. Requires Claude Code v2.1.285 or later. To see when a `customHeadersHelper` command in a machine’s managed settings takes precedence over server-managed settings, read [that key’s Scope note in the settings reference](../02-Claude-Code-CLI/settings-reference.md#customheadershelper). When an admin source sets `allowManagedMcpServersOnly` or an `allowedMcpServers` list and that value isn’t the one in force, `/status` and `claude doctor` name that source and key.

#### [](#which-managed-source-supplies-login-keys)Which managed source supplies login keys

On a machine with an MDM policy or managed settings file, Claude Code takes the login keys from that policy or file, even for a key [remote settings](#how-claude-code-combines-managed-sources) also set. Settings from the claude.ai admin console are remote settings, so set login keys such as [`forceLoginOrgUUID`](../02-Claude-Code-CLI/settings-reference.md#forceloginorguuid) in the MDM policy or file. If a machine has both an MDM policy and a managed settings file, use the MDM policy. When that policy sets any [policy key](#how-claude-code-combines-managed-sources), Claude Code ignores login keys in the file, [even under `managedSourcesBehavior: "merge"`](#compose-every-managed-source). The login keys are:

- `forceLoginOrgUUID` and `forceLoginMethod` set to `"claudeai"` or `"console"`: if the policy or file omits either key, the value in remote settings applies. Until every client runs v2.1.299 or later, set the keys in [server-managed settings](server-managed-settings.md) from claude.ai as well
- The [gateway login keys](#choose-a-delivery-mechanism): Claude Code doesn’t use a value in remote settings for the gateway sign-in
- [`allowedAdminConsoleOrgUUIDs`](../02-Claude-Code-CLI/settings-reference.md#allowedadminconsoleorguuids): Claude Code ignores a value in remote settings

### [](#compose-every-managed-source)Compose every managed source

To have Claude Code apply every [admin source](#how-claude-code-combines-managed-sources) your organization delivers, set [`managedSourcesBehavior`](../02-Claude-Code-CLI/settings-reference.md#managedsourcesbehavior) to `"merge"` in the highest-ranked source you deploy. Claude Code reads the key only from the highest-ranked source that carries either that key or a [policy key](#how-claude-code-combines-managed-sources). For a machine that doesn’t receive server-managed settings, set the key in its MDM profile too. Requires Claude Code v2.1.242 or later. Under `"merge"`, Claude Code adds a lower source’s list entries, such as `permissions.allow` rules and hooks, to the policy. Turn it on only when every source ranked below your highest one is under an administrator’s control. The user-writable HKCU registry takes no part in the merge. This table shows how Claude Code combines keys under `"merge"`:

| Kind of key | How Claude Code combines it | Examples |
|:---|:---|:---|
| Lists | Combines the entries from every source | `permissions.allow`, `hooks`, `sandbox.network.allowedDomains`, `deniedMcpServers`, `deniedModels` |
| Locks | Applies the strictest value any source sets; a looser value applies only from the highest-ranked source | `allowManagedHooksOnly`, `permissions.disableBypassPermissionsMode`, `crossSessionInbound`, `availableModelsMatch` |
| Restriction allowlists | Takes the list whole from the highest-ranked source that sets it, without adding entries from lower sources | `availableModels`, `allowedMcpServers`, `strictKnownMarketplaces`, `allowedChannelPlugins`, and the `fallbackModel` chain |
| Values taken whole | Takes the value whole from the highest-ranked source that sets it, without combining entries or fields from lower sources | `sandbox.credentials.awsPairs`, `sandbox.ripgrep` |
| Provided MCP servers | Combines the server names from every source; when two sources set the same name, applies the higher-ranked source’s whole entry | `managedMcpServers` |
| Keys read from the highest-ranked source only | Ignores the key in every lower source, including when the highest-ranked source leaves it unset | `modelPicker`, `permissions.defaultMode`, and credential helpers such as `apiKeyHelper`. For the exception that applies to `customHeadersHelper`, see [its Scope note](../02-Claude-Code-CLI/settings-reference.md#customheadershelper). |
| `env` | Merges per variable across admin sources under either setting, as [Keys read from every admin source](#keys-read-from-every-admin-source) describes |  |
| Login keys | Under either setting, takes them from the MDM policy or managed settings file, whichever is the higher-ranked one carrying a [policy key](#how-claude-code-combines-managed-sources), [ahead of remote settings](#which-managed-source-supplies-login-keys) | `forceLoginOrgUUID`, `forceLoginMethod`, and the [gateway login keys](#choose-a-delivery-mechanism) |
| Other strings, numbers, and Booleans | Takes the value from the highest-ranked source that sets it | `model`, `cleanupPeriodDays` |

The [`managedSourcesBehavior` entry](../02-Claude-Code-CLI/settings-reference.md#managedsourcesbehavior) names every restriction allowlist key. To confirm which sources combined on a machine, [read the `Setting sources` line in `/status`](#read-the-source-in-/status).

### [](#compute-the-policy-with-a-helper-program)Compute the policy with a helper program

A [`policyHelper`](../02-Claude-Code-CLI/settings-reference.md#policyhelper) is an executable your MDM policy or managed settings file names, and Claude Code runs it to compute managed settings at startup. When the selected source configures one and the helper emits a `managedSettings` object, that output changes what Claude Code reads:

- **The emitted `managedSettings` object is the only managed settings for the session**, including for [keys otherwise read from every admin source](#keys-read-from-every-admin-source), apart from [a few keys](../02-Claude-Code-CLI/settings-reference.md#write-the-helper-output)

For which helper runs fail, and what Claude Code does when one does, see [Helper failures](../02-Claude-Code-CLI/settings-reference.md#helper-failures).

### [](#let-an-embedding-host-add-policy)Let an embedding host add policy

When another application launches Claude Code, such as Claude Desktop, an IDE extension, or an Agent SDK app, that host can pass its own managed settings through the SDK `managedSettings` option. Claude Code calls these parent settings. By default, Claude Code ignores parent settings whenever an admin source is present: server-managed settings, an MDM or OS-level policy, or a managed settings file. To have Claude Code merge parent settings alongside an admin source, set [`parentSettingsBehavior`](../02-Claude-Code-CLI/settings-reference.md#parentsettingsbehavior) to `"merge"` in the highest-priority managed source; Claude Code reads the key from that source only. Claude Code then keeps only the host’s values that restrict what Claude can do, with one gap to know about: unless you also set the `allowManaged*Only` locks, the host’s permission allow rules and sandbox allowlists still apply. See [Restrict parent settings](claude-apps-gateway.md#restrict-parent-settings) for the locks. A [`policyHelper`](../02-Claude-Code-CLI/settings-reference.md#policyhelper) can turn parent merging off regardless of this key; its entry says when. Claude Code also applies these checks to parent-supplied values on their own:

- When any admin source sets `allowManagedPermissionRulesOnly`, Claude Code drops [parent-supplied](claude-apps-gateway.md#restrict-parent-settings) permission allow rules and `additionalDirectories` as it reads them, even when a higher-priority source leaves the key unset. The key’s effect on your own permission rules comes from the managed settings Claude Code applies, or from parent settings you’ve chosen to merge
- Claude Code enforces the `forceLoginOrgUUID` or `allowedMcpServers` value in the managed settings it applies and blocks a parent-supplied one. If you deliver more than one managed source, see [which source supplies `forceLoginOrgUUID`](#which-managed-source-supplies-login-keys). On Claude Code v2.1.273 or later, while `allowManagedMcpServersOnly` is on, the `allowedMcpServers` list from the highest-ranked admin source that sets one applies and blocks the parent’s, as a [cross-source key](#keys-read-from-every-admin-source). The parent’s list applies only when no admin source sets one. The [`managedSourcesBehavior`](../02-Claude-Code-CLI/settings-reference.md#managedsourcesbehavior) entry says which source supplies each key under `"merge"`. Before v2.1.223, a value in any admin source blocked the parent’s
- For `availableModels`, Claude Code enforces the value in the managed settings it applies and blocks a parent-supplied list
- For `strictKnownMarketplaces`, Claude Code likewise enforces the list in the managed settings it applies and blocks a parent-supplied one. The parent’s list applies only when no applied managed source sets one. Requires Claude Code v2.1.282 or later
- For `allowedProviders`, a list in the [selected managed source](#which-managed-source-claude-code-uses) blocks a parent-supplied one, and under the [`managedSourcesBehavior`](../02-Claude-Code-CLI/settings-reference.md#managedsourcesbehavior) `"merge"` opt-in a list in any admin source does. Requires Claude Code v2.1.285 or later
- A parent-supplied `blockedMarketplaces` applies in addition to any blocklist that a managed source sets. Requires Claude Code v2.1.282 or later

#### [](#keep-cowork-folder-access-when-only-managed-rules-apply)Keep Cowork folder access when only managed rules apply

[Cowork](https://claude.com/docs/cowork/overview) sessions in the Claude Desktop app run on Claude Code with allow rules that Cowork supplies for their working folders, such as the folder the user connects. If you set [`allowManagedPermissionRulesOnly`](../02-Claude-Code-CLI/settings-reference.md#allowmanagedpermissionrulesonly), file edits in those folders lose their pre-approval. In a Cowork session that asks before edits, Cowork can’t show the permission prompt. Claude then reports each write as blocked and gives a protected location or a path outside the connected folder as the reason. To restore the writes, add allow rules for those folders to the managed source Claude Code [selects](#precedence-within-the-managed-tier) on those machines: on an MDM-managed fleet, that’s the MDM policy rather than a separate managed settings file. This example uses the file form, and an MDM policy takes the same keys. It keeps `allowManagedPermissionRulesOnly` set and allows edits under a `CoworkProjects` folder in each user’s home directory; replace the path with the folders your users connect:

managed-settings.json

```python
{
  "allowManagedPermissionRulesOnly": true,
  "permissions": {
    "allow": [
      "Edit(~/CoworkProjects/**)"
    ]
  }
}
```

After you deploy the policy, Claude can save files under that folder in a new Cowork session. [Read and Edit rules](../02-Claude-Code-CLI/permissions.md#read-and-edit) cover the path syntax, including the `//` form for absolute paths.

### [](#what-a-developer-can-change)What a developer can change

Some managed keys set a default that a developer can change with a flag, a command, or an environment variable. The following table shows five of those keys, how a developer changes each one, and the key you deploy to limit the choice:

| Managed key | How a developer changes it | Key that limits the choice |
|:---|:---|:---|
| [`model`](../02-Claude-Code-CLI/settings-reference.md#model) | `--model`, `ANTHROPIC_MODEL`, `/model` | [`deniedModels`](../02-Claude-Code-CLI/settings-reference.md#deniedmodels), or [`availableModels`](../02-Claude-Code-CLI/settings-reference.md#availablemodels) plus [`enforceAvailableModels`](../02-Claude-Code-CLI/settings-reference.md#enforceavailablemodels) to cover the model picker’s Default option |
| [`fallbackModel`](../02-Claude-Code-CLI/settings-reference.md#fallbackmodel) | `--fallback-model` | `deniedModels` or `availableModels` |
| [`permissions.defaultMode`](../02-Claude-Code-CLI/settings-reference.md#permissions-defaultmode) | `--permission-mode`, `--dangerously-skip-permissions`, `Shift+Tab` during a session | A [key that blocks one mode](../02-Claude-Code-CLI/permissions.md#permission-modes), such as [`permissions.disableBypassPermissionsMode`](../02-Claude-Code-CLI/settings-reference.md#permissions-disablebypasspermissionsmode) |
| [`effortLevel`](../02-Claude-Code-CLI/settings-reference.md#effortlevel) | `--effort`, `/effort`, `CLAUDE_CODE_EFFORT_LEVEL` | [`maxEffortLevel`](../02-Claude-Code-CLI/settings-reference.md#maxeffortlevel), which caps the level |
| [`autoCompactWindow`](../02-Claude-Code-CLI/settings-reference.md#autocompactwindow) | [`--autocompact`](../02-Claude-Code-CLI/model-config.md#set-the-auto-compact-window), `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | A managed [`env`](../02-Claude-Code-CLI/settings-reference.md#env) value for that variable, which also overrides the flag, unless the [Desktop or self-hosted runner launch environment](../02-Claude-Code-CLI/settings-reference.md#how-env-values-interact-with-your-shell) already sets it |

For other keys, see the **Per-session overrides** lines in the [settings reference](../02-Claude-Code-CLI/settings-reference.md#all-settings). Managed settings also have these limits:

- **Local admin rights**: a developer who is an administrator on the machine can edit the managed source itself, which is why MDM tooling can redeploy the profile or file on a schedule and why the HKLM registry and the macOS managed preferences domain exist.
- **The server-managed cache**: a developer’s edit to the local cache [can apply at startup](server-managed-settings.md#security-considerations).
- **A repository’s API key**: a developer who runs Claude Code with a Console organization’s API key from a repository’s settings [can lose server-managed settings](server-managed-settings.md#security-considerations).
- **Other tools**: managed settings bind Claude Code only. A developer who calls the API from another tool isn’t under them.
- **Allow rules and allowlists**: a developer can [add entries](../02-Claude-Code-CLI/settings.md#lists-merge-instead-of-overriding) to lists such as `permissions.allow` and `allowedMcpServers`, so deploy the list’s [`allowManaged*Only` key](#managed-only-settings) where it has one. With [`allowManagedPermissionRulesOnly`](../02-Claude-Code-CLI/settings-reference.md#allowmanagedpermissionrulesonly), move the deny and ask rules you rely on into managed settings too.
- **Allow rules that widen the sandbox**: if you set `allowManagedPermissionRulesOnly`, a developer can still add these allow rules:
  - **`WebFetch(domain:...)` rules**: to stop them, set [`allowManagedDomainsOnly`](../02-Claude-Code-CLI/settings-reference.md#sandbox-network-allowmanageddomainsonly) to `true`
  - **`Edit` rules**: you can’t lock out the ones in a developer’s user settings or `--settings` file

## [](#check-that-a-policy-is-in-force)Check that a policy is in force

A developer reports that a policy isn’t applying, or you want to confirm a rollout landed before pushing it to the fleet. Two commands on that machine answer it: `/status` shows which managed source Claude Code selected, and `claude doctor` lists what it dropped.

### [](#read-the-source-in-/status)Read the source in /status

On the developer’s machine, run `/status` inside Claude Code and read the `Setting sources` line. When a managed source is in effect, the line lists `Enterprise managed settings` with the source Claude Code selected in parentheses:

- `(remote)`: server-managed settings from claude.ai or a gateway
- `(plist)` or `(HKLM)`: an MDM or OS policy
- `(file)`, `(drop-ins)`, or `(file + drop-ins)`: `managed-settings.json`, the drop-in directory, or both
- `(remote + file, merged)`, or another list ending in `, merged`: your organization [composes every managed source](#compose-every-managed-source), and Claude Code merged the listed sources into the policy. A lower source can still supply `env` variables without appearing in the list. Requires Claude Code v2.1.242 or later
- `(HKCU)`: the user-writable registry fallback
- `(parent process)`: an [embedding host](#let-an-embedding-host-add-policy) supplied the settings
- `(helper)`: a [`policyHelper`](../02-Claude-Code-CLI/settings-reference.md#policyhelper) configured by the selected MDM or file source

These `/status` lines name a managed source that reached the machine and that Claude Code didn’t select:

- `Skipped sources`: Claude Code selected another source. [How Claude Code combines managed sources](#how-claude-code-combines-managed-sources) gives the order. Requires Claude Code v2.1.242 or later.
- `Partly applied sources`: the developer is signed in to an Enterprise Admin Console organization, and some of the source’s settings [apply alongside the organization’s](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code#which-settings-take-priority). Requires Claude Code v2.1.336 or later

On v2.1.242 or later, if no `/status` line names your managed settings file or MDM policy, check that it sits at [the location for the OS](#where-each-mechanism-stores-the-policy). Also check that it contains a [policy key](#how-claude-code-combines-managed-sources) rather than only the control keys. If no line names your server-managed settings, run `claude doctor`, which reports the [fetch outcome](server-managed-settings.md#verify-settings-delivery).

### [](#find-entries-claude-code-dropped)Find entries Claude Code dropped

If your managed settings file, MDM profile, registry value, or server-managed payload fails schema validation, Claude Code first skips each individual entry it can repair, such as one invalid permission rule, and warns about each one. Claude Code then drops any value that still fails, unless the value belongs to one of the keys that [fail closed](#keys-that-fail-closed) instead. Claude Code is stricter with the `managedSettings` a [`policyHelper`](../02-Claude-Code-CLI/settings-reference.md#policyhelper) emits: it makes the same entry repairs, but any schema violation that survives fails the whole helper run, and at startup Claude Code refuses to start, the same as for a helper that exits non-zero. When a managed settings file, drop-in file, MDM plist, or HKLM registry value is present but can’t be parsed as a JSON object, Claude Code refuses to start and prints [an error naming the source](../02-Claude-Code-CLI/errors.md#managed-settings-document-could-not-be-parsed), even when another admin source delivers a valid policy. Each source fails this way when:

- **Managed settings file or drop-in file**: the file isn’t valid JSON, or its top level isn’t an object
- **MDM plist**: macOS’s `plutil` reports the plist malformed, or its converted content isn’t a JSON object
- **HKLM registry value**: the `Settings` value isn’t a string, is empty, or doesn’t hold a JSON object

Three source states don’t cause this refusal:

- An absent file, profile, or registry value isn’t a failure; Claude Code runs without that source.
- An empty managed settings file counts as `{}`.
- A malformed value in the user-writable HKCU registry key never blocks launch. Claude Code reports it as a notice in `/status` and `claude doctor` instead.

If a managed settings file, drop-in file, `managed-settings.d/` directory, or MDM profile exists but can’t be read and no admin source supplies a policy, sessions exit unless access was denied:

- If the operating system denied the read, for example on a root-only file, every session starts without that source’s policies. `/status` and `claude doctor` record the failure, and a run with `-p` also prints it to stderr.
- For any other read failure, such as an I/O error, every session exits at startup with [a message to contact an administrator](../02-Claude-Code-CLI/errors.md#unable-to-read-managed-policy-settings).

To find a dropped entry, look in one of three places:

- Interactive sessions show a dialog at startup listing the invalid entries.
- Non-interactive runs with `-p` print a summary to stderr.
- [`claude doctor`](../02-Claude-Code-CLI/debug-your-config.md) lists each invalid entry with its source and field.

#### [](#keys-that-fail-closed)Keys that fail closed

When a managed source sets a top-level key that has a single restrictive value, such as `allowManagedPermissionRulesOnly`, `disableAutoMode`, or `skipDangerousModePermissionPrompt`, to something Claude Code can’t read, the key reads as that value until you fix it. The report says the key `was present but invalid` and names the value Claude Code treats it as. For a key inside `sandbox`, see [Invalid values inside `sandbox`](#invalid-values-inside-sandbox). These cases don’t fail closed:

- A `null` removes the key.
- In settings you deploy, an invalid `disableAllHooks`, even a quoted Boolean, is dropped with a warning, because enforcing `true` would also unload your managed hooks. An invalid value from an [embedding host](#let-an-embedding-host-add-policy) can still turn off user, project, and local hooks.
- For every other Boolean key the rule covers, the string `"true"` or `"false"` reads as that Boolean, with a notice in `/status` asking you to drop the quotes.

Claude Code repairs the `permissions`, `autoMode`, `worktree`, and `attribution` blocks per field instead of dropping them whole:

- A lock inside one, such as `permissions.disableBypassPermissionsMode`, reads as its restrictive value.
- An invalid `permissions.defaultMode` reads as `default`.
- While a `deny` or `ask` list in `permissions` can’t be read at all, Claude Code withholds `allow` and `additionalDirectories`, so the grants never apply without the restrictions written beside them. The report names each withheld grant and the list that couldn’t be read.
- In `autoMode`, a `soft_deny` or `hard_deny` list that can’t be read, or that lost an invalid entry, withholds `allow` and `environment` the same way.

The fail-closed rule for keys with a single restrictive value and the per-field repairs require Claude Code v2.1.282 or later. These keys have their own fallback:

| Field | Behavior when present but invalid |
|:---|:---|
| `allowedMcpServers` | Enforced as an empty allowlist until the value is fixed, so no MCP servers that users add are admitted. Servers your organization delivers through [`managedMcpServers`](../02-Claude-Code-CLI/settings-reference.md#managedmcpservers) still load, and `managed-mcp.json` servers load per [Servers that skip the allowlist check](../06-MCP-Tools/General/managed-mcp.md#servers-that-skip-the-allowlist-check). An individual invalid entry is stripped and the valid subset is enforced. |
| [`allowedProviders`](../02-Claude-Code-CLI/settings-reference.md#allowedproviders) | Enforced as an empty allowlist until the value is fixed, so every API provider is refused and Claude Code doesn’t start on the machine. If only an individual entry isn’t a known provider name, Claude Code drops and reports that entry and enforces the rest. |
| `allowedHttpHookUrls` | Claude Code enforces an empty managed [allowlist](../02-Claude-Code-CLI/settings-reference.md#allowedhttphookurls) until you fix the value, so an HTTP hook runs only if another settings file lists its URL. If only an individual entry is invalid, Claude Code strips that entry and enforces the rest. |
| `httpHookAllowedEnvVars` | Claude Code enforces an empty managed [allowlist](../02-Claude-Code-CLI/settings-reference.md#httphookallowedenvvars) until you fix the value, so a header variable is interpolated only if another settings file names it. If only an individual entry is invalid, Claude Code strips that entry and enforces the rest. |
| `allowedChannelPlugins` | Claude Code enforces an empty allowlist until you fix the value, so no channel plugin passed to `--channels` is admitted. If only an individual entry is invalid, it strips that entry and enforces the rest. |
| `strictKnownMarketplaces` | Enforced as an empty allowlist until the value is fixed, so no [marketplace source](../08-Plugins-Skills/plugins-org.md#restrict-what-users-can-install) is admitted. An individual entry that is invalid or can’t be enforced, such as a `hostPattern` regex that doesn’t compile, is stripped and the valid subset is enforced. |
| `availableModels` | Enforced as an empty allowlist until fixed, so only the Default model is available; a non-string entry is stripped and the valid subset enforced. |
| [`availableModelsMatch`](../02-Claude-Code-CLI/settings-reference.md#availablemodelsmatch) | Treated as `exact` until the value is fixed. |
| [`allowedAdminConsoleOrgUUIDs`](../02-Claude-Code-CLI/settings-reference.md#allowedadminconsoleorguuids) | Treated as an empty list until the value is fixed. |
| `forceLoginOrgUUID` | No organization is permitted to log in until the value is fixed. |
| `gatewayInternalNetworks` | When the invalid value comes from the highest managed source on the machine, `/login` refuses new [cloud gateway](claude-apps-gateway.md#allow-a-gateway-on-public-address-space-you-own) sign-ins on that machine until the value is fixed. |
| `crossSessionInbound` | Treated as `refuse`, the most restrictive value, so inbound [cross-session messages](../02-Claude-Code-CLI/cross-session-messaging.md#control-inbound-messages) are refused until the value is fixed. The developer sees [a warning](../02-Claude-Code-CLI/errors.md#crosssessioninbound-must-be-one-of-accept-hold-refuse). |
| `deniedMcpServers` | An individual invalid entry is stripped and the valid subset is enforced. A wholly invalid value is dropped with a warning, since denying every server would block servers the policy never named. |
| [`deniedModels`](../02-Claude-Code-CLI/settings-reference.md#deniedmodels) | A non-string entry is stripped and the rest of the list is enforced. A wholly invalid value is dropped with a warning and blocks no models until it is fixed. |
| `blockedMarketplaces` | An individual invalid entry is stripped and the valid subset is enforced. An entry that parses but can never match, such as a `hostPattern` regex that doesn’t compile, is kept with a warning. It blocks nothing until fixed, but [marketplace restrictions](../08-Plugins-Skills/plugins-org.md#restrict-what-users-can-install) stay active. A wholly invalid value is dropped with a warning, since blocking every marketplace would block sources the policy never named. |
| `sandbox` | When one value inside the block is invalid, Claude Code doesn’t drop the whole block. For what happens to each kind of invalid field, see [Invalid values inside `sandbox`](#invalid-values-inside-sandbox). |
| `sandbox.credentials` | A recoverable invalid entry is degraded to `mode: "deny"` with a warning; an unrecoverable one is stripped; valid entries stay enforced. See [invalid credential entries](../02-Claude-Code-CLI/settings-reference.md#invalid-credential-entries-in-managed-settings). |
| `strictPluginOnlyCustomization` | Treated as `true`, locking all four surfaces, when the value is neither a boolean nor an array. An array entry that this version doesn’t recognize as a surface locks nothing; a status note counts such entries so you can check them for typos. |
| `enabledPlugins` | An invalid entry is dropped with a warning and the other entries stay enforced. A value that isn’t a map of plugin IDs, or whose every entry is invalid, is dropped whole with a warning. |

`allowedHttpHookUrls` and `httpHookAllowedEnvVars` merge across settings files, so entries in your user, project, or local settings still apply while the managed list is empty. The fallbacks for those two keys and for `allowedChannelPlugins` require Claude Code v2.1.267 or later; earlier versions drop the whole key when its value or any entry is invalid. The `strictKnownMarketplaces` and `blockedMarketplaces` fallbacks require Claude Code v2.1.277 or later; earlier versions drop the whole key when its value or any entry is invalid. The `strictPluginOnlyCustomization` and `enabledPlugins` fallbacks require Claude Code v2.1.282 or later. `requiredMinimumVersion` and `requiredMaximumVersion` fail open by design: an invalid value is dropped rather than enforced.

#### [](#invalid-values-inside-sandbox)Invalid values inside `sandbox`

When one value in your managed `sandbox` block is invalid, Claude Code doesn’t drop the whole block, because it validates each field on its own. This per-field handling requires Claude Code v2.1.283 or later. On versions before v2.1.283, Claude Code drops every `sandbox` field except [`credentials`](../02-Claude-Code-CLI/settings-reference.md#invalid-credential-entries-in-managed-settings) when a value outside `credentials` is invalid. The warning you get for an invalid field names the field and tells you what happens to it. What happens depends on what the field controls:

- If you set a Boolean key to a quoted `"true"` or `"false"`, the value counts as that Boolean. Instead of a warning, `/status` shows a notice asking you to remove the quotes.
- If `failIfUnavailable` is invalid, Claude Code drops the value rather than treating it as `true`, so an unreadable value never stops sessions from starting across your fleet.
- Claude Code treats every other invalid Boolean as the value that keeps the sandbox strictest until you fix it. A key that turns the sandbox or one of its restrictions on, such as `enabled` or `network.allowManagedDomainsOnly`, counts as `true`. A key that loosens it, such as `allowUnsandboxedCommands`, counts as `false`.
- In a list outside `credentials`, such as `excludedCommands` or `network.allowedDomains`, Claude Code drops an invalid entry and keeps the rest of the list. A list that isn’t an array, or that has no valid entry, doesn’t apply at all.
- While `network.deniedDomains` or any entry in it is invalid, Claude Code also withholds `network.allowedDomains`, so the managed allowlist grants nothing until you fix the deny list.
- While `filesystem.denyRead`, `filesystem.denyWrite`, or any entry in either is invalid, Claude Code also withholds both `filesystem.allowRead` and `filesystem.allowWrite` until you fix the deny list.

## [](#keys-only-a-managed-source-can-set)Keys only a managed source can set

Claude Code reads the following keys only from a managed source; placing them in user or project settings files has no effect. Some managed-only keys lock another key. For example, any level can set `sandbox.network.allowedDomains`, and `sandbox.network.allowManagedDomainsOnly` makes the sandbox honor only the managed value. The table covers the permission, plugin, and delivery controls. For any key not listed here, the Scope column of the [settings reference](../02-Claude-Code-CLI/settings-reference.md#all-settings) index says whether it’s managed-only.

| Setting | Description |
|:---|:---|
| [`allowAllClaudeAiMcps`](../02-Claude-Code-CLI/settings-reference.md#allowallclaudeaimcps) | Load the claude.ai connectors Claude Code fetches itself alongside a deployed `managed-mcp.json` instead of suppressing them |
| [`allowedChannelPlugins`](../02-Claude-Code-CLI/settings-reference.md#allowedchannelplugins) | Allowlist of channel plugins that may push messages. Replaces the default Anthropic allowlist when set. Requires `channelsEnabled: true`. See [Restrict which channel plugins can run](../02-Claude-Code-CLI/channels.md#restrict-which-channel-plugins-can-run) |
| [`allowManagedHooksOnly`](../02-Claude-Code-CLI/settings-reference.md#allowmanagedhooksonly) | When `true`, restricts which hooks run; see [what runs under `allowManagedHooksOnly`](../02-Claude-Code-CLI/settings-reference.md#what-runs-under-allowmanagedhooksonly) for the full effect list |
| [`allowManagedMcpServersOnly`](../02-Claude-Code-CLI/settings-reference.md#allowmanagedmcpserversonly) | When `true`, only `allowedMcpServers` from managed settings are respected. See [Keys read from every admin source](#keys-read-from-every-admin-source) for which managed sources can set it, and [Managed MCP configuration](../06-MCP-Tools/General/managed-mcp.md) |
| [`allowManagedPermissionRulesOnly`](../02-Claude-Code-CLI/settings-reference.md#allowmanagedpermissionrulesonly) | Limits which permission rules from developers’ settings apply |
| [`blockedMarketplaces`](../02-Claude-Code-CLI/settings-reference.md#blockedmarketplaces) | Blocklist of marketplace sources. Blocked sources are checked before downloading, so they never touch the filesystem. See [managed marketplace restrictions](../08-Plugins-Skills/plugins-org.md#restrict-what-users-can-install) |
| [`channelsEnabled`](../02-Claude-Code-CLI/settings-reference.md#channelsenabled) | Allow [channels](../02-Claude-Code-CLI/channels.md) for the organization. See [enterprise controls](../02-Claude-Code-CLI/channels.md#enterprise-controls) for the default on each plan |
| [`disableCommandPluginSources`](../02-Claude-Code-CLI/settings-reference.md#disablecommandpluginsources) | When `true`, blocks [`command` plugin sources](../08-Plugins-Skills/plugins-marketplace-reference.md#command-plugin-source) entirely, so the marketplace-declared command never runs. Also blocks marketplace [`headersHelper` commands](../08-Plugins-Skills/plugins-host-marketplace.md#authenticate-archive-downloads), except for a marketplace that managed settings themselves declare. When unset, follows `allowManagedHooksOnly`. Requires Claude Code v2.1.229 or later, and the `headersHelper` block requires v2.1.238 or later |
| [`disableDirectMcpSkills`](../02-Claude-Code-CLI/settings-reference.md#disabledirectmcpskills) | Controls [skills from MCP servers other than claude.ai connectors](../06-MCP-Tools/General/mcp.md#turn-on-skills-for-an-organization). Set to `false` to turn them on for Team and Enterprise plans or a [cloud provider](../06-MCP-Tools/General/mcp.md#mcp-skills-on-cloud-providers), or to `true` to turn them off. Skills from MCP servers require Claude Code v2.1.331 or later, or v2.1.347 or later on a cloud provider |
| [`disableSideloadFlags`](../02-Claude-Code-CLI/settings-reference.md#disablesideloadflags) | Reject the `--plugin-dir`, `--plugin-url`, `--agents`, and `--mcp-config` flags at startup. In cloud sessions, Claude Code instead starts the session and ignores the server-delivered `--mcp-config` servers, with exceptions such as those the [`disableSideloadFlags` entry](../02-Claude-Code-CLI/settings-reference.md#disablesideloadflags) lists. Requires Claude Code v2.1.193 or later |
| [`forceRemoteSettingsRefresh`](../02-Claude-Code-CLI/settings-reference.md#forceremotesettingsrefresh) | When `true`, a session that fetches server-managed settings waits for a fresh fetch at startup and exits if the fetch fails. See [fail-closed enforcement](server-managed-settings.md#enforce-fail-closed-startup) |
| [`managedMcpServers`](../02-Claude-Code-CLI/settings-reference.md#managedmcpservers) | Remote MCP servers provided to every user alongside their own. It provides servers rather than locking anything down. See [Provide servers through managed settings](../06-MCP-Tools/General/managed-mcp.md#provide-servers-through-managed-settings). Requires Claude Code v2.1.259 or later |
| [`managedSourcesBehavior`](../02-Claude-Code-CLI/settings-reference.md#managedsourcesbehavior) | Whether Claude Code applies only the highest-priority managed source or [composes every one of them](#compose-every-managed-source) |
| [`parentSettingsBehavior`](../02-Claude-Code-CLI/settings-reference.md#parentsettingsbehavior) | Whether host-supplied parent settings merge under the managed policy |
| [`pluginSuggestionMarketplaces`](../02-Claude-Code-CLI/settings-reference.md#pluginsuggestionmarketplaces) | Marketplaces whose plugins Claude Code may suggest to users in the terminal |
| [`pluginTrustMessage`](../02-Claude-Code-CLI/settings-reference.md#plugintrustmessage) | Custom message appended to the plugin trust warning |
| [`policyHelper`](../02-Claude-Code-CLI/settings-reference.md#policyhelper) | Executable that computes managed settings at startup; see [Compute managed settings with a policy helper](../02-Claude-Code-CLI/settings-reference.md#policyhelper) |
| [`sandbox.filesystem.allowManagedReadPathsOnly`](../02-Claude-Code-CLI/settings-reference.md#sandbox-filesystem-allowmanagedreadpathsonly) | When `true`, only `filesystem.allowRead` paths from managed settings are respected. `denyRead` still merges from all sources |
| [`sandbox.network.allowManagedDomainsOnly`](../02-Claude-Code-CLI/settings-reference.md#sandbox-network-allowmanageddomainsonly) | Honor only managed allow entries, such as `allowedDomains` and `WebFetch(domain:...)` allow rules, in the sandbox’s network allowlist; block other domains for sandboxed commands automatically |
| [`strictKnownMarketplaces`](../02-Claude-Code-CLI/settings-reference.md#strictknownmarketplaces) | Controls which plugin marketplace sources users can add and install plugins from. See [managed marketplace restrictions](../08-Plugins-Skills/plugins-org.md#restrict-what-users-can-install) |
| [`strictPluginOnlyCustomization`](../02-Claude-Code-CLI/settings-reference.md#strictpluginonlycustomization) | Block skills, agents, hooks, and MCP servers from user and project sources; `true` locks all four, an array names which |
| [`wslInheritsWindowsSettings`](../02-Claude-Code-CLI/settings-reference.md#wslinheritswindowssettings) | When set in the HKLM registry or a file under `C:\Program Files\ClaudeCode`, have WSL read the Windows policy chain, and read `/etc/claude-code` only when [no Windows admin document is present](#present-admin-documents); the entry gives the order |

On Team and Enterprise plans, an Owner enables or disables [Remote Control](../02-Claude-Code-CLI/remote-control.md) and [cloud sessions](../02-Claude-Code-CLI/claude-code-on-the-web.md) organization-wide in [Claude Code admin settings](https://claude.ai/admin-settings/claude-code). When an Owner turns Remote Control off, already-connected sessions that run Claude Code v2.1.286 or later disconnect too. Each one disconnects the next time it refreshes your organization’s policy, about once an hour. For what happens in those sessions, see [`Remote Control was turned off by your organization's policy`](../02-Claude-Code-CLI/remote-control.md#remote-control-was-turned-off-by-your-organizations-policy).Remote Control can additionally be disabled per device with the [`disableRemoteControl`](../02-Claude-Code-CLI/settings-reference.md#disableremotecontrol) setting. Cloud sessions have no per-device managed settings key.To check whether these organization settings reached a given machine, run `claude doctor` there and read the `Organization policy` line, which says where Claude Code loaded the policy from or why it didn’t load. Requires Claude Code v2.1.261 or later. In a running session, `/status` shows the same line when the policy didn’t load.

## [](#turn-telemetry-off-for-your-organization)Turn telemetry off for your organization

Claude Code sends Anthropic operational [telemetry](data-usage.md#telemetry-services) by default on sessions that use the Anthropic API, whether directly, through an LLM gateway, or through a custom `ANTHROPIC_BASE_URL`; [Default behaviors by API provider](data-usage.md#default-behaviors-by-api-provider) says which providers send it. To turn it off for every developer without relying on each person’s shell, deliver `DISABLE_TELEMETRY` through the `env` block of your managed settings. This example sets `DISABLE_TELEMETRY` for everyone the policy reaches:

```python
{
  "env": {
    "DISABLE_TELEMETRY": "1"
  }
}
```

Claude Code applies a value of `1` without showing the user the [approval dialog](server-managed-settings.md#environment-variables-and-the-approval-dialog). If you turn telemetry off, Claude Code stops sending the usage data that feeds your organization’s [analytics dashboard](analytics.md) for the developers the policy reaches. The variable also turns off [feature-flag fetching](../02-Claude-Code-CLI/env-vars.md#features-that-need-feature-flag-fetching) for those developers. For Remote Control, see the [Remote Control requirements](../02-Claude-Code-CLI/remote-control.md#requirements). [Where and when a policy applies](#where-and-when-a-policy-applies) says which delivery mechanism reaches each surface, and [Platform availability](server-managed-settings.md#platform-availability) says which sessions skip the server-managed settings fetch. If your organization uses customer-managed encryption keys and routes Claude Code through a gateway, [Configure proxies and gateways](../02-Claude-Code-CLI/third-party-integrations.md#configure-proxies-and-gateways) says why those sessions need this variable.

## [](#see-also)See also

- [Set up Claude Code for your organization](admin-setup.md): decide what to enforce and how
- [Server-managed settings](server-managed-settings.md): deliver policy from the claude.ai console or a gateway
- [Managed MCP configuration](../06-MCP-Tools/General/managed-mcp.md): control which MCP servers developers can use
- [All settings](../02-Claude-Code-CLI/settings-reference.md): every key, with whether a managed source can set it
- [Example settings files](../02-Claude-Code-CLI/settings-example.md#an-organizations-managed-settings): a complete `managed-settings.json` showing the shape of the managed keys


Authentication


Server-managed settings
