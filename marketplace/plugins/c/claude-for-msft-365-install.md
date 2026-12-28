---
title: "Claude for Microsoft 365 Install"
source_url: https://claude.com/marketplace/plugins/claude-for-msft-365-install
description: "Provision direct cloud access (Vertex AI, Bedrock, Azure AI Foundry, or LLM gateway) for the Claude Office add-in. Generates the customized add-in manifest, walks through Azure admin consent, and writes per-user config via Microsoft Graph extension attributes."
updated: 2026-12-28
---

# Claude for Microsoft 365 Install

Provision direct cloud access (Vertex AI, Bedrock, Azure AI Foundry, or LLM gateway) for the Claude Office add-in. Generates the customized add-in manifest, walks through Azure admin consent, and writes per-user config via Microsoft Graph extension attributes.

[Add to Claude](https://claude.ai/plugins/id/c8000884-367a-41ae-9322-02878c724aaf%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** IT and security, Software and SaaS, APIs, Claude settings, Servers and cloud
- **Source:** [GitHub](https://github.com/anthropics/financial-services/tree/HEAD/claude-for-msft-365-install)
- **Listed:** May 2026

## What’s included

### Commands

- **/access-policies**: Build the access_policies value — the granular, IAM-shaped way to allow or deny add-in features
- **/bootstrap**: Build the bootstrap endpoint — per-user MCP servers, skills, dynamic config
- **/consent**: Azure admin consent URLs — one-time tenant approval for Entra SSO and Outlook Graph access
- **/debug**: Diagnose deployment issues (stale config, connect failures, missing add-in)
- **/entra-app**
- **/export-data**: Export a copy of a user's add-in chat history, skills, MCP registrations, and settings before a machine is rebuilt
- **/manifest**: Generate the add-in manifest XML with your cloud config baked in
- **/setup**: Setup wizard — provision Vertex/Bedrock/Foundry/gateway, admin consent, generate manifest(s)
- **/update-user-attrs**: Set per-user config (tokens, region overrides) via Azure AD extension attributes
