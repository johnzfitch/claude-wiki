---
title: "Dart and Flutter"
source_url: https://claude.com/marketplace/plugins/dart-and-flutter
description: "Official Claude plugin for Dart and Flutter that installs Flutter/Dart Skills and Dart MCP server for building natively compiled, visually stunning applications for mobile, web, desktop, and embedded devices from a single codebase"
updated: 2026-12-28
---

# Dart and Flutter

Official Claude plugin for Dart and Flutter that installs Flutter/Dart Skills and Dart MCP server for building natively compiled, visually stunning applications for mobile, web, desktop, and embedded devices from a single codebase

[Add to Claude](https://claude.ai/plugins/id/e5114e9e-9476-4aba-8cd8-3f7c8b8f22ae%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install dart-and-flutter@anthropic-plugin-directory
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Computing (as a hobby), Files and documents
- **Source:** [GitHub](https://github.com/flutter/agent-plugins)
- **Listed:** September 2026
- **More info:** [Developer website](https://github.com/flutter/agent-plugins)

## What’s included

### Connectors

- **Dart MCP Server**: Runs on your computer

### Skills

- **dart-add-unit-test**: Write and organize unit tests for functions, methods, and classes using \`package:test\`. Use when creating new logic or fixing bugs to ensure code remains correct and regression-free.
- **dart-build-cli-app**: Architectural patterns, entrypoint structure, exit codes, stream routing, and subprocess spawning for Dart command-line interface (CLI) applications. Use when building CLI tools, console utilities, sc…
- **dart-collect-coverage**: Collect coverage using the coverage packge and create an LCOV report
- **dart-fix-runtime-errors**: Uses get_runtime_errors and lsp to fetch an active stack trace, locate the failing line, apply a fix, and verify resolution via hot_reload.
- **dart-generate-test-mocks**: Define and generate mock objects for external dependencies using \`package:mockito\` and \`build_runner\`. Use when unit testing classes that depend on complex external services like APIs or databases.
- **dart-migrate-to-checks-package**: Replace the usage of \`expect\` and similar functions from \`package:matcher\` to \`package:checks\` equivalents.
- **dart-resolve-package-conflicts**: Workflow for fixing package version conflicts. Use this when \`pub get\` fails due to incompatible package versions.
- **dart-run-static-analysis**: Execute \`dart analyze\` to identify warnings and errors, and use \`dart fix --apply\` to automatically resolve mechanical lint issues. Use during development to ensure code quality and before committing…
- **dart-setup-ffi-assets**: Guides agents in compiling and packaging C/C++ source code into dynamic or static libraries (Code Assets) using Dart's Native Assets hook system (via hook/build.dart and hook/link.dart utilizing packa…
- **dart-use-doc-examples**: How to inject external code examples into Dartdoc using the {@example} directive, and how to filter those files using #hide, #region, and #endregion tags.
- **dart-use-ffigen**: Guide agents to use \`package:ffigen\` to automatically generate FFI bindings instead of writing them manually. Use this skill when a task involves writing new FFI bindings, extending C/Objective-C/Swif…
- **dart-use-path-package**: Cross-platform file and directory path manipulation, segment splitting, extension extraction, and context conversion using \`package:path\` and \`package:file\`. Use when writing, inspecting, joining, spl…
- **dart-use-pattern-matching**: Applies Dart 3 pattern matching, switch expressions, and destructuring idiomatically to validate data schemas, handle algebraic data types, and decompose control flow. Use when refactoring complex if-…
- **dart-use-primary-constructors**: Help users write syntactically and semantically correct primary constructors in Dart, and migrate/use the new constructor syntax, empty-body semicolon syntax, in-body initializer list syntax, and abbr…
- **dart-write-documentation**: Rules and formatting guidelines for writing Dart /// API documentation and doc comments. Use when documenting Dart code, writing doc comments for any Dart declaration (libraries, classes, methods, var…
- **flutter-add-integration-test**: Configures Flutter Driver for app interaction and converts MCP actions into permanent integration tests. Use when adding integration testing to a project, exploring UI components via MCP, or automatin…
- **flutter-add-widget-preview**: Adds interactive widget previews to the project using the previews.dart system. Use when creating new UI components or updating existing screens to ensure consistent design and interactive testing.
- **flutter-add-widget-test**: Implement a component-level test using \`WidgetTester\` to verify UI rendering and user interactions (tapping, scrolling, entering text). Use when validating that a specific widget displays correct data…
- **flutter-apply-architecture-best-practices**: Architects a Flutter application using the recommended layered approach (UI, Logic, Data). Use when structuring a new project or refactoring for scalability.
- **flutter-build-responsive-layout**: Use \`LayoutBuilder\`, \`MediaQuery\`, or \`Expanded/Flexible\` to create a layout that adapts to different screen sizes. Use when you need the UI to look good on both mobile and tablet/desktop form factors…
- **flutter-fix-layout-issues**: Fixes Flutter layout errors (overflows, unbounded constraints) using Dart and Flutter MCP tools. Use when addressing "RenderFlex overflowed", "Vertical viewport was given unbounded height", or similar…
- **flutter-implement-json-serialization**: Create model classes with \`fromJson\` and \`toJson\` methods using \`dart:convert\`. Use when manually mapping JSON keys to class properties for simple data structures.
- **flutter-setup-declarative-routing**: Configure \`MaterialApp.router\` using a package like \`go_router\` for advanced URL-based navigation. Use when developing web applications or mobile apps that require specific deep linking and browser hi…
- **flutter-setup-localization**: Add \`flutter_localizations\` and \`intl\` dependencies, enable "generate true" in \`pubspec.yaml\`, and create an \`l10n.yaml\` configuration file. Use when initializing localization support for a new Flutte…
- **flutter-use-http-package**: Use the \`http\` package to execute GET, POST, PUT, or DELETE requests. Use when you need to fetch from or send data to a REST API.
