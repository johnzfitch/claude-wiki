---
title: "SNOMED CT Terminology"
source_url: https://claude.com/marketplace/plugins/snomed-ct-terminology
description: "Search, validate, and expand SNOMED CT concepts, directly from SNOMED International"
updated: 2026-12-28
---

# SNOMED CT Terminology

Search, validate, and expand SNOMED CT concepts, directly from SNOMED International

[Add to Claude](https://claude.ai/directory/b07954c3-84df-4843-b861-6229435ce9e3)

- **Developer tier:** Verified
- **Categories:** Health and life sciences, Reference docs
- **Made by:** [SNOMED International](https://snomed.org/)
- **Sign-in:** Not required
- **Plugin URL:** `https://snowstorm-mcp.snomedtools.org/mcp`
- **Listed:** June 2026
- **More info:** [Documentation](https://github.com/IHTSDO/snowstorm-mcp-server), [Support](mailto:techsupport@snomed.org), [Privacy policy](https://github.com/IHTSDO/snowstorm-mcp-server/blob/main/PRIVACY.md)

SNOMED CT is the world's most comprehensive clinical terminology, used in electronic health records across more than 80 countries. This connector gives Claude direct access to it through SNOMED International's terminology server.

Use it to look up concepts by code or name, validate that a code exists and is active, test subsumption between concepts, navigate the hierarchy (ancestors, children, descendants), and expand value sets using Expression Constraint Language (ECL). It works across all SNOMED CT editions available on the connected backend, including the International, US and Australian editions.

Every tool is read-only, the connector never modifies terminology data. It runs as a stateless proxy to the configured Snowstorm instance, holding no query content or personal data between requests.

Built and maintained by SNOMED International, the owners of SNOMED CT.

## Tools

`fhir_metadata`, `list_terminologies`, `server_capabilities`, `server_health`, `snomed_expand`, `snomed_get_ancestors`, `snomed_get_children`, `snomed_get_descendants`, `snomed_lookup`, `snomed_subsumes`, `snomed_validate_code`, `snowstorm_get_concept_native`, `snowstorm_list_codesystems`, `snowstorm_list_versions`, `snowstorm_search_concepts`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
