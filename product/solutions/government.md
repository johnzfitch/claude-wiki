---
title: "Claude for government"
source_url: https://claude.com/solutions/government
description: "Claude is trusted AI for government agencies with authorizations up to FedRAMP High. It finds and patches exploitable flaws, helps retire legacy software backlogs, and allows for same-day constituent solutions."
updated: 2026-12-17
---

# Claude for government

Serve people better with AI built for government

Claude brings advanced AI into your government organizations with the security and compliance controls your mission requires.

> “We’re about using [Anthropic] technology the California way: responsibly, transparently, and in service of people. AI should not replace the human work of government; it should help our workers move faster, solve problems more effectively, and deliver better results for Californians.”
>
> — Gavin Newsom, California Governor

> “This partnership with Anthropic is an important milestone in Rwanda’s AI journey. Our goal is to continue to design and deploy AI solutions that can be applied at a national level to strengthen education, advance health outcomes, and enhance governance with an emphasis on our context.”
>
> — Paula Ingabire, Rwanda Minister of Information and Communications Technology

> “Albertans trust their government with sensitive information, and it is our responsibility to protect it. By using AI to find and fix vulnerabilities across our systems, we accomplished in hours what would have taken years. This is what responsible government looks like in the AI era, and the best is still ahead of us.”
>
> — Nate Glubish, Alberta Minister of Technology and Innovation

## Trusted by governments and institutions worldwide

Local governments, national agencies, and international institutions rely on Claude.

### Add capacity for your mission

Government teams have more work than headcount allows. Claude handles document review, research, drafting, case processing, and coding with reasoning your teams can review before they decide. That frees staff for the people and policies they serve.

### Retire technical debt and legacy O&M

Most government IT spending goes toward keeping old systems running. Claude reads legacy codebases, documents them, and rewrites them in modern languages, so stalled modernization moves again and budgets shift from maintenance to new outcomes.

### Safe to deploy and fast to approve

Claude for Government is delivered through a FedRAMP High authorized environment, so agencies build on an assessed package, not from zero. Claude is also available through Amazon Bedrock and Google Cloud Vertex AI. Capabilities reach the mission in weeks, not years.

[Visit trust center](https://trust.anthropic.com/)

**Claude for Government Desktop, now generally available**

Claude and Claude Code are live, built on the same application our commercial customers use and delivered through a FedRAMP High authorized environment.

[Learn more](../../blog/2026/claude-for-government-ga.md)

## Change what’s possible for your mission

### International governments: Turn department data into national programs

Join datasets across departments, see where health and education outcomes overlap, and draft briefs with interventions the departments can run together.

> **Prompt:** Using the attached district health reports and school enrollment data, identify the ten districts where cervical cancer screening rates and secondary school attendance for girls are both below the national median. Draft a brief for the Minister with the overlap, likely causes, and three joint interventions the two ministries could run together.
>
> **Attachments:** District_Health_Facilities_Q2_2026 (XLSX, 4.2 MB), School_Enrollment_2026 (CSV, 23.6 MB)

[Turn department data into national programs — interactive demo](https://assets.claude.ai/brand/artifacts/solutions/government/govt-internationalgovt.html)

### Federal civilian agencies: Modernize legacy technology

Update the COBOL backlog years ahead of plan. Claude Code reads legacy systems, documents unrecorded logic, writes tests, and moves modules to modern languages. Your engineers set the architecture and sign off on every merge. Best for agencies running decades-old benefit, tax, and case systems.

> **Prompt:** Analyze the attached COBOL claims-adjudication module. Document business rules, generate a test suite that captures current behavior, then migrate to Java with the same outputs. Flag any rule that looks like dead code or a policy exception. Compare against our existing rules doc.
>
> **Attachments:** CLMADJ-legacy (ZIP, 2.4 MB), Business_Rules (MD, 13,203 lines)

```
› Indexing CLMADJ-legacy… 18 programs · 47,200 lines · 9 copybooks · VSAM + DB2 
› Tracing the adjudication path · intake → eligibility → pricing → payment 
› Documented 214 business rules · 63 appear nowhere in Business_Rules.docx 
› Dead code · 9 rules unreachable since the 2006 eligibility rewrite 
› Policy exception · 4 hardcoded provider-ID overrides with no policy citation 
› Generated 340 characterization tests · 12 months of de-identified claims in the repo 
✓ Migrated adjudication logic to Java 21 · DB2 access behind an adapter 
✓ All 340 tests match recorded legacy payments to the cent 
✓ Wrote BUSINESS_RULES.md + FLAGGED_RULES.md · every rule cited to its COBOL paragraph 
✓ Saved to CLMADJ-java.zip · awaiting engineer review 
✓ Done in 3h 12m. 13 flagged rules need policy-team sign-off before cutover.
```

### National security: Fix vulnerabilities in mission systems

Find exploitable flaws before an attacker does. Claude scans mission codebases, ranks findings by how risky they are, and proposes fixes. Your security team approves every patch. Built for government cybersecurity teams.

> **Prompt:** Scan the attached repository for security vulnerabilities. Rank by severity and reachability, map each to CWE, propose a patch for anything critical, produce a remediation plan sized for a two-week sprint, and map each finding to our ATO controls.
>
> **Attachments:** mission-planning-svc (ZIP, 3.4 MB), ATO_Controls (XLSX, 720 KB)

```
› Indexing mission-planning-svc… 412 files · Go + Python · 38 dependencies 
› Tracing untrusted input from 14 API entry points to data stores and file parsers 
› Ranked 14 findings by severity × reachability · 2 critical · 3 high · 6 medium · 3 low 
› Critical CWE-89 SQL injection in waypoint search · reachable from public search endpoint 
› Critical CWE-502 unsafe deserialization in mission file import · reachable via unauthenticated upload 
› Cross-referencing ATO_Controls.xlsx… findings affect 5 controls (SI-10, SI-2, AC-6, CM-7, SA-11) 
✓ Patches drafted for both criticals: parameterized queries · safe loader (added 6 tests · full suite passes) 
✓ Saved to critical-fixes.patch · awaiting security team approval 
✓ Wrote REMEDIATION_PLAN.md · week 1: criticals + 3 highs · week 2: 6 mediums + control evidence · 3 lows to backlog 
✓ Done in 6m 12s.
```

### State and local: Serve residents faster

Clear the backlog and answer residents the same day. A plain-language assistant handles questions on food assistance, health coverage, and housing support around the clock, and hands eligibility decisions and incomplete cases to a caseworker.

> **Prompt:** Let's prep materials for my meetings. This needs Comms team review for public release as an update on the backlog and what we're doing about it. Their comms guidance doc is in my Google Drive. Keep placeholders for date, contact info, and corrective actions. For now, focus on the findings and why we're prioritizing this.
>
> **Connectors:** [Google Drive](https://claude.com/marketplace/plugins/google-drive)

[Serve residents faster — interactive demo](https://assets.claude.ai/brand/artifacts/solutions/government/govt-state-local.html)

### GovTech: Build the next generation of government software

Ship agentic features into the products your organizations already use. Build on Claude to check applications against local code, draft decisions, and log every step for audit with a person reviewing before anything goes to the applicant.

> **Prompt:** Build an agent for our permitting product that takes a submitted application, checks it against the municipality’s zoning code and fee schedule, drafts the deficiency letter or approval, and writes a structured audit record for every decision. Expose it as an API our front end can call, with a human review step before anything is sent to the applicant.
>
> **Attachments:** Zoning_Code_Ch14 (PDF, 6.8 MB), Fee_Schedule_2026 (XLSX, 148 Kb)

```
› Reading Zoning_Code_Ch14.pdf… 112 pages · 14 districts 
› Reading Fee_Schedule_2026.xlsx · 38 fee lines 
› Mapping Permit_Schema.json · 41 fields → zoning checks 
› Built zoning_check · 27 rules, each cited to Ch. 14 
› Built fee_calc · deterministic, straight from the schedule 
› Drafts deficiency letter or approval · cites code + cure 
✓ Audit record per decision · inputs, rules, citations, fees 
✓ API · POST /applications/{id}/review · POST /decisions/{id}/approve 
✓ Human gate · drafts hold at pending_review until approved 
✓ Ran 48 past applications · matched staff decisions on 45 · 3 flagged 
✓ Done in 11m 52s. Wrote permit_agent/ · awaiting engineering review.
```

## Flexible deployment for any environment

### Claude for Government

For federal, state, and local agencies, delivered in a FedRAMP High–authorized environment

### API

Available on AWS GovCloud and Google Cloud with authorizations up to FedRAMP High

### Claude Code and Claude Desktop

Available through your cloud. FedRAMP High follows your region

### Claude Enterprise

Not FedRAMP authorized today. For government uses that don’t require it

### Security details

#### Authorization

Claude for Government runs in a dedicated, pre-authorized environment built for government use. Claude Enterprise is independently assessed against federal security controls but isn't FedRAMP authorized today. Claude runs on your cloud provider's authorized service, and your agency's ATO covers the deployment.

#### Data classification

Claude for Government is built for controlled unclassified information and high-impact systems, and your account team covers export-controlled requirements during contracting. Claude Enterprise is independently assessed against the federal standard for safeguarding controlled unclassified information (NIST 800-171), but isn't designed for export-controlled data. Through your own cloud, the data Claude can handle depends on your provider’s authorization for Claude models.

#### Where your data stays

Claude for Government keeps conversation history on each user's device, and admins can export usage and audit records at any time. With Claude Enterprise, you set how long your data is stored, and we don't use it for training. Through your own cloud, requests stay with your cloud provider. Claude Code and Claude Desktop can be configured to keep data on the end user's machine.

#### Admin controls

Claude for Government comes with the most extensive controls, with defaults set for government use: an admin console, sign-in through your identity provider, automatic user provisioning, and a compliance export. Claude Enterprise offers the same core controls with commercial defaults. Through your own cloud, you manage access, logging, and configuration with your existing tools, and your prompts go straight to your cloud provider.

## Government resources

- [Australian government and Anthropic work on AI safety and research](../../news/2026/australia-mou.md) (News)
- [Government of Rwanda and Anthropic unite for AI in health and education](../../news/2026/anthropic-rwanda-mou.md) (News)
- [Learn more about Anthropic’s security and compliance](https://trust.anthropic.com/) (Trust center)
- [Deploy Claude in the public sector with the controls and compliance you need](../../claude-apps/government/overview.md) (Help center)

## FAQ

### Products and features

#### What is Claude for Government?

Claude for Government is Anthropic’s FedRAMP-High authorized product. It runs in the Claude Desktop app (Chat and Claude Code), connected to a dedicated government environment inside Palantir’s FedRAMP High boundary. It is available to U.S. federal, state, and local government agencies and to organizations that support government work, such as government contractors.

See [Claude for Government administrator guide.](../../claude-apps/government/overview.md)

#### How can my organization access and start using Claude for Government?

Government organizations can start using Claude for Government by submitting a request via the [Contact Sales](../contact-sales.md) form (choose “Government & Public Sector” as your industry). Claude for Government is available to US federal, state, and local government agencies and qualifying public sector organizations.

To learn more or get started, see the [Claude for Government administrator guide](../../claude-apps/government/overview.md) or contact our Sales team.

#### What is the difference between Claude Enterprise and Claude for Government?

Claude Enterprise has robust enterprise-level security features that meet many standards of highly regulated industry and is appropriate for government uses that don’t require FedRAMP authorization.

Claude for Government is our FedRAMP-High offering. It includes admin-managed connectors (including Microsoft 365), web search, and skills, but it is not at full feature parity with Claude Enterprise. For example, there is no web based experience or mobile access.

#### Does Claude for Government include Claude Code and Claude Cowork?

Claude Code is now included in the Claude for Government Desktop app, and its sign-in and inference run through the FedRAMP High boundary.

Claude Cowork is now just Claude, so you don’t have to choose where to get work done. The update is available in Claude for Government. We hope you enjoy the simpler experience.

Read more about [Claude Code](../../blog/2026/claude-code-and-cowork-for-government.md) and [how Claude Cowork changed](../../blog/2026/cowork-is-now-claude.md).

#### Can I use Claude API in government environments?

The Claude API can be used via Amazon Bedrock (in AWS GovCloud - FedRAMP High) and Google Vertex with Assured Workloads (FedRAMP-High). The Claude API from Anthropic (including Claude Platform on AWS) is not FedRAMP authorized today, so use Bedrock or Vertex when you need a FedRAMP environment.

For more information, see [Claude on Vertex AI](../../api-guides/build-with-claude/google-cloud/google-managed.md).

#### What models are available in Claude for Government?

Our Claude for Government application typically receives new Claude models shortly after their commercial release. Administrators choose which models each user can access. See [Model availability in Claude for Government](../../claude-apps/government/desktop/models.md) for the current list.

For Claude in Amazon Bedrock in AWS GovCloud, AWS authorizes each model separately. See [AWS services in scope for FedRAMP](https://aws.amazon.com/compliance/services-in-scope/FedRAMP/) for the current list.

#### What admin and security controls are available, and where can we find security documentation?

Claude Enterprise includes SSO, domain capture, SCIM provisioning, role-based permissions, audit logs, custom data retention, the Compliance API, and an option for US-only inference. The Team plan includes SSO and domain capture but not SCIM or audit logs. Claude for Government has its own admin portal with SSO, SCIM, seat tiers, spend caps, and an audit log. Security documentation, including SOC 2 Type II reports and ISO 27001 and ISO 42001 certificates, is available on the Trust Portal. Accessibility Conformance Reports (VPATs) for the Claude web and mobile apps are available on request.

#### Does the Department of War’s supply chain risk designation affect our use of Claude?

In March 2026, the Department of War (DoW, also referred to as the Department of Defense) designated Anthropic a supply chain risk. That designation, as currently in effect following the court’s orders, applies to the use of Claude as a direct part of DoW contracts and subcontracts. It does not apply to other federal agencies, to state or local governments, or to commercial use. For DoW contractors, it does not limit their use of Claude outside their covered DoW work.

Anthropic is challenging the designation in court. On August 27, 2026, a federal court in the Northern District of California ruled that one supply chain risk designation was unlawful. On September 25, 2026, the D.C. Circuit, in a 2-1 decision, upheld a separate designation and denied our petition for review; we are evaluating next steps. Claude remains available to commercial and non-DoW customers, including through our cloud partners.

Learn more: [Where things stand with the Department of War.](../../news/2026/where-stand-department-war.md)

### FedRAMP and compliance

#### What types of data can be used in Claude?

FIPS 199 High Impact data and most CUI (Controlled Unclassified Information) can be processed in Claude for Government, which is FedRAMP High authorized.

For ITAR-controlled data, use Claude through Amazon Bedrock in AWS GovCloud (US).

For most other government agencies like State and Local handling PHI or PII, Anthropic offers a HIPAA-ready configuration for Enterprise and API customers, including the ability to sign a Business Associate Agreement (BAA).

You can learn more here:

- BAA details: [Business Associate Agreements (BAA) for Commercial Customers](../../help/privacy-center/business-associate-agreements-baa.md)
- HIPAA-ready plans: [HIPAA-ready Enterprise plans](../../help/team-security/hipaa-ready-enterprise-plans.md)
- Certifications overview (HIPAA, SOC 2, ISO 27001, ISO 42001): [What Certifications has Anthropic obtained?](../../help/privacy-center/certifications.md)

#### What is Claude’s FedRAMP authorization level?

Claude for Government and Claude via Amazon Bedrock in AWS GovCloud and Google Vertex with Assured Workloads are all FedRAMP-High. Bedrock in the AWS US East/West regions supports FedRAMP Moderate. Claude Enterprise and the Claude API from Anthropic are not FedRAMP authorized today. However, we are pursuing FedRAMP Moderate authorization for Claude Enterprise through the FedRAMP 20x program, and we’re listed as “in process” on the [FedRAMP Marketplace](https://www.fedramp.gov/marketplace/products/FR2633053633/). We don’t have a confirmed timeline to share yet.

#### Are Claude’s models themselves FedRAMP authorized?

FedRAMP and DoD Impact Levels are certifications for cloud services (IaaS, PaaS, SaaS). AI models are software components, not cloud services. Claude models deploy within authorized environments, and customers maintain their compliance posture through the hosting platform.

Learn more here: [Are Claude’s models FedRAMP authorized?](https://trust.anthropic.com/faq?s=rdmttek91vydppjk1y2xib)

#### How can I get access to your FedRAMP authorization information and other associated documentation?

Please submit a request for the documentation package directly to FedRAMP using this [FedRAMP Package Access Request Form](https://www.fedramp.gov/resources/documents/Agency_Package_Request_Form.pdf).

Claude for Government’s FedRAMP High authorization is listed on the FedRAMP Marketplace under Palantir Federal Cloud Service – Supporting Services, because Claude for Government runs on Palantir’s FedStart platform.

See [How do I find Claude for Government in the FedRAMP Marketplace?](https://trust.anthropic.com/faq?s=t9b2k7v60659sh49bra0h) and [Why is Claude for Government listed under Palantir?](https://trust.anthropic.com/faq?s=xyg4eshqru059hvdnnxfq)

#### Can I use Claude for CUI (Controlled Unclassified Information)?

Most CUI can be processed in a FedRAMP High environment via Claude for Government, Bedrock, or Vertex. For Claude Enterprise, a third-party NIST SP 800-171r3 attestation is available under NDA. It’s not a government authorization or a CMMC certification, so customers determine suitability: [[Anthropic] 2026 NIST 800-171r3 Attestation Letter](https://trust.anthropic.com/resources?s=zfucqt7j6yandbrsvlk2&name=[anthropic]-2026-nist-800-171-r-3-attestation-letter)

#### If a customer purchases Claude Enterprise via AWS Marketplace, is that FedRAMP?

No. Claude Enterprise and Claude Platform on AWS (the Claude API with AWS billing) are available on AWS Marketplace. Neither is FedRAMP authorized, and buying through AWS Marketplace doesn’t change a product’s authorization. Customers requiring FedRAMP compliance must use Claude for Government or access Claude models through FedRAMP-authorized CSPs (Bedrock GovCloud or Vertex Assured Workloads).

#### Can we use Claude with CJIS, IRS 1075, or other regulated state data?

Claude Enterprise is not FedRAMP authorized, so agencies with criminal justice information (CJIS), federal tax information (IRS Publication 1075), or similarly restricted data typically use Claude for Government, or Claude through Amazon Bedrock in AWS GovCloud or Google Cloud Vertex AI with Assured Workloads, inside an environment their security team has approved.

### Cloud service and pricing

#### How do I deploy Claude in Amazon Bedrock on AWS GovCloud/GCP Vertex in Assured Workloads?

Work with your Anthropic and AWS/GCP account teams. Claude is available as a managed service through Bedrock/Vertex. These links can help get you started:

- [Access Amazon Bedrock foundation models in AWS GovCloud (US)](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html#model-access-govcloud)
- [Claude on Vertex AI](../../api-guides/build-with-claude/google-cloud/google-managed.md)

#### What is the pricing and commitment information for Claude on Vertex/Bedrock?

Contact your AWS or Google Cloud account team for pricing and commitment requirements. Usage is typically pay-per-token through standard Bedrock or Vertex AI pricing, billed by your cloud provider.

AWS Bedrock: [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/)

Google Cloud Vertex AI: [Cost of building and deploying AI models in Vertex AI](https://cloud.google.com/vertex-ai/generative-ai/pricing)

#### Can we purchase directly from Anthropic or only through Carahsoft?

You can purchase either directly through Anthropic or through Carahsoft. Both options are available to government entities. Anthropic can sell directly, and/or resell/distribute via Carahsoft. Through Carahsoft, Claude is available on the GSA Multiple Award Schedule and cooperative contracts such as NASPO ValuePoint and OMNIA Partners (see [Carahsoft’s current contracts](https://www.carahsoft.com/anthropic/contracts)). Commercial entities are not able to procure via Carahsoft.

#### How much does Claude cost?

Claude for Government is sold as prepaid usage in fixed increments, with no per-seat fee and a hard not-to-exceed cap. There is no seat minimum. Contact sales for pricing.

Claude Enterprise is $20/seat/month (billed annually), plus usage billed separately at standard API rates. There is a 20 seat minimum. See [How am I billed for my Enterprise plan?](../../help/plans-team/how-am-i-billed-for-my-enterprise-plan.md)

Other pricing plans are available here: [Team and Enterprise plan pricing](../pricing.md#team--enterprise).

#### Is there a California statewide contract for Claude, and how do we order from it?

California state entities and local governments, including cities and counties, can buy Claude through the California Department of Technology’s (CDT) Statewide IT Shared Services (SITeS) program, under agreement STP-GENAI-26-ANTHROPIC with the applicable discounts. CDT administers the contract and owns eligibility determinations.

To place an order:

1. Work with Anthropic’s public sector team to right-size your order and answer any product questions. Submit a [Contact Sales](../contact-sales.md) form to begin this process.
2. Complete Std. Form 20A (Statewide Telecommunications/IT Order Request), listing only the SKUs you need from Exhibit B of the [contract](https://caleprocure.ca.gov/PSRelay/ZZ_PO.ZZ_CTR_SUP_CMP.GBL?Page=ZZ_CTR_SUP_PG&Action=U&SETID=STATE&CNTRCT_ID=STP-GENAI-26-ANTHROPICPBC) (pages 25–26). The electronic form is at [cadtprod.service-now.com/ostp](https://cadtprod.service-now.com/ostp).
3. Submit Form 20A to CDT. State entities submit through the [OSTP Intake portal](https://cadtprod.service-now.com/stp). Local agencies email the completed form to [CDTStatewides@state.ca.gov](mailto:CDTStatewides@state.ca.gov).

Learn more: [California expands AI access across state government through Anthropic partnership](https://www.cdt.ca.gov/newsroom/2026/07/california-expands-ai-access-across-state-government-through-anthropic-partnership/)

## Bring Claude to your government

Trusted AI that supports your mission. Talk to our public sector team about the right deployment for your government.
