---
title: "NightVision"
source_url: https://claude.com/marketplace/plugins/nightvision
description: "NightVision: DAST/API Discovery platform finding exploitable vulnerabilities in web applications and APIs"
updated: 2026-12-28
---

# NightVision

NightVision: DAST/API Discovery platform finding exploitable vulnerabilities in web applications and APIs

Claude Code:

```
claude plugin install nightvision@claude-plugins-official
```

- **Install in:** Claude Code
- **Made by:** [NightVision Engineering](https://www.nightvision.net)
- **Source:** [GitHub](https://github.com/nvsecurity/nightvision-skills.git)

NightVision is a white-box-assisted DAST (Dynamic Application Security Testing) and API Discovery platform that finds exploitable vulnerabilities in web applications and REST APIs. This plugin brings NightVision's security scanning capabilities directly into your development workflow, letting you configure scans, triage findings, discover APIs, and set up CI/CD integrations through natural language.

The plugin provides four core skills. **Scan Configuration** helps you set up DAST scans by creating targets, configuring authentication (Playwright, headers, or cookies), managing projects, recording HTTP traffic for complex workflows, and defining scope exclusions. **Scan Triage** interprets scan results from ZAP and Nuclei engines in SARIF or CSV format, pinpoints vulnerable code using Code Traceback annotations, constructs curl commands for validation, and suggests remediations for issues like SQL injection, XSS, SSRF, and more. **API Discovery** extracts OpenAPI specifications from source code via static analysis across Python, Java, JavaScript, C#, Go, and Ruby frameworks — no running application required — and can diff specs to detect breaking API changes. **CI/CD Integration** generates pipeline configurations for GitHub Actions, GitLab CI, Azure DevOps, Jenkins, BitBucket, and JFrog.

**How to use:** Install the NightVision CLI and authenticate with your API token, then try prompts like: `"Set up a NightVision scan for my web app at https://myapp.com"`, `"Triage the results from my latest NightVision scan"`, `"Extract an OpenAPI spec from this codebase"`, or `"Add NightVision scanning to my GitHub Actions pipeline"`. You can also invoke skills directly with `/scan-configuration`, `/scan-triage`, `/api-discovery`, or `/ci-cd-integration`.
