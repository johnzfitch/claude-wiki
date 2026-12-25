---
title: "Using the ICD-10 Connector in Claude"
source_url: https://academy.claude.com/tutorials/using-the-icd-10-connector-in-claude
description: "Using the ICD-10 Connector in Claude"
---

# Using the ICD-10 Connector in Claude

The ICD-10 connector gives Claude access to ICD-10-CM diagnosis codes and ICD-10-PCS procedure codes, enabling healthcare organizations to search, validate, and explore medical coding hierarchies required for HIPAA-compliant billing and clinical documentation. This article explains how to set up and use the ICD-10 integration with Claude to streamline medical coding and billing compliance workflows.

The ICD-10 integration relies upon Claude's ability to [use remote connectors](../../help/connectors/connectors-extend-claude-capabilities.md).

## What this integration provides

This integration provides access to the International Classification of Diseases, 10th Revision code sets used in the United States healthcare system. ICD-10 is based on the World Health Organization (WHO) classification system, with ICD-10-CM (Clinical Modification) authorized by WHO and developed by the CDC's National Center for Health Statistics (NCHS) for diagnosis coding, and ICD-10-PCS (Procedure Coding System) developed by CMS for inpatient procedure coding. Both code sets are HIPAA-mandated standards that became effective October 1, 2015, and are updated annually. Each fiscal year's release takes effect on October 1. The connector checks codes against the current fiscal year's code set unless you give Claude a date of service, so include one when you look up or validate a code for a past encounter. Search and browsing cover only the current code set, so they won't find retired codes. The connector's history goes back to fiscal year 2020 for diagnosis codes and 2021 for procedure codes. Some codes also change partway through a year, usually on April 1, so check recent changes against the CMS files.

This connector provides tools that access ICD-10-CM and ICD-10-PCS codes.

- **search_codes** finds diagnosis or procedure codes by description or by code. Search diagnoses by disease name or medical terminology (e.g., "diabetes", "myocardial infarction", "breast cancer") and procedures by anatomical terms and root operations (e.g., "appendix", "resection", "percutaneous endoscopic" for laparoscopic procedures), because PCS uses standardized terminology rather than common procedure names. Search by exact code or prefix to explore a code family (e.g., "E11" for Type 2 diabetes codes, "0DT" for gastrointestinal resection procedures). By default, description searches return only HIPAA-valid codes and exclude category headers that cannot be billed.
- **lookup_code** retrieves complete details for a specific code when the exact code is known (e.g., "E11.65", "0DTJ4ZZ"), returning short and long descriptions plus HIPAA transaction validity status.
- **validate_code** checks whether a code exists in the database and confirms its validity for HIPAA-covered transactions, distinguishing between billable codes and category headers.
- **get_hierarchy** retrieves the full code family tree under a category prefix (e.g., "E11" returns all 117 Type 2 diabetes codes), showing parent-child relationships and complication progressions.
- **get_by_category** navigates diagnosis codes by chapter (single letter like "E" for Endocrine diseases) or 3-character category (e.g., "E11" for Type 2 Diabetes).
- **get_by_body_system** retrieves ICD-10-PCS procedure codes for specific anatomical systems using the body system character, usually the second character of the code (e.g., "0" for Central Nervous System, "D" for Gastrointestinal).

On the provider side, the connector accesses a locally stored database of the ICD-10-CM and ICD-10-PCS code sets published by CMS and CDC/NCHS. The database includes code structure (chapter and category for diagnoses, section and body system for procedures), short and long descriptions, and HIPAA transaction validity flags. ICD-10-CM codes are 3-7 alphanumeric characters documenting diagnoses; ICD-10-PCS codes are exactly 7 alphanumeric characters documenting inpatient procedures. Category header codes (like "E11" or "E11.3") serve as organizational groupings and are NOT valid for billing. Only fully specified codes are valid for HIPAA-covered transactions.

## Who should use the ICD-10 integration

- **Medical Coders & Health Information Management Professionals:** Search and validate diagnosis and procedure codes for accurate medical record documentation, ensure code specificity meets billing requirements, verify HIPAA transaction validity, and explore code hierarchies to select the most appropriate codes.
- **Revenue Cycle Management Teams & Billing Specialists:** Validate code accuracy before claim submission to reduce denials, verify codes are valid for the current fiscal year, identify codes requiring additional documentation specificity, and check that codes exist and are billable.
- **Clinical Documentation Improvement (CDI) Specialists:** Query physicians for more specific documentation when codes lack required detail, identify incomplete or non-specific codes that may result in claim denials, ensure documentation supports the most accurate and specific ICD-10 codes, and track code hierarchy relationships for comorbidity and complication coding.
- **Healthcare IT & EHR Integration Teams:** Build and maintain code validation logic in electronic health record systems, implement automated code suggestion features based on clinical documentation, create coding reference tools integrated into clinical workflows, and ensure coding databases are updated with annual ICD-10 revisions.
- **Medical Auditors & Compliance Officers:** Audit coded medical records for accuracy and specificity, identify patterns of coding errors or undercoding, verify compliance with CMS coding guidelines and HIPAA standards, and conduct retrospective reviews of diagnosis and procedure coding quality.
- **Healthcare Data Analysts & Population Health Teams:** Analyze disease prevalence and treatment patterns using standardized ICD-10 codes, track diagnosis trends across patient populations, conduct outcomes research using procedure codes, and support quality reporting and value-based care initiatives with accurate coded data.

## Setting up the ICD-10 integration

**For Organization Owners (Team and Enterprise)**

1. Navigate to [Organization settings > Connectors](https://claude.ai/admin-settings/connectors)
2. Use the Add button to browse all available connectors, then find **ICD-10 Codes** and add it for your team

**For Individual Claude Users**

1. Open [ICD-10 Codes in the connectors directory](https://claude.ai/directory/icd-10-codes)
2. Connect it to Claude

Learn about [finding and connecting tools](../../help/features/browse-skills-connectors-plugins.md) in Claude.

**For Claude Code Users**

1. Command: `/plugin marketplace add anthropics/healthcare`
2. Command: `/plugin install healthcare@healthcare`
3. Restart Claude Code
4. Verify that the ICD10 Codes server is connected with /mcp

## Example use cases

**Medical Coding & Documentation Accuracy**

- Scenario: Coders and CDI specialists ensuring accurate, specific code selection for billing and documentation
- Sample Prompts:

- “Find all ICD-10 codes for Type 2 diabetes with complications. Show me the complete hierarchy”
- “Validate code E11.65 for HIPAA billing. Is this code specific enough or is it a category header?”
- “Search for diagnosis codes related to hypertension with chronic kidney disease”
- “What ICD-10-PCS codes exist for laparoscopic appendectomy? Search procedures for 'appendix' and 'percutaneous endoscopic'”

**Billing Compliance & Claims Processing**

- Scenario: Revenue cycle teams validating codes before claim submission to prevent denials
- Sample Prompts:

- “Is E11.9 valid for HIPAA transactions? What's the full description?”
- “Search for all myocardial infarction diagnosis codes that are valid for billing”
- “Find procedure codes for coronary artery bypass graft by searching code prefix '021'”
- “Validate this procedure code 0DTJ4ZZ - is it valid for inpatient hospital billing?”

**Clinical Documentation Improvement & Audit**

- Scenario: CDI specialists and auditors reviewing documentation specificity and code appropriateness
- Sample Prompts:

- “Show me the hierarchy of breast cancer diagnosis codes to identify if we're using the most specific code”
- “Search for diabetes codes with retinopathy complications - which codes distinguish between severity levels?”
- “What ICD-10 codes exist in the category E08 for diabetes due to underlying condition?”
- “Find all gastrointestinal resection procedures by body system. Are we coding to the appropriate specificity level?”
