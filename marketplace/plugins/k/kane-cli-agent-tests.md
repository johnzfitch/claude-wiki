---
title: "Kane CLI Agent Tests"
source_url: https://claude.com/marketplace/plugins/kane-cli-agent-tests
description: "Testing skills for your coding agent. It reads your repo, proposes what to test, writes the tests you approve, and triages failures without weakening the checks. Local by default, no account needed. Real-browser runs with Kane CLI are optional and stay off until you allow them."
updated: 2026-12-28
---

# Kane CLI Agent Tests

Testing skills for your coding agent. It reads your repo, proposes what to test, writes the tests you approve, and triages failures without weakening the checks. Local by default, no account needed. Real-browser runs with Kane CLI are optional and stay off until you allow them.

[Add to Claude](https://claude.ai/plugins/id/c7c08c6f-13ce-442f-a21e-52fd98a380b5%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Made by:** TestMu AI
- **Categories:** Engineering, Code, Logs and errors, Pull requests
- **Source:** [GitHub](https://github.com/lambdatest/kane-cli-plugin)
- **Listed:** December 2026
- **More info:** [Developer website](https://github.com/LambdaTest/kane-cli-plugin), [Documentation](https://github.com/LambdaTest/kane-cli-plugin), [Support](https://www.testmuai.com/contact-us/), [Privacy policy](https://www.testmuai.com/legal/privacy/), [Terms of service](https://www.testmuai.com/legal/terms-of-service/)

## What’s included

### Skills

- **kane-failure-triage**: Use only when the user asks to fix, debug or triage a failing or flaky end-to-end, UI, browser, Playwright, Cypress or Kane CLI test, or a red build caused by one. Classifies the failure first, as a r…
- **kane-pr-evidence**: Use only when the user asks what was tested, or asks for the testing section of a pull request description, and tests were run in this session. Writes a short Tested section: the acceptance criteria,…
- **kane-write-e2e**: Use only when the user asks to add, write or generate end-to-end, UI or browser tests for approved acceptance criteria. Writes the tests in whatever the repo already uses: idiomatic Playwright, Cypres…
- **run-kane-tests**: Use only when the user asks to run, execute, verify or check end-to-end tests, agent tests or the criteria in tests/kane/. Runs tests written in the repo's own framework with the repo's own runner, lo…
- **scaffold-agent-tests**: Use only when the user asks to set up, scaffold, plan or write agent tests, end-to-end tests or Kane tests for the app in this repository, for example "set up agent tests for this app". Reads the repo…
