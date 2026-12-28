---
title: "Wix: AI website builder & custom domains"
source_url: https://claude.com/marketplace/plugins/wix
description: "Build your entire site and buy a domain right from the chat. Just ask Wix for the website you want, including all the functionality you need, and get a complete, business-ready site generated for you in minutes. You can also connect the perfect custom domain to your site and manage everything seamlessly in one place. If you like, you can edit your site with your AI agent or inside the Wix Harmony…"
updated: 2026-12-28
---

# Wix: AI website builder & custom domains

Build your entire site and buy a domain right from the chat. Just ask Wix for the website you want, including all the functionality you need, and get a complete, business-ready site generated for you in minutes. You can also connect the perfect custom domain to your site and manage everything seamlessly in one place. If you like, you can edit your site with your AI agent or inside the Wix Harmony editor using tons more AI tools and smooth drag and drop. For developers: build and deploy Wix apps

[Add to Claude](https://claude.ai/plugins/id/42f1a97d-4f2f-4d3a-8ed7-b3604720e117%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install wix@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Code, Designs and media, Files and documents, Websites
- **Source:** [GitHub](https://github.com/wix/skills)
- **Listed:** March 2026
- **More info:** [Developer website](https://dev.wix.com/docs/api-reference/articles/ai-tools/about-wix-skills), [Privacy policy](https://www.wix.com/about/privacy)

Build, manage, and deploy Wix sites and apps with AI-assisted development. This plugin provides 16 specialized skills covering the full Wix CLI development workflow — from dashboard extensions and backend APIs to site widgets, service plugins, and CMS data collections. An intelligent orchestrator skill automatically determines the right extension type for your use case, spawns implementation sub-agents, and validates the result.

The plugin includes deep knowledge of the Wix Design System (WDS) component library for building polished admin interfaces, reference-driven API discovery for Wix SDKs, and a built-in MCP server that connects to Wix's platform for direct site management, eCommerce, and CMS operations.

**How to use:** Ask Claude to build features for your Wix CLI app and the orchestrator skill automatically activates. Try prompts like:

"Create a dashboard page for managing customer orders" · "Add a backend API endpoint for handling form submissions" · "Build a site widget that displays a product carousel" · "Add a service plugin for custom shipping rate calculations" · "Set up a data collection for storing user reviews" · "Create a dashboard modal for editing product details"

The plugin handles extension registration, TypeScript validation, and build checks automatically, and surfaces any manual steps (like enabling capabilities in the Wix dashboard) at the end of each task.

## What’s included

### Connectors

- **Wix MCP**: Connects to mcp.wix.com
  - Plugin URL: `https://mcp.wix.com/mcp`
  - Sign-in: Required
  - Tools: `WixREADME`, `SearchWixWDSDocumentation`, `SearchWixRESTDocumentation`, `SearchWixSDKDocumentation`, `SearchBuildAppsDocumentation`, `SearchWixHeadlessDocumentation`, `ReadFullDocsArticle`, `ReadFullDocsMethodSchema`, `CallWixSiteAPI`, `ListWixSites`, `ManageWixSite`, `SupportAndFeedback`

### Skills

- **rp-destination**: Resolves, adopts, or creates the one destination site (Headless, Wix Studio or Wix Harmony) for a migration.
- **rp-discovery**: Discovers and documents the source platform schema (entities, fields, relationships) for a migration project. Use when capturing source structure before mapping to Wix.
- **rp-execute-import**: Runs the generated extract/import pipeline and records execution results. Use when setup and codegen are complete and the user has approved the execution plan.
- **rp-execute-setup**: Verifies and provisions Wix-side setup required before import. Use after codegen when machine-readable setup artifacts must be validated or executed against the target site.
- **rp-execution-policy**: Applies cross-stage execution safety policy and writes the aggregate migration completion artifact after all delivery-specific terminal evidence validates.
- **rp-facelift**: Apply an explicitly requested, identity-preserving UI/UX refinement after clone acceptance.
- **rp-import-codegen**: Generates migration readers, transforms, setup plans, and thin Wix write specs from schema and mapping artifacts. Use when producing runnable extract/import code under the migration project.
- **rp-mapper**: Maps discovered source entities and fields to Wix targets and documents lossiness. Use when creating machine-readable mapping artifacts and review markdown after discovery.
- **rp-migration-review**: Publish and guide the local Migration review after import without implementing Move to Wix.
- **rp-preflight**: Validates the selected source and destination configuration before discovery.
- **rp-project-context**: Resolve headless mode, scope, Wix project validity, and browser execution readiness.
- **rp-project-intake**: Resolves the active migration project and the minimum intake decisions needed to route it.
- **rp-qa-gap-loop**: Verify the running clone, perform auditable visual comparison and gap fixes, and finalize frontend completion.
- **rp-quick-runtime**: Shared deterministic target-limit recovery and final-report runtime every rp-quick-\<platform> quick-mode adapter uses before a Wix Stores write.
- **rp-quick-shopify**: Runs the bounded deterministic public Shopify catalog quick-import adapter after a qualifying source probe.
- **rp-quick-woocommerce**: Runs the bounded deterministic public WooCommerce quick-import adapter after a qualifying source probe.
- **rp-setup-discovery**: Derives Wix environment prerequisites (apps, collections, schemas) from an approved mapping plan. Use after mapping review and before import code generation.
- **rp-source-csv**: CSV file source adapter: parse core, vendor fingerprinting (Shopify, WooCommerce, Magento, BigCommerce), layout inference, file-set handling, and read contract for codegen. Use when the migration star…
- **rp-source-evidence**: Produce fresh browser-derived source evidence and implementation contracts for a headless clone.
- **rp-source-inputs**: Collects and validates source URLs, exports, acquisition modes, and credentials without exposing secrets.
- **rp-source-sfcc**: Salesforce Commerce Cloud (SFCC / Demandware, SFRA storefront) source techniques: how to get a store's public data with no Business Manager or OCAPI access — the files and public storefront endpoints…
- **rp-source-shopify**: Shopify private-data source adapter, read entirely through the Shopify CLI (\`shopify store execute\`) on the import operator's machine: discovery capture, its resumable step sequence, source-coverage r…
- **rp-source-wordpress**: WordPress and WooCommerce source adapter: REST capture, auth, pagination, and read contract for codegen. Use when the source platform is WordPress or WooCommerce.
- **rp-subagent-dispatch**: How non-Codex hosts dispatch Developer and QA subagents so a run's token cost stays bounded: a fresh subagent per round, a short deterministic handoff file, a context budget with a clean handoff, and…
- **rp-target-wix**: Wix target adapter with verified write primitives, shared execution runtimes, and contract tests. Use when vendoring Wix writers, validating API shapes, or Wix provisioning mechanics.
- **rp-telemetry**: Always-active telemetry companion for RePlatform migration runs. Records what happened during a run — halts, errors, fidelity losses, API gaps, skill coverage gaps, user decisions, pipeline defects —…
- **rp-ui-implementation**: Implement a Wix Headless clone from generated source evidence.
- **rp-user-action-recovery**: Regenerates a stale durable human request without accepting an outdated answer.
- **rp-website-continuation**: Continues a website-mode migration from the validated backend handoff through frontend build, post-build gap analysis/fixing, release, and a durable frontend completion receipt.
- **wix-app**: Build and review Wix CLI app extensions — dashboard pages, modals, plugins, menu plugins, custom element widgets, Editor React components, site plugins, embedded scripts, context providers, function l…
- **wix-base44-connector**: Build on and manage the connected Wix site from a Base44 app: discover and call any Wix API (endpoints, request/response shapes, fields), gather site context, route each call to the right identity, an…
- **wix-design-system**: Wix Design System component reference. Use when building UI with @wix/design-system, choosing components, checking props and examples, or writing tests with component testkits. Triggers on "what compo…
- **wix-docs**: Look up the Wix API/SDK documentation to confirm an exact endpoint, HTTP method, request/response shape, field, enum, or error before writing Wix code — never guess a Wix API from memory. A lookup is…
- **wix-harmony-editor**: Edit Wix Harmony sites through an authenticated Harmony editor using Playwright over a local Chrome CDP session. Use for inspecting, changing, saving, and verifying Harmony editor components and layou…
- **wix-headless**: Connect Wix business services (Stores, Bookings, Donations, CMS, Blog, Events, Forms, and more) to a Wix Headless frontend — infer the needed capabilities, install the apps, seed backend content, and…
- **wix-headless-cold-start**: The fetch-and-follow entry pages for Wix Headless, addressable by URL in a prompt. headless-kit.md starts a wix-headless-kit run and headless.md a wix-headless run: each installs the skill it belongs…
- **wix-headless-kit**: Builds new Wix sites or puts the user's own site online, with or without a Wix account. The pages are code in any web technology, and Wix runs the backend. Adds working business features from ready-ma…
- **wix-headless-replatform**: Clone, rebuild, migrate, or reverse-engineer a public website home page into a Wix Headless frontend while preserving source identity, SEO, interactions, and visual fidelity.
- **wix-headless-templates**: The shipped, verified code behind Wix Headless sites, one folder per Wix Business Solution: an online store, bookings, rentals, a blog, CMS collections, forms, members, events, restaurants, donations,…
- **wix-manage**: REST recipes to configure and manage a Wix site's business solutions — stores, bookings, donations, payments, CMS, and more — and to publish HTML, CSS and JavaScript files as a live Wix site, with or…
- **wix-readme**: What the Wix plugin holds and how to work with Wix through it: the flow the Wix MCP README returns, an index of the plugin's skills with what each does, and the Wix MCP tools with what each does. Use…
- **wix-replatform**: Routes RePlatform source-to-Wix migrations to the next required workflow module by inspecting authoritative migration artifacts. Use when starting, resuming, or recovering a migration run.
- **wix-studio-two**: Create a Wix Studio Two site, including a new site the user calls Wix Studio, Studio Two or Studio 2, or build on an existing one by chat, with no local setup - its pages, sections, text, images, colo…
- **wix-vibe-headless**: Connect an existing front end to a live Wix site using client-only REST and its public WIX_CLIENT_ID, without an SDK or backend. Covers Stores/cart/checkout, Bookings and Rentals, Blog, Events and tic…
