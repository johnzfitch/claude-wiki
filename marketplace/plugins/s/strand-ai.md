---
title: "Strand AI"
source_url: https://claude.com/marketplace/plugins/strand-ai
description: "Predict spatial proteomics from H&E histology slides"
updated: 2026-12-28
---

# Strand AI

Predict spatial proteomics from H&E histology slides

[Add to Claude](https://claude.ai/directory/f01388b3-2372-4a2c-85ab-6510e9380f4f)

- **Developer tier:** Verified
- **Categories:** Data & analytics, Health & life sciences
- **Made by:** [Strand AI](https://strandai.com/)
- **Sign-in:** Required
- **Plugin URL:** `https://mcp.strandai.com/mcp`
- **Listed:** August 2026
- **More info:** [Documentation](https://docs.strandai.com/mcp/claude), [Support](mailto:support@strandai.com), [Privacy policy](https://strandai.com/privacy)

Strand AI builds AI models that predict missing biological readouts from the data researchers already have. The first capability available through this connector is Lattice, which predicts spatially resolved protein-marker channels (virtual multiplex immunofluorescence) from routine H&E histology slides, so teams can recover spatial proteomics from archival tissue without extra staining or sample consumption.

In Claude, researchers can upload a de-identified whole-slide image, browse samples and available markers, estimate credits before submitting, run or cancel an inference job, request cell segmentation, and download OME-Zarr or OME-TIFF results.

OAuth binds each connection to one Strand AI user and organization. Reads, marker discovery, segmentation, and dry-run estimates are credit-free; a real submission reserves the displayed estimate. Slide and result bytes transfer directly between the client and Strand AI-managed storage. Slides must be de-identified. Research use only. Not for clinical or diagnostic procedures.

## Tools

`cancel_job`, `download_results`, `get_job`, `get_sample`, `list_markers`, `list_samples`, `segment_sample`, `submit_job`, `update_sample`, `upload_sample`

Only use plugins from developers you trust. Anthropic does not control which tools developers make available and cannot verify that they will work as intended or that they won’t change.
