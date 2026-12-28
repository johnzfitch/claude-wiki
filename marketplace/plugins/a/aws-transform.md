---
title: "AWS Transform"
source_url: https://claude.com/marketplace/plugins/aws-transform
description: "Migrate, modernize, and upgrade codebases to AWS. Transforms .NET Framework to .NET 8/10, mainframe COBOL to Java, VMware VMs to EC2, SQL Server to Aurora, and upgrades Java/Python/Node.js versions and AWS SDKs. AWS Transform - continuous modernization analyzes codebases for tech debt, security issues, and upgrade opportunities, then remediates them."
updated: 2026-12-28
---

# AWS Transform

Migrate, modernize, and upgrade codebases to AWS. Transforms .NET Framework to .NET 8/10, mainframe COBOL to Java, VMware VMs to EC2, SQL Server to Aurora, and upgrades Java/Python/Node.js versions and AWS SDKs. AWS Transform - continuous modernization analyzes codebases for tech debt, security issues, and upgrade opportunities, then remediates them.

[Add to Claude](https://claude.ai/plugins/id/57d26b2e-bd61-4198-b9a2-efb53d941fb1%40anthropic-plugin-directory)

Claude Code:

```
claude plugin install aws-transform@claude-plugins-official
```

- **Developer tier:** Verified
- **Install in:** Claude Code
- **Categories:** Engineering, Code, Databases, Dependencies and packages, Servers and cloud
- **Source:** [GitHub](https://github.com/awslabs/agent-plugins/tree/HEAD/plugins/aws-transform)
- **Listed:** June 2026
- **More info:** [Developer website](https://github.com/awslabs/agent-plugins)

Migrate, modernize, and upgrade codebases to AWS with guided, multi-phase workflows. AWS Transform handles .NET Framework to .NET 8/10, mainframe COBOL to Java, VMware VMs to EC2, SQL Server to Aurora, and language/SDK version upgrades for Java, Python, and Node.js. It connects to the AWS Transform MCP server to run assessments, generate migration plans, and execute transformations — all with human-in-the-loop checkpoints at every stage.

The plugin also provides continuous modernization analysis: scan your repositories for tech debt, security vulnerabilities, and upgrade opportunities, then remediate them directly. Each transformation follows a strict assess → plan → transform → validate workflow so nothing is skipped, and state is persisted between sessions so you can resume where you left off.

**How to use:** Ask Claude to perform a migration or analysis task. Example prompts:

- `migrate .NET Framework to .NET 8` — start a guided .NET modernization
- `assess this codebase for tech debt` — run continuous modernization analysis
- `find security vulnerabilities in my repos` — scan for CVEs and security issues
- `convert SQL Server to Aurora` — plan and execute a database migration
- `modernize my mainframe COBOL` — transform COBOL to Java
- `move VMware to EC2` — migrate virtual machines to AWS
- `upgrade Java to version 21` — upgrade language and SDK versions

## What’s included

### Connectors

- **AWS Transform MCP**: Runs on your computer

### Skills

- **aws-transform**: Migrate, modernize, and upgrade codebases to AWS. Run analysis on repos for tech debt, security vulnerabilities, and modernization opportunities. Transforms .NET Framework to .NET 8/10, mainframe COBO…
