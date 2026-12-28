---
title: "Runway Dev"
source_url: https://claude.com/marketplace/plugins/runway-dev
description: "Get guidance for integrating video, image and audio generation with the Runway API and official SDKs. Connect to your Runway Dev account to inspect available models and task errors, manage Model Routers and existing real-time avatars, and inspect recorded routing decisions."
updated: 2026-12-28
---

# Runway Dev

Get guidance for integrating video, image and audio generation with the Runway API and official SDKs. Connect to your Runway Dev account to inspect available models and task errors, manage Model Routers and existing real-time avatars, and inspect recorded routing decisions.

[Add to Claude](https://claude.ai/plugins/id/f69f72a3-29aa-443e-b14a-d192df6933ac%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install runway-api@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Made by:** Runway
- **Categories:** Engineering, Media and entertainment, AI models and agents, APIs, Designs and media
- **Source:** [GitHub](https://github.com/runwayml/skills/tree/HEAD/claude)
- **Listed:** October 2026
- **More info:** [Developer website](https://dev.runway.com/agents), [Documentation](https://docs.dev.runwayml.com/), [Support](https://help.runwayml.com/hc/en-us), [Privacy policy](https://runway.com/privacy-policy), [Terms of service](https://runway.com/terms-of-use)

## What’s included

### Connectors

- **Runway Dev**: Connects to dev.runwayml.com
  - Plugin URL: `https://dev.runwayml.com/mcp/claude`
  - Sign-in: Required
  - Tools: `create_avatar_knowledge_document`, `create_model_router`, `delete_avatar`, `delete_avatar_knowledge_document`, `delete_model_router`, `get_avatar`, `get_avatar_knowledge_document`, `get_credit_balance`, `get_model_router`, `get_task`, `get_task_routing`, `get_workflows_setup_guide`, `list_avatar_knowledge_documents`, `list_avatars`, `list_model_routers`, `list_models`, `list_projects`, `update_avatar`, `update_avatar_knowledge_document`, `update_model_router`, `whoami`

### Skills

- **runway-dev**: Use whenever you build, modify, or debug an application integration with Runway Dev: inspect the app, connect Dev MCP when useful, find current API contracts, integrate through the official SDK, and k…
- **runway-dev-characters**: Use when building or maintaining a Runway Characters integration, including avatar discovery or management, realtime Sessions, knowledge, and the call interface. Follow current Characters and SDK docs…
- **runway-dev-model-routers**: Use when an application should send image, video, or audio generation through a saved Runway Model Router configuration, or when the user asks to inspect or manage one. Resolve the live config and fol…
- **runway-dev-models**: Use when adding or maintaining a direct Runway Dev model endpoint in an application, including image, video, audio, or task handling. Discover current model access and constraints when needed, follow…
- **runway-dev-recipes**: Use when integrating a documented Runway Dev Recipe, choosing a prebuilt multi-step image or video workflow, or maintaining an existing Recipe call. Read the live Recipe guide for its current inputs,…
- **runway-dev-setup**: Use when the user installs or starts using Runway Dev, needs to sign in or create a Developer Portal account, connect Dev MCP, verify account/project access, or finish setup after a developer_not_foun…
- **runway-dev-workflows**: Use when connecting an application to a published Runway app Workflow through the Dev API, or when maintaining an existing Workflow invocation. Use live setup guidance when project-specific connection…
