---
title: "Plugins overview"
source_url: https://code.claude.com/docs/en/plugins/overview
description: "Understand what a Claude Code plugin is, when you need one instead of a standalone skill or MCP server, and which page to read to install or create one."
updated: 2026-12-23
---

# Plugins overview

A Claude Code plugin is a directory of skills, agents, hooks, MCP servers, or other components that Claude Code installs and loads as one unit. Most plugins come from a marketplace, which is a catalog that lists plugins and where to fetch each one. You can also load a plugin from a folder someone gives you, or [build your own](create.md).

> [!NOTE]
> These cases are covered on other pages:
>
> * **You use claude.ai chat or Cowork and not Claude Code**: see [Plugins on claude.ai and in Cowork](../../claude-apps/plugins/overview.md)
> * **You built an MCP server and want it in Anthropic's directory**: see [Publish to the directory](../../claude-apps/directory/publish.md)
> * **You want Claude Code inside VS Code or a JetBrains IDE**: that's the VS Code extension or the JetBrains plugin, not a Claude Code plugin. See [Use Claude Code in VS Code](../vs-code.md) or [JetBrains IDEs](../jetbrains.md)

To try a plugin now, run `/plugin` in a Claude Code terminal session and install one from the **Discover** tab, which lists the plugins from your marketplaces. From there:

* [Install and manage plugins](install.md): the full install steps, scopes, and other surfaces
* [Create a plugin](create.md): build your own
* [Decide whether you need a plugin](#decide-whether-you-need-a-plugin): whether a plugin is the right tool for what you want

## Understand what a plugin is

A plugin is a directory of components, usually with a manifest. The manifest, a JSON file at `.claude-plugin/plugin.json`, gives the plugin its name and can add a version, a description, and other [metadata](manifest-reference.md). The components are what the plugin adds to Claude Code, such as:

* [**Skills**](components.md#skills): `SKILL.md` instructions Claude loads when relevant, and that you can also run as a command
* [**Agents**](components.md#agents): subagent definitions Claude can delegate to
* [**Hooks**](components.md#hooks): commands Claude Code runs at points in its lifecycle, such as after every edit
* [**A hooks module**](mods/overview.md): hooks written as JavaScript functions, which can also draw panes and add commands. A plugin that has one is called a mod. Some mods are [built into Claude Code](mods/overview.md#mods-built-into-claude-code).
* [**MCP servers**](components.md#mcp-servers): tool servers Claude Code connects to while the plugin is enabled

This diagram shows a plugin named `my-plugin` that holds a skill, an agent, hooks, and an MCP server, and what you get from each file once the plugin loads.

*[Image: Diagram in two columns joined by five straight arrows. Left, the directory of a plugin named my-plugin, holding a manifest at .claude-plugin/plugin.json, skills/review/SKILL.md, agents/reviewer.md, hooks/hooks.json, .mcp.json, and other components. Right, what each file gives you in your session: the manifest sets the plugin name, my-plugin; the skill runs as /my-plugin:review; the agent file is a subagent Claude can delegate to; the hooks file holds hooks that run on lifecycle events; and .mcp.json adds an MCP server that gives Claude tools.]*

For component types a plugin can hold, with an example of each, see [Plugin components](components.md). To see where each piece is located in a plugin's directory, use the [plugin explorer](components.md#explore-the-plugin-directory) on that page.

### Decide whether you need a plugin

Skills, subagents, hooks, and MCP servers all work on their own, without a plugin. A skill you save in `~/.claude/skills/`, for example, is available in every project on your machine. To set one up on its own, see [Skills](../skills.md), [Subagents](../sub-agents.md), [Hooks](../hooks-guide.md), or [MCP](../mcp.md).

Use a plugin when you want several skills, subagents, hooks, or MCP servers packaged as one unit. Install one to get a setup someone else built, with one command and updates from its marketplace. Make one to share your own setup, install it in many projects, or publish versioned releases.

### What an enabled plugin adds to your sessions

An enabled plugin is part of every session, not only the sessions where you use it. That has a few consequences worth knowing before you install one:

* **Context and usage**: for each skill, agent, and command that [Claude can invoke on its own](../skills.md#control-who-invokes-a-skill), the name and description are in Claude's context on every turn so that Claude knows it exists. Those tokens count toward your usage and leave less room in the [context window](../context-window.md) even in sessions where nothing from the plugin runs. The full text of a skill or agent loads only when it's used. What the plugin's MCP servers add per turn follows [MCP tool search](../mcp.md#scale-with-mcp-tool-search).
* **Processes**: MCP servers the plugin defines run alongside each session where it's enabled, and its hooks fire at their events.
* **Permissions**: what the plugin runs, it runs as you. See [Plugin security and trust](security.md) for what to review first.

You can check a plugin's footprint at each stage:

* **Before you install**: open the plugin from the **Marketplaces** tab in `/plugin`. Plugins in Anthropic's official marketplace show a **Context cost** estimate there.
* **After you install**: [Measure what a plugin costs](measure.md#measure-what-a-plugin-costs) shows how to read a plugin's footprint, and the **Installed** tab's **Not used recently** group lists plugins you could turn off.
* **To stop it without uninstalling**: disable the plugin with `/plugin` or, in your shell, `claude plugin disable`. See [Manage installed plugins](install.md#manage-installed-plugins).

## Get plugins from a marketplace

A marketplace is a repository or directory with a `.claude-plugin/marketplace.json` file that lists plugins and where to fetch each one. It's a catalog, not a hosted store. You add a marketplace once, then install plugins from it by name, such as `commit-commands@claude-plugins-official`.

> [!NOTE]
> A plugin marketplace isn't [Claude Marketplace](https://claude.com/marketplace). Claude Marketplace is the website at claude.com/marketplace where you browse plugins, connectors, partner products, and service partners. It isn't a marketplace you add with `/plugin marketplace add`.

Claude Code adds Anthropic's official marketplace the first time you start an interactive terminal session, unless a [managed policy](org.md#allow-the-official-marketplace-and-your-own) blocks it. For topic-specific and deprecated marketplaces, see [Anthropic's marketplaces](anthropic-marketplaces.md). To see what the official one lists, open the **Discover** tab of `/plugin` in a session or browse [Claude Marketplace](https://claude.com/marketplace/plugins).

This diagram shows the path from a marketplace to your session. A marketplace lists a plugin, you install that plugin, and Claude Code loads its components.

*[Image: Diagram of the marketplace path in three boxes, left to right. A marketplace, a catalog of plugins, lists a plugin. The plugin is one directory installed as a unit, holding skills, agents, hooks, MCP servers, and other components. You install the plugin into Claude Code, which loads its components.]*

[Install and manage plugins](install.md#install-a-plugin) has the install steps for each place you run Claude Code. While you're developing a plugin, load it straight from its folder with `--plugin-dir`, as [Develop without a marketplace](create.md#develop-without-a-marketplace) shows.

### Make an installed plugin available in your session

Before a plugin you installed gives you a skill you can run, it has to be present at each of these layers:

* **Settings**: your settings list the marketplaces you've added and the plugins that are enabled.
* **Disk**: `~/.claude/plugins/` holds what Claude Code has fetched and installed.
* **Session**: plugins load at startup, or when you [reload plugins](loading.md#check-which-stage-a-plugin-reached).

Read [Plugin loading reference](loading.md) for the rules at each layer, including which settings file takes precedence and where the files are on disk.

## Tell Anthropic's marketplaces from third-party ones

A marketplace's name places it in one of three tiers. Claude Code accepts the official and community names for marketplaces sourced from `github.com/anthropics/` repositories:

* **Official**: marketplaces with one of Anthropic's [official marketplace names](security.md#official-marketplace-names), including `claude-plugins-official` and `claude-code-plugins`.
* **Community**: marketplaces with one of Anthropic's community names, such as `claude-community`. [Identify Anthropic's marketplaces by name](security.md#identify-anthropics-marketplaces-by-name) lists them.
* **Third-party**: every other marketplace. A marketplace your coworker or your organization publishes is third-party.

Whatever the tier, a plugin you install can run code with your user privileges. Read [Plugin security and trust](security.md) for how to review a plugin before you install it.

Through [managed settings](../settings.md#settings-files-and-who-they-affect), an organization can allowlist or block marketplaces, force-install plugins, and turn off session-only loading. Read [Manage plugins for your organization](org.md) for those controls.

## Understand install scopes

You can enable a plugin for yourself, for everyone in a repository, or for yourself in one repository:

* **User scope**: enabled for you in every project on this computer
* **Project scope**: enabled for everyone who works in this repository, through the committed `.claude/settings.json`. Each collaborator still [installs it on their own machine](loading.md#enabled-in-project-settings-but-not-installed)
* **Local scope**: enabled for you in this repository only

A plugin you install at user scope in the terminal, the desktop app's local sessions, or the VS Code extension is available in the other two on that computer, because all three read the same settings files. See [Choose an install scope](install.md#choose-an-install-scope) for how to pick one.

A cloud session, including one in the browser at claude.ai/code, doesn't load the plugins in your local settings. For install steps in the terminal, VS Code, and the desktop app, and for what a cloud session loads, see [Install a plugin](install.md#install-a-plugin).

> [!NOTE]
> The same plugin format also installs on claude.ai and in Cowork, where a different set of components loads. For those surfaces, see [Plugins on claude.ai and in Cowork](../../claude-apps/plugins/overview.md) on claude.com and its [component support table](../../claude-apps/plugins/platform-support.md#compare-component-support-by-app).

## Next steps

Start by [installing a plugin](install.md) from Anthropic's official marketplace, which Claude Code adds the first time you start an interactive terminal session. To see what's available, run `/plugin` in a terminal session or browse [Claude Marketplace](https://claude.com/marketplace/plugins) on the web.

To build your own, [Create a plugin](create.md) starts with an empty directory and ends with a working plugin.

Once you've installed or built a plugin, these pages cover what comes next:

* **Share what you built**: [Publish and distribute a plugin](publish.md), through your own marketplace or [Anthropic's directory](publish.md#submit-to-anthropics-directory)
* **Check whether it works and is used**: [Test plugins with evals](../plugin-evals.md) and [Measure plugin cost and usage](measure.md)
* **Run a marketplace**: [Create a marketplace](create-marketplace.md), then [Host and maintain a marketplace](host-marketplace.md)
* **Set plugin policy for an organization**: [Manage plugins for your organization](org.md)
* **Fix a problem**: [Troubleshoot plugins](troubleshooting.md)
