---
title: "Bash sandboxing reference - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/sandbox-reference"
category: "02-Claude-Code-CLI"
fetched_at: "2026-12-17T06:19:41Z"
last_modified: "Thu, 17 Dec 2026 05:36:23 GMT"
tags: ["claude-code"]
---

## On this page

Back to top

- [What sandboxed commands can reach](#what-sandboxed-commands-can-reach)
  - [Default access for sandboxed commands](#filesystem-isolation)
  - [Credentials hidden by default](#credentials-hidden-by-default)
  - [Hidden credentials in Claude Desktop](#hidden-credentials-in-claude-desktop)
  - [Block reads outside your working directories](#block-reads-outside-your-working-directories)
  - [Configuration files that sandboxed writes can fail on](#protected-paths)
  - [Permission rules that change sandbox access](#permission-rules)
  - [Sandbox network proxy](#sandbox-network-proxy)
- [What runs outside the sandbox](#what-runs-outside-the-sandbox)
  - [Git data written inside the sandbox](#git-data)
- [Approvals while sandboxing is on](#approvals-while-sandboxing-is-on)
  - [New hosts and unsandboxed commands by permission mode](#hosts-outside-your-allowed-domains)
  - [Commands auto-allow can still ask about](#commands-auto-allow-can-still-ask-about)
- [Settings files for sandbox settings](#settings-files-for-sandbox-settings)
- [Related resources](#related-resources)

Bash sandboxing

# Bash sandboxing reference

Copy pageCopy page

Reference for Bash sandboxing: default access, what runs outside the sandbox, new hosts by permission mode, and sandbox settings files.

Copy pageCopy page

Bash sandboxing is a Claude Code feature in which your operating system limits where the shell commands Claude runs can write files and which network hosts they can reach. This page lists what sandboxed commands can reach, what runs outside the sandbox, and which requests your permission mode still decides. The [Bash sandboxing overview](sandboxing.md) explains how sandboxing works, and the [settings reference](settings-reference.md#sandbox-settings) describes each setting.

## [](#what-sandboxed-commands-can-reach)What sandboxed commands can reach

These sections list what a sandboxed command can write, read and connect to by default, and which permission settings change that access.

### [](#filesystem-isolation)Default access for sandboxed commands

The following table shows what a sandboxed command can reach before you change any sandbox settings:

| What the command touches | What it can reach by default |
|:---|:---|
| Writing files | Your [working directories](permissions.md#working-directories), a temporary folder at `$TMPDIR`, and [some other folders](settings-reference.md#sandbox-filesystem) |
| Reading files | Most files you can read on the computer running Claude Code, including credential files such as `~/.npmrc` and `~/.kube/config`. Some [common credential locations are hidden](#credentials-hidden-by-default) |
| Environment variables | Claude Code’s environment, including secrets such as `GITHUB_TOKEN` if you exported them |
| Network | Hosts on your [allowed list](sandbox-setup.md#network-isolation), which starts empty |

A host is a website or server, named by its domain, such as `example.com`. For other hosts, [your permission mode decides](#hosts-outside-your-allowed-domains) whether you’re asked, the command connects, or it’s blocked. [Set up Bash sandboxing](sandbox-setup.md#configure-sandboxing) shows how to allow other folders and hosts, or deny credentials.

### [](#credentials-hidden-by-default)Credentials hidden by default

On macOS, Linux, and WSL2, the sandbox hides these credential locations from sandboxed commands by default. This includes sandboxed commands on [self-hosted runners](../13-Enterprise-Admin/self-hosted-environments.md). Requires Claude Code v2.1.341 or later. [Some Claude Desktop sessions](#hidden-credentials-in-claude-desktop) leave these locations readable.

| Credentials | Hidden location |
|:---|:---|
| SSH | `~/.ssh` except `known_hosts`, `allowed_signers`, and up to 100 `*.pub` files |
| AWS | `~/.aws` |
| Google Cloud | `~/.config/gcloud` |
| Azure | `~/.azure` |
| Okta | `~/.okta` |
| Vault | `~/.vault-token` |
| Terraform | `~/.terraform.d/credentials.tfrc.json` and `~/.terraformrc` |
| GnuPG | `~/.gnupg` |
| Claude Code | Its sign-in token files |

The list applies only to sandboxed commands. Claude’s Read tool, unsandboxed retries, and [other things that run outside the sandbox](#what-runs-outside-the-sandbox) can still read these locations. To block the Read tool, add a [deny rule](permissions.md) such as `Read(~/.aws/**)`.The list doesn’t apply if you [disable filesystem isolation](settings-reference.md#sandbox-filesystem-disabled), or on Linux and WSL2 if you set [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](env-vars.md#what-the-subprocess-environment-scrub-removes). A location is also readable if you start Claude Code inside it or grant write access to it, such as with `filesystem.allowWrite` or `--add-dir`. On Linux and WSL2, a command can read a location that’s created or replaced after the command started.

Credentials for npm, the GitHub CLI, Git over HTTPS, Docker, and Kubernetes stay readable, because everyday commands use them. Environment variables, the macOS Keychain, API keys saved in `~/.claude.json`, and credentials stored in other locations aren’t covered. On WSL2, credentials in your Windows profile also aren’t covered. To protect another file or an environment variable, [add your own entry](sandbox-setup.md#protect-credentials). To let sandboxed commands read one location again, add its exact path to [`filesystem.allowRead`](settings-reference.md#sandbox-filesystem-allowread) in your user settings. To turn the whole list off, set [`sandbox.credentials.preset`](settings-reference.md#sandbox-credentials-preset) to `"none"` in the same file. If your organization [restricts `allowRead` to managed settings](settings-reference.md#sandbox-filesystem-allowmanagedreadpathsonly), ask your administrator to make the change. A repository you trust can still read these locations through hooks, MCP servers, and anything else that [runs outside the sandbox](#what-runs-outside-the-sandbox).

### [](#hidden-credentials-in-claude-desktop)Hidden credentials in Claude Desktop

In some sessions in Claude Desktop’s **Code** tab, sandboxed commands can read the [credential locations that are hidden by default](#credentials-hidden-by-default), even if you set [`sandbox.credentials.preset`](settings-reference.md#sandbox-credentials-preset) to `"standard"`. Which Desktop sessions hide these locations can change, so configure each location you need hidden or readable even if your sandboxed commands already work. To choose what sandboxed commands can read in both Desktop and terminal sessions, edit `~/.claude/settings.json` on the machine that runs the session:

- **To hide a location**: add a `deny` entry to [`sandbox.credentials.files`](sandbox-setup.md#protect-credentials) for its path, such as `~/.aws` or `~/.claude/.credentials.json`
- **To let commands read a location that your session hides by default**: add its exact path to [`sandbox.filesystem.allowRead`](settings-reference.md#sandbox-filesystem-allowread). If your organization [restricts `allowRead` to managed settings](settings-reference.md#sandbox-filesystem-allowmanagedreadpathsonly), ask your administrator to add the entry.

If you’re an administrator, check [when Claude Code applies the policy Desktop passes to it](../13-Enterprise-Admin/managed-settings.md#let-an-embedding-host-add-policy) before you add managed settings. Unless your [highest-priority managed source](../13-Enterprise-Admin/managed-settings.md#how-claude-code-combines-managed-sources) sets [`parentSettingsBehavior`](settings-reference.md#parentsettingsbehavior) to `"merge"`, Claude Code can drop that policy, which turns the sandbox off if only Desktop turned it on. On Windows, if you create a managed settings file, users also lose WSL sessions until you [allow them](../13-Enterprise-Admin/admin-setup.md#wsl-sessions-in-claude-code-desktop).

### [](#block-reads-outside-your-working-directories)Block reads outside your working directories

Sandboxed commands can read files in your home folder by default. To limit those reads, set the [`permissions.blockReadsOutsideWorkingDirectories`](settings-reference.md#permissions-blockreadsoutsideworkingdirectories) key to `true` in a [settings file](#settings-files-for-sandbox-settings). Requires Claude Code v2.1.257 or later. The key limits what sandboxed commands can read in your home folder and in common mount points, such as `/mnt`. They can still read your [working directories](permissions.md#working-directories) and some files that Git and Claude Code need. Claude’s file tools, such as Read and Grep, also refuse most reads outside your working directories. The settings reference lists [what stays readable and when the block skips sandboxed commands](settings-reference.md#sandboxed-commands-under-the-block).

### [](#protected-paths)Configuration files that sandboxed writes can fail on

A sandboxed command’s writes to some configuration files can fail, even inside your working directories. Such files include `.claude` settings files, `.mcp.json`, `.git/hooks`, `.git/config`, `.zshrc`, `.vscode`, `.idea`, and most of `~/.claude`. For example, `git config user.name "Your Name"` writes to `.git/config` and can fail. Edit these configuration files yourself, outside Claude Code. To see more paths for your session, run `/sandbox` and check the **Writes denied** row on the **Config** tab.

### [](#permission-rules)Permission rules that change sandbox access

Claude Code can apply the following [permission rules](permissions.md) from your [settings files](#settings-files-for-sandbox-settings) to sandboxed commands:

- **Domains**: `WebFetch(domain:host)` allow and deny rules. The **Yes, and don’t ask again** option on a network prompt adds one of these allow rules.
- **Write paths**: `Edit(path)` allow and deny rules
- **Read paths**: `Read(path)` deny rules

For domains, use an exact host or `*.example.com`, because sandboxing ignores domain wildcards such as `example.*`. For wildcards in paths, check [where wildcards work in sandbox paths](settings-reference.md#where-wildcards-work-in-sandbox-paths).

### [](#sandbox-network-proxy)Sandbox network proxy

By default, the operating system blocks a sandboxed command’s direct network connections, so the command connects through a sandbox network proxy on your computer. The proxy checks each host against your allowed and denied domains. Most database drivers ignore the proxy’s environment variables, such as `HTTPS_PROXY`, so they fail to connect, even to hosts you allow. [Troubleshoot Bash sandboxing](sandbox-troubleshooting.md#tools-that-ignore-the-proxy) shows how to run such programs.

The proxy checks hostnames, which can leave room for [domain fronting](../05-Agent-SDK/agent-sdk-secure-deployment.md#sandbox-runtime).

## [](#what-runs-outside-the-sandbox)What runs outside the sandbox

Sandboxing covers the shell commands Claude runs with the Bash, PowerShell, and Monitor tools, and the programs those commands start. Claude’s file and web tools, such as Read, Edit, Write, WebFetch, and WebSearch, run outside the sandbox and follow your [permission rules](permissions.md). Apps that Claude controls through [computer use](computer-use.md) run unsandboxed too, and so do the git commands Claude Code runs for features such as [worktrees](worktrees.md). Programs configured in Claude Code can run with the same access you have on your computer, for example:

- Command [hooks](../07-Hooks/hooks.md)
- Local [MCP servers](../06-MCP-Tools/General/mcp.md)
- [Plugin](../08-Plugins-Skills/plugins-security.md) LSP servers and monitors
- [Mods](../08-Plugins-Skills/plugins-mods-overview.md#what-a-mod-can-reach)
- Your [status line](statusline.md) command and [`apiKeyHelper`](settings-reference.md#apikeyhelper) script

Shell commands can run unsandboxed too, for example:

- Commands you [exclude](sandbox-setup.md#run-commands-outside-the-sandbox-with-excludedcommands)
- Commands Claude [retries outside the sandbox](sandbox-setup.md#the-unsandboxed-retry-escape-hatch)
- Commands you type [after `!` at the Claude Code prompt](interactive-mode.md#shell-mode-with-prefix)
- Commands Claude runs when [sandboxing fails to start](sandbox-setup.md#require-a-working-sandbox)

To limit tools and commands that run outside the sandbox, run Claude Code (local mode) in a [container or virtual machine](sandbox-environments.md) with a network allowlist.

### [](#git-data)Git data written inside the sandbox

A sandboxed command can write to parts of your repository’s `.git` folder. If it plants malicious files there, git may write files or run programs outside the sandbox the next time you, Claude Code, or CI runs git. To lower this risk, use [auto mode](permission-modes.md#eliminate-prompts-with-auto-mode) with the [regular permissions](sandbox-setup.md#sandbox-modes) sandbox mode, or [block writes](settings-reference.md#sandbox-filesystem-denywrite) to the `.git` folder. In a linked worktree, block the main repository’s `.git` folder. If you block writes, git commands that write, such as `git commit`, fail inside the sandbox.

## [](#approvals-while-sandboxing-is-on)Approvals while sandboxing is on

These sections list requests your [permission mode](permission-modes.md) still decides, and the commands [auto-allow](sandbox-setup.md#auto-allow-mode) can still ask about.

### [](#hosts-outside-your-allowed-domains)New hosts and unsandboxed commands by permission mode

While sandboxing is on, your permission mode still decides when a command tries to connect to a host you haven’t allowed. Your permission mode also decides when Claude asks to run a command unsandboxed, such as after a failure. A denied domain, the `strictAllowlist` setting, or the managed `allowManagedDomainsOnly` setting can [refuse a host](sandbox-troubleshooting.md#connection-blocked-by-network-allowlist) before your permission mode sees it. This table shows what each permission mode does with both requests, in both [sandbox modes](sandbox-setup.md#sandbox-modes) and even with an empty list of allowed domains:

| Permission mode | Host you haven’t allowed | Unsandboxed command needing approval |
|:---|:---|:---|
| Manual, `acceptEdits` | You’re asked | You’re asked |
| `auto` | Claude can name the host in the command’s `allowed_domains` parameter for the [classifier](permission-modes.md#how-the-classifier-evaluates-actions) to review with the command. Hosts Claude didn’t name can be blocked | The classifier decides, apart from [actions no mode auto-approves](permission-modes.md#actions-no-mode-auto-approves) |
| `plan` | The command can connect if `bypassPermissions` mode is available. Otherwise, you’re asked | See [how plan mode handles commands](permission-modes.md#analyze-before-you-edit-with-plan-mode) |
| `dontAsk` | Blocked | Denied |
| `bypassPermissions` | The command connects with no prompt | The command can run with no prompt, apart from [actions no mode auto-approves](permission-modes.md#actions-no-mode-auto-approves) |

Some unsandboxed commands can skip approval, for example:

- Unsandboxed retries and [excluded commands](sandbox-setup.md#run-commands-outside-the-sandbox-with-excludedcommands) that match an allow rule such as `Bash(curl *)`
- Read-only excluded commands
- Excluded filesystem commands, such as `mkdir` and `touch`, in `acceptEdits` mode

### [](#commands-auto-allow-can-still-ask-about)Commands auto-allow can still ask about

With [auto-allow](sandbox-setup.md#auto-allow-mode) on, Claude Code approves most sandboxed Bash commands with no prompt. Claude Code can still ask about or block sandboxed commands, for example:

- Commands that match a [Bash deny rule](permissions.md#bash-rule-limits), or an [ask rule](permissions.md#how-permissions-interact-with-sandboxing) such as `Bash(git push *)`
- Some commands that name a path under a [`Read` or `Edit` deny rule](permissions.md#read-and-edit), even one in the [`allowRead` list](settings-reference.md#sandbox-filesystem-allowread). Requires Claude Code v2.1.345 or later
- A top-level `rm` or `rmdir` command on a recognized [critical path](permission-modes.md#which-paths-are-critical)
- PowerShell commands and some Monitor commands
- Commands in [plan mode](permission-modes.md#analyze-before-you-edit-with-plan-mode) or [auto mode](permission-modes.md#eliminate-prompts-with-auto-mode)
- Commands that set a variable first, such as `FOO=bar npm test`

## [](#settings-files-for-sandbox-settings)Settings files for sandbox settings

Add sandbox settings to one of these files. The file decides whether a setting applies across your projects or to one.

- **`~/.claude/settings.json`**: applies across projects.
- **`.claude/settings.local.json`**: applies to one project. Claude Code [can ignore entries in this file](sandbox-admin-config.md#repository-settings-under-an-admin-required-sandbox), such as when managed settings set `allowManagedDomainsOnly` to `true` or `allowUnsandboxedCommands` to `false`. [Background sessions](../09-Agents-Patterns/agent-view.md#settings-and-provider) read settings from the folder they run in.

## [](#related-resources)Related resources

These pages explain Bash sandboxing, its setup, and its errors.

- [Bash sandboxing overview](sandboxing.md): what sandboxing is and how it works with permissions
- [Set up Bash sandboxing](sandbox-setup.md): turn sandboxing on and allow folders, hosts, and programs
- [Troubleshoot Bash sandboxing](sandbox-troubleshooting.md): fixes for specific error messages


Set up


Troubleshoot
