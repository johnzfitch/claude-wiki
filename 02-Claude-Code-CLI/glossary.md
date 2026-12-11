---
title: "Glossary - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/glossary"
category: "02-Claude-Code-CLI"
fetched_at: "2026-12-11T06:24:03Z"
last_modified: "Fri, 11 Dec 2026 05:02:31 GMT"
tags: ["claude-code"]
---

## On this page

Back to top

- [A](#a)
  - [Advisor](#advisor)
  - [AGENTS.md](#agents-md)
  - [Agent teams](#agent-teams)
  - [Agent view](#agent-view)
  - [Agentic coding](#agentic-coding)
  - [Agentic harness](#agentic-harness)
  - [Agentic loop](#agentic-loop)
  - [Artifact](#artifact)
  - [Auto memory](#auto-memory)
  - [Auto mode](#auto-mode)
- [B](#b)
  - [Background session](#background-session)
  - [Bare mode](#bare-mode)
  - [Bundled skills](#bundled-skills)
- [C](#c)
  - [Channel](#channel)
  - [Checkpoint](#checkpoint)
  - [.claude directory](#claude-directory)
  - [CLAUDE.md](#claude-md)
  - [Claude Ship](#claude-ship)
  - [Cloud session](#cloud-session)
  - [Code Mode](#code-mode)
  - [Command](#command)
  - [Compaction](#compaction)
  - [Connector](#connector)
  - [Context window](#context-window)
- [D](#d)
  - [Dispatch](#dispatch)
  - [Dynamic workflow](#dynamic-workflow)
- [E](#e)
  - [Effort level](#effort-level)
  - [Extended thinking](#extended-thinking)
- [F](#f)
  - [Fork](#fork)
  - [Frontmatter](#frontmatter)
- [H](#h)
  - [Hook](#hook)
- [M](#m)
  - [Managed settings](#managed-settings)
  - [MCP (Model Context Protocol)](#mcp-model-context-protocol)
  - [MCP server](#mcp-server)
  - [MCP Tool Search](#mcp-tool-search)
  - [Mod](#mod)
- [N](#n)
  - [Non-interactive mode](#non-interactive-mode)
- [O](#o)
  - [Output style](#output-style)
- [P](#p)
  - [Permission mode](#permission-mode)
  - [Permission rule](#permission-rule)
  - [Plan mode](#plan-mode)
  - [Plugin](#plugin)
  - [Plugin marketplace](#plugin-marketplace)
  - [Projects](#projects)
  - [Prompt injection](#prompt-injection)
- [R](#r)
  - [Remote Control](#remote-control)
  - [Rules](#rules)
- [S](#s)
  - [Sandboxing](#sandboxing)
  - [Scheduled task](#scheduled-task)
  - [Session](#session)
  - [Settings layers](#settings-layers)
  - [Skill](#skill)
  - [Subagent](#subagent)
  - [Surface](#surface)
  - [System prompt](#system-prompt)
  - [System reminder](#system-reminder)
- [T](#t)
  - [Teleport](#teleport)
  - [Tool](#tool)
  - [Transcript](#transcript)
  - [Turn](#turn)
- [U](#u)
  - [Ultracode](#ultracode)
- [V](#v)
  - [Verification loop](#verification-loop)
- [W](#w)
  - [Workspace trust](#workspace-trust)
  - [Worktree isolation](#worktree-isolation)
- [Deprecated and renamed terms](#deprecated-and-renamed-terms)

Glossary

# Glossary

Copy pageCopy page

Definitions for Claude Code terminology. Learn what agentic loop, compaction, CLAUDE.md, hooks, subagents, MCP, and other core concepts mean.

Copy pageCopy page

This glossary defines Claude Code terminology. Each entry links to the page where the concept is covered in depth. For model-level concepts like tokens, temperature, and RAG, see the [platform glossary](../04-API-Reference/About/about-claude-glossary.md). For Claude Desktop terms such as desktop extension, MCPB, and DXT, see the [Claude Help Center](https://support.claude.com/).

## [](#a)A

### [](#advisor)Advisor

A second, typically stronger model that Claude consults at key moments in a task, such as before committing to an approach. To turn it on, choose a model with `/advisor`. The advisor is experimental. Learn more: [Escalate hard decisions with the advisor tool](advisor.md)

### [](#agents-md)AGENTS.md

A markdown file of project instructions you write for AI coding agents. If your repository has one and no [CLAUDE.md](#claude-md), Claude reads it as your project instructions. You can change the **Project instructions** setting in `/config` to have Claude read both files or only `CLAUDE.md`. Reading `AGENTS.md` directly requires Claude Code v2.1.277 or later. In some sessions Claude [can’t read `AGENTS.md`](memory.md#when-agents-md-support-is-unavailable), so [import it from a `CLAUDE.md`](memory.md#share-one-file-with-other-coding-tools) there instead. Learn more: [AGENTS.md](memory.md#agents-md)

### [](#agent-teams)Agent teams

Multiple independent Claude Code sessions, called teammates, coordinated by a team lead. Teammates message each other, and you can interact with any of them directly. Agent teams are experimental and disabled by default; see [Enable agent teams](../09-Agents-Patterns/agent-teams.md#enable-agent-teams). Learn more: [Run agent teams](../09-Agents-Patterns/agent-teams.md)

### [](#agent-view)Agent view

A screen where you start [background sessions](#background-session) and see which ones need your input. Open it with `claude agents`. Agent view is in research preview. Learn more: [Manage multiple agents with agent view](../09-Agents-Patterns/agent-view.md)

### [](#agentic-coding)Agentic coding

A workflow where the AI can read files, run commands, and make changes autonomously while you watch, redirect, or step away, as opposed to chat-based assistants that only respond with text you must apply yourself. Claude Code is agentic because it has [tools](#tool) that let it act, not just advise. Learn more: [How Claude Code works](how-claude-code-works.md)

### [](#agentic-harness)Agentic harness

The tools, context management, and execution environment that turn a language model into a capable coding agent. Claude Code is the harness; Claude is the model inside it. The harness supplies file access, shell execution, permission gating, memory loading, and the loop that chains actions together. Learn more: [How Claude Code works](how-claude-code-works.md)

### [](#agentic-loop)Agentic loop

The cycle Claude works through for every task: gather context, take action, verify results, and repeat until done. Each tool use returns information that informs the next step. You can interrupt the loop at any point to redirect. Most extension points, including [hooks](#hook), [skills](#skill), and [MCP](#mcp-model-context-protocol), plug into specific phases of this loop. Learn more: [How Claude Code works](how-claude-code-works.md#the-agentic-loop)

### [](#artifact)Artifact

A live, interactive web page Claude Code publishes from your session to a private URL on claude.ai, so you can see output visually or share it instead of reading terminal text. The page updates in place when the session republishes. Artifacts you create from Claude Code appear in the same gallery as artifacts created in claude.ai conversations. Sharing options depend on your plan: see [Share an artifact](artifacts.md#share-an-artifact). Learn more: [Share session output as artifacts](artifacts.md)

### [](#auto-memory)Auto memory

Notes Claude writes for itself based on your corrections and preferences, stored per git repository under `~/.claude/projects/`. All worktrees of the same repository share one auto memory directory. The first 200 lines or 25 KB of the `MEMORY.md` index loads at session start while auto memory is on. Auto memory is the Claude-written counterpart to [CLAUDE.md](#claude-md), which you write. Learn more: [Auto memory](memory.md#auto-memory)

### [](#auto-mode)Auto mode

A [permission mode](#permission-mode) where a separate classifier model reviews actions instead of you, so Claude Code runs most of them without asking you. Claude Code still asks you before actions your explicit ask rules match. The classifier blocks scope escalation, untrusted infrastructure, and [prompt injection](#prompt-injection).

- **Claude Code v2.1.283 or later**: auto mode is the [built-in starting permission mode](permission-modes.md#which-mode-a-session-starts-in) for interactive terminal and VS Code sessions
- **Earlier versions**: auto mode is the built-in starting permission mode only on Pro, Max, Ultra, and Team plans

Learn more: [Eliminate prompts with auto mode](permission-modes.md#eliminate-prompts-with-auto-mode)

## [](#b)B

### [](#background-session)Background session

A [session](#session) that keeps running without a terminal attached, so you can leave it and come back. Start one with `claude --bg`, or send your current session to the background with `/background`. Learn more: [Manage multiple agents with agent view](../09-Agents-Patterns/agent-view.md)

### [](#bare-mode)Bare mode

With `--bare`, Claude Code starts without your hooks, skills, custom commands, subagents, MCP servers, auto memory, or CLAUDE.md, apart from skills in a directory you pass with `--add-dir`. Recommended for CI and scripted calls. Learn more: [Start faster with bare mode](headless.md#start-faster-with-bare-mode)

### [](#bundled-skills)Bundled skills

Prompt-based playbooks included with Claude Code, such as `/batch`, `/code-review`, `/debug`, and `/loop`. Unlike built-in commands, which execute fixed logic, bundled skills give Claude a detailed prompt and let it orchestrate the work, so they can spawn agents, read files, and adapt to your codebase. Learn more: [Bundled skills](../08-Plugins-Skills/skills.md#bundled-skills)

## [](#c)C

### [](#channel)Channel

An [MCP server](#mcp-model-context-protocol) that pushes events into your running session so Claude can react to things that happen while you’re away from the terminal. Channels can be two-way: Claude reads an inbound event and replies back through the same channel. Telegram, Discord, and iMessage are included in the research preview. Learn more: [Channels](channels.md)

### [](#checkpoint)Checkpoint

A restore point created at each prompt you send that starts a turn. Claude Code snapshots the files Claude edits so you can restore those files. Press `Esc` twice or run `/rewind` to restore code, conversation, or both to an earlier point, or to summarize part of the conversation from a selected message. Checkpoints are saved with the conversation, so a resumed session can still `/rewind` to them. Rewinding doesn’t undo a Bash command’s changes to a file unless Claude had already used its file editing tools on that file in your conversation. Learn more: [Checkpointing](checkpointing.md)

### [](#claude-directory)`.claude` directory

The directory where Claude Code reads project-scoped configuration: settings, hooks, skills, subagents, and rules. A project has `.claude/` at its root; your user-level defaults are at `~/.claude/`. Learn more: [The `.claude` directory](claude-directory.md)

### [](#claude-md)CLAUDE.md

A markdown file of persistent instructions you write for Claude, loaded at the start of every session as a user message after the system prompt. Put project conventions, architecture notes, and “always do X” rules here. Project-root CLAUDE.md survives [compaction](#compaction) and is re-read fresh from disk afterward. You can place CLAUDE.md at project scope in `./CLAUDE.md` or `./.claude/CLAUDE.md`, at user scope in `~/.claude/CLAUDE.md`, or as [managed policy](#managed-settings) for your organization. All discovered files are concatenated into context rather than overriding each other, ordered from broadest scope to most specific. Claude Code can also load a project’s [AGENTS.md](#agents-md) files in place of CLAUDE.md. Learn more: [CLAUDE.md files](memory.md#claude-md-files)

### [](#claude-ship)Claude Ship

A set of agents that help get your team’s GitHub pull requests ready to merge: [Code Review](code-review.md), [PR Steward](pr-steward.md), and [Claude Approvals](approvals.md). Learn more: [Claude Ship](claude-ship.md)

### [](#cloud-session)Cloud session

A Claude Code session that keeps running after you close your laptop, because it runs on cloud infrastructure instead of your machine. That infrastructure is Anthropic-managed by default, or a [self-hosted environment](../13-Enterprise-Admin/self-hosted-environments.md) your organization operates. You start one from claude.ai/code, the Claude mobile app, the Desktop app with **Cloud** selected, `claude --cloud`, or a [cloud scheduled task](code-claude-com-web-scheduled-tasks.md). A session in your terminal, IDE, or the Desktop app with **Local** selected is a local session; to reach a local session from another device, use [Remote Control](#remote-control). Learn more: [Use Claude Code in the cloud](claude-code-on-the-web.md)

### [](#code-mode)Code Mode

An experimental feature that lets Claude make several [tool](#tool) calls in one step. Claude writes JavaScript that makes the calls, and Claude Code runs it in your session. Learn more: [Run tool calls from code with Code Mode](code-mode.md)

### [](#command)Command

A reusable instruction you invoke by typing `/name` in the prompt. Built-in commands such as `/clear`, `/model`, and `/compact` control the session. You can define your own commands as files in `.claude/commands/`, or install them from a [plugin](#plugin). [Skills](#skill) are the recommended way to package multi-step commands. Two other uses of the word are unrelated: `claude` CLI subcommands such as `claude mcp add`, listed in the [CLI reference](cli-reference.md#cli-commands), and the `command` field of a stdio [MCP server](#mcp-server) entry, which specifies the executable Claude Code launches to start the server. Learn more: [Commands](commands.md) · [Skills](../08-Plugins-Skills/skills.md)

### [](#compaction)Compaction

Automatic summarization of your conversation when it approaches the [auto-compact window](model-config.md#context-window-and-auto-compaction). Project-root CLAUDE.md and auto memory survive compaction, but instructions given only in conversation may not. Run `/compact` to trigger manually, optionally with a focus like `/compact focus on the API changes`. Learn more: [What survives compaction](context-window.md#what-survives-compaction) · [When context fills up](how-claude-code-works.md#when-context-fills-up) · [When Claude Code compacts a conversation you leave idle](settings-reference.md#idlecompaction)

### [](#connector)Connector

An [MCP server](#mcp-server) added to your claude.ai account rather than configured in Claude Code. When you sign in to Claude Code with that account, your connectors appear in `/mcp` alongside the servers you added locally. Organizations can also provision connectors and set per-tool controls on them. Learn more: [Use MCP servers from claude.ai](../06-MCP-Tools/General/mcp.md#use-mcp-servers-from-claude-ai)

### [](#context-window)Context window

The working memory for a session, holding conversation history, file contents, command outputs, CLAUDE.md, auto memory, loaded skills, and system instructions. As you work, context fills up until [compaction](#compaction) summarizes it. Run `/context` to see what’s using space. For the underlying model concept, see the [platform glossary](../04-API-Reference/About/about-claude-glossary.md#context-window). Learn more: [Explore the context window](context-window.md)

## [](#d)D

### [](#dispatch)Dispatch

A retired feature that started Claude Code sessions in the Desktop app from tasks you sent from your phone. Learn more: [Sessions from Dispatch](../16-Mobile-Desktop/desktop.md#sessions-from-dispatch)

### [](#dynamic-workflow)Dynamic workflow

A script that runs many [subagents](#subagent) at once, for work such as a codebase-wide audit or a large migration. Claude writes the script for the task you describe, and it runs in the background while you keep working. Learn more: [Dynamic workflows](workflows.md)

## [](#e)E

### [](#effort-level)Effort level

A setting that controls adaptive reasoning, which lets the model decide whether and how much to think on each step. Higher effort means more thinking tokens and deeper reasoning; lower effort is faster and cheaper. Effort is supported on Fable models, on Opus 4.6 and later, on Sonnet 4.6 and later, and on Haiku 5.5. Learn more: [Adjust effort level](model-config.md#adjust-effort-level)

### [](#extended-thinking)Extended thinking

Step-by-step reasoning the model performs before responding. You can adjust it with the [effort level](#effort-level), or cap thinking tokens with `MAX_THINKING_TOKENS` on models with a fixed thinking budget. Learn more: [Use extended thinking](model-config.md#extended-thinking)

## [](#f)F

### [](#fork)Fork

A copy of the conversation so far that takes on separate work. A fork can run as a [subagent](#subagent) that returns its result to your conversation, or as a separate [session](#session). Learn more: [Fork the current conversation](../09-Agents-Patterns/sub-agents.md#fork-the-current-conversation) · [Send or copy a session to the background](../09-Agents-Patterns/agent-view.md#from-inside-a-session)

### [](#frontmatter)Frontmatter

A block of YAML settings at the very top of a Markdown file, between an opening `---` line and a closing `---` line. Skills, subagents, output styles, and rules each read their configuration from frontmatter, such as a skill’s `description` or a subagent’s `tools`, and treat everything after the closing `---` as the instructions. The opening `---` must be the file’s first line. Each file type accepts its own set of fields. Learn more: [Skill frontmatter](../08-Plugins-Skills/skills.md#frontmatter-reference), [Subagent frontmatter](../09-Agents-Patterns/sub-agents.md#supported-frontmatter-fields), [Output style frontmatter](output-styles.md#frontmatter), [Rule frontmatter](memory.md#rules-frontmatter-reference)

## [](#h)H

### [](#hook)Hook

A user-defined handler that executes automatically at a specific point in Claude Code’s lifecycle, such as before a tool runs, after a file edit, or at session start. Handlers can be a shell command, HTTP endpoint, MCP tool, LLM prompt, or subagent. Hooks are deterministic: they fire at fixed lifecycle points rather than at the model’s discretion. A hook configuration has three levels:

- **Hook event**: the lifecycle point
- **Matcher**: filters which events fire it
- **Hook handler**: what runs

Learn more: [Get started with hooks](../07-Hooks/hooks-guide.md) · [Hooks reference](../07-Hooks/hooks.md)

## [](#m)M

### [](#managed-settings)Managed settings

Settings enforced org-wide by IT or DevOps, delivered from Anthropic’s servers through the admin console or deployed to devices at an OS-level path outside `~/.claude`. User and project settings cannot override managed settings. Server-managed delivery applies on [eligible configurations](../13-Enterprise-Admin/server-managed-settings.md#platform-availability); see [Security considerations](../13-Enterprise-Admin/server-managed-settings.md#security-considerations). Use this for security policies, compliance requirements, or standardized tooling across a fleet. Learn more: [Server-managed settings](../13-Enterprise-Admin/server-managed-settings.md) · [Settings files](settings.md#where-settings-live)

### [](#mcp-model-context-protocol)MCP (Model Context Protocol)

An open standard for connecting AI tools to external data sources and services. MCP servers give Claude new tools for Slack, Jira, databases, browsers, and hundreds of other integrations. For the protocol itself, see the [platform glossary](../04-API-Reference/About/about-claude-glossary.md#mcp-model-context-protocol). Learn more: [Model Context Protocol](../06-MCP-Tools/General/mcp.md)

### [](#mcp-server)MCP server

A program that gives Claude tools, prompts, or resources over [MCP](#mcp-model-context-protocol). You add servers with `claude mcp add`, in `.mcp.json`, through a [plugin](#plugin), or as a claude.ai [connector](#connector). A local stdio server runs as a process Claude Code starts from the `command` and `args` fields of its configuration, which have nothing to do with the [commands](#command) you type at the prompt. Learn more: [Model Context Protocol](../06-MCP-Tools/General/mcp.md)

### [](#mcp-tool-search)MCP Tool Search

A context-saving mechanism that defers MCP tool schemas until needed. Only tool names and server instructions load at startup; Claude fetches the full schema on demand when it decides to use a specific tool. This keeps idle MCP servers from consuming much context. Learn more: [Scale with MCP Tool Search](../06-MCP-Tools/General/mcp.md#scale-with-mcp-tool-search)

### [](#mod)Mod

A [plugin](#plugin) that changes how Claude Code looks and behaves, such as by adding a pane beside the conversation. A mod is made of JavaScript or TypeScript event handlers. Learn more: [Mods overview](../08-Plugins-Skills/plugins-mods-overview.md)

## [](#n)N

### [](#non-interactive-mode)Non-interactive mode

A mode that executes a single prompt and exits without an interactive prompt, invoked with `-p` or `--print`. Used for CI, scripts, and piping. The run is still saved as a resumable session unless you pass `--no-session-persistence`. The [Agent SDK](../05-Agent-SDK/agent-sdk-overview.md) is the Python and TypeScript equivalent. Formerly called headless mode. Learn more: [Run Claude Code programmatically](headless.md)

## [](#o)O

### [](#output-style)Output style

A configuration that changes the instructions Claude Code gives Claude, to set response behavior, tone, or format. Unlike [CLAUDE.md](#claude-md), which adds project context alongside Claude Code’s default instructions, a custom output style adds its own instructions and can leave out the default software engineering instructions. Learn more: [Output styles](output-styles.md)

## [](#p)P

### [](#permission-mode)Permission mode

The baseline approval behavior for the session. Cycle with `Shift+Tab` in the CLI or use the mode selector in VS Code, Desktop, and claude.ai. Available modes are `default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, and `bypassPermissions`. The `default` mode is labeled Manual in the CLI, in the VS Code and JetBrains extensions, and in the desktop app, and Claude Code accepts `manual` as an alias for the value. Learn more: [Choose a permission mode](permission-modes.md)

### [](#permission-rule)Permission rule

A settings entry that allows, asks about, or denies a tool invocation based on the tool name and argument pattern. Rules are evaluated deny→ask→allow, first match wins. Permission rules are fine-grained controls layered on top of the broader [permission mode](#permission-mode). Learn more: [Configure permissions](permissions.md)

### [](#plan-mode)Plan mode

A [permission mode](#permission-mode) where Claude researches and proposes changes. It can read, search, and run exploration commands, then presents a plan for approval before starting the work. Enter plan mode with `/plan` or by pressing `Shift+Tab`. Learn more: [Analyze before you edit with plan mode](permission-modes.md#analyze-before-you-edit-with-plan-mode)

### [](#plugin)Plugin

A bundle of skills, hooks, subagents, and MCP servers packaged as a single installable unit. Plugin skills are namespaced as `plugin-name:skill-name` so multiple plugins coexist. Distribute plugins across teams via a [marketplace](#plugin-marketplace). Learn more: [Plugins](../08-Plugins-Skills/plugins.md)

### [](#plugin-marketplace)Plugin marketplace

A catalog that lists [plugins](#plugin) and where to fetch each one. You add a marketplace once, then install plugins from it by name. Learn more: [Get plugins from a marketplace](../08-Plugins-Skills/plugins.md#get-plugins-from-a-marketplace)

### [](#projects)Projects

A feature where Claude coordinates a stream of related work from one ongoing conversation. Claude runs each task in a separate [session](#session) called a thread. Projects are in public beta. Learn more: [Let Claude coordinate ongoing work with Projects](claude-projects.md)

### [](#prompt-injection)Prompt injection

Hostile instructions embedded in a file, web page, or tool result that attempt to redirect Claude toward actions you didn’t ask for. Claude Code’s defenses include the permission system, command injection detection, and trust verification. In [auto mode](#auto-mode), a server-side probe scans tool results for suspicious content, and a classifier reviews actions. Learn more: [Protect against prompt injection](../13-Enterprise-Admin/security.md#protect-against-prompt-injection)

## [](#r)R

### [](#remote-control)Remote Control

A way to continue a local Claude Code session from your phone or browser via claude.ai. Your code execution and files stay on your machine; the interface is remote. Different from a [cloud session](claude-code-on-the-web.md), which runs in a cloud sandbox. Learn more: [Remote Control](remote-control.md)

### [](#rules)Rules

Modular instruction files in `.claude/rules/` that load alongside CLAUDE.md. A rule can be path-scoped with YAML `paths:` frontmatter so it only loads when Claude reads, writes, or edits a matching file, keeping context lean until it’s relevant. Learn more: [Organize rules with `.claude/rules/`](memory.md#organize-rules-with-claude/rules/)

## [](#s)S

### [](#sandboxing)Sandboxing

OS-level filesystem and network isolation for the Bash tool. Commands run inside a boundary you define upfront. Sandboxing is a separate layer from [permission rules](#permission-rule). Learn more: [Sandboxing](sandboxing.md)

### [](#scheduled-task)Scheduled task

A prompt that runs automatically, such as on a recurring interval or once at a set time. Scheduled tasks differ in where they run:

- **[Cloud scheduled task](code-claude-com-web-scheduled-tasks.md)**: runs as a [cloud session](#cloud-session)
- **[Desktop scheduled task](../16-Mobile-Desktop/desktop-scheduled-tasks.md)**: runs on your machine through the Desktop app
- **[Session-scoped scheduled task](scheduled-tasks.md)**: runs inside an open session, for example with `/loop`

Learn more: [Compare scheduling options](scheduled-tasks.md#compare-scheduling-options)

### [](#session)Session

A conversation tied to your current directory, with its own independent [context window](#context-window). Sessions can be resumed with `claude -c`, forked with `--fork-session` to preserve history under a new session ID, or run in parallel across terminals. Running `/clear` starts a new session; the previous one stays stored and is available via `/resume`. Each session’s transcript is stored under `~/.claude/projects/`. Learn more: [Work with sessions](how-claude-code-works.md#work-with-sessions)

### [](#settings-layers)Settings layers

The hierarchy Claude Code reads configuration from. From highest to lowest precedence, the layers are [managed policy](#managed-settings), settings you pass with the `--settings` flag, local settings at `.claude/settings.local.json`, project settings at `.claude/settings.json`, and user settings at `~/.claude/settings.json`. Most lists, such as `permissions.allow`, [merge across files](settings.md#lists-merge-instead-of-overriding). See [Settings precedence](settings.md#settings-precedence). Learn more: [Settings files](settings.md#where-settings-live)

### [](#skill)Skill

A `SKILL.md` file containing instructions, knowledge, or a workflow that Claude adds to its toolkit. Claude loads a skill automatically when relevant, or you invoke it directly with `/skill-name`. Skills follow the Agent Skills open standard; Claude Code extends it with invocation control and subagent execution. Skills are the recommended successor to custom commands. A file at `.claude/commands/deploy.md` and one at `.claude/skills/deploy/SKILL.md` both create `/deploy` and work the same way; existing command files continue to work. Learn more: [Extend Claude with skills](../08-Plugins-Skills/skills.md)

### [](#subagent)Subagent

A specialized AI assistant that runs in its own context window with a custom system prompt, specific tool access, and your permission rules. It works on a delegated task and returns a summary to the main conversation. Use subagents to keep large explorations out of your primary context or run parallel research. A subagent stays inside the session that spawned it. To pass findings between separate sessions, use [cross-session messaging](cross-session-messaging.md). Built-in subagents include Explore, Plan, and general-purpose. Learn more: [Create custom subagents](../09-Agents-Patterns/sub-agents.md)

### [](#surface)Surface

Any place you access Claude Code: the CLI, VS Code, JetBrains, Desktop, or claude.ai. All surfaces share the same engine. Sessions on your machine read your local CLAUDE.md, settings, and skills; [cloud sessions](cloud-environments.md#what-carries-over-from-your-setup) start from a fresh clone of your repository and don’t read `~/.claude/` on your machine. Slack and the Chrome extension are integrations that connect to a surface rather than surfaces themselves. Learn more: [Platforms and integrations](platforms.md)

### [](#system-prompt)System prompt

The instructions Claude Code sends ahead of your conversation on every request, covering how Claude uses tools, behaves safely, and formats its responses. You can add to the system prompt with `--append-system-prompt` or replace it with `--system-prompt`. The system prompt is the first layer of the [prompt cache](prompt-caching.md#how-the-cache-is-organized). Your [CLAUDE.md](#claude-md) files and the instructions of your [output style](#output-style) aren’t part of the system prompt. Claude Code delivers them in the conversation as [system reminders](#system-reminder). Learn more: [System prompt flags](cli-reference.md#system-prompt-flags)

### [](#system-reminder)System reminder

A message that Claude Code, as the [harness](#agentic-harness), adds to the conversation to give Claude context. You don’t send system reminders yourself. Claude Code inserts them as a session runs, for example when the session starts or when a hook returns text. Claude reads them alongside your messages. The following all reach Claude as system reminders:

- Your [CLAUDE.md](#claude-md) files
- The instructions of your [output style](#output-style)
- Text a [hook](#hook) returns as `additionalContext`
- The list of available [skills](#skill)
- A note that a file Claude edited earlier has since changed on disk
- The commit and pull request attribution lines

In a logged API request, a system reminder appears wrapped in `<system-reminder>` tags inside a user message, or on some models as a separate message with the `system` role. Learn more: [Context Claude Code adds outside the system prompt](../05-Agent-SDK/agent-sdk-modifying-system-prompts.md#context-claude-code-adds-outside-the-system-prompt)

## [](#t)T

### [](#teleport)Teleport

A command, `/teleport`, that pulls a cloud Claude Code session into your local terminal. The reverse direction is `--cloud`, which sends a local task to run in the cloud. Learn more: [Continue a cloud session in your terminal](claude-code-on-the-web.md#from-cloud-to-terminal)

### [](#tool)Tool

An action Claude can take: read a file, edit code, run a shell command, search the web, spawn a subagent. Tools are what make Claude Code agentic. Without them, Claude can only respond with text. Each tool use returns a result that informs Claude’s next decision in the [agentic loop](#agentic-loop). Learn more: [Tools available to Claude](tools-reference.md)

### [](#transcript)Transcript

The stored record of a [session](#session). The conversation is what you and Claude exchange; the transcript is that conversation kept as a file, by default at `~/.claude/projects/<project>/<session-id>.jsonl`. Claude Code reads the file back when you resume, which is how a conversation continues after the session ends. For the on-screen view of the same conversation, see the [transcript viewer](interactive-mode.md#transcript-viewer). Learn more: [Where transcripts are stored](sessions.md#where-transcripts-are-stored)

### [](#turn)Turn

One complete response from Claude within a [session](#session). A turn begins when you send a message and ends when Claude finishes responding, with any number of [tool](#tool) calls in between. [Stop hooks](#hook) fire at the end of each turn. A session consists of many turns, and the [agentic loop](#agentic-loop) describes what happens inside one. Learn more: [How Claude Code works](how-claude-code-works.md#the-agentic-loop)

## [](#u)U

### [](#ultracode)Ultracode

A setting that has Claude plan a [dynamic workflow](#dynamic-workflow) for each substantive task in the session. Turn it on with `/effort ultracode`. Requests use more tokens while it’s on. Learn more: [Let Claude decide with ultracode](workflows.md#let-claude-decide-with-ultracode) · [Ask for a workflow in your prompt](workflows.md#ask-for-a-workflow-in-your-prompt)

## [](#v)V

### [](#verification-loop)Verification loop

How a session knows the work is actually done instead of accepting a result that looks plausible. You give Claude a check it can run, such as a test suite, a build, or a screenshot comparison, and Claude iterates until the check passes instead of stopping after one attempt. A verification loop is the prerequisite for [`/goal`](goal.md), unattended runs, and [dynamic workflows](workflows.md): without one, the only thing deciding the agent is finished is the agent itself. Learn more: [Give Claude a check to run](best-practices.md#give-claude-a-check-to-run)

## [](#w)W

### [](#workspace-trust)Workspace trust

The approval you give a directory in the [workspace trust dialog](../13-Enterprise-Admin/security.md#additional-safeguards). Until you trust a directory, Claude Code holds back some of the content its repository supplies, such as project allow rules and marketplaces from `.claude/settings.json`. To see what Claude Code holds back, and what a `-p` session runs without the dialog, read [What runs before you trust a folder](permissions.md#what-runs-before-you-trust-a-folder). Learn more: [Project allow rules and workspace trust](permissions.md#project-allow-rules-and-workspace-trust)

### [](#worktree-isolation)Worktree isolation

An isolation mode that runs Claude in a separate git worktree under `.claude/worktrees/`, enabled with the `-w` flag or `isolation: worktree` in subagent config. Changes stay on a separate branch in a separate directory, so parallel agents each edit their own copy of the files. Learn more: [Run parallel sessions with git worktrees](worktrees.md)

------------------------------------------------------------------------

## [](#deprecated-and-renamed-terms)Deprecated and renamed terms

These terms appear in older docs, blog posts, and community content. Use the current name when searching this site.

| Old term | Now called | Notes |
|----|----|----|
| Headless mode | [Non-interactive mode](#non-interactive-mode) | Same `-p` flag, same behavior |
| Web session; “Claude Code on the web” as the name for any cloud session | [Cloud session](#cloud-session) | ”Claude Code on the web” now names only the browser surface at claude.ai/code |
| Custom commands | [Skills](#skill) | `.claude/commands/` files still work |
| Slash commands | Commands | ”Slash” dropped from product copy |
| Routines | [Cloud scheduled tasks](code-claude-com-web-scheduled-tasks.md) | `/routines` is an alias for `/schedule` |
| Extra usage | [Usage credits](../17-Billing-Plans/costs.md#add-usage-credits-to-your-subscription) | The command is `/usage-credits` |
| `Task` tool that started subagents | [Agent tool](tools-reference.md#agent-tool-behavior) | `Task(...)` in settings and agent definitions still works |


Channels reference
