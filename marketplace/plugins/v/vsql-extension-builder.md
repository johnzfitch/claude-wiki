---
title: "VillageSQL Skills"
source_url: https://claude.com/marketplace/plugins/vsql-extension-builder
description: "Skills for VillageSQL (MySQL with extensions): build extensions end-to-end (including porting PostgreSQL extensions to MySQL) and install VillageSQL Server."
updated: 2026-12-28
---

# VillageSQL Skills

Skills for VillageSQL (MySQL with extensions): build extensions end-to-end (including porting PostgreSQL extensions to MySQL) and install VillageSQL Server.

[Add to Claude](https://claude.ai/plugins/id/1148e66f-94a3-45fd-ba27-07778ebbb0e9%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install vsql-extension-builder@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Databases, Servers and cloud
- **Source:** [GitHub](https://github.com/villagesql/villagesql-skills)
- **Listed:** June 2026

Builds production-quality VillageSQL (MySQL) extensions end-to-end through a structured 7-phase, persona-driven workflow. Five specialized personas — Product Strategist, Architect, Team Lead, CTO, and End-User — each own distinct phases with strict quality gates, ensuring every extension passes feasibility analysis, incremental implementation with parallel code review, CTO quality audit, and live user acceptance testing before delivery.

The skill dynamically discovers the current VillageSQL Extension Framework (VEF) API from live SDK headers rather than hardcoded references, ensuring compatibility across SDK updates. It supports both C++ (default) and Rust extensions, and is commonly used to port PostgreSQL extensions to MySQL using a dedicated porting guide. Each phase produces tracked artifacts — architecture docs, limitation logs, acceptance criteria, and test output — so nothing is lost between steps.

**How to use:** Install the plugin and invoke the skill to start building an extension. The workflow begins automatically at Phase 0, where you describe your extension and confirm your environment. Example prompts:

`/vsql-extension-builder Build a JSON path query extension for MySQL` — starts the full 7-phase workflow from scratch.  
`/vsql-extension-builder Port the pg_trgm trigram extension from PostgreSQL to MySQL` — activates the PostgreSQL porting guide and walks through adaptation.  
Say `resume` at any point to pick up from the last completed gate after a session interruption.

The workflow handles scaffold generation from GitHub templates, CMake build configuration, automated test execution, three parallel code-review agents (Reuse, Quality, Efficiency), a CTO critic checklist audit, and final documentation generation including README, TESTING guide, known limitations with upstream issue drafts, and a structured closing summary.

## What’s included

### Connectors

- **Villagesql Docs**: Connects to villagesql.com

### Skills

- **vsql-docs**: Answer a VillageSQL question from the published documentation at villagesql.com/docs. Use when the user asks how a VillageSQL feature, extension, SQL statement, system variable, or error message works…
- **vsql-extension-builder**: Build a VillageSQL extension — custom SQL functions or custom types — in C++ or Rust, including a port of an existing PostgreSQL extension. Use when the user wants to create, scaffold, test, or port a…
- **vsql-install-server**: Get a working VillageSQL server on this machine and prove it works — choose an install path (installer, Docker, or source), start the server, connect, load a bundled extension, and call one of its fun…
