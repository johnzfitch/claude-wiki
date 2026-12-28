---
title: "Qt Development Skills"
source_url: https://claude.com/marketplace/plugins/qt-development-skills
description: "Agentic engineering skills for Qt software development, including Qt C++/QML code review, QML coding, and Qt C++/QML code documentation. These skills use AI and can make mistakes. Always double-check the output carefully."
updated: 2026-12-28
---

# Qt Development Skills

Agentic engineering skills for Qt software development, including Qt C++/QML code review, QML coding, and Qt C++/QML code documentation. These skills use AI and can make mistakes. Always double-check the output carefully.

[Add to Claude](https://claude.ai/plugins/id/323afd8c-ff88-4d58-8d2e-fee437696c3b%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install qt-development-skills@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Designs and media
- **Source:** [GitHub](https://github.com/theqtcompanyrnd/agent-skills)
- **Listed:** April 2026

Agentic engineering skills for Qt software development — Qt C++/QML code review, QML coding, and Qt C++/QML code documentation.

## What’s included

### Connectors

- **Qt Docs**: Connects to qt-docs-mcp.qt.io

### Skills

- **qt-canvas2d**: Applies Qt Canvas2D (QtCanvas2D / Qt Canvas Painter, Qt 6.12+) best practices when producing or working with Canvas2D QML source code. Use whenever Canvas2D, Canvas2DContext, path2d, boxshadow2d, boxg…
- **qt-cmake-project**: Use to generate or update Qt 6 CMake projects or edit CMakeLists.txt, add sources/resources or define targets (executable, QML module, library).
- **qt-cpp-docs**: Generates standalone Markdown reference documentation for any Qt/C++ source files — Qt Widgets classes, Qt Quick backends, Qt/C++ modules, plain C++ utilities, structs, free-function headers, and entr…
- **qt-cpp-review**: Invoke when the user asks to review, check, audit, or look over Qt6 C++ code — or suggest before committing. Runs deterministic linting (60+ rules) then deep-analysis agents (scaled to the size of the…
- **qt-figma-component-generation**: Extract component metadata from a Figma design system and generate production-ready QML controls. Use this skill whenever someone wants to turn Figma components into QML files — whether they say "gene…
- **qt-figma-token-extraction**: Extract design tokens, text styles, and variables from a Figma design system and produce a design-tokens.json plus ready-to-use QML singletons. Use this skill whenever someone wants to pull their desi…
- **qt-qml**: Applies QML best practices when producing or working with QML source code. Use whenever QML code is the primary subject: writing, fixing, refactoring, optimizing, or debugging QML files, components, o…
- **qt-qml-docs**: Generates standalone Markdown reference documentation for QML components and applications. Use this skill whenever you want to document QML files, create API reference docs for a QML component or modu…
- **qt-qml-profiler**: Use when the user is investigating QML / Qt Quick performance — both vague complaints ("the UI feels laggy", "this is slow", "frames are dropping", "the app stutters") and explicit asks to profile, fi…
- **qt-qml-review**: Invoke when the user asks to review, check, audit, or look over Qt6 QML code -- or suggest before committing. Runs deterministic linting (48+ rules) then deep-analysis agents (scaled to the size of th…
- **qt-qml-test**: Generates Qt Quick Test cases (TestCase, SignalSpy, tryCompare) for QML components. Use for "write QML tests", "qml test", "qt quick test".
- **qt-qml-test-run**: Builds and runs Qt Quick Test (qmltestrunner / CTest) for a QML project, then writes a Markdown report. Use for "run qml tests", "run qmltestrunner".
- **qt-ui-design**: Design or audit UI for Qt/QML, Qt projects, web, or embedded MPU or MCU targets. Use when creating screens, layouts, navigation, or auditing UX.
- **qt-widgets-to-quick**: Ports Qt Widgets (QtWidgets, QWidget, QMainWindow, QDialog, .ui files, QPainter paintEvent) applications to Qt Quick: UI becomes QML with Qt Quick Controls and Qt Quick Layouts, custom QPainter widget…

### Agents

- **cpp-review-agent**: Read-only deep-analysis worker for the qt-cpp-review skill. Launched by the skill with the path of references/agent-rules.md and the rule sections (A1-A6) to apply, or all six for a file shard. Do not…
- **qml-review-agent**: Read-only deep-analysis worker for the qt-qml-review skill. Launched by the skill with the path of references/agent-rules.md and the rule sections (A1-A6) to apply, or all six for a file shard. Do not…
