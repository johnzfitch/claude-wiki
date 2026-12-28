---
title: "Testing"
source_url: https://claude.com/marketplace/plugins/testing
description: "Connect to Kobiton mobile testing platform - manage devices, run automation suites, and view test results"
updated: 2026-12-28
---

# Testing

Connect to Kobiton mobile testing platform - manage devices, run automation suites, and view test results

[Add to Claude](https://claude.ai/plugins/id/6978446c-8216-4dd0-b3a1-b1b8e828affe%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Categories:** Engineering, Code, Logs and errors, Automation and workflows, Servers and cloud
- **Safety and access:** Can run code without asking
- **Source:** [GitHub](https://github.com/kobiton/automate)
- **Listed:** April 2026
- **More info:** [Developer website](https://kobiton.com/)

## What’s included

### Connectors

- **Kobiton**: Connects to api.kobiton.com

### Skills

- **create-test-run**: Create a Kobiton test run from a test case or suite, then offer to monitor it. When the user gives only partial details (or just a test case id), fill the rest with sensible defaults that match the cr…
- **drive-automation-session**: Drive an already-reserved Kobiton device from a natural-language intent. Opens an automation Appium session directly against the Kobiton WebDriver hub, runs an observe-decide-act loop with one action…
- **monitor-test-run**: Watch a running Kobiton test run and narrate it to the user: read the org's live-remediation flag up front, poll the run until every execution is terminal, surface the live-remediation URL the moment…
- **run-automation-suite**: Run local Appium test scripts against Kobiton devices. Guides through app upload, device selection, capability parsing, and local execution. Use when the user asks to run mobile tests, validate an APK…
- **run-interactive-session**: Perform interactive testing on Kobiton devices using natural language. Translates user intents into CLI commands - WebDriver actions (find elements, type, click, swipe), device operations (adb shell,…

### Commands

- **/doctor**: Run read-only health checks on the Kobiton automate plugin (CLI, credentials, profile).
- **/setup**: Fetch Kobiton credentials from the authenticated MCP server and write them to ~/.kobiton/.credentials.

### Hooks

- **SessionStart**: Runs when a session starts
