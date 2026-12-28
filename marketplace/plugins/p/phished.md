---
title: "Phished"
source_url: https://claude.com/marketplace/plugins/phished
description: "Phished MCP plus reporting, simulation and risk-detection scripts for Claude Code"
updated: 2026-12-28
---

# Phished

Phished MCP plus reporting, simulation and risk-detection scripts for Claude Code

[Add to Claude](https://claude.ai/plugins/id/17bee399-adef-40c9-ad04-b5ebc3d8e6ef%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** IT and security, Logs and errors, Tickets and tasks
- **Source:** [GitHub](https://github.com/phished-bv/phished-claude-plugin)
- **Listed:** July 2026
- **More info:** [Developer website](https://github.com/Phished-BV/phished-claude-plugin)

## What’s included

### Connectors

- **Phished**: Connects to mcp.phished.io
  - Plugin URL: `https://mcp.phished.io/mcp`
  - Sign-in: Required
  - Tools: `create-administrator`, `create-allow-block-list-entry`, `create-button-response`, `create-department`, `create-domain`, `create-email-branding-template`, `create-landing-page`, `create-location`, `create-recipient`, `create-simulation-template`, `create-smtp-profile`, `create-sso-configuration`, `create-target-list`, `delete-activation-report`, `delete-administrator`, `delete-allow-block-list-entry`, `delete-button-response`, `delete-department`, `delete-email-branding-template`, `delete-landing-page`, `delete-location`, `delete-recipient`, `delete-recipient-by-email`, `delete-smtp-profile`, `delete-sso-configuration`, `delete-target-list`, `get-academy-settings`, `get-activation-report`, `get-administrator`, `get-departments-brs`, `get-email-branding-template`, `get-landing-page`, `get-recipient`, `get-recipient-brs`, `get-recipient-brs-history`, `get-recipient-default-module-stats`, `get-recipient-progression`, `get-recipient-progression-expired`, `get-recipient-summary`, `get-recipient-training-session-stats`, `get-recipient-upcoming-simulation-send`, `get-recipients`, `get-simulation-settings`, `get-simulation-template`, `get-sso-configuration`, `get-target-list`, `limit-recipient-access`, `list-academy-modules`, `list-activation-report-emails`, `list-activation-report-links`, `list-activation-report-logs`, `list-activation-reports`, `list-administrators`, `list-allow-block-list-entries`, `list-automated-simulation-sends`, `list-button-responses`, `list-departments`, `list-domains`, `list-email-branding-templates`, `list-landing-pages`, `list-level-progression`, `list-locations`, `list-manual-simulation-sends`, `list-organisation-events`, `list-organisation-events-history`, `list-recipient-events`, `list-recipient-events-history`, `list-recipient-my-apps-and-devices-completion`, `list-recipient-simulation-events`, `list-recipient-threat-alerts-completion`, `list-recipients`, `list-recipients-with-tags`, `list-reply-templates`, `list-scheduled-simulations`, `list-simulation-domains`, `list-simulation-events`, `list-simulation-templates`, `list-smtp-profiles`, `list-sso-configurations`, `list-target-lists`, `list-training-progression`, `send-simulation-template-test`, `update-academy-application-branding-settings`, `update-academy-settings`, `update-activation-report`, `update-administrator`, `update-button-response`, `update-email-branding-template`, `update-landing-page`, `update-recipient`, `update-recipient-by-email`, `update-simulation-settings`, `update-smtp-profile`, `update-sso-configuration`, `update-target-list`, `validate-domain`

### Skills

- **department-report**: Use to build a security-awareness report for one department in Phished. Triggers on "department report", "how is \<department> doing", "risk report for the Sales department".
- **detect-new-in-risk-categories**: Use to detect which recipients newly entered a risk category in Phished, where risk categories are recipient tags (e.g. "first-time clicker", "low BRS"). Triggers on "who's new in the high-risk group"…
- **generate-simulation**: Use when the user wants to generate company-specific phishing simulation templates for Phished, grounded in a company's website and documentation. Triggers on "generate a simulation", "company-specifi…
- **my-department**: Use to give a focused report for a single department the user names — a lightweight, department-scoped view. Triggers on "show me my department", "how is \<department> doing", "report for the Marketing…
- **onboarding**: Use to onboard a new Phished organisation end to end — create and verify a domain, add recipients (or set up user provisioning), set up simulations, and set up the Academy. Triggers on "onboard a new…
- **periodic-report**: Use for weekly / monthly / quarterly Phished reporting that the user can chat with, Power BI style. Triggers on "monthly report", "how did we do this quarter", "weekly security posture", followed by d…
- **team-report**: Use to build a security-awareness report for one team in Phished. Triggers on "team report", "how is \<team> doing". Note the platform has no "team" entity — this maps to a location (or department).
