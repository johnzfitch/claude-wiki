---
title: "Require Bash sandboxing for your organization - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/sandbox-admin-config"
category: "02-Claude-Code-CLI"
fetched_at: "2026-12-22T06:27:34Z"
last_modified: "Tue, 22 Dec 2026 06:22:01 GMT"
tags: ["claude-code"]
---

## On this page

Back to top

- [Prepare computers for sandboxing](#prepare-computers-for-sandboxing)
  - [Prepare Linux and WSL2 computers](#prepare-linux-and-windows-machines)
  - [Choose a rollout option for Windows computers](#plan-for-native-windows)
- [Deploy a Bash sandboxing policy](#enforce-sandboxing-with-managed-settings)
  - [Keep iOS Simulator tools on in the desktop app](#keep-ios-simulator-tools-on-in-the-desktop-app)
  - [Send sandboxed traffic through a corporate proxy](#use-a-corporate-proxy)
  - [Test your sandboxing policy on one computer per platform](#test-your-policy-on-one-machine-per-platform)
- [Limit what developers and repositories can change](#limit-what-developers-and-repositories-can-change)
  - [Limit which sandbox settings developers can change](#keep-developers-from-widening-the-policy)
  - [Limit how a repository can loosen Bash sandboxing](#repository-settings-under-an-admin-required-sandbox)
- [Plan for tools and commands that run unsandboxed](#plan-for-what-runs-outside-the-sandbox)
- [Next steps](#next-steps)

Setup and access

# Require Bash sandboxing for your organization

Copy pageCopy page

Require Bash sandboxing with managed settings, limit which settings developers can change, and test your policy.

Copy pageCopy page

You can require [Bash sandboxing](sandboxing.md) on your organization’s computers through [managed settings](../13-Enterprise-Admin/managed-settings.md). Bash sandboxing has the operating system limit where Claude’s shell commands can write and which websites and servers they can reach. For one computer, see [Set up Bash sandboxing](sandbox-setup.md). Under the [example policy](#enforce-sandboxing-with-managed-settings), Claude Code exits at startup on native Windows, and on Linux or WSL2 when the `bubblewrap` or `socat` package is missing. [Prepare your computers](#prepare-computers-for-sandboxing) before you deploy the policy.

## [](#prepare-computers-for-sandboxing)Prepare computers for sandboxing

Bash sandboxing runs on macOS with nothing to install. Linux and WSL2 computers need two packages, and Windows computers need a rollout choice.

### [](#prepare-linux-and-windows-machines)Prepare Linux and WSL2 computers

On Linux and WSL2, [install the `bubblewrap` and `socat` packages](sandbox-setup.md#set-up-linux-and-wsl2) that Bash sandboxing needs. If your policy sets the `sandbox.enabled` and [`sandbox.failIfUnavailable`](settings-reference.md#sandbox-failifunavailable) keys to `true`, Claude Code [exits at startup](sandbox-troubleshooting.md#sandbox-required-but-unavailable) on a computer that’s missing either package. On Ubuntu, check whether you need an [AppArmor profile for bubblewrap](sandbox-troubleshooting.md#apparmor-restriction-stops-bubblewrap). If you deploy your policy on Windows, set the [`wslInheritsWindowsSettings`](settings-reference.md#wslinheritswindowssettings) key to `true` so that Claude Code in WSL2 reads that policy. Set the key in the HKLM registry or the Windows managed settings file.

### [](#plan-for-native-windows)Choose a rollout option for Windows computers

On Windows, Bash sandboxing runs only in WSL2. If your policy sets the `sandbox.enabled` and `sandbox.failIfUnavailable` keys to `true`, Claude Code exits at startup on native Windows. Before you deploy the policy, handle Windows computers in one of the following ways:

- **Move developers to WSL2**: have them [install Claude Code in WSL2](../01-Getting-Started/setup.md#install-in-wsl), then [prepare their WSL2 setup](#prepare-linux-and-windows-machines). If you use [server-managed settings](../13-Enterprise-Admin/server-managed-settings.md), pick this option, because those settings reach native Windows computers too.
- **Skip Windows computers**: deliver the policy through MDM or a `managed-settings.json` file to macOS and Linux computers only

If you change the `failIfUnavailable` key to `false` or remove it, Claude Code starts on native Windows but can’t sandbox commands:

- **Bash tool**: commands run unsandboxed
- **PowerShell tool**: if you also set the [`sandbox.allowUnsandboxedCommands`](settings-reference.md#sandbox-allowunsandboxedcommands) key to `false`, commands don’t run, except for some [excluded commands](sandbox-setup.md#run-commands-outside-the-sandbox-with-excludedcommands). On most computers without [Git for Windows](../01-Getting-Started/setup.md#install-on-native-windows), PowerShell is Claude’s only shell.

## [](#enforce-sandboxing-with-managed-settings)Deploy a Bash sandboxing policy

To require Bash sandboxing, [deliver a policy as managed settings](../13-Enterprise-Admin/managed-settings.md#delivery-mechanisms). Start with [one test computer per platform](#test-your-policy-on-one-machine-per-platform).

Some tools and commands [run unsandboxed](#plan-for-what-runs-outside-the-sandbox) under your policy, and developers can exclude more commands with the [`excludedCommands`](settings-reference.md#sandbox-excludedcommands) key. Bash sandboxing [isn’t a security boundary](sandboxing.md).

This example policy requires Bash sandboxing, sets a managed list of allowed hosts, and denies two credential paths and one environment variable. Replace the hosts and credential entries with your own.

managed-settings.json

```python
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false,
    "autoAllowBashIfSandboxed": false,
    "enableWeakerNestedSandbox": false,
    "enableWeakerNetworkIsolation": false,
    "allowAppleEvents": false,
    "allowNestedUserNamespaces": false,
    "allowNewRepositories": false,
    "filesystem": { "disabled": false },
    "network": {
      "allowManagedDomainsOnly": true,
      "allowedDomains": ["git.example.com", "packages.example.com"],
      "allowAllUnixSockets": false,
      "allowLocalBinding": false
    },
    "credentials": {
      "files": [
        { "path": "~/.aws/credentials", "mode": "deny" },
        { "path": "~/.ssh", "mode": "deny" }
      ],
      "envVars": [{ "name": "GITHUB_TOKEN", "mode": "deny" }]
    }
  }
}
```

The following table shows what each key in the example policy does once you deploy it:

| Key | Result |
|----|----|
| [`enabled`](settings-reference.md#sandbox-enabled) | Claude Code turns on Bash sandboxing and uses the managed value over any value a developer sets |
| `failIfUnavailable` | Claude Code exits when sandboxing fails its startup check, such as with a missing package, and [refuses sandboxed commands](sandbox-troubleshooting.md#commands-refused-with-sandbox-is-required) if sandboxing fails later in the session. After a later failure, excluded commands and commands a developer types [after `!`](interactive-mode.md#shell-mode-with-prefix) can run. |
| [`allowUnsandboxedCommands`](settings-reference.md#sandbox-allowunsandboxedcommands) | Claude Code ignores Claude’s requests to [run a command unsandboxed](sandbox-setup.md#the-unsandboxed-retry-escape-hatch) |
| [`autoAllowBashIfSandboxed`](settings-reference.md#sandbox-autoallowbashifsandboxed) | Sandboxed commands follow permission rules and the permission mode. Set the key to `true` to turn on [auto-allow](sandbox-setup.md#auto-allow-mode), which approves most sandboxed Bash commands with no prompt. |
| [`network.allowManagedDomainsOnly`](settings-reference.md#sandbox-network-allowmanageddomainsonly), [`network.allowedDomains`](settings-reference.md#sandbox-network-alloweddomains) | The [sandbox network proxy](sandbox-reference.md#sandbox-network-proxy) refuses hosts you haven’t allowed in managed settings, including [hosts Claude names for a command in auto mode](sandbox-reference.md#per-command-allowed-domains-in-auto-mode) |
| [`credentials`](settings-reference.md#sandbox-credentials) | The sandbox blocks reads of the listed paths, and Claude Code removes the listed variables from the environment it starts sandboxed commands with. If you deny `~/.ssh`, [git over SSH can fail](sandbox-troubleshooting.md#git-over-ssh-fails) in sandboxed commands. |
| The other keys set to `false` | [Settings that loosen sandboxing](#keep-developers-from-widening-the-policy) stay off |

If you remove the `failIfUnavailable` key from the example, Claude Code runs Bash commands unsandboxed when sandboxing fails its startup check. Keep the `allowedDomains` list to the hosts your developers need, because sandboxed commands can send data to any allowed host. The sandbox network proxy filters by hostname, which can leave room for [domain fronting](../05-Agent-SDK/agent-sdk-secure-deployment.md#sandbox-runtime).

### [](#keep-ios-simulator-tools-on-in-the-desktop-app)Keep iOS Simulator tools on in the desktop app

The example policy also turns off Claude’s tools for the iOS Simulator pane on Claude Desktop v5.1231.0 or later. If your developers need them, set [`allowMobileSimulatorToolsOutsideSandbox`](../16-Mobile-Desktop/desktop-ios-simulator.md#keep-simulator-tools-on-with-a-required-sandbox). Builds and apps that Claude starts with these tools run outside the sandbox.

### [](#use-a-corporate-proxy)Send sandboxed traffic through a corporate proxy

If your network uses a corporate proxy, set the `HTTPS_PROXY` or `HTTP_PROXY` [environment variable](../13-Enterprise-Admin/network-config.md#proxy-configuration) to an `http://` or `https://` URL. The [sandbox network proxy](sandbox-reference.md#sandbox-network-proxy) then checks each host against your allowed and denied domains, and sends allowed traffic on through your corporate proxy.

### [](#test-your-policy-on-one-machine-per-platform)Test your sandboxing policy on one computer per platform

Test your policy with the programs your teams use, including programs that write to the macOS Keychain.

1

Confirm your policy loaded

Run `/status` at the Claude Code prompt. The `Setting sources` line lists [`Enterprise managed settings`](../13-Enterprise-Admin/managed-settings.md#read-the-source-in-/status).

2

Confirm a write outside the project fails

In a terminal, open a project folder other than your home folder and run `claude --permission-mode manual`. Ask Claude to run `touch ~/sandbox-probe`, and approve the command. The command [fails](sandbox-setup.md#confirm-commands-run-inside-the-sandbox) with `Read-only file system` on Linux and WSL2, or `Operation not permitted` on macOS.

When a program your teams use fails under the policy, find the setting for its error in [Troubleshoot Bash sandboxing](sandbox-troubleshooting.md). Then add that setting to your managed settings.

## [](#limit-what-developers-and-repositories-can-change)Limit what developers and repositories can change

Developers can loosen Bash sandboxing through their user settings, and repositories through their `.claude` settings files. These sections show which settings you can lock.

### [](#keep-developers-from-widening-the-policy)Limit which sandbox settings developers can change

Developers can loosen Bash sandboxing in `~/.claude/settings.json` or with the `--settings` flag. This table lists settings you can lock against developer changes, with keys named by their path in the `sandbox` object:

| Setting | How to lock it in managed settings |
|----|----|
| `network.allowedDomains`, `WebFetch(domain:...)` allow rules, [`network.httpProxyPort`](settings-reference.md#sandbox-network-httpproxyport), [`network.socksProxyPort`](settings-reference.md#sandbox-network-socksproxyport) | Set `network.allowManagedDomainsOnly` to `true`. Otherwise, traffic a developer sends through their own proxy port skips your managed allowed and denied domains. |
| [`filesystem.allowRead`](settings-reference.md#sandbox-filesystem-allowread) | Set [`filesystem.allowManagedReadPathsOnly`](settings-reference.md#sandbox-filesystem-allowmanagedreadpathsonly) to `true` |
| [`credentials.preset`](settings-reference.md#sandbox-credentials-preset) | Set the key to `"standard"`. Requires Claude Code v2.1.341 or later. Developers can still open a location that’s [hidden by default](sandbox-reference.md#credentials-hidden-by-default), such as with a `filesystem.allowRead` entry. [Some Claude Desktop sessions](sandbox-reference.md#hidden-credentials-in-claude-desktop) ignore the key, so add managed `deny` entries for the locations to hide there. |
| [`filesystem.disabled`](settings-reference.md#sandbox-filesystem-disabled), [`enableWeakerNestedSandbox`](settings-reference.md#sandbox-enableweakernestedsandbox), [`enableWeakerNetworkIsolation`](settings-reference.md#sandbox-enableweakernetworkisolation), [`allowAppleEvents`](settings-reference.md#sandbox-allowappleevents), [`allowNestedUserNamespaces`](settings-reference.md#sandbox-allownestedusernamespaces), [`allowNewRepositories`](settings-reference.md#sandbox-allownewrepositories), [`network.allowAllUnixSockets`](settings-reference.md#sandbox-network-allowallunixsockets), [`network.allowLocalBinding`](settings-reference.md#sandbox-network-allowlocalbinding) | Set each key to `false` |

Developers can add entries to the following keys, on top of your managed entries:

- `excludedCommands`
- [`filesystem.allowWrite`](settings-reference.md#sandbox-filesystem-allowwrite)
- [`filesystem.ask`](settings-reference.md#sandbox-filesystem-ask)
- [`network.allowUnixSockets`](settings-reference.md#sandbox-network-allowunixsockets)
- [`network.allowMachLookup`](settings-reference.md#sandbox-network-allowmachlookup)
- [`ignoreViolations`](settings-reference.md#sandbox-ignoreviolations)

Developers can also add paths that sandboxed commands can write to with [`Edit` allow rules](sandbox-reference.md#permission-rules), the `permissions.additionalDirectories` setting, and the `--add-dir` flag.

### [](#repository-settings-under-an-admin-required-sandbox)Limit how a repository can loosen Bash sandboxing

A repository’s `.claude/settings.json` and `.claude/settings.local.json` files can contain entries that loosen Bash sandboxing. You can have Claude Code ignore some of those entries. Requires Claude Code v2.1.285 or later. In managed settings, set the `sandbox.enabled` key to `true` and make either of the following changes:

- Set the `sandbox.network.allowManagedDomainsOnly` key to `true`
- Set the `sandbox.allowUnsandboxedCommands` key to `false`. You can also set `allowUnsandboxedCommands` to `false` with the `--settings` flag, unless managed settings set it to `true`.

The [example policy](#enforce-sandboxing-with-managed-settings) makes both changes. After either change, Claude Code ignores these repository entries for sandboxed commands:

| Repository setting | Entries Claude Code ignores |
|----|----|
| `excludedCommands`, `ignoreViolations`, `allowedDomains`, `allowUnixSockets`, `allowMachLookup` | List entries |
| `httpProxyPort`, `socksProxyPort` | Port values |
| `allowWrite`, `Edit` allow rules, `additionalDirectories` | Write paths |
| `WebFetch` allow rules | Hosts |
| `enableWeakerNestedSandbox`, `enableWeakerNetworkIsolation`, `allowAllUnixSockets`, `allowLocalBinding` | A `true` value |
| `enabled`, `failIfUnavailable` | A `false` value, when that key is `true` in user settings |
| `allowRead` | Network paths, paths with a wildcard other than a trailing `/**`, and paths at or under a path denied in managed settings, `--settings`, or user settings |

If a repository needs one of these entries, move the entry to managed settings. Developers might see no notice when Claude Code ignores a repository entry. Claude Code still applies a repository’s deny entries and its `autoAllowBashIfSandboxed` value. To control auto-allow, set the `autoAllowBashIfSandboxed` key in your policy.

## [](#plan-for-what-runs-outside-the-sandbox)Plan for tools and commands that run unsandboxed

Some tools and programs run outside the file, host, and credential limits in your sandboxing policy. The following list shows the separate control for each:

- **Claude’s file and web tools**: add [permission rules](permissions.md#tool-specific-permission-rules), such as [`Read` deny rules](permissions.md#read-and-edit)
- **Command hooks**: see the [`allowManagedHooksOnly`](settings-reference.md#allowmanagedhooksonly) key
- **Local MCP servers**: see [managed MCP](../06-MCP-Tools/General/managed-mcp.md)
- **Other processes**: see [tools and commands that run unsandboxed](sandbox-reference.md#what-runs-outside-the-sandbox)

Some shell commands and sessions can also run outside your policy’s limits:

- **Excluded commands**: commands matching an `excludedCommands` entry from you or [a developer](#keep-developers-from-widening-the-policy) can run unsandboxed and reach the same files, credentials, and hosts as the developer
- **Typed commands**: commands a developer types [after `!`](interactive-mode.md#shell-mode-with-prefix) run unsandboxed in most sessions
- **Anthropic-hosted sessions**: a session in an Anthropic-hosted environment [can start](settings-reference.md#sandbox-failifunavailable) with sandboxing dependencies missing, and then runs without your `sandbox` rules

## [](#next-steps)Next steps

These pages explain how to fix sandboxing errors, what sandboxed commands can reach, and what each sandbox setting does:

- [Fix Bash sandboxing errors](sandbox-troubleshooting.md)
- [Look up what sandboxed commands can reach](sandbox-reference.md)
- [Look up sandbox settings](settings-reference.md#sandbox-settings)


Configure auto mode


Overview
