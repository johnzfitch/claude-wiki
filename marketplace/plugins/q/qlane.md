---
title: "Qlane"
source_url: https://claude.com/marketplace/plugins/qlane
description: "AI QA that runs your app in a browser on every pull request: set up a test target, read what it found on a pull request, and plan tests for a local diff."
updated: 2026-12-28
---

# Qlane

AI QA that runs your app in a browser on every pull request: set up a test target, read what it found on a pull request, and plan tests for a local diff.

[Add to Claude](https://claude.ai/plugins/id/2d2b4f4c-7ddd-483a-8403-507540f53439%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** Qlane
- **Categories:** Engineering, Code, Logs and errors, Pull requests
- **Source:** [GitHub](https://github.com/qlaneai/agent-plugin/tree/HEAD/plugins/qlane)
- **Listed:** December 2026
- **More info:** [Developer website](https://qlane.ai/), [Documentation](https://docs.qlane.ai/), [Support](https://qlane.ai/contact), [Privacy policy](https://qlane.ai/privacy), [Terms of service](https://qlane.ai/terms)

## What’s included

### Connectors

- **Qlane**: Connects to mcp.qlane.ai
  - Plugin URL: `https://mcp.qlane.ai/mcp`
  - Sign-in: Required
  - Tools: `archive_test_case`, `create_environment`, `create_project`, `create_test_cases`, `create_test_plan`, `draft_test_cases`, `get_boot_check`, `get_environment`, `get_project`, `get_qa_baseline`, `get_test_case`, `get_test_case_drafts`, `get_test_plan`, `get_test_result`, `get_test_session`, `list_defects`, `list_environments`, `list_projects`, `list_source_repositories`, `list_test_cases`, `list_test_sessions`, `request_environment_variables`, `request_test_credentials`, `resolve_project`, `start_boot_check`, `start_qa_baseline`, `start_test_session`, `update_environment`, `update_project`, `update_test_case`

### Skills

- **bugs**: Show what Qlane found on a pull request or a recent test run — defects, failing and blocked cases, the steps to reproduce them and their evidence — then locate the likely cause in this repository and…
- **setup-env**: Set up Qlane testing for this repository — find or create its Qlane project, create or fix a test target, have the developer enter its variables and test credentials on a Qlane page, run a configurati…
- **test-local-changes**: Test uncommitted local changes before opening a pull request. Asks Qlane to plan what should be tested for the current diff, then exercises those cases against the running app — driving the browser, r…
