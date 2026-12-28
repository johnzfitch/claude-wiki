---
title: "Clangd LSP"
source_url: https://claude.com/marketplace/plugins/clangd-lsp
description: "C/C++ language server (clangd) for code intelligence"
updated: 2026-12-28
---

# Clangd LSP

C/C++ language server (clangd) for code intelligence

[Add to Claude](https://claude.ai/plugins/id/6c383a6e-0c2e-4e8d-909a-92a448c6bcf0%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install clangd-lsp@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code
- **Source:** [GitHub](https://github.com/anthropics/claude-plugins-official/tree/HEAD/plugins/clangd-lsp)
- **Listed:** December 2025

Integrates clangd, the official LLVM/Clang language server, into Claude Code to provide intelligent C and C++ code assistance. Get real-time error detection, code completion, and automatic formatting for your C/C++ projects. Supports all common file extensions including .c, .h, .cpp, .cc, .cxx, .hpp, and .hxx.

**Key features:** Code intelligence with IntelliSense and symbol navigation, real-time diagnostics and linting, automatic code formatting, and background indexing for improved performance on large codebases.

**How to use:** Once installed, the language server activates automatically when you open C or C++ files. Claude will have access to enhanced code understanding, allowing you to ask questions like "What's wrong with this function?" or "Find all references to this struct." The plugin requires clangd to be installed on your system — use `brew install llvm` on macOS, `apt install clangd` on Ubuntu/Debian, or `winget install LLVM.LLVM` on Windows.

## What’s included

### Language servers

- **clangd**: Runs on your computer
