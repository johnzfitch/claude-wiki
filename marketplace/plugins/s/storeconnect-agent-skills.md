---
title: "StoreConnect Agent Skills"
source_url: https://claude.com/marketplace/plugins/storeconnect-agent-skills
description: "Portable skills and specialist agents for building, reviewing, and operating StoreConnect storefronts and point of sale (POS)."
updated: 2026-12-31
---

# StoreConnect Agent Skills

Portable skills and specialist agents for building, reviewing, and operating StoreConnect storefronts and point of sale (POS).

[Add to Claude](https://claude.ai/plugins/id/8467d2f4-6bd5-4b19-a9e3-a353610db5f4%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, Retail and e-commerce, Code, Files and documents, Servers and cloud, Websites
- **Source:** [GitHub](https://github.com/getstoreconnect/ai/tree/HEAD/providers/claude/storeconnect)
- **Listed:** September 2026
- **More info:** [Developer website](https://support.storeconnect.com/ai), [Documentation](https://support.storeconnect.com/ai), [Support](https://support.storeconnect.com/), [Privacy policy](https://storeconnect.com/privacy-policy), [Terms of service](https://storeconnect.com/terms-and-conditions)

## What’s included

### Connectors

- **Storeconnect**: Connects to mcp.storeconnect.com

### Skills

- **storeconnect-apex-integration**: Customer-owned Apex and other Salesforce-side patterns around a StoreConnect storefront — deciding whether a requirement needs Apex, using supported records and automation, safely generating storefron…
- **storeconnect-components**: StoreConnect reloadable Liquid components and storefront interactivity — the {% component %} tag and its reload events, {% context %} state that survives a reload, lazy and deferred rendering, remote…
- **storeconnect-controllers**: Run server-side logic around a StoreConnect page request using Liquid controller templates — the before/after/final phases, the registered controller/action key rule, action tags (params, variables, r…
- **storeconnect-debug-performance**: Instrument and speed up StoreConnect Liquid — the web Console, the debug and timer tags, drop and record introspection, cache key design and invalidation, collection and pagination cost, per-item hot…
- **storeconnect-forms**: StoreConnect storefront forms — the Liquid form tag, registered form names and usable fields (login, register, account, add-to-cart, cart, the four checkout steps, vouchers, promo codes, account credi…
- **storeconnect-liquid**: Write StoreConnect Liquid template logic and read record data — Drops and their exact attributes, the {% query %} tag, {% cache %}, {% component %}, {% paginate %}, {% update %}, search pages, store-r…
- **storeconnect-platform**: Entry point for all StoreConnect work — the Salesforce-native commerce, POS, CMS, and website platform. Covers deciding whether a request belongs in Salesforce records or the website, finding the stan…
- **storeconnect-pos-customization**: Customize StoreConnect POS through supported layouts, filters, views, actions, scripts, styles, and print templates. Use when changing what a POS screen, list, cart, button, menu, modal, receipt, dock…
- **storeconnect-pos-setup**: Configure and troubleshoot StoreConnect POS outcomes — outlet and register readiness, staff access, product availability and pricing, payment and fulfillment setup, supported Store Variable settings,…
- **storeconnect-salesforce-data**: Create, query, relate, and delete StoreConnect Salesforce records - stores, pages, content blocks, menus, articles, categories, themes, junction objects, Custom Data Mappings, offers (discounts, promo…
- **storeconnect-sync-deploy**: Safely deploy changes to a StoreConnect store with connected StoreConnect tools, storeconnect-cli, or an explicitly approved Salesforce workflow. Covers target confirmation, rollback baselines, valida…
- **storeconnect-theme-development**: Change how a StoreConnect storefront looks or is structured — override base-theme templates by key (pages/blocks/snippets/layouts/components/helpers), ship brand CSS through theme-supplement.css or th…
- **storeconnect-theme-review**: Read-only quality audit of a StoreConnect Liquid theme or storefront — layout integrity, SEO and structured data, accessibility, responsive images, caching and performance, form correctness, and trans…

### Commands

- **/sc-auth**: Sign in to one store now and confirm the store, environment, and signed-in identity. For platform and tool-selection rules, load \`storeconnect-platform\`.
- **/sc-publish**: Publish one staged change now — review, explicit human approval, submit, then verify live. For deployment planning and cache rules, load \`storeconnect-sync-deploy\`.
- **/sc-theme-review**: Audit one theme path, template, or page URL now and return ranked, verified findings. For the check catalog and severity rubric, load \`storeconnect-theme-review\`.

### Agents

- **sc-pos-developer**: Configure and extend StoreConnect POS, including outlets, registers, payments, fulfillment, layouts, views, actions, printing, sync, and hardware. Use for StoreConnect point-of-sale work.
- **sc-salesforce-manager**: Manage StoreConnect records and relationships through connected StoreConnect tools or Salesforce data tooling. Use for store content, catalog, theme, and configuration data operations.
- **sc-store-designer**: Plan StoreConnect builds and redesigns, coordinate content, data, theme, and quality work, and define a safe implementation sequence. Use for a new store or major redesign.
- **sc-theme-developer**: Implement StoreConnect Liquid templates, theme assets, forms, components, controllers, and styling. Use for storefront theme and frontend work.
- **sc-theme-reviewer**: Read-only audit of a StoreConnect storefront or theme, run in a separate context. Follows \`storeconnect-theme-review\`, verifies findings against source, and changes nothing.
