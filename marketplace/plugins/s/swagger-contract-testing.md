---
title: "Swagger Contract Testing"
source_url: https://claude.com/marketplace/plugins/swagger-contract-testing
description: "Expert assistant for PactFlow and Pact contract testing — consumer-driven contracts, provider verification, can-i-deploy, BDCT, Drift CLI, and OpenAPI spec parsing. Includes specialized agents for reviewing and generating pact tests."
updated: 2026-12-28
---

# Swagger Contract Testing

Expert assistant for PactFlow and Pact contract testing — consumer-driven contracts, provider verification, can-i-deploy, BDCT, Drift CLI, and OpenAPI spec parsing. Includes specialized agents for reviewing and generating pact tests.

[Add to Claude](https://claude.ai/plugins/id/33ce5326-5b0b-45f0-81d5-a70e4674eb41%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, APIs, Code
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/pactflow/pactflow-agent-skills/tree/HEAD/plugins/swagger-contract-testing)
- **Listed:** April 2026

## What’s included

### Connectors

- **Smartbear**: Runs on your computer

### Skills

- **asyncapi-generator**: Generates an AsyncAPI 3.x YAML spec from a service codebase using ripwire when no spec exists. Invoke this skill whenever the user needs an AsyncAPI spec for an event-driven service that doesn't have…
- **asyncapi-parser**: Parses AsyncAPI 3.x specs and generates Drift test cases from them. Use whenever the user wants to generate, write, or scaffold Drift tests from an AsyncAPI spec — especially when the spec contains co…
- **drift-testing**: Verifies API implementations against OpenAPI specifications using the Drift CLI, catching spec drift and supporting Bi-Directional Contract Testing (BDCT). Use when the user mentions Drift, API contra…
- **oas-generator**: Generates an OpenAPI 3.x YAML spec from a provider codebase using ripwire when no spec exists. Invoke this skill whenever the user needs an OpenAPI spec for a service that doesn't have one published —…
- **openapi-parser**: Parses complex OpenAPI specs and generates Drift test cases from them. Use whenever the user wants to generate, write, or scaffold Drift tests from an OpenAPI spec — especially when the spec contains…
- **pact-coverage**: Runs a coverage check to find which API operations, status codes, request body required fields, and response body required fields are NOT exercised by existing Pact consumer tests. Invoke this skill w…
- **pactflow**: Expert assistant for PactFlow and Pact contract testing. Use this skill whenever the user mentions PactFlow, Pact, contract testing, consumer-driven contracts, provider verification, can-i-deploy, pac…

### Agents

- **bdct-tester**: Agentic BDCT (Bi-Directional Contract Testing) driver. Invoke this agent when the user wants to implement a full BDCT flow end-to-end: it generates high-coverage consumer Pact tests and a provider Ope…
- **pact-coverage**: Runs Pact consumer coverage. Uses any available code-intelligence / knowledge-graph tool (ripwire, codebase-memory-mcp, repowise, graphify, Aider repo-map, ...) or plain Read/Grep/Glob on the consumer…
- **pact-generator**: Specialized agent for generating new Pact consumer tests and provider state handlers from existing code, OpenAPI specs, or example request/response pairs. Invoke this agent when the user wants to writ…
- **pact-implementor**: Specialized agent for building a new Pact client library from scratch in any language. Invoke this agent when the user wants to create a Pact implementation for a language that doesn't have one yet —…
- **pact-maintainer**: Pact ecosystem maintenance agent. Invoke when the user wants to audit the health of their PactFlow workspace, fix failing verifications, clean up stale branches or old versions, update consumer tests…
- **pact-reviewer**: Specialized agent for reviewing Pact consumer tests and provider verification code. Invoke this agent when the user wants to audit existing pact tests for best practice violations, identify false posi…

### Hooks

- **PostToolUse**: Runs after a tool call
- **SessionStart**: Runs when a session starts
