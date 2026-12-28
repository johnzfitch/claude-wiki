---
title: "Sanity"
source_url: https://claude.com/marketplace/plugins/sanity
description: "Sanity content platform integration with MCP server, agent skills, and slash commands. Query and author content, build and optimize GROQ queries, design schemas, and set up Visual Editing."
updated: 2026-12-28
---

# Sanity

Sanity content platform integration with MCP server, agent skills, and slash commands. Query and author content, build and optimize GROQ queries, design schemas, and set up Visual Editing.

[Add to Claude](https://claude.ai/plugins/id/3b15aadd-685c-4731-96cf-49b5b0dabe59%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install sanity@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Databases, Files and documents
- **Source:** [GitHub](https://github.com/sanity-io/agent-toolkit)
- **Listed:** March 2026
- **More info:** [Developer website](https://github.com/sanity-io/agent-toolkit)

Sanity content platform integration with MCP server, agent skills, and slash commands. Query and author content, build and optimize GROQ queries, design schemas, and set up Visual Editing.

## What’s included

### Connectors

- **Sanity**: Connects to mcp.sanity.io
  - Plugin URL: `https://mcp.sanity.io/`
  - Sign-in: Required
  - Tools: `add_cors_origin`, `create_dataset`, `create_documents_from_json`, `create_documents_from_markdown`, `create_project`, `create_version`, `deploy_schema`, `discard_drafts`, `get_document`, `get_project_studios`, `get_sanity_rules`, `get_schema`, `list_datasets`, `list_embeddings_indices`, `list_organizations`, `list_projects`, `list_sanity_rules`, `list_workspace_schemas`, `migration_guide`, `patch_document_from_json`, `patch_document_from_markdown`, `publish_documents`, `query_documents`, `read_docs`, `search_docs`, `semantic_search`, `unpublish_documents`, `update_dataset`, `version_discard`, `version_replace_document`, `version_unpublish_document`

### Skills

- **content-experimentation-best-practices**: Content experimentation and A/B testing guidance covering experiment design, hypotheses, metrics, sample size, statistical foundations, CMS-managed variants, and common analysis pitfalls. Use this ski…
- **content-modeling-best-practices**: Structured content modeling guidance for schema design, content architecture, content reuse, references versus embedded objects, separation of concerns, and taxonomies across Sanity and other headless…
- **portable-text-conversion**: Convert HTML and Markdown content into Portable Text blocks for Sanity. Use when migrating content from legacy CMSs, importing HTML or Markdown into Sanity, building content pipelines that ingest exte…
- **portable-text-serialization**: Render and serialize Portable Text to React, Svelte, Vue, Astro, HTML, Markdown, and plain text. Use when implementing Portable Text rendering in any frontend framework, building custom serializers fo…
- **sanity-best-practices**: Sanity development best practices for schema design, GROQ queries, TypeGen, Visual Editing, images, Portable Text, Studio structure, localization, migrations, Sanity Functions, webhooks, Blueprints, a…
- **sanity-form-component-suspense**: Fix a Sanity Studio custom form component (components.input, components.field, components.item, or a plugin's form.components) that suspends without its own Suspense boundary, so it loads without layo…
- **sanity-migration**: Plans, implements, and reviews migrations from other CMSes and content systems into Sanity. Use when migrating or replatforming to Sanity from AEM, Adobe Experience Manager, Contentful, Strapi, Webflo…
- **sanity-singletons**: Configure singleton documents in a Sanity Studio using the document.singletons registry. Use when a developer wants a fixed-id document (settings, navigation, footer) edited in place, hidden from the…
- **sanity-studio-listeners**: Keep Sanity Studio customizations (custom tools, inputs, document views, structure and plugins) from opening a real-time listener per document, which fills the browser's shared connection to the Sanit…
- **sanity-studio-upgrade**: Produces a tailored Sanity Studio upgrade plan by inspecting the repository's installed versions, config, and source, then reporting only the breaking changes that actually apply. Covers Studio v3 and…
- **sanity-studio-v7-migration**: Migrates a Sanity Studio from v6 to v7 by running the official \`studio-v7\` codemod, then working through every step it leaves for a person (removed exports still in use, config changes it couldn't mak…
- **seo-aeo-best-practices**: SEO and AEO best practices for metadata, Open Graph, sitemaps, robots.txt, hreflang, JSON-LD structured data, EEAT, and content optimized for search engines and AI answer surfaces. Use this skill when…

### Commands

- **/deploy-schema**: Deploy Sanity schema to the Content Lake with verification.
- **/sanity**: Lists available Sanity skills and help topics.
- **/sanity-review**: Review code for Sanity best practices and common issues.
- **/typegen**: Run Sanity TypeGen and troubleshoot type generation issues.
