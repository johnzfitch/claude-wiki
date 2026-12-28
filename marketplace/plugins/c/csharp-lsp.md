---
title: "C# LSP"
source_url: https://claude.com/marketplace/plugins/csharp-lsp
description: "C# language server for code intelligence"
updated: 2026-12-28
---

# C# LSP

C# language server for code intelligence

[Add to Claude](https://claude.ai/plugins/id/a34d6358-9cdf-4a73-bae0-38766d87806b%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install csharp-lsp@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/csharp-lsp)
- **Listed:** December 2025

C# language server integration for Claude Code, providing rich code intelligence for C# projects. Powered by the Roslyn-based csharp-ls language server, this plugin enables intelligent code completion, real-time diagnostics, symbol navigation, hover documentation, and refactoring capabilities for .cs files.

Key features include automatic error detection and reporting, go-to-definition, find references, code formatting with .editorconfig support, and smart suggestions based on your project context. The plugin supports .NET Core, .NET Framework, and multi-project solutions.

**How to use:** After installing the plugin and the csharp-ls language server (via `dotnet tool install --global csharp-ls` or `brew install csharp-ls`), Claude Code automatically provides enhanced C# support. Simply open a C# project and start coding—you'll get intelligent completions, inline diagnostics, and quick-fix suggestions as you work. Requires .NET SDK 6.0 or later.

## What’s included

### Language servers

- **csharp-ls**: Runs on your computer
