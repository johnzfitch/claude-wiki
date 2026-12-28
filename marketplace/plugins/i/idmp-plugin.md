---
title: "IDMP Plugin"
source_url: https://claude.com/marketplace/plugins/idmp-plugin
description: "TDengine IDMP plugin with packaged skills for discovery, schema inspection, and safe operational workflows."
updated: 2026-12-28
---

# IDMP Plugin

TDengine IDMP plugin with packaged skills for discovery, schema inspection, and safe operational workflows.

[Add to Claude](https://claude.ai/plugins/id/294c9b12-870b-428c-9634-180415cdc10c%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install idmp-plugin@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Operations, Manufacturing, Databases, Designs and media, Logs and errors, Servers and cloud
- **Source:** [GitHub](https://github.com/taosdata/agent-skills/tree/HEAD/plugins/idmp-plugin)
- **Listed:** July 2026

TDengine IDMP plugin with packaged skills for discovery, schema inspection, and safe operational workflows.

## What’s included

### Skills

- **idmp-ai**: IDMP AI skill. Use it to confirm AI availability and usable data, inspect chat sessions, generate recommended questions or panels, create analyses or panels from prompts, and distinguish chat recordin…
- **idmp-analysis**: IDMP analysis skill for listing, searching, reading, resuming, and preparing analysis create flows with path, trigger type, sub-template, and output-attribute checks.
- **idmp-annotation**: IDMP annotation skill. Use it to read and write element annotations while keeping element annotations separate from event annotations.
- **idmp-attribute**: IDMP attribute skill for reading definitions and values, checking history, evaluating expressions, reserving names, and safely writing test data.
- **idmp-dashboard**: IDMP dashboard skill for listing dashboards, reading details, updating layout and order, templating stable dashboards, and keeping dashboard lifecycle separate from panel lifecycle.
- **idmp-data**: IDMP data import/export skill. Use it to inspect exportable root elements, review import/export records, download artifacts, and distinguish package export, artifact download, and import flows.
- **idmp-datasource**: IDMP datasource skill. Use it to list and inspect connections, verify connectivity before deeper metadata reads, and diagnose database or table visibility issues instead of stopping at the connection…
- **idmp-element**: IDMP element skill for locating elementId, resolving business-root paths, browsing children, and preparing downstream analysis or panel work.
- **idmp-event**: IDMP event skill for listing, searching, confirming, resending, annotating, and reading event context through the real unacknowledged-event workflow.
- **idmp-notification**: IDMP notification skill. Use it to inspect global notification config, contact points, templates, delivery history, template-level rules, and test-send behavior.
- **idmp-openapi-explorer**: IDMP OpenAPI explorer skill. Use it to inspect schema paths, required inputs, and generated commands; fall back to raw API only after schema and generated commands are exhausted.
- **idmp-panel**: IDMP panel skill for listing panels, reading details, creating and validating panel queries, and separating panel lifecycle from dashboard placement.
- **idmp-shared**: Shared IDMP CLI rules for choosing element mode vs template mode, resolving business-root rootElementId, acknowledging risky writes, and verifying results.
- **idmp-template**: IDMP template skill for reading element templates, template attributes, sub-templates, trigger types, and create-safe names without mixing template mode with live element mode.
- **idmp-uom**: IDMP unit-of-measure skill. Use it to inspect UOM classes, class-scoped units, free UOM lookup, search, and conversion, while keeping \`get\` and \`get-get\` clearly separated.
- **idmp-user-access**: IDMP user-access skill. Use it to inspect users, roles, permission groups, assignable roles, and granted roles while keeping current-user reads separate from admin paginated user lists.
- **idmp-workflow-alert-create**: IDMP alert creation workflow. Prepare the event template, create the Event-trigger analysis, and treat reread plus Running as success without actively triggering alerts.
- **idmp-workflow-alert-debug**: IDMP alert debugging workflow. Walk the operator chain from event count and detail to context, acknowledgement, resend, annotations, notify rules, and delivery history.
- **idmp-workflow-analysis-create**: IDMP analysis creation workflow. Resolve mode, owner, trigger types, output attributes, creation payload, post-create verification, resume, and cleanup.
- **idmp-workflow-asset-bootstrap**: IDMP asset bootstrap workflow. Read roots, paths, templates, attribute templates, UOMs, datasources, and record visibility before any modeling or ingestion write.
- **idmp-workflow-data-import-export**: IDMP data import and export workflow. Separate package import or export from datasource CSV import, read first, write carefully, and reread records after every write.
- **idmp-workflow-datasource-diagnose**: IDMP datasource diagnosis workflow. Read the connection, probe connectivity, inspect databases and metadata, compare model mappings, and reread after every probe or write.
- **idmp-workflow-panel-build**: IDMP panel build workflow. Resolve owner, reserve names, create panel objects, verify query and SQL output, place panels into dashboards, and clean up safely.
