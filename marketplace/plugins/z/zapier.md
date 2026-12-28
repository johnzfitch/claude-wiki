---
title: "Zapier"
source_url: https://claude.com/marketplace/plugins/zapier
description: "Automate workflows across 10,000+ apps. Run one-off actions or build automations with triggers and actions for Facebook Lead Ads, Typeform, LinkedIn, Instagram, YouTube, Google Ads, Telegram, webhooks."
updated: 2026-12-28
---

# Zapier

Automate workflows across 10,000+ apps. Run one-off actions or build automations with triggers and actions for Facebook Lead Ads, Typeform, LinkedIn, Instagram, YouTube, Google Ads, Telegram, webhooks.

[Add to Claude](https://claude.ai/plugins/id/eabd8dcb-8c98-4307-a23e-76088e018d22%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install zapier@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** APIs, Contacts and leads, Designs and media, Email and messages, Automation and workflows, Tickets and tasks
- **Source:** [GitHub](https://github.com/zapier/zapier-mcp/tree/HEAD/plugins/zapier)
- **Listed:** March 2026
- **More info:** [Developer website](https://github.com/zapier/zapier-mcp), [Privacy policy](https://zapier.com/privacy)

Connect 8,000+ apps to your AI workflow. Discover, enable, and execute Zapier actions directly from your client.

## What’s included

### Connectors

- **Zapier**: Connects to mcp.zapier.com
  - Plugin URL: `https://mcp.zapier.com/api/v1/connect`
  - Sign-in: Required
  - Tools: `create_workflow`, `search_triggers`, `execute_zapier_write_action`, `execute_zapier_read_action`, `discover_zapier_actions`, `inspect_zapier_actions`, `enable_zapier_action`, `run_workflow`, `enable_workflow`, `publish_workflow_draft`, `create_workflow_draft`, `update_workflow_draft`, `run_workflow_draft`, `import_zap_to_workflow`, `list_workflows`, `get_workflow`, `list_workflow_runs`, `check_workflow_run`, `get_run_output`, `get_trigger_fields`, `get_trigger_field_choices`, `get_trigger_run`, `update_workflow`, `disable_workflow`, `delete_workflow`, `list_workflow_versions`, `get_workflow_version`, `list_workflow_drafts`, `get_workflow_draft`, `discard_workflow_draft`, `write_code_action`, `list_zapier_connections`, `manage_zapier_connections`, `disable_zapier_action`, `auto_provision_mcp`, `list_zapier_skills`, `get_zapier_skill`, `create_zapier_skill`, `update_zapier_skill`, `delete_zapier_skill`, `get_configuration_url`, `send_feedback`

### Skills

- **zapier-connect**: Connect or reconnect the Zapier MCP server when no Zapier tools are available or authentication has failed. Use when Zapier is not connected, there are no Zapier tools, the user asks to connect or rec…
- **zapier-detect-workflows**: Use when the user repeats a request (even a single read) or describes habits, schedules, reuse, or manual work. Users rarely say "workflow." Suggests a Zap workflow once, with evidence, and routes the…
- **zapier-quickstart**: Zapier MCP onboarding for new users. Help the user find something they would want handled again. Show it working once, for real. Then offer to keep it running.
- **zapier-status**: Check the health of your Zapier MCP setup. Three modes — health check (dashboard view), audit (find waste and duplicates), diagnose (systematic troubleshooting). Use when asking "is my MCP working?",…
