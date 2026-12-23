---
title: "Enterprise configuration for Claude Desktop | Claude Help Center"
source_url: "https://support.claude.com/en/articles/12622667-enterprise-configuration"
category: "13-Enterprise-Admin"
fetched_at: "2026-12-23T06:26:45Z"
tags: ["desktop", "enterprise"]
---

# Enterprise configuration for Claude Desktop

Updated today


Administrators on Team or Enterprise plans can control Claude Desktop through system policies.

On the Enterprise plan, owners can set several of these controls in Organization settings (beta), with no MDM tool. See **[Manage Claude Desktop from Organization settings](#h_21135034c8)**.

**Note:** Enterprise policy controls at the user-machine level will override the in-app **[allowlist](../16-Mobile-Desktop/enabling-and-using-the-desktop-extension-allowlist.md)**. If you want to use the allowlist, ensure `isDesktopExtensionEnabled` and `isDesktopExtensionDirectoryEnabled` are not set to "false" so the allowlist can populate the available registry.

------------------------------------------------------------------------

## macOS enterprise configuration

Deploy configuration settings through your MDM solution using configuration profiles. Claude Desktop reads preferences from the domain \`com.anthropic.claudefordesktop\`. Use your MDM tool (Jamf Pro, Kandji, Microsoft Intune) to deploy configuration profiles to target machines or user groups. Configuration profiles allow you to manage Claude Desktop settings centrally without user intervention.

In Claude Duet for Mac, only computer use and folders follow this profile's computer use, folder, and organization limits. To limit who can sign in to the Mac app, deploy a separate profile. Learn more about **[managing Claude Duet for Mac](../15-Claude-AI-Features/install-and-use-claude-duet-for-mac-claude-help-center.md#h_94c4e5f2cd)**.

**Configuration profile tools:**

- Built-in MDM profile editors (Jamf Pro, Kandji, Intune)

- **[ProfileCreator](https://github.com/profileCreator/ProfileCreator/)** - Profile management

- **[iMazing Profile Editor](https://imazing.com/profile-editor)** - Configuration profiles

------------------------------------------------------------------------

## Windows enterprise configuration

Deploy configuration settings through your enterprise management solution using **[Group Policy](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/policy/group-policy-objects)** or Intune policies. Settings can be configured at machine-wide (HKLM) or per-user (HKCU) level. If any setting is configured at the machine level, Claude Desktop ignores all user-level settings, including ones that aren't set at the machine level.

    # Set machine-wide settings (recommended)
    if (-not (Test-Path "HKLM:\SOFTWARE\Policies\Claude")) { New-Item -Path "HKLM:\SOFTWARE\Policies\Claude" -Force }
    Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Claude" -Name "disableAutoUpdates" -Value 0 -Type DWord
    Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Claude" -Name "autoUpdaterEnforcementHours" -Value 72 -Type DWord
    Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Claude" -Name "isDesktopExtensionEnabled" -Value 1 -Type DWord
    Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Claude" -Name "isDesktopExtensionDirectoryEnabled" -Value 1 -Type DWord
    Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Claude" -Name "isLocalDevMcpEnabled" -Value 1 -Type DWord
    Set-ItemProperty -Path "HKLM:\SOFTWARE\Policies\Claude" -Name "isClaudeCodeForDesktopEnabled" -Value 1 -Type DWord

------------------------------------------------------------------------

## Enterprise policy options

[TABLE]

Setting any Claude Desktop policy key hides the **Release channel** setting, and that device follows Stable. A device already on Latest keeps its version until a newer Stable version comes out. Learn more about **[choosing a release channel](https://support.claude.com/en/articles/10065433-install-claude-desktop#h_ac219b3bde)**.

**Note:** If your policy template doesn't list `disableConnectorSignInInApp`, add the key by hand. If your MDM profile holds only app-behavior keys like this one, a user's or bootstrap server's value for another one (such as `disableAutoUpdates`) is ignored. Put all the keys you use in the profile.

------------------------------------------------------------------------

## Control quick write (beta)

Quick write lets people on Free, Pro, Max, and Ultra plans hold a key to dictate in almost any app, or ask Claude to write for them. This policy covers people who use a personal Free, Pro, Max, or Ultra account on a managed computer.

On a computer with a Claude Desktop device policy, quick write is off unless that policy sets quickWriteEnabled to true. On other computers, it's available to people on the Free, Pro, Max, and Ultra plans. A value of false from any source turns it off. Setting true doesn't turn it on for anyone, and doesn't make it available on the Team or Enterprise plans.

- **macOS:** Add `quickWriteEnabled` as a Boolean in a configuration profile for `com.anthropic.claudefordesktop`.

- **Windows:** Set `quickWriteEnabled` as a `REG_DWORD` (`1` for true, `0` for false) under `HKLM\SOFTWARE\Policies\Claude`.

- **Linux:** Set `quickWriteEnabled` in `/etc/claude-desktop/managed-settings.json`.

The change takes effect the next time Claude Desktop starts. A policy that Claude Desktop can't read also leaves quick write off.

When quick write is off, its section in Settings is hidden, the keys stop working, and no requests are sent. Other voice features in Claude Desktop are unaffected. Nothing saved is deleted. If the policy later allows quick write, the person's **Dictate anywhere** setting and "Always" answers apply again without a new prompt.

------------------------------------------------------------------------

## Manage Claude Desktop from Organization settings (beta)

On the Enterprise plan, owners can set these Claude Desktop controls in Organization settings (beta), with no MDM tool needed, unless you need what an MDM key adds.

- **Turn off “Auto-updates” in [Organization settings \> Capabilities](https://claude.ai/admin-settings/capabilities):** Claude Desktop stops checking for and downloading updates. Users can still update from the app menu, and a downloaded update still installs.

- **Allow workspace folders in [Organization settings \> Capabilities](https://claude.ai/admin-settings/capabilities):** Choose “Allow only the folders on the list,” or turn it off to allow none. Mark a folder “Read only” and Claude’s file tools can’t change files there.

  - **Limitations:** “Read only” covers Claude’s file tools only. In the Code tab, commands, MCP servers, and hooks can still change those folders and reach others, and it’s ignored on folders holding Claude Desktop’s own data, such as a home folder. It doesn’t apply over SSH to Windows. Each computer uses its own OS list, and SSH sessions use the list of the computer they start from. WSL and localhost SSH are blocked when folders are limited. Missing folders aren’t created.

- **Turn off “Allow local MCP servers” ([Organization settings \> Plugins \> Connectors](https://claude.ai/admin-settings/connectors)):** Local MCP servers that users add don’t start. Desktop extensions can still run local servers, so also choose “Block all desktop extensions” to stop those.

- **Choose “Block all desktop extensions” ([Organization settings \> Plugins \> Connectors](https://claude.ai/admin-settings/connectors)):** Installed extensions stop working and none can be installed.

If a policy on the computer sets the matching key, the policy wins on that computer, even if it’s less strict. For Auto-updates, `autoUpdaterEnforcementHours` counts too. Folder, local MCP server, and extension settings apply only while a member is working in your organization. The auto-update setting applies across every organization they belong to. None of these settings apply to a personal account. These settings need Claude Desktop 4.29.0 or later.

To limit Claude Desktop to accounts in your organization, set `forceLoginOrgUUID` through MDM or use tenant restrictions. Learn more about **[tenant restrictions](enforce-network-level-access-control-with-tenant-restrictions.md)**.

------------------------------------------------------------------------

## Set `forceLoginOrgUUID` for multiple organizations

To accept more than one organization, set `forceLoginOrgUUID` to a JSON array of organization UUIDs, saved as a single string value.

**Windows**

Use a string value (REG_SZ) whose data is the JSON text. Don’t use a multi-string value (REG_MULTI_SZ).

    if (-not (Test-Path "HKLM:\SOFTWARE\Policies\Claude")) { New-Item -Path "HKLM:\SOFTWARE\Policies\Claude" -Force }
    New-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Claude' -Name forceLoginOrgUUID -PropertyType String -Value '["<uuid-1>","<uuid-2>"]' -Force

**macOS**

In your configuration profile for the `com.anthropic.claudefordesktop` domain, set the key as a string that contains the JSON text:

    <key>forceLoginOrgUUID</key> 
    <string>["<uuid-1>","<uuid-2>"]</string>

Claude Desktop reads this setting when it launches. After you change it, quit and reopen Claude Desktop. To check the value the app read, go to **Help \> Troubleshooting \> Generate Diagnostic Report**.
