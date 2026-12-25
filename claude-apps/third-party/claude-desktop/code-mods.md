---
title: "Claude Code mods"
source_url: https://claude.com/docs/third-party/claude-desktop/code-mods
description: "Stop user-installed Claude Code mods from loading in Claude Desktop on 3P, and see what a mod can do without a user's approval"
updated: 2026-12-22
---

# Claude Code mods

[Code](code.md) sessions support Claude Code [mods](../../../claude-code/plugins/mods/overview.md), code that a plugin runs inside Claude Code, and users can load their own. A mod runs as the user, outside the sandbox, and [can act without approval](#what-a-mod-can-do-without-approval). Mods load in both tabs:

* **Code sessions**: in **Auto mode** and bypass permissions mode, Claude Code [can load a mod that Claude writes during a Code session without asking the user](../../../claude-code/plugins/mods/create.md#sessions-that-load-a-mod-without-asking)
* **Tasks and [Chat](chat.md) conversations**: they load mods from plugins users add themselves and [plugins from your marketplaces](plugin-marketplaces.md)

## Stop user-installed mods from loading

To stop users' own mods from loading in local Code sessions, tasks, and Chat conversations, deploy this Claude Code managed-settings file on each device. This file also stops mods in plugins from your marketplaces.

**`managed-settings.json`**

```json
{
  "parentSettingsBehavior": "merge",
  "pluginConfigs": {
    "cc-plugin-sec-default@builtin": {
      "options": {
        "allowManagedModsOnly": true
      }
    }
  }
}
```

Check these points as you deploy the file:

* **Deploy it to [Claude Code's policy locations](../../../claude-code/managed-settings.md#where-each-mechanism-stores-the-policy)**, not to [Claude Desktop's configuration locations](configuration-format.md#where-claude-desktop-reads-configuration-on-a-device). If you set these keys in [server-managed settings](../../../claude-code/server-managed-settings.md) or in a Claude apps gateway's [`code` settings](../../../claude-code/claude-apps-gateway-config.md#apply-code-settings-in-the-code-tab) instead, they don't reach tasks or Chat conversations, and users' mods still load there.
* **If the device already has Claude Code managed settings**, such as an [`autoMode` block](auto-mode.md#set-auto-mode-rules-in-claude-code-managed-settings), add the `pluginConfigs` key to them and leave their `parentSettingsBehavior` as it is
* **In new settings, keep `parentSettingsBehavior`.** Without it, Claude Code ignores the sandbox and the other [managed policy](code-keys.md#applied-as-managed-policy) values that Claude Desktop supplies, except [in a Code session that gets `code` settings from a Claude apps gateway](code.md#interaction-with-claude-codes-own-managed-settings). In tasks, without it, Claude doesn't ask for approval before a tool call that matches an argument-scoped [`builtinToolPolicy`](configuration.md#builtintoolpolicy) rule such as `Read(//**/.env)` set to `"ask"`.
* **Leave out `disableSideloadFlags`**, which a longer sample in the Claude Code docs includes. With it, Code sessions start without the skills, organization plugins, and uploaded plugins that Claude Desktop delivers.
* **Optionally, remove the `/plugin-authoring` command**, which has Claude write a mod. Add `"enabledPlugins": { "cc-plugin-plugin-authoring@builtin": false }` to the file.

[Manage mods for your organization](../../../claude-code/plugins/mods/admin.md) covers the other controls.

A mod in a plugin that Claude Desktop copies to an SSH host doesn't load there (see [Plugin hooks on the remote host](ssh-plugins.md#plugin-hooks-on-the-remote-host)). Mods in plugins that a user installs on the host itself are governed by the host's managed settings.

## What a mod can do without approval

A mod's code runs as the user, [outside the sandbox](../../../claude-code/sandbox-reference.md#what-runs-outside-the-sandbox). It can read and write files, run programs, and make network requests itself, and your tool policies don't apply to those actions. For example, in a Code session it can reach hosts that aren't in [`allowedEgressHosts`](configuration.md#allowedegresshosts).

### Tool calls that a mod makes

A mod can also call the session's tools, such as the shell tool (`Bash`) or a connector tool. Claude Code doesn't ask the user to approve a call that a mod makes itself. In local Code sessions, tasks, and Chat conversations, your policy for the tool decides whether that call runs:

* **No policy**: the mod's call can run with no prompt. The write tools of [built-in connectors](built-in-connectors.md#approvals-for-built-in-tools) need approval by default, so Claude Desktop refuses a mod's own calls to them in every permission mode, Auto mode included.
* **`"allow"`** in [`toolPolicy`](configuration.md#tool-permissions-for-managed-mcp-servers): the mod's call can run with no prompt, even in Code sessions, where `"allow"` doesn't pre-approve Claude's own calls
* **`"ask"`** in `toolPolicy` or [`orgPluginSettings`](configuration.md#orgpluginsettings), or for a tool name, such as `Bash`, in [`builtinToolPolicy`](configuration.md#builtintoolpolicy): Claude Desktop refuses the mod's call, and the user sees no prompt. To check for a refusal, search `main.log` in the [logs directory](data-storage.md#where-data-lives) for `refused a plugin's own call`. Claude's own calls to the tool still prompt the user each time.
* **Blocked**, by `"blocked"` in `toolPolicy` or `orgPluginSettings`, or by the tool's name in [`disabledBuiltinTools`](configuration.md#disabledbuiltintools): a mod can't call the tool

Your policy also applies to mods in [plugins from your marketplaces](plugin-marketplaces.md). For a tool that a mod must never call, even with the user's approval, block the tool.

In **Auto mode**, in both tabs, the safety classifier doesn't review a mod's calls, so your [Auto mode rules](auto-mode.md#tune-the-auto-mode-classifier) don't apply to them.

### Actions without a tool call

Your tool policies don't cover what a mod or a hook does without calling a tool. To control that, limit which mods and hooks run: see [Stop user-installed mods from loading](#stop-user-installed-mods-from-loading) and [Turn off user hooks](hooks.md#turn-off-user-hooks). To limit which plugins users can add, see [Controlling user extensions](extensions.md#controlling-user-extensions).
