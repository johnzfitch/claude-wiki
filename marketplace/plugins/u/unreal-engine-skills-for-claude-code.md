---
title: "Unreal Engine Skills"
source_url: https://claude.com/marketplace/plugins/unreal-engine-skills-for-claude-code
description: "Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools exposed via Unreal's ToolsetRegistry across 30+ toolsets: actors, blueprints, materials, Niagara, Control Rigs, Sequencer, State Trees, widgets, Gameplay Ability System, automation testing, and more."
updated: 2026-12-28
---

# Unreal Engine Skills

Control Unreal Editor directly from Claude Code via MCP. Hundreds of tools exposed via Unreal's ToolsetRegistry across 30+ toolsets: actors, blueprints, materials, Niagara, Control Rigs, Sequencer, State Trees, widgets, Gameplay Ability System, automation testing, and more.

[Add to Claude](https://claude.ai/plugins/id/b8562a75-b166-4116-801a-491608cd1a7f%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install unreal-engine-skills-for-claude-code@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, AI models and agents, Code, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/epicgames/unreal-engine-skills-for-claude-code-plugin)
- **Listed:** June 2026

Control Unreal Editor directly from Claude Code through the Model Context Protocol. This plugin exposes hundreds of tools across 30+ toolsets via Unreal's ToolsetRegistry, letting you spawn actors, edit blueprints, author materials, build UI widgets, script Sequencer animations, configure Niagara VFX, set up Control Rigs, wire up Gameplay Ability System logic, run automation tests, and much more — all without leaving your terminal.

The plugin uses a three-step discover-and-dispatch workflow: it lists available toolsets, describes their schemas, then invokes tools with validated arguments. A SessionStart hook auto-detects Unreal projects (including engine source trees) and injects the right context so Claude defaults to UE conventions like UObject patterns, Slate UI, and UHT reflection. Built-in safety rules enforce save-before-and-after for bulk changes, serial execution to avoid game-thread deadlocks, and compilation wait guards.

**How to use:** Make sure the ModelContextProtocol and AllToolsets plugins are enabled in Unreal Editor, then start the MCP server with `ModelContextProtocol.StartServer` in the console. Once connected, ask Claude to work on your Unreal project naturally — for example: "Spawn a BP_Enemy at the player start location," "Create a new material instance from M_Base with roughness set to 0.3," "Add a Niagara emitter to the campfire actor," "Set up a montage in Sequencer for the intro cutscene," or "Run the automation tests for the inventory system." The plugin also supports project-specific Agent Skills that override defaults for custom studio workflows.

## What’s included

### Skills

- **create-toolset**: Use this skill when authoring or extending an Unreal Engine toolset, a class of static, AI-callable functions registered with \`ToolsetRegistry\` and exposed through the unreal-mcp server. Trigger when…
- **unreal-mcp**: Use this skill to perform actions inside an Unreal Engine project via a live-editor MCP connection. Trigger when the user wants to change, query, or run something in their Unreal Engine project, not f…
- **unreal-skill**: Use this skill when creating, editing, or reviewing an Unreal Engine Agent Skill, a named bundle of instructions registered with the unreal-mcp server (distinct from Claude Code's harness skills under…

### Hooks

- **SessionStart**: Runs when a session starts
