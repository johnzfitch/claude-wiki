---
title: "Set up Bash sandboxing"
source_url: https://code.claude.com/docs/en/sandbox-setup
description: "Choose a sandbox mode, turn on Bash sandboxing, check that it works, and change which folders, hosts, and credentials sandboxed commands can reach."
updated: 2026-12-22
---

# Set up Bash sandboxing

[Bash sandboxing](sandboxing.md) limits where Claude's shell commands can write and which websites and servers they can connect to. Use this page to turn it on and change those limits. Bash sandboxing [isn't a security boundary](sandboxing.md).

## Prerequisites

The packages you need for Bash sandboxing depend on your operating system.

**macOS**

Bash sandboxing runs on macOS with nothing to install.

**Linux and WSL2**

Install bubblewrap and socat, two programs the Linux sandbox uses. On Debian or Ubuntu, install both with this command, then restart Claude Code.

```bash
sudo apt-get install bubblewrap socat
```

On Ubuntu, [AppArmor can stop bubblewrap from starting](sandbox-troubleshooting.md#ubuntus-apparmor-restriction-on-user-namespaces-stops-bubblewrap-here).

**Windows**

On Windows, run Claude Code in [WSL2](setup.md#set-up-on-windows) to use Bash sandboxing, and install what the Linux and WSL2 tab lists.

## Turn on Bash sandboxing

To turn sandboxing on, choose one of two sandbox modes. Then turn sandboxing on for [one project](#turn-on-sandboxing-for-one-project-with-sandbox) or across projects, and run two test commands.

If you use [auto mode](permission-modes.md#eliminate-permission-prompts-with-auto-mode), restart Claude Code after turning sandboxing on. After the restart, Claude can [list the websites and servers a command needs](sandbox-reference.md#new-hosts-and-unsandboxed-commands-by-permission-mode).

### Choose a sandbox mode

A sandbox mode sets how often Claude Code asks you to approve sandboxed commands. Both sandbox modes apply the same limits.

The following table shows what each sandbox mode does and when to pick it:

| Mode (label in `/sandbox`) | What happens | Pick it when |
| --- | --- | --- |
| **Sandbox commands, with regular permissions** | Claude Code asks for approval as your permission rules and permission mode say. | You want to keep reviewing commands. |
| **Sandbox commands, with auto-allow** | Claude Code approves most sandboxed Bash commands for you, so you see fewer prompts. | You want fewer prompts. |

Regular permissions is [the default](settings-reference.md#sandboxautoallowbashifsandboxed). With auto-allow, [some commands can still prompt](sandbox-reference.md#commands-auto-allow-can-still-ask-about), such as ones that match an [ask rule](permissions.md) like `Bash(git push *)`.

Auto-allow is a sandbox mode. [Auto mode](permission-modes.md) is a permission mode in which a [classifier](permission-modes.md#how-auto-mode-evaluates-actions) reviews Claude's actions. In Claude Code v2.1.345 and later, auto-allow doesn't approve commands in auto mode. On earlier versions, commands that auto-allow approves can skip that classifier. If every command prompts you in auto mode, see [How permissions interact with sandboxing](permissions.md#how-permissions-interact-with-sandboxing).

> [!WARNING]
> With auto-allow, Bash commands can change or delete files with no prompt, in folders that sandboxed commands can write to. A script a command writes there can later run outside the sandbox. For example, Claude can ask to rerun it unsandboxed, or you might run it yourself.

### Turn on sandboxing for one project with `/sandbox`

The `/sandbox` command turns sandboxing on for one project. A project is the folder you started Claude Code in, or the git repository that contains that folder. Claude Code saves the sandbox mode you pick in the project's `.claude/settings.local.json` file.

**1. Open the sandbox panel**

Type `/sandbox` in Claude Code and press Enter.

**2. Pick a sandbox mode**

On the **Mode** tab, press the down arrow to move into the list. Use the arrow keys to reach a sandbox mode, then press Enter.

The check mark shows the sandbox mode in use.

*[Image: The Sandbox panel with three tabs: Mode, Overrides, and Config. The Mode tab lists three options: Sandbox commands, with auto-allow; Sandbox commands, with regular permissions, which the cursor points to; and No sandbox, which has a check mark.]*

**3. Read the confirmation**

Claude Code prints a line such as `✓ Sandbox enabled with regular bash permissions`.

*[Image: The /sandbox command in the conversation, followed by the line: Sandbox enabled with regular bash permissions.]*

#### If `/sandbox` shows only the Dependencies tab

When a program that the sandbox needs is missing, the `/sandbox` panel shows only the **Dependencies** tab. The tab lists each program and marks the missing ones. Install them, then restart Claude Code. If the tab reports Ubuntu's AppArmor restriction, [fix the restriction](sandbox-troubleshooting.md#ubuntus-apparmor-restriction-on-user-namespaces-stops-bubblewrap-here).

In this picture from Linux, bubblewrap is missing.

*[Image: The Sandbox panel with a single tab, Dependencies. It lists ripgrep as found, bubblewrap as not installed with the hint apt install bubblewrap, and socat and the seccomp filter as installed.]*

### Turn on sandboxing across projects

To turn sandboxing on across projects, add this setting to `~/.claude/settings.json`.

```json
{
  "sandbox": {
    "enabled": true
  }
}
```

To use auto-allow, set both `sandbox.enabled` and `sandbox.autoAllowBashIfSandboxed` to `true`. The Bash sandboxing reference explains [which settings file applies](sandbox-reference.md#settings-files-for-sandbox-settings).

You can ask Claude to make these edits for you.

### Check that sandboxing works

Two commands that the sandbox blocks show whether sandboxing works. Run this check in the Manual [permission mode](permission-modes.md). Other permission modes can approve Claude's request to rerun a command outside the sandbox, and the rerun can then succeed.

**1. Start Claude Code in the Manual permission mode**

Start Claude Code in a project where sandboxing is on, and switch to the Manual permission mode. Pick a project folder other than your home folder, which the first test command writes to.

**2. Ask Claude to run two commands**

Ask Claude to run these two commands, and approve each one if asked.

```bash
touch ~/sandbox-probe
curl --noproxy '*' https://example.com
```

**3. Decline any unsandboxed retry**

If Claude asks to rerun either command unsandboxed, choose the **No** option.

**4. Read the errors**

Claude receives the error text, so ask Claude what each error says. The first command fails with `Read-only file system` on Linux and WSL2, or `Operation not permitted` on macOS. The second fails with `Could not resolve host`.

If the file `~/sandbox-probe` appears, delete it. Then type `/sandbox` to check that sandboxing is on and [the programs it needs](#if-sandbox-shows-only-the-dependencies-tab) are installed.

### Turn off sandboxing

To turn sandboxing off for the project you're in, run `/sandbox` and select the **No sandbox** option on the **Mode** tab.

The **No sandbox** option can be missing when both of these are true:

* Your administrator turned on the [`allowManagedDomainsOnly`](sandbox-admin-config.md#limit-how-a-repository-can-loosen-bash-sandboxing) setting
* You turned sandboxing on in your user settings file, `~/.claude/settings.json`

To bring the option back, remove the `sandbox.enabled` key from your user settings file. Sandboxing then also turns off in other projects that rely on that file.

## Change what sandboxed commands can reach

A sandboxed command can fail when the program it runs needs a folder or host outside the ones the sandbox allows by [default](sandbox-reference.md#default-access-for-sandboxed-commands). A host is a website or server.

### Allow writes to another folder

To let sandboxed commands write to another folder, add the folder to the `sandbox.filesystem.allowWrite` setting in `~/.claude/settings.json`. A program that keeps a cache or build output outside the folder you started Claude Code in can fail when it first writes there.

> [!WARNING]
> Keep any folder you allow off your `$PATH` and away from shell startup files such as `~/.bashrc`. A command could write a program there, and that program could later run outside the sandbox.

On Linux and WSL2, create each folder before you add it, or writes there fail with `Read-only file system`. This `allowWrite` setting allows two folders.

```json
{
  "sandbox": {
    "filesystem": {
      "allowWrite": ["~/.cache/my-tool", "/tmp/build"]
    }
  }
}
```

### Allow a website or server

To let sandboxed commands connect to a website or server, allow its host name, such as `example.com`. In the Manual permission mode, a command that tries to connect to a host you haven't allowed can bring up the **Network request outside of sandbox** prompt. The **Yes** option allows that host for the session.

> [!WARNING]
> A command can send anything it reads to a host you allow, so avoid broad hosts such as `github.com`.

To allow hosts ahead of time, list them in `sandbox.network.allowedDomains` in `~/.claude/settings.json`. In this example, `example.com` matches only that host, and `*.example.com` matches subdomains such as `www.example.com`.

```json
{
  "sandbox": {
    "network": {
      "allowedDomains": ["example.com", "*.example.com"]
    }
  }
}
```

### Block hosts you haven't allowed

By default, your [permission mode decides on hosts you haven't allowed](sandbox-reference.md#new-hosts-and-unsandboxed-commands-by-permission-mode), so a command can reach the network even when you've allowed no hosts. To refuse those hosts with no prompt, set [`sandbox.network.strictAllowlist`](settings-reference.md#sandboxnetworkstrictallowlist) to `true` in `~/.claude/settings.json`.

### Deny access to your credentials

Claude Code v2.1.341 and later [hide common credential locations by default](sandbox-reference.md#credentials-hidden-by-default). Sandboxed commands can read your other credential files and see secrets you exported as environment variables. To limit that access, deny each file, folder, and variable in the [`sandbox.credentials`](settings-reference.md#sandboxcredentials) setting in `~/.claude/settings.json`.

This `sandbox.credentials` setting denies two credential locations and one variable.

```json
{
  "sandbox": {
    "credentials": {
      "files": [
        {"path": "~/.npmrc", "mode": "deny"},
        {"path": "~/.kube", "mode": "deny"}
      ],
      "envVars": [{"name": "GITHUB_TOKEN", "mode": "deny"}]
    }
  }
}
```

To block Claude's Read tool too, add a [`Read` deny rule](permissions.md#read-and-edit).

## Control what runs outside the sandbox

Some commands can run outside the sandbox, with no sandbox limits, such as commands you exclude.

### Run a program outside the sandbox

To run a program that fails inside the sandbox, add a pattern for its command to `sandbox.excludedCommands` in `~/.claude/settings.json`. First, try [allowing the folders](#allow-writes-to-another-folder) and [hosts](#allow-a-website-or-server) that the program needs, because that keeps the command sandboxed.

> [!WARNING]
> An excluded command runs with no sandbox limits and goes through your permission rules and permission mode, so it can skip the prompt. Claude can edit a script or Docker Compose file first, then run it unsandboxed. Keep each pattern as narrow as the program allows.

This `excludedCommands` pattern runs `docker compose` commands outside the sandbox. End a pattern with ` *` to match the command with or without arguments.

```json
{
  "sandbox": {
    "excludedCommands": ["docker compose *"]
  }
}
```

Some forms of a matching command [can stay sandboxed](settings-reference.md#sandboxexcludedcommands), such as one chained after another command with `&&`. On Linux and WSL2, Claude Code ignores the list while the [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](env-vars.md#variables) variable is set to `1`.

### Turn off unsandboxed retries

By default, Claude can ask to retry a command outside the sandbox, such as after the command fails. In the Manual permission mode, you see a prompt. In a terminal, its title includes the word **unsandboxed**. A matching [allow rule](permissions.md), auto mode's classifier, or `bypassPermissions` mode can approve the request with no prompt.

To keep these retries inside the sandbox, turn on strict sandbox mode with the **Strict sandbox mode** option on the **Overrides** tab of `/sandbox`. Commands you [exclude](#run-a-program-outside-the-sandbox) and commands you type [after `!`](interactive-mode.md#shell-mode-with--prefix) can still run outside it. To set strict sandbox mode in a settings file, set [`sandbox.allowUnsandboxedCommands`](settings-reference.md#sandboxallowunsandboxedcommands) to `false` in `~/.claude/settings.json`.

### Require a working sandbox

By default, Claude's commands run outside the sandbox when sandboxing is unavailable, such as when bubblewrap isn't installed. Type `/status` to see a **Sandbox not running** line with the reason. That line requires Claude Code v2.1.327 or later.

To make Claude Code refuse to start in that case, set [`sandbox.failIfUnavailable`](settings-reference.md#sandboxfailifunavailable) to `true` in `~/.claude/settings.json`.

## Related resources

These pages cover settings, fixes, and team setup.

* [Bash sandboxing reference](sandbox-reference.md): default file and network access, what each permission mode does, and where sandbox settings live
* [Troubleshoot Bash sandboxing](sandbox-troubleshooting.md): fixes for specific error messages
* [Require Bash sandboxing for your organization](sandbox-admin-config.md): managed settings for teams
