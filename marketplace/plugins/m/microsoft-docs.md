---
title: "Microsoft Docs"
source_url: https://claude.com/marketplace/plugins/microsoft-docs
description: "Access official Microsoft documentation, API references, and code samples for Azure, .NET, Windows, and more."
updated: 2026-12-28
---

# Microsoft Docs

Access official Microsoft documentation, API references, and code samples for Azure, .NET, Windows, and more.

[Add to Claude](https://claude.ai/plugins/id/b8f3f97d-ee53-4c87-9755-e4dd3e4e82d7%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install microsoft-docs@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Software and SaaS, APIs, Code, Reference docs
- **Source:** [GitHub](https://github.com/microsoftdocs/mcp)
- **Listed:** March 2026
- **More info:** [Developer website](https://learn.microsoft.com/)

Connects Claude directly to official Microsoft documentation on learn.microsoft.com, giving you accurate, up-to-date technical information for Azure, .NET, Windows, Microsoft 365, Power Platform, and more. The plugin provides three core tools: semantic search across Microsoft's documentation library, full-page fetching that converts docs to markdown, and a dedicated code sample search with language filtering. This helps prevent hallucinations by grounding responses in first-party Microsoft content.

The plugin includes three skills. The **microsoft-docs** skill guides documentation lookups for concepts, tutorials, configuration, and best practices. The **microsoft-code-reference** skill validates SDK code against official API references and working examples — confirming method signatures, parameter types, and deprecation status before you ship. The **microsoft-skill-creator** skill helps you build custom hybrid knowledge packages for specific Microsoft technologies, combining local reference content with dynamic documentation lookups.

**How to use:** Ask Claude to look up any Microsoft technology topic and it will automatically search official docs. Try prompts like "How does Cosmos DB partitioning work?", "Find the quickstart guide for Azure Functions in Python", "Show me code samples for the Azure Blob Storage SDK in C#", or "Verify that the method HttpClient.GetStringAsync exists in .NET 8". You can also ask Claude to fetch full documentation pages when you need complete tutorials or detailed API references.

## What’s included

### Connectors

- **Microsoft Learn**: Connects to learn.microsoft.com
  - Plugin URL: `https://learn.microsoft.com/api/mcp`
  - Sign-in: Not required
  - Tools: `microsoft_docs_search`, `microsoft_docs_fetch`, `microsoft_code_sample_search`

### Skills

- **microsoft-code-reference**: Find working code samples, verify API signatures, and fix Microsoft SDK errors using official docs. Use whenever the user is writing, debugging, or reviewing code that touches any Microsoft SDK, .NET…
- **microsoft-docs**: Understand Microsoft technologies by querying official documentation. Use whenever the user asks how something works, wants tutorials, needs configuration options, limits, quotas, or best practices fo…
- **microsoft-skill-creator**: Create agent skills for Microsoft technologies using official documentation. Use whenever the user wants to build, generate, or scaffold a skill for any Microsoft technology (Azure, .NET, M365, VS Cod…
