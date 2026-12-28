---
title: "Make"
source_url: https://claude.com/marketplace/plugins/make
description: "Turn recurring work you spot in Claude into Make automations and AI Agents that keep running in the cloud. Build, run, and manage them from Claude Chat, Cowork, or Claude Code, connected to the apps and data they need. Everything stays visible in Make's visual landscape, so you can inspect and change it anytime."
updated: 2026-12-28
---

# Make

Turn recurring work you spot in Claude into Make automations and AI Agents that keep running in the cloud. Build, run, and manage them from Claude Chat, Cowork, or Claude Code, connected to the apps and data they need. Everything stays visible in Make's visual landscape, so you can inspect and change it anytime.

[Add to Claude](https://claude.ai/plugins/id/1fc6a5b3-1736-4cfb-b71c-8ed0332a6a4e%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Make
- **Categories:** APIs, Automation and workflows
- **Source:** [GitHub](https://github.com/integromat/make-skills/tree/HEAD/plugins/make-skills-claude)
- **Listed:** November 2026
- **More info:** [Developer website](https://www.make.com/), [Documentation](https://developers.make.com/), [Support](https://help.make.com/), [Privacy policy](https://www.make.com/en/privacy-notice), [Terms of service](https://www.make.com/en/terms-and-conditions)

## What’s included

### Connectors

- **Make**: Connects to mcp.make.com
  - Plugin URL: `https://mcp.make.com/`
  - Sign-in: Required
  - Tools: `scenarios_list`, `scenarios_get`, `scenarios_create`, `scenarios_update`, `scenarios_delete`, `scenarios_activate`, `scenarios_deactivate`, `scenarios_run`, `scenarios_interface`, `scenarios_set_interface`, `connections_list`, `connections_get`, `data-stores_list`, `data-stores_get`, `data-stores_create`, `data-stores_update`, `data-stores_delete`, `data-store-records_list`, `data-store-records_create`, `data-store-records_update`, `data-store-records_replace`, `data-store-records_delete`, `teams_list`, `teams_get`, `teams_create`, `teams_delete`, `organizations_list`, `organizations_get`, `organizations_create`, `organizations_update`, `organizations_delete`, `users_me`, `executions_list`, `executions_get_detail`, `executions_get`, `hooks_list`, `hooks_get`, `hooks_create`, `hooks_update`, `hooks_delete`, `keys_list`, `keys_get`, `keys_create`, `keys_update`, `keys_delete`, `folders_list`, `folders_create`, `folders_update`, `folders_delete`, `data-structures_list`, `data-structures_get`, `data-structures_create`, `data-structures_update`, `data-structures_delete`, `enums_countries`, `enums_regions`, `enums_timezones`, `app-modules_list`, `app-module_get`, `rpc_execute`, `apps_recommend`, `tools_create`, `tools_get`, `tools_update`, `validate_module_configuration`, `validate_blueprint_schema`, `validate_scheduling_schema`

### Skills

- **make-credential-requests**: Use when Make Endpoints or custom-app testing needs a third-party app connection or API key stored in Make, or its approved re-authorization. Sends the owner a Credential Request link and resumes with…
- **make-endpoints**: Use when calling a third-party app (Google Docs, Slack, Notion, GitHub, ...) through Make Endpoints from a shell with make-endpoints-cli, i.e. finding the team id, which endpoints the team can run, wh…
- **make-functions-v2**: Guides authoring, testing, publishing and operating Make Functions v2 through the Make MCP connection. Covers TypeScript Functions, Endpoint contracts, version conflicts and uncertain execution; not l…
- **make-scenario-building**: Use when creating a new Make scenario or editing an existing one — finding modules, connections and account-dependent values, wiring the flow, saving through scenario_create or scenario_patch. Not for…
- **make-scenario-explore**: Use when orienting in a Make account — listing organizations, teams and scenarios, explaining what an existing scenario does, checking connection health, auditing several scenarios. Not for creating,…
- **make-scenario-operations**: Use when running a scenario, switching it on or off, reviewing or debugging executions, or investigating a webhook that receives nothing. Not for creating, editing or explaining a scenario.
- **make-scenario-reference**: Load when a Make scenario tool answers 403, refuses a write for a reason you cannot explain, or no tool seems to cover the request — the shared conventions of environment_get, scenario\_\*, app_find, mo…
