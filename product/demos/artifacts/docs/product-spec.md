---
title: "Client Portal — product spec"
source_url: https://assets.claude.ai/brand/artifacts/product/artifacts/docs/product-spec.html
description: "Demo shown on “Artifacts”"
updated: 2026-12-28
---

# Client Portal — product spec

Sep 8, 2026 · @Priya Raman

## Overview

Fernbrook customers run their jobs in the office app, but their clients still get updates by phone and email. The Client Portal gives every client a link to see scheduled visits, approve quotes, and pay invoices.

## Decisions

- Sep 5, 2026 Client accounts use passwords with optional two-factor. **Magic-link sign-in only.** Nothing for clients to reset, and the security review signed off on link-based access for read-only views. Claude  
  RP Ravi Patel 11:02 AM  
  Security signed off on link-based access yesterday — @Claude update this decision to magic-link only and note the sign-off.  
  Claude is updating the decision…
- Sep 2, 2026 Launch scope is visits, quotes, and invoices. Job-site photos move to v1.1.
- Sep 8, 2026 Invoices are US-only at launch; card and ACH through the existing billing provider.

## Goals

- Cut “where’s my tech?” calls in half within one quarter of rollout
- Every quote approved online, with a record of who approved it and when
- Nothing for clients to install or remember — the link is the product

## Requirements

1. Client list syncs from the office app — no separate client records to maintain
2. Quote approval writes back to the job and notifies the assigned tech
3. Portal pages load in under two seconds on a phone in the field
4. Every client action lands in the job’s activity feed

Sign-in depends on the auth cutover, tracked in Auth service runbook.

## Rollout

Staged by region. Pilot with twelve Pacific Northwest accounts the week of Sep 22, then every US account at launch on Oct 6. Read-only portals go first; quote approval and payments switch on per account as billing verification clears.

## Open questions

- Do property-manager clients need multi-property views at launch? @Priya Raman decides by Sep 12, 2026
- When a job runs late, does the portal show the real ETA or a soft window? Field Ops is leaning soft window.
- Do pilot accounts keep portal access if the pilot ends? Flagging for Claude
