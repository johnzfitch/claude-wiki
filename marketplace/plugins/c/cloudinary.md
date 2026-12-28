---
title: "Cloudinary"
source_url: https://claude.com/marketplace/plugins/cloudinary
description: "Use Cloudinary directly in Claude. Manage assets, apply transformations, optimize media, and more through natural conversation."
updated: 2026-12-28
---

# Cloudinary

Use Cloudinary directly in Claude. Manage assets, apply transformations, optimize media, and more through natural conversation.

[Add to Claude](https://claude.ai/plugins/id/58c91e2e-cde8-4f78-980a-105492acefb4%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install cloudinary@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Designs and media, Files and documents, Servers and cloud
- **Source:** [GitHub](https://github.com/cloudinary-devs/cloudinary-plugin)
- **Listed:** March 2026
- **More info:** [Developer website](https://cloudinary.com/)

Bring Cloudinary's full media management platform into Claude. This plugin connects five MCP servers covering asset management, environment configuration, structured metadata, AI-powered image and video analysis, and automated media workflows (Mediaflows). Upload, organize, and transform images and videos without leaving the conversation.

The plugin includes a transformations skill that builds and validates Cloudinary delivery URLs from natural language — supporting resize and crop modes, format and quality optimization, effects like background removal and generative fill, video trimming, overlays, and more. A documentation skill fetches live Cloudinary docs so responses are always accurate and backed by official references.

**How to use:** After installing, authorize via OAuth to connect your Cloudinary account (the Mediaflows server requires manual API key setup). Then ask Claude to perform tasks like:

- "Upload this image to my Cloudinary account"
- "Generate a transformation URL that crops to 400x300 with face detection and auto quality"
- "Analyze this product photo and suggest optimizations"
- "Remove the background from my hero image and replace it with a gradient"
- "Show me the Cloudinary docs for video transcoding options"
- "Set up a Mediaflow to auto-optimize images on upload"

## What’s included

### Connectors

- **Cloudinary Analysis**: Connects to analysis.mcp.cloudinary.com
- **Cloudinary Asset Mgmt**: Connects to asset-management.mcp.cloudinary.com
  - Plugin URL: `https://asset-management.mcp.cloudinary.com/sse`
  - Sign-in: Required
  - Tools: `upload-asset`, `asset-public_id-rename`, `download-asset`, `generate-archive`, `download-asset-backup`, `delete-asset`, `list-images`, `list-videos`, `list-files`, `get-asset-details`, `asset-update`, `list-tags`, `delete-derived-assets`, `get-usage-details`, `create-asset-relations`, `delete-asset-relations`, `move-folder`, `create-folder`, `delete-folder`, `search-folders`, `search-assets`, `visual-search-assets`
- **Cloudinary Env Config**: Connects to environment-config.mcp.cloudinary.com
- **Cloudinary Mediaflows**: Connects to mediaflows.mcp.cloudinary.com
- **Cloudinary Smd**: Connects to structured-metadata.mcp.cloudinary.com

### Skills

- **claimable-cloud**: Provision a working Cloudinary cloud with no signup (a Claimable Cloud) when the user wants to build with Cloudinary but has no credentials. Use when a Cloudinary task such as an upload, transformatio…
- **cloudinary-docs**: Looks up implementation details in the latest Cloudinary docs via the relevant llms.txt file. Use when building code or answering questions relating to image or video uploads, management, SDKs, APIs,…
- **cloudinary-transformations**: Create and debug Cloudinary transformation URLs from natural language instructions. Use when building Cloudinary delivery URLs, applying image/video transformations, optimizing media, or debugging tra…
