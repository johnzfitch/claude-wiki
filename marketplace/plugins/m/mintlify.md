---
title: "Mintlify"
source_url: https://claude.com/marketplace/plugins/mintlify
description: "Build beautiful documentation sites with Mintlify. Convert non-markdown files into properly formatted MDX pages, add and modify content with correct component use, and automate documentation updates."
updated: 2026-12-28
---

# Mintlify

Build beautiful documentation sites with Mintlify. Convert non-markdown files into properly formatted MDX pages, add and modify content with correct component use, and automate documentation updates.

[Add to Claude](https://claude.ai/plugins/id/bc6b85b0-a6ed-4e80-be2f-b5af2ac3971f%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install mintlify@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, APIs, Code, Files and documents
- **Source:** [GitHub](https://github.com/mintlify/mintlify-claude-plugin)
- **Listed:** March 2026

The Mintlify plugin gives Claude accurate knowledge of the Mintlify platform and direct access to your project. The plugin gives Claude component syntax and configuration options from precise reference knowledge that covers every Mintlify component, navigation pattern, and configuration setting. Claude can read and edit your content directly through Mintlify's MCP server.

Key capabilities include creating and editing pages with correct MDX and component syntax, restructuring navigation, updating site configuration, and opening pull requests with your changes. A live documentation lookup connects Claude to Mintlify's published docs for real-time reference if the built-in knowledge is ever insufficient to complete a task.

**How to use:** Ask Claude to help with any Mintlify task and the skill activates automatically. Try prompts like "Update the quickstart guide based on this user feedback", "Set up a changelog", or "Use the mint CLI to get recent user comments and identify any pages to update." For live editing sessions, start with "check out my Mintlify project." Claude will authenticate and open a preview so you can watch changes render in real time.

## What’s included

### Connectors

- **Mintlify Admin**: Connects to mcp.mintlify.com
  - Plugin URL: `https://mcp.mintlify.com/`
  - Sign-in: Required
  - Tools: `checkout`, `save`, `discard_session`, `read`, `search`, `list_nodes`, `get_session_state`, `diff`, `edit_page`, `write_page`, `create_node`, `update_node`, `move_node`, `delete_node`, `update_config`
- **Mintlify Search**: Connects to mintlify.com

### Skills

- **mintlify**: Set up, write, and publish documentation sites with Mintlify, and work on existing Mintlify projects. Use when the user wants to create a docs site for a repo or product, turn a docs/ folder or README…
