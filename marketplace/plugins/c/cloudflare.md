---
title: "Cloudflare"
source_url: https://claude.com/marketplace/plugins/cloudflare
description: "Build, test, and deploy applications on Cloudflare with platform guidance Skills and the Cloudflare MCP server."
updated: 2026-12-28
---

# Cloudflare

Build, test, and deploy applications on Cloudflare with platform guidance Skills and the Cloudflare MCP server.

[Add to Claude](https://claude.ai/plugins/id/a512755b-94f6-458c-a1fb-b0d9df34a230%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install cloudflare@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, APIs, Code, Automation and workflows, Servers and cloud, Websites
- **Source:** [GitHub](https://github.com/cloudflare/skills)
- **Listed:** March 2026
- **More info:** [Developer website](https://developers.cloudflare.com/), [Privacy policy](https://www.cloudflare.com/privacypolicy/)

Skills for the Cloudflare developer platform: Workers, Durable Objects, Agents SDK, MCP servers, Wrangler CLI, and web performance.

## What’s included

### Connectors

- **Cloudflare**: Connects to mcp.cloudflare.com
  - Plugin URL: `https://mcp.cloudflare.com/mcp`
  - Sign-in: Required
  - Tools: `docs`, `search`, `execute`, `whoami`, `submit_feedback`, `workers_diagram`, `d1_studio`, `d1_raw`

### Skills

- **agents-sdk**: Build, debug, or review Cloudflare Agents SDK applications using the agents package.
- **artifacts**: Build, debug, or review code that uses Cloudflare Artifacts, Git-compatible versioned storage, from Workers, the REST API, or Git clients. Use for the env.ARTIFACTS binding, creating, forking, or impo…
- **basin**: Build and troubleshoot Cloudflare Basin analytics workflows with Basin Pipelines, Basin Catalog, and Basin SQL. Use for streaming data into R2 Iceberg tables, managing catalogs, or querying those tabl…
- **cf-cli**: Cloudflare's official cf CLI (1.0, generally available) — the recommended default CLI for all new and existing Cloudflare projects. Use for finding and running Cloudflare commands from the terminal —…
- **cloudflare**: Discover and choose Cloudflare products for apps, APIs, AI agents, storage, networking, and security. Use for architecture and product selection, including when the user describes a need without namin…
- **cloudflare-app-bootstrap**: Get a Cloudflare Workers app to a working local request by connecting its bindings, secrets, and initial data, then verifying real application behavior. Use for app setup or onboarding after the proje…
- **cloudflare-email-service**: Implement or troubleshoot Cloudflare Email Sending and Email Routing integrations and their delivery configuration.
- **cloudflare-one**: Design, configure, troubleshoot, or review Cloudflare One Zero Trust and SASE deployments. Use cloudflare-one-migrations for migration planning from other vendors. Also use when an agent, script, craw…
- **cloudflare-one-migrations**: Assess and plan migrations from existing VPN, SWG, or SASE platforms to Cloudflare One, including policy mapping, parity gaps, and rollout.
- **durable-objects**: Build, debug, or review Cloudflare Durable Objects code for persistent state and coordination.
- **flagship**: Build, debug, or review code that uses Cloudflare Flagship feature flags from Workers, OpenFeature SDKs, the evaluation API, or Wrangler. Use for the Flagship binding, targeting rules, percentage roll…
- **frameworks-on-cloudflare**: Build, migrate, and deploy web-framework applications on Cloudflare Workers. Use when a framework project such as Astro, SvelteKit, React Router, TanStack Start, Nuxt, Hono, or a React or Vue SPA targ…
- **gateway-workers**: Build, debug, or review Cloudflare Workers invoked by the Forward action in Gateway HTTP policies, including the GatewayMiddleware entrypoint, Gateway types, context, and continuation.
- **k2**: Build and troubleshoot Cloudflare K2 or K2 Streams durable logs. Use for stream setup, producing from Workers or HTTP, configuring retention and inputs, and consuming through subscriptions.
- **nextjs-on-cloudflare**: Build, migrate, and deploy Next.js apps on Cloudflare Workers with vinext. Use when starting a Next.js project on Cloudflare, moving an existing app to Workers, choosing between vinext and OpenNext, o…
- **programmable-flow-protection**: Write, verify, test, debug, review, or deploy Cloudflare Programmable Flow Protection (PFP) programs, C compiled to eBPF that passes or drops UDP packets for Magic Transit. Use for \`cf_ebpf_main\`, pfp…
- **sandbox-migrate-to-next**: Migrate Cloudflare Sandbox apps from stable @cloudflare/sandbox to @cloudflare/sandbox@next (SDK 1.0 preview). Use sandbox-next for apps already on the preview.
- **sandbox-next**: Build or maintain Cloudflare Sandbox apps on @cloudflare/sandbox@next (SDK 1.0 preview). Use sandbox-migrate-to-next when porting a stable app.
- **sandbox-stable**: Build or maintain Cloudflare Sandbox apps on the stable @cloudflare/sandbox package. Use sandbox-next for preview apps and sandbox-migrate-to-next for stable-to-preview migrations.
- **turnstile-spin**: Set up, repair, or migrate to Cloudflare Turnstile bot verification in an existing frontend and backend, including server-side Siteverify.
- **web-perf**: Audit, diagnose, or optimize website loading and interaction performance, Core Web Vitals, and Lighthouse performance scores.
- **workers-best-practices**: Cloudflare Workers best practices for production applications. Use when writing, reviewing, or configuring Workers.
- **workers-development**: Run, inspect, and debug Cloudflare Workers during local development with cf dev, wrangler dev, or the Cloudflare Vite plugin, using Local Explorer to read and seed binding data and query local traces…
- **workers-profiling**: Profile or debug CPU usage and memory allocation in deployed Cloudflare Workers and Durable Objects. Then use this information to optimize your code.
- **wrangler**: Run or troubleshoot Wrangler CLI commands in existing projects that still have a wrangler.jsonc, wrangler.json, or wrangler.toml file, including local development, Previews, deployment, and resource m…
