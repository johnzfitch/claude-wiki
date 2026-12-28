---
title: "Canva"
source_url: https://claude.com/marketplace/plugins/canva
description: "Create, edit, review, resize, and brand-check Canva designs with the Canva MCP server."
updated: 2026-12-28
---

# Canva

Create, edit, review, resize, and brand-check Canva designs with the Canva MCP server.

[Add to Claude](https://claude.ai/plugins/id/49fb5376-75c1-49c8-89cc-c3a3cc576efa%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install canva@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Designs and media, Files and documents
- **Source:** [GitHub](https://github.com/canva-sdks/canva-skills/tree/HEAD/plugins/canva)
- **Listed:** June 2026

Bring your Canva design workflow into Claude. This plugin connects to Canva's MCP server to let you create, edit, review, resize, and brand-check designs through natural conversation. It includes six specialized skills: edit existing designs with a safe transaction-based protocol, resize designs for Facebook, Instagram, and LinkedIn in one step, bulk-create designs from spreadsheet data using brand templates, run brand-kit compliance checks for colors, fonts, and logo usage, get structured design feedback on visual hierarchy and accessibility, and automatically implement comment feedback on your designs.

All edits go through a preview-and-approve flow before being committed, so you stay in control. The brand-check skill audits designs across five dimensions — color palette, typography, logo treatment, copy tone, and overall consistency — and flags issues as on-brand, off-brand, or unverifiable. The resize skill handles all major social platforms in parallel with exact pixel specifications.

**How to use:** Once installed, just describe what you want in plain language. Try prompts like `Check this Canva design against my brand kit`, `Resize design DABcd1234ef for all social media platforms`, `Bulk create designs from this spreadsheet using my brand template`, `Edit the headline text in my Canva design`, or `Give me feedback on this design's visual hierarchy`. You can also ask it to read comment threads on a design and apply the suggested changes automatically.

Requires connecting to the Canva MCP server. The bulk-create skill requires a Canva Enterprise plan.

## What’s included

### Connectors

- **Canva** (Auto-connect): Connects to mcp.canva.com
  - Plugin URL: `https://mcp.canva.com/mcp`
  - Sign-in: Required
  - Tools: `search-designs`, `get-design`, `get-design-pages`, `get-design-content`, `search`, `fetch`, `import-design-from-url`, `get-design-import-from-url-status`, `export-design`, `get-export-formats`, `get-design-export-status`, `create-folder`, `move-item-to-folder`, `list-folder-items`, `add-comment-thread-to-design`, `generate-design`, `get-design-generation-job`

### Skills

- **canva-agent-guide**: Start here for any Canva task. Explains how to discover the Canva MCP tools and skills available in the current session, which tool to use for which design job, the shape every multi-step Canva workfl…
- **canva-autofill**: Populate Canva Brand Templates (or existing Canva designs) with structured data through the Canva MCP autofill flow - find a template with data fields, read its field schema, map the user's content to…
- **canva-brand-check**: Check a Canva design against a brand kit and report where it diverges — off-palette colors, non-brand fonts, logo misuse, and off-tone copy. Read-only; makes no changes. Use when the user asks "is thi…
- **canva-bulk-create**: Bulk-create Canva designs from tabular data using a brand template with autofill fields, producing one design per row. Use when users say "bulk create designs from this CSV", "generate one design per…
- **canva-cli**: Use the Canva CLI (\`canva api\`) for Canva REST API workflows with local files, scripts, and coding agents. Use when the request needs direct, programmatic work with Canva designs, folders, assets, exp…
- **canva-create-flyer**: Create a new single-page flyer in Canva from a brief. Collects the facts the flyer must carry, settles paper size and brand starting point, generates an editable design, checks every date, price and c…
- **canva-design-feedback**: Read a Canva design and return structured, actionable design feedback — visual hierarchy, copy/messaging, layout & spacing, consistency, readability, and accessibility. Read-only; makes no changes to…
- **canva-edit-design**: Make edits to an existing Canva design — change or fix text, replace/insert/delete images and videos, reformat text (size, weight, style, color, alignment, lists, line height), reposition or resize el…
- **canva-implement-feedback**: Implement reviewer feedback on a Canva design. Reads all comment threads, synthesises what reviewers want, makes the clear-cut changes directly, and flags anything that needs a human decision. Use whe…
- **canva-instagram-post**: Create one editable Instagram feed post, Story, or multi-page carousel in Canva from a brief or brand reference.
- **canva-product-ad**: Create an editable ecommerce product ad in Canva from the user's own product image. Takes product details from a message, a CSV or spreadsheet, a product page URL, or a connected store such as Shopify…
- **canva-resize-for-social-media**: Resize existing Canva artwork for TikTok, Instagram, LinkedIn, Facebook, YouTube, Pinterest, X or custom dimensions. Use when users ask for size variants by channel, platform-ready resized copies, or…
- **canva-social-media-campaign**: Create a coordinated, editable social campaign in Canva from a brief, website, product image, document or existing design. Use for a campaign or a set of assets whose copy, crop and layout need adapti…
- **canva-template-autofill-setup**: Turn a Canva design into a reusable, fillable template. Use when someone wants to reuse, repurpose, scale or bulk-generate from a template, fill a design from emails, CRM, sheets or other data, or pre…
- **canva-thumbnail-maker**: Create editable Canva YouTube thumbnails from a user's video or stills. When browser tools are available, research top thumbnails from the last 30 days in the video's category and use their design pat…
