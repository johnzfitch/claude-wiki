---
title: "Rill"
source_url: https://claude.com/marketplace/plugins/rill
description: "Skills for developing and querying projects in the Rill business intelligence platform"
updated: 2026-12-28
---

# Rill

Skills for developing and querying projects in the Rill business intelligence platform

[Add to Claude](https://claude.ai/plugins/id/e1a5c7be-6ed1-4066-83fe-c7db08d35598%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install rill@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Data, Code, Databases, Designs and media
- **Source:** [GitHub](https://github.com/rilldata/agent-skills)
- **Listed:** May 2026

Provides skills for developing and querying projects in the **Rill** business intelligence platform. Rill is a code-first BI tool where projects are built from YAML and SQL resources organized as a declarative DAG. This plugin gives your agent deep knowledge of Rill's resource types — models, metrics views, canvas dashboards, explore dashboards, connectors, and themes — so it can build and iterate on Rill projects from scratch or modify existing ones.

The plugin includes eight specialized skills covering the full Rill development workflow: project structure and development patterns (`rill-development`), data models with incremental and partitioned loading (`rill-model`), semantic-layer metrics views with dimensions, measures, and security policies (`rill-metrics-view`), interactive explore dashboards (`rill-explore`), free-form canvas dashboards with charts, KPIs, and custom Vega-Lite visualizations (`rill-canvas`), connector configuration (`rill-connector`), project-level settings (`rill-rillyaml`), and theming (`rill-theme`). It also connects to a local Rill Developer server via MCP for live project status, SQL queries, and data profiling.

**How to use:** Skills load automatically when you work on Rill project files. You can also invoke them directly — try prompts like *"Create a metrics view for my orders table with revenue and customer count measures"*, *"Build a canvas dashboard summarizing sales by region"*, *"Add an incremental model that ingests data from S3"*, or *"Profile the columns in my events model and suggest dimensions"*. The MCP integration requires a running Rill Developer server on localhost:9009.

## What’s included

### Connectors

- **Rill Developer**: Runs on your computer

### Skills

- **rill-analysis**: Overview of how to analyze data in a Rill project
- **rill-canvas**: Detailed instructions and examples for developing canvas dashboard resources in Rill
- **rill-charts**: How to chart a metrics view with the create_chart tool, which chart type fits which question, and the pitfalls that produce misleading charts
- **rill-component**: Detailed instructions and examples for developing component (custom viz) resources in Rill
- **rill-connector**: Detailed instructions and examples for developing connector resources in Rill
- **rill-development**: Overview of how to develop a Rill project
- **rill-explore**: Detailed instructions and examples for developing explore dashboard resources in Rill
- **rill-metrics-view**: Detailed instructions and examples for developing metrics view resources in Rill
- **rill-model**: Detailed instructions and examples for developing model resources in Rill
- **rill-notification-template**: Detailed instructions and examples for developing notification templates in Rill, which set the brand, wording and sender name of report and alert emails
- **rill-rillyaml**: Detailed instructions and examples for developing the rill.yaml file
- **rill-theme**: Detailed instructions and examples for developing theme resources in Rill
