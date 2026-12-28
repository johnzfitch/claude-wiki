---
title: "Legal Builder Hub"
source_url: https://claude.com/marketplace/plugins/legal-builder-hub
description: "Finds, evaluates, and installs community legal skills — with a security review gate before anything lands in your environment."
updated: 2026-12-28
---

# Legal Builder Hub

Finds, evaluates, and installs community legal skills — with a security review gate before anything lands in your environment.

[Add to Claude](https://claude.ai/plugins/id/6551f142-5c9b-40ff-8bf4-e29a484f5888%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Legal, Legal, Code, Dependencies and packages
- **Source:** [GitHub](https://github.com/anthropics/claude-for-legal/tree/HEAD/legal-builder-hub)
- **Listed:** May 2026

## What’s included

### Connectors

- **Google Drive**: Connects to drivemcp.googleapis.com
  - Plugin URL: `https://drivemcp.googleapis.com/mcp/v1`
  - Sign-in: Required
  - Tools: `copy_file`, `create_file`, `download_file_content`, `get_file_metadata`, `get_file_permissions`, `list_recent_files`, `read_file_content`, `search_files`, `share_file`, `trash_file`, `update_file`
- **Lawve AI**: Connects to mcp.lawve.ai
  - Plugin URL: `https://mcp.lawve.ai/mcp`
  - Sign-in: Required
  - Tools: `lawvable_search_skills`, `lawvable_get_skill_manifest`
- **Slack** (Auto-connect): Connects to mcp.slack.com
  - Plugin URL: `https://mcp.slack.com/mcp`
  - Sign-in: Required
  - Tools: `slack_send_message`, `slack_search_public_and_private`, `slack_search_users`, `slack_search_channels`, `slack_search_public`, `slack_read_channel`, `slack_read_thread`, `slack_create_canvas`, `slack_update_canvas`, `slack_read_canvas`, `slack_read_user_profile`

### Skills

- **auto-updater**: Check installed community skills for updates. Shows a diff and requires explicit approval before applying. Use when the user says "check for updates", "update my skills", "anything new for my installe…
- **cold-start-interview**: Practice-profile interview that recommends and installs a starter pack of community legal skills. This IS the cold start for the whole ecosystem — it asks what kind of lawyer you are and recommends wh…
- **customize**: Guided customization of your Legal Builder Hub profile — change one thing without re-running the whole cold-start interview. Adjust practice profile, installed starter pack, watched registries, update…
- **disable**: Disable a community skill installed through the hub without removing its files. Use when the user wants to temporarily quiet a community skill ("disable [skill]"), stop its hooks from firing while kee…
- **registry-browser**: Search watched registries for community legal skills, showing matches with descriptions and offering to show the full SKILL.md before install. Use when the user says "browse", "search skills", "find a…
- **related-skills-surfacer**: Suggest community skills based on recent activity in other plugins. Checks whether the community has built something relevant to a task and mentions it once, non-intrusively. Use when the user says "i…
- **skill-installer**: Install a community skill from a watched registry. Reads the allowlist first, fetches, shows the RAW SKILL.md (not just a summary), runs structural trust checks, runs skills-qa, and only writes files…
- **skill-manager**: Reference: detailed uninstall, disable, and re-enable workflows for community skills installed via the legal builder hub. Safe by default — refuses to touch first-party plugin skills, confirms before…
- **skills-qa**: Evaluate a skill against the Legal Skill Design Framework — thirteen design parameters (including trust-surface, freshness, schema validation, and conflict detection), three legal failure modes, and a…
- **uninstall**: Uninstall a community skill that was installed via the hub. Confirms before deleting files, refuses to touch first-party plugin skills, and logs every action. Use when the user wants to fully remove a…

### Agents

- **registry-sync**: Periodic check of watched registries for new and updated skills. Posts notifications per update preferences. Trigger: "sync registries", "anything new", or on schedule.
