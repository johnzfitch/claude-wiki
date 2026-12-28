---
title: "Sonatype Guide"
source_url: https://claude.com/marketplace/plugins/sonatype-guide
description: "Sonatype Guide MCP server for software supply chain intelligence and dependency security analysis. Scan dependencies for vulnerabilities, get version recommendations, and check component quality metrics."
updated: 2026-12-28
---

# Sonatype Guide

Sonatype Guide MCP server for software supply chain intelligence and dependency security analysis. Scan dependencies for vulnerabilities, get version recommendations, and check component quality metrics.

[Add to Claude](https://claude.ai/plugins/id/434d148d-d105-4c11-bdc8-0d966c9a08e7%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install sonatype-guide@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Dependencies and packages
- **Source:** [GitHub](https://github.com/sonatype/sonatype-guide-claude-plugin)
- **Listed:** February 2026
- **More info:** [Developer website](https://guide.sonatype.com/)

Sonatype Guide connects Claude Code to Sonatype's software supply chain intelligence platform via MCP. It lets you scan your project's dependencies for known vulnerabilities, get secure version recommendations, and evaluate open-source components based on security, licensing, and quality metrics — all without leaving your editor.

The plugin connects to Sonatype's hosted MCP server, providing access to their comprehensive component database. It authenticates using an API token from [guide.sonatype.com](https://guide.sonatype.com/settings/tokens), set via the `SONATYPE_GUIDE_TOKEN` environment variable.

**How to use:** After installing and setting your API token, try prompts like: "What vulnerabilities exist in log4j 2.14.0?", "Scan my package.json for vulnerable dependencies", "What's the most secure version of lodash?", or "Evaluate the quality and licensing of this npm package".

## What’s included

### Connectors

- **Sonatype Guide**: Connects to mcp.guide.sonatype.com

### Skills

- **sonatype-guide**: MUST use before installing, adding, or upgrading any dependency. Trigger when: running pip install, npm install, cargo add, go get, or any package manager command; adding a package to requirements.txt…
