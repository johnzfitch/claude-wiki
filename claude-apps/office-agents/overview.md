---
title: "Claude for M365 overview"
source_url: https://claude.com/docs/office-agents/overview
description: "Claude for Excel, PowerPoint, Word, and Outlook."
updated: 2026-12-10
---

# Claude for M365 overview

Claude for M365 is a set of Claude-powered add-ins that work inside your Microsoft
365 apps. Chat with Claude about the file or email you have open, ask it
to read or edit content, and move work between Excel, PowerPoint, Word,
and Outlook without leaving the app.

For Google Docs, Google Sheets, and Google Slides, see
[Use Claude in Google Docs, Sheets, and Slides](../../help/features/claude-google-docs-sheets-slides.md).

## What's available today

The pages below cover each surface and the features that span them.

* [Claude for Excel](excel.md): read and write cells,
  formulas, formatting, pivot tables, and charts.
* [Claude for PowerPoint](powerpoint.md): read, edit,
  and generate slides using your existing templates.
* [Claude for Word](word.md): draft, redline, and
  review documents with tracked changes and comment-driven editing.
* [Claude for Outlook](outlook.md): triage your inbox,
  draft replies in your voice, summarize threads, and find meeting times.
  Admins must complete a one-time
  [Microsoft Graph consent](outlook.md#grant-microsoft-graph-consent)
  before deployment.
* [Work across M365 apps](work-across-apps.md):
  Claude for Excel, PowerPoint, Word, and Outlook share conversation
  state, so actions in one app are informed by what happened in the
  others.
* [Connectors and Skills](connectors-and-skills.md):
  extend Claude with external context and reusable task recipes.
* [Dictation](dictation.md): speak prompts instead
  of typing them.

## Deployment

These pages cover enterprise admin setup and observability.

* [Use Claude for M365 with third-party platforms](third-party-platforms.md):
  connect through Amazon Bedrock, Google Cloud Vertex AI, Microsoft Foundry,
  or an LLM gateway.
* [Security, admin auditability, and analytics](enterprise-readiness.md):
  security architecture diagrams, OpenTelemetry audit, usage analytics,
  and spend tracking.
* [Configure a custom OpenTelemetry collector](opentelemetry.md):
  route the audit trail to a collector you operate, with the
  configuration keys and span reference.
* [Data storage and retention](data-storage.md):
  what the add-ins store on each device, what leaves the device, and how
  long it is kept.
