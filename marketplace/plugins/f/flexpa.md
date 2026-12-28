---
title: "Flexpa"
source_url: https://claude.com/marketplace/plugins/flexpa
description: "All your health records, from your doctor's office to your health insurance, in one place"
updated: 2026-12-28
---

# Flexpa

All your health records, from your doctor's office to your health insurance, in one place

[Add to Claude](https://claude.ai/directory/68b61b55-7bc5-416e-882b-73341b0cb282)

- **Developer tier:** Verified
- **Categories:** Consumer health, Health & life sciences
- **Made by:** [Flexpa](https://www.flexpa.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://api.flexpa.com/mcp/consent`
- **Listed:** October 2026
- **More info:** [Documentation](https://www.flexpa.com/docs/guides/agents), [Support](https://www.flexpa.com/docs/support), [Privacy policy](https://www.flexpa.com/privacy)

Bring your health records into one place and ask questions about your care in plain language. After you authorize access, Flexpa retrieves your record directly from the source and returns it as one normalized FHIR record.

Ask about:

\- Coverage: your plans, member IDs, group numbers, and plan type.

\- Claims and costs: your medical and pharmacy claims, what you paid, and a spending summary.

\- Clinical history: your conditions, medications and prescriptions, allergies, immunizations, procedures, visits, care plans, and care team.

\- Results: your lab panels and individual observations, with reference ranges and abnormal flags.

\- Documents: your clinical notes and other documents, with full text search across your whole record.

Flexpa never writes to your record, and you can revoke access at any time. Your records come from major payers, provider organizations, and health information networks, and are normalized so the same questions work across sources.

Flexpa is a health data interoperability company. This connector is for reviewing your own records. It is not a clinical decision-making tool and does not provide medical advice.

## Tools

`fhir_read`, `find_in_record`, `get_allergies`, `get_care_team`, `get_claims`, `get_coverage`, `get_document_content`, `get_documents`, `get_financial_summary`, `get_health_summary`, `get_immunizations`, `get_labs`, `get_medications`, `get_patient`, `get_problems`, `get_procedures`, `get_visits`, `get_vitalsigns`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
