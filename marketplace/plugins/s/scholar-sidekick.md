---
title: "Scholar Sidekick"
source_url: https://claude.com/marketplace/plugins/scholar-sidekick
description: "Resolve any scholarly identifier (DOI, PMID, PMCID, ISBN, arXiv, ISSN, ADS, WHO IRIS) into 10,000+ CSL styles or nine export formats, single or batch, plus ret…"
updated: 2026-12-28
---

# Scholar Sidekick

Resolve any scholarly identifier (DOI, PMID, PMCID, ISBN, arXiv, ISSN, ADS, WHO IRIS) into 10,000+ CSL styles or nine export formats, single or batch, plus retraction, open-access, and citation-verification checks (Topaz et al. Lancet 2026 fabrication-pattern detection).

[Add to Claude](https://claude.ai/directory/ant.dir.gh.mlava.scholar-sidekick-mcp)

- **Developer tier:** Verified
- **Made by:** [Scholar Sidekick](https://scholar-sidekick.com/)
- **Listed:** June 2026
- **More info:** [Documentation](https://github.com/mlava/scholar-sidekick-mcp#readme), [Support](https://github.com/mlava/scholar-sidekick-mcp/issues), [Privacy policy](https://scholar-sidekick.com/legal/privacy)

Scholar Sidekick MCP resolves any scholarly identifier (DOI, PMID, PMCID, ISBN, arXiv, ISSN, NASA ADS bibcodes, WHO IRIS URLs) into structured bibliographic metadata, formats citations in 10,000+ CSL styles (Vancouver, APA, AMA, IEEE, Chicago, Harvard, MLA, Nature, BMJ, Lancet, and many more), and exports references to BibTeX, RIS, CSL JSON, EndNote (XML/Refer), RefWorks, MEDLINE, Zotero RDF, and CSV. The format/export/resolve tools accept a single identifier or a comma/newline-separated batch, so an assistant can chain resolveIdentifier → formatCitation → exportCitation in one prompt for an end-to-end 'raw IDs → exportable bibliography' workflow. Three single-citation checks complete the picture: checkRetraction surfaces retractions, corrections, and expressions of concern from Crossref / Retraction Watch; checkOpenAccess returns OA status and the best legal landing or PDF URL from Unpaywall; verifyCitation cross-checks the cited title against the resolved record at the cited identifier to detect the AI-driven fabrication pattern documented by Topaz et al. (Lancet 2026 — 1 in 277 biomedical papers in early 2026 contains at least one fabricated reference; the dominant pattern is real DOI + invented title, which simple identifier resolution cannot catch). Each formatted response carries a provenance metadata block (formatter, styleUsed, requestId, warnings) so users can see exactly which engine produced each citation.

## Tools

`resolveIdentifier`, `formatCitation`, `exportCitation`, `checkRetraction`, `checkOpenAccess`, `verifyCitation`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
