---
title: "Trace API requests and agent sessions with OpenTelemetry"
source_url: https://claude.com/changelog/opentelemetry-export-beta
description: "OpenTelemetry export, in beta, sends spans for Messages API requests and Claude Managed Agents sessions to your own tools."
published: 2026-10-14
---

# Trace API requests and agent sessions with OpenTelemetry

OpenTelemetry export, in beta, sends spans for Messages API requests and Claude Managed Agents sessions to your own tools.

You can now follow Messages API requests and Claude Managed Agents sessions in your own observability platform, next to the rest of your systems. OpenTelemetry export is in beta and sends traces to any platform that accepts OTLP.

Spans come from two places. The Claude SDK emits them in Python, TypeScript, C#, Go, Java, PHP, and Ruby. For spans from the API itself, add an [OpenTelemetry destination](https://platform.claude.com/settings/telemetry-destinations) in the Claude Console.

- **Launch stage:** Beta
- **Product:** Claude Platform, Claude Managed Agents
- **Department:** Engineering
- **Account type:** API
- **Related links:** [Open telemetry settings](https://platform.claude.com/settings/telemetry-destinations), [Docs](../../api-guides/manage-claude/opentelemetry.md), [Add a destination](../../api-guides/manage-claude/opentelemetry/api.md#1-add-a-destination)
