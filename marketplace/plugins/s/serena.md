---
title: "Serena"
source_url: https://claude.com/marketplace/plugins/serena
description: "Semantic code analysis MCP server providing intelligent code understanding, refactoring suggestions, and codebase navigation through language server protocol integration."
updated: 2026-12-28
---

# Serena

Semantic code analysis MCP server providing intelligent code understanding, refactoring suggestions, and codebase navigation through language server protocol integration.

[Add to Claude](https://claude.ai/plugins/id/a49e0a99-194b-4ff1-9590-8faa92f65dea%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install serena@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/external_plugins/serena)
- **Listed:** November 2025

Serena transforms Claude into a powerful coding agent with IDE-like capabilities. This MCP server provides semantic code retrieval and editing tools that work at the symbol level, enabling intelligent navigation of large codebases without reading entire files. Supporting over 30 programming languages including Python, JavaScript, TypeScript, Java, Rust, Go, and C++, Serena leverages Language Server Protocol integration to deliver precise code understanding.

Key features include symbol-level code extraction with tools like `find_symbol` and `find_referencing_symbols`, precision editing operations such as `insert_after_symbol`, and token-efficient codebase interaction. The toolkit exploits the relational structure of code to help Claude work effectively on complex projects.

**How to use:** Once installed, Claude gains semantic code tools automatically. Ask Claude to find symbol definitions, locate references across your codebase, or make targeted edits. Example prompts: "Find all references to the UserService class", "Show me where the authenticate function is defined", "Insert a logging statement after the validateInput method".

## What’s included

### Connectors

- **Serena**: Runs on your computer
