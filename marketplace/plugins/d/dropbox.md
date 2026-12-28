---
title: "Dropbox"
source_url: https://claude.com/marketplace/plugins/dropbox
description: "The Dropbox plugin for Claude connects your Dropbox files directly to Claude, so you can search, organize, save generated content, and create sharing links without switching tools. It respects your existing Dropbox permissions, and Claude only works with files you already have access to."
updated: 2026-12-28
---

# Dropbox

The Dropbox plugin for Claude connects your Dropbox files directly to Claude, so you can search, organize, save generated content, and create sharing links without switching tools. It respects your existing Dropbox permissions, and Claude only works with files you already have access to.

[Add to Claude](https://claude.ai/plugins/id/511817dd-09a1-45f1-a1cd-73f01657956e%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install dropbox@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/directory/plugins/dropbox%40knowledge-work-plugins)
- **Categories:** Files and documents
- **Source:** [GitHub](https://github.com/dropbox/dropbox-ai-plugins/tree/HEAD/claude)
- **Listed:** June 2026
- **More info:** [Developer website](https://www.dropbox.com/), [Privacy policy](https://www.dropbox.com/privacy)

The Dropbox plugin connects Claude to your Dropbox account so you can find, inspect, organize, share, and clean up content without leaving Claude, and it works only with files you already have access to and respects your existing Dropbox permissions.

**Key features**

- Search files and folders by name, keyword, type, or location, and browse folder and file metadata.
- Read and summarize supported file content.
- Save generated content and outputs directly back to Dropbox.
- Inspect, create, or reuse Dropbox shared links after confirmation.
- Create and inspect file requests to collect uploads.
- Organize folders by creating, copying, and moving content, with async job-status checks.

**How to use**

Install the plugin, complete Dropbox OAuth when prompted, and review the requested permissions. Then ask in plain language:

- "Find the Q4 planning deck in Dropbox."
- "Summarize this Dropbox file and tell me when it was last modified."
- "Create a shared link for the Launch folder."
- "Create a Dropbox file request for vendor invoices."
- "Review duplicate exports in this folder and ask before deleting anything."

## What’s included

### Connectors

- **Claude App MCP**: Connects to mcp.dropbox.com

### Skills

- **clean-up-dropbox-content**: Clean up Dropbox content by identifying obsolete, duplicate, temporary, or unwanted files and deleting only after explicit review. Use when the user explicitly asks to delete, remove, or clean up Drop…
- **collect-files-with-request**: Create, inspect, and manage Dropbox file requests for collecting uploads from other people. Use when the user asks to collect files, request uploads, create an upload portal, check a file request, or…
- **find-dropbox-content**: Find Dropbox files and folders relevant to a user request. Use when the user asks to search Dropbox, find a document, locate recent files, browse a folder, identify likely source files, or narrow down…
- **inspect-dropbox-file**: Inspect a Dropbox file or folder by checking metadata, shared links, and file content when needed. Use when the user asks what a file is, whether it is shared, when it changed, what access links exist…
- **organize-dropbox-folder**: Organize Dropbox files and folders by creating folders, copying content, or moving content into a cleaner structure. Use when the user asks to organize, archive, consolidate, restructure, copy, or mov…
- **share-dropbox-content**: Share Dropbox files or folders by creating shared links, inspecting existing shared links, or explaining current shared-link state. Use only when the user explicitly asks to create a shared link, chec…
