---
title: "Using the CMS Coverage Connector in Claude"
source_url: https://academy.claude.com/tutorials/using-the-cms-coverage-connector-in-claude
description: "Set up and use the CMS Coverage integration with Claude to search Medicare Part B coverage policies, NCDs, LCDs, and billing articles instantly."
---

# Using the CMS Coverage Connector in Claude

The CMS Coverage connector gives Claude access to the CMS Medicare Coverage Database, enabling searches of National Coverage Determinations (NCDs), Local Coverage Determinations (LCDs), billing articles, and coverage policy updates for Medicare Part B services. This article explains how to set up and use the CMS Coverage integration with Claude to search Medicare Part B coverage policies instantly.

The CMS Coverage integration relies upon Claude's ability to [use remote connectors](../../help/connectors/connectors-extend-claude-capabilities.md).

This server may return data governed by third-party license agreements, including those available [here](https://api.coverage.cms.gov/v1/metadata/license-agreement/). By connecting to this server, you understand and agree to abide by any applicable agreements.

## What this integration provides

This integration connects to the CMS Coverage API v1, providing access to the Medicare Coverage Database maintained by the Centers for Medicare & Medicaid Services. This connector enables users to search and monitor Medicare Part B coverage policies that determine whether and under what circumstances Medicare will pay for medical services, procedures, durable medical equipment (DME), laboratory tests, and injectable drugs administered in medical settings across the United States. It's important to note that this connector does not include Medicare Part D prescription drug formularies or Medicare Advantage plan policies.

The connector provides tools for different coverage research needs:

- **National coverage:** Search official nationwide coverage policies (NCDs), coverage analyses (NCAs), coding analyses for labs (CALs), advisory committee meetings, and technology assessments.
- **Local coverage:** Search regional coverage policies (LCDs) from Medicare Administrative Contractors (MACs), proposed LCDs, and billing and coding articles. Each result gives the title, contractor, dates, and a link to the full document on the CMS website.

Claude can also fetch the text of an NCD, including its indications, limitations, and effective dates, and check the status of a coverage or coding analysis. Other tools list MACs, report recent national and local policy changes, and check self-administered drug exclusions.

On the provider side, the connector retrieves structured data directly from CMS's official repository through the CMS Medicare Coverage Database API. Data returned from these APIs may be governed by third-party license agreements, including those available [here](https://api.coverage.cms.gov/v1/metadata/license-agreement/).

## Who should use the CMS Coverage integration

- **Healthcare Providers & Physicians:** Verify coverage for procedures, understand medical necessity requirements, and ensure compliance with Medicare billing policies before providing services
- **Medical Coders & Billers:** Find detailed billing articles with CPT/HCPCS codes, ICD-10 diagnosis codes, modifiers, and documentation requirements for accurate claims submission
- **Healthcare Compliance Officers:** Monitor policy changes, track coverage updates, and ensure organizational adherence to Medicare coverage guidelines
- **Prior Authorization Specialists:** Research coverage criteria, medical necessity requirements, and documentation standards for authorization requests
- **Durable Medical Equipment (DME) Suppliers:** Look up LCD coverage policies for equipment like wheelchairs, oxygen systems, and CPAP devices by geographic region
- **Healthcare Policy Researchers:** Analyze coverage trends, find regional LCDs to compare, and track national coverage decision-making processes
- **Medical Affairs & Market Access Teams:** Research coverage landscapes for medical devices, procedures, and treatments to inform commercialization strategies
- **Clinical Trial Investigators:** Verify Medicare coverage status for procedures and services used in clinical research protocols

## Setting up the CMS Coverage integration

**For Organization Owners (Team and Enterprise)**

1. Navigate to [Organization settings > Connectors](https://claude.ai/admin-settings/connectors)
2. Use the Add button to browse all available connectors, then find **CMS Coverage** and add it for your team

**For Individual Claude Users**

1. Open [CMS Coverage in the connectors directory](https://claude.ai/directory/cms-coverage)
2. Connect it to Claude

Learn about [finding and connecting tools](../../help/features/browse-skills-connectors-plugins.md) in Claude.

**For Claude Code Users**

1. Command: `/plugin marketplace add anthropics/healthcare`
2. Command: `/plugin install healthcare@healthcare`
3. Restart Claude Code
4. Verify that the CMS Coverage server is connected with /mcp

## Example use cases

**Pre-Service Coverage Verification**

- Healthcare providers need to verify Medicare coverage before performing procedures or prescribing equipment to avoid claim denials and ensure patients understand their coverage.
- Sample Prompts:

> Does Medicare cover continuous glucose monitoring for type 2 diabetes patients?

> Find the LCD with the medical necessity criteria for home oxygen therapy in California

> Find the LCD with the documentation requirements for power wheelchairs in my region

> Is sacral nerve stimulation covered by Medicare for urinary incontinence?

**Billing & Coding Compliance**

- Medical coders and billers need specific HCPCS codes, ICD-10 diagnosis codes, and billing requirements to submit clean claims and avoid denials.
- Sample Prompts:

> Find the billing article that lists the covered ICD-10 codes for diabetes self-management training

> Find the LCD and billing article that list the HCPCS codes for home oxygen equipment

> Find the billing article that covers modifiers for wheelchair accessories in Texas

> Find the billing article with the documentation requirements for cardiac rehabilitation services

**Policy Monitoring & Updates**

- Compliance officers and healthcare administrators need to stay current with coverage policy changes that affect their practice or organization.
- Sample Prompts:

> What Medicare coverage policies have changed in the last 30 days?

> Show me recent LCD updates for my Medicare contractor

> Have there been any new NCDs published for cardiovascular procedures this quarter?

> Are there any proposed LCDs for laboratory testing that I should review?
