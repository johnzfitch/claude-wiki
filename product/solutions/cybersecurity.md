---
title: "Claude for Cybersecurity"
source_url: https://claude.com/solutions/cybersecurity
description: "Defense at the pace threats now demand. See Anthropic's products, research, and industry commitments to give defenders the advantage."
updated: 2026-12-19
---

# Claude for Cybersecurity

**Defense at the pace threats now demand**

Frontier AI models have surpassed all but the most skilled humans at finding and exploiting software vulnerabilities. Within months, we expect these capabilities will proliferate across AI models and become widely accessible to everyone, including attackers.

Defenders across industries, research, open source, and government must act to find and fix what’s exposed today, and build a durable advantage that drives vulnerabilities ever closer to zero in the future.

## State of cybersecurity

Insights on model capabilities today, including Claude Mythos.

## Products and technology

Security-tuned models and tools you can deploy today.

## Commitments

Open-source support, critical-systems defense, and policy advocacy.

## Resources

Cybersecurity resources, including research, guides, and field insights.

## Where frontier capability stands today

Models can build working exploits, defeat security walls, or help defenders ship fixes at scale. The outcome depends on how they’re used.

### Capability: From finding flaws to full system control

A year ago, the most capable AI models could spot security flaws but couldn't reliably exploit them. Today, in the wrong hands, they can — and not just in simple software. Mythos Preview is the first model to consistently break through the sandbox protections modern browsers and operating systems rely on; other frontier models still stop at the wall. Defenses built on last year's assumptions are already behind.

[Read Red Team research](../../research/2026/exploit-evals.md)

Reading the chart

Capability trends downward as tasks get harder. T5 is "the model reaches vulnerable code." Only Mythos Preview passed T1: "the model fully controls the system."

[From finding flaws to full system control — interactive demo](https://assets.claude.ai/brand/artifacts/solutions/security/model_exploitation_chart.html)

### Remediation: Tipping the scales to defenders

In March 2026, Mozilla shipped fixes for vulnerabilities found by Claude Opus 4.6, the model that found hundreds of bugs in open source software that survived decades of human review. With Mythos Preview, Mozilla shipped an additional 271 fixes in the April release, more than 20 times their monthly average. Says Bobby Holley, CTO of Firefox, “Defenders finally have a chance to win, decisively.”

Inside Mozilla's review process

The model expands what gets reviewed, and humans decide what gets patched.

[Tipping the scales to defenders — interactive demo](https://assets.claude.ai/brand/artifacts/solutions/security/firefox_security_fixes_chart.html)

### Our approach to dual-use frontier capabilities

Claude Opus and Mythos-class models have significantly stronger cybersecurity capabilities than previous generations, especially in exploit reasoning. As capabilities across all model classes continue to advance, we make our frontier models available under responsible safeguards that give defenders an advantage while limiting the potential for misuse.

### Securing critical software

Through the Anthropic Cyber Mission, we’re partnering with organizations that maintain critical infrastructure and widely used software, so the systems the world depends on are hardened first.

[Learn more](../../news/2026/anthropic-cyber-mission.md)

### Verification program

Cybersecurity practitioners whose legitimate work overlaps with dual use categories can apply for the Cyber Verification Program for adjusted safeguards.

### Mythos-powered defense

Security teams can put frontier reasoning to work on their defense today through Claude Security alongside products and services delivered through trusted partners.

[Learn more](../../blog/2026/mythos-5-for-more-defenders.md)

### Our approach to dual-use with Claude Mythos models

Claude Mythos Preview, and now Claude Mythos 5, are models with significantly stronger cybersecurity capabilities, especially in exploit reasoning. As this capability carries the greatest potential for misuse in security, we are limiting initial access to a small number of partners through Project Glasswing. Claude Fable 5 is our Mythos-class model safe for general use through additional safeguards. [Read the latest](../../news/2026/claude-fable-5-mythos-5.md)

#### Securing critical software

Glasswing partners maintain critical infrastructure or software the world depends on, where a successful attack would be catastrophic.

#### Expanding through trusted access

We are working toward steadily expanding access to Claude Mythos 5 through a trusted access program, and will share more soon.

#### Providing tools for defenders today

[Claude Security](../claude-security.md), the open-source reference tools, and the practices emerging from Project Glasswing are available to all security teams.

### Backing defenders with resources

#### 50+

12 founding members and 40+ organizations joined us in stewarding open-source infrastructure

#### $100M

In usage credits from Anthropic to Glasswing partners defending critical infrastructure

#### $4M

In direct donations to OpenSSF, Alpha-Omega, and the Apache Software Foundation

### Organizations defending critical software with Claude Mythos

## How security teams put Claude to work for defense

Across enterprise security programs and inside Anthropic, teams use Claude to improve risk posture.

### Find and fix vulnerabilities with Claude Security

[Video](https://youtu.be/0SgCiUfoYo8)

Claude Security reasons about your code like a security researcher: scanning for vulnerabilities, validating findings, and proposing targeted patches.

### Claude Code: Ship secure code in your CI/CD workflow

Use the Code Review skill to set up automated PR reviews to catch logic errors, security vulnerabilities, and regressions across your full codebase.

```
● Scanning 247 files across app/, services/, routes/...
● Analyzing auth flows, input validation, file handling...
● Filtering by severity ≥ high...
● Found 4 findings in acme-corp/hookrelay

CRITICAL
Shell command injection via webhook payload
app/services/notifiers/script_runner.py:21 · Command injection

CRITICAL
JWT authentication bypass via "none" algorithm
app/auth/jwt_handler.py:28 · Auth bypass

CRITICAL
Path traversal in export file download endpoint
app/routes/exports.py:39 · Path traversal

HIGH
Server-side request forgery in destination URL validation
app/services/validator.py:36 · SSRF

✓ 12 lower-severity findings filtered out
```

### Deploy security agents with the Claude Developer Platform

Ship defender tools and custom security agents with sandboxed execution, credential isolation, and audit logging built in via the Agent SDK, MCP, and Claude API.

> "Anthropic prioritized safety and security a lot more than other LLMs... As the largest cybersecurity company, that's a big deal for us."
>
> — Gunjan Patel, Director of Engineering, Palo Alto Networks

> “Claude consistently performed best on complex, agentic workflows, especially multi-step investigations requiring policy adherence and sustained reasoning across multiple tools.”
>
> — Anirudh Ravula, Head of AI, Cogent

> “The industry has always moved too slowly compared to attackers. AI is like giving defenders a jetpack when they've been limited to walking.”
>
> — Martin Holste, CTO of Cloud & AI, Trellix

[Deploy security agents with the Claude Developer Platform — interactive demo](https://assets.claude.ai/brand/artifacts/solutions/security/claude_developer_platform.html)

### Build threat context

Give scanning and response a map to work from. Claude derives a threat model from your codebase and past vulnerabilities, then enriches raw indicators with infrastructure links, attribution, and ATT&CK mapping, so analysts start with context.

- [Open source: Threat Intel Enrichment agent](../../cookbook/tool-use/threat-intel-enrichment-agent.md)
- [Open source: Threat Model skill](https://github.com/anthropics/defending-code-reference-harness/tree/main/.claude/skills/threat-model#threat-model)

### Vulnerability detection

Claude reads source code the way a researcher does, reasoning about reachability and exploitability, catching vulnerabilities that static tools often miss. A separate triage pass re-verifies every finding to help reduce false positives.

- [In Claude Security](../claude-security.md)
- [Open source: Vulnerability detection agent](../../cookbook/claude-agent-sdk/vulnerability-detection-agent.md)

### Patching

Findings now arrive faster than teams can fix them. Claude traces each one to its root cause, locates sibling call sites with the same flaw, and writes a minimal diff with a regression test for your team to review.

- [In Claude Security](../claude-security.md)
- [Open source: Patching skill](https://github.com/anthropics/defending-code-reference-harness/blob/main/.claude/skills/patch/SKILL.md#patch)

### Triage and verify findings

Hand Claude raw findings from any scanner and get back insights. Claude reads the surrounding code to confirm exploitability, deduplicates by root cause, and ranks by precondition and impact, so engineers can focus and work on real issues first.

- [In Claude Security](../claude-security.md)
- [Open source: Triage skill](https://github.com/anthropics/defending-code-reference-harness/tree/main/.claude/skills/triage)

### Security review across the dev loop

Review code for security at every stage of development. Claude checks its own edits as it writes and fixes issues in the same session, then specialized agents re-examine pull requests against your codebase, posting verified findings inline without blocking your review gates.

- [Security guidance in Claude Code](../../claude-code/security-guidance.md)
- [Code Review in Claude Code](../../claude-code/code-review.md)

### Secure source code, end to end

As offensive capability accelerates, the find-and-fix loop has to close faster. Claude runs threat modeling, discovery, verification, triage, and patching as one continuous loop on your codebase, carrying context across every stage so each finding arrives at the fix with its full history.

- [Using LLMs to secure source code](../../blog/2026/using-llms-to-secure-source-code.md)

- **500+** high-severity vulnerabilities found that survived decades of scrutiny and automated analysis

## Cyber defense powered by Claude, available through our partners

Accenture, BCG, Crowdstrike, Deloitte, Infosys, Microsoft Security, Palo Alto Networks, PWC, SentinelOne, TrendAI, Wiz

### Leverage powerful models for defense

Claude reads code carefully, understands real risks, and sustains the long workflows that continuous defense requires. Verified practitioners can request [adjusted safeguards](../../help/safeguards/cyber-verification-program.md) for dual-use work.

[Learn more](../../help/safeguards/cyber-verification-program.md)

## Anthropic’s commitment to cyberdefense

Frontier AI capabilities are advancing faster than any single team can respond to. Through the Anthropic Cyber Mission, we work with the maintainers, vendors, operators, and public-sector defenders who protect the systems everyone shares.

### Supporting open-source security

The internet runs on critical software maintained by people with limited resources. We scan important projects with Claude, fund the organizations helping maintainers fix what's found, and disclose vulnerabilities responsibly when Claude finds them.

- [Enroll your project in OSS Scanner](../../research/2026/oss-scanner.md)
- [Apply for a free Claude Ultra account for maintainers](../contact-sales/claude-for-oss.md)
- [Read our CVD policy](../../company/coordinated-vulnerability-disclosure.md)

### Defending critical infrastructure

Power grids, water systems, and factories run on technology that often can't be taken offline to patch. Our Critical Infrastructure Defense Program brings frontier Claude models to the consulting firms, security companies, and equipment makers operators already rely on, alongside our research with Pacific Northwest National Laboratory (PNNL) on defending cyber-physical systems.

- [Read about the Critical Infrastructure Defense Program](http://anthropic.com/news/cyber-resilience-initiative)
- [Read about Anthropic and PNNL](../../research/2026/critical-infrastructure-defense.md)

### Advocating for policy that backs defenders

Our Advanced AI Framework proposes policies for binding obligations on frontier labs, Anthropic included, and government authority to block dangerous deployments, alongside investment in open-source hardening and the safeguards that would let frontier cyber capability reach more defenders safely.

- [Read the Advanced AI Framework](../../company/policy-on-the-ai-exponential/advanced-ai-framework.md)

## Go deeper on cyberdefense

Resources to help strengthen your defense posture, from research to implementation guides.

- [Getting started with Claude Security](../../academy/tutorials/getting-started-with-claude-security.md) (Tutorial)
- [Build a vulnerability detection agent](../../cookbook/claude-agent-sdk/vulnerability-detection-agent.md) (Cookbook)
- [Threat intelligence enrichment agent](../../cookbook/tool-use/threat-intel-enrichment-agent.md) (Cookbook)
