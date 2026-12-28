---
title: "Bio Research"
source_url: https://claude.com/marketplace/plugins/bio-research
description: "Connect to preclinical research tools and databases (literature search, genomics analysis, target prioritization) to accelerate early-stage life sciences R&D"
updated: 2026-12-28
---

# Bio Research

Connect to preclinical research tools and databases (literature search, genomics analysis, target prioritization) to accelerate early-stage life sciences R&D

[Add to Claude](https://claude.ai/plugins/id/4f39e9c7-9bb2-480e-982a-eb42697a160c%40anthropic-plugin-directory)

- **Developer tier:** Verified
- **Install in:** [Claude](https://claude.ai/desktop/customize/plugins/new?marketplace=anthropics/knowledge-work-plugins&plugin=bio-research)
- **Categories:** Data, Health and life sciences, AI models and agents, Databases, Files and documents, Papers and articles, Automation and workflows, Science
- **Source:** [GitHub](https://github.com/anthropics/knowledge-work-plugins/tree/HEAD/bio-research)
- **Listed:** January 2026

Bio Research consolidates 10 MCP server integrations and 6 analysis skills into a single package for life science researchers. Search biomedical literature via PubMed and preprint servers, access journal articles, explore drug target databases, and browse clinical trial registries — all from one plugin.

The plugin includes deep analysis workflows: run automated quality control on single-cell RNA-seq data, use scvi-tools for batch correction and cell type annotation, or launch nf-core bioinformatics pipelines for RNA-seq, variant calling, and ATAC-seq on local or public GEO/SRA data.

For translational work, generate FDA/NIH-compliant clinical trial protocols, convert lab instrument output files to Allotrope Simple Model format (supporting 40+ instrument types), and apply a systematic research problem selection framework.

Common workflows include literature review, single-cell analysis, sequencing pipelines, drug discovery research, and clinical trial design. Use commands like `/start` to see available tools and get oriented.

## What’s included

### Connectors

- **Benchling**: Sends data to another service
  - Sign-in: Required
  - Tools: `benchling_agent`, `benchling_task_status`, `benchling_agent_edit_entry`
- **BioRender**: Connects to mcp.services.biorender.com
  - Plugin URL: `https://mcp.services.biorender.com/mcp`
  - Sign-in: Required
  - Tools: `search-biorender`, `render-figure`, `custom-figure-get-preview-job`, `custom-figure-create-session`, `custom-figure-get-session`, `custom-figure-confirm-preview`
- **bioRxiv**: Connects to hcls.mcp.claude.com
  - Plugin URL: `https://hcls.mcp.claude.com/biorxiv/mcp`
  - Sign-in: Not required
  - Tools: `search_biorxiv_publications`, `search_by_funder`, `get_categories`, `get_preprint`, `search_published_articles`, `search_publisher_articles`, `search_preprints`, `get_content_statistics`
- **C Trials**: Connects to hcls.mcp.claude.com
- **ChEMBL**: Connects to hcls.mcp.claude.com
  - Plugin URL: `https://hcls.mcp.claude.com/chembl/mcp`
  - Sign-in: Not required
  - Tools: `get_admet`, `get_bioactivity`, `compound_search`, `drug_search`, `get_mechanism`, `target_search`
- **Consensus**: Connects to mcp.consensus.app
  - Plugin URL: `https://mcp.consensus.app/mcp`
  - Sign-in: Required
  - Tools: `search`, `create_thread`, `add_to_thread`, `get_thread`, `find_threads`, `get_full_text`, `get_references`, `get_citations`, `list_collections`, `list_papers_in_collection`, `create_collection`, `update_collection`, `add_papers_to_collection`, `remove_papers_from_collection`, `delete_collection`, `list_extraction_presets`, `create_extraction`, `list_extractions`, `get_extraction`, `add_extraction_papers`, `add_extraction_columns`, `rerun_extraction`, `delete_extraction`, `get_usage`, `feedback`
- **Ot**: Connects to mcp.platform.opentargets.org
- **Owkin**: Connects to mcp.k.owkin.com
  - Plugin URL: `https://mcp.k.owkin.com/mcp`
  - Sign-in: Required
  - Tools: `list_cell_types`, `list_cohorts`, `features_description`, `filter_slides`, `get_histomics`, `display_slide_thumbnail`, `survival_analysis`, `histoplus_help`
- **PubMed**: Connects to pubmed.mcp.claude.com
  - Plugin URL: `https://pubmed.mcp.claude.com/mcp`
  - Sign-in: Not required
  - Tools: `search_articles`, `get_article_metadata`, `find_related_articles`, `lookup_article_by_citation`, `convert_article_ids`, `get_full_text_article`, `get_copyright_status`
- **Synapse**: Connects to mcp.synapse.org
  - Plugin URL: `https://mcp.synapse.org/mcp`
  - Sign-in: Required
  - Tools: `get_entity`, `get_entity_annotations`, `get_entity_provenance`, `get_entity_children`, `search_synapse`
- **Wiley**: Connects to connector.scholargateway.ai
  - Plugin URL: `https://connector.scholargateway.ai/v2/mcp`
  - Sign-in: Required
  - Tools: `search_wiley_fulltext`, `getUsageLimit`

### Skills

- **instrument-data-to-allotrope**: Convert laboratory instrument output files (PDF, CSV, Excel, TXT) to Allotrope Simple Model (ASM) JSON format or flattened 2D CSV. Use this skill when scientists need to standardize instrument data fo…
- **nextflow-development**: Run nf-core bioinformatics pipelines (rnaseq, sarek, atacseq) on sequencing data. Use when analyzing RNA-seq, WGS/WES, or ATAC-seq data—either local FASTQs or public datasets from GEO/SRA. Triggers on…
- **scientific-problem-selection**: This skill should be used when scientists need help with research problem selection, project ideation, troubleshooting stuck projects, or strategic scientific decisions. Use this skill when users ask…
- **scvi-tools**: Deep learning for single-cell analysis using scvi-tools. This skill should be used when users need (1) data integration and batch correction with scVI/scANVI, (2) ATAC-seq analysis with PeakVI, (3) CI…
- **single-cell-rna-qc**: Performs quality control on single-cell RNA-seq data (.h5ad or .h5 files) using scverse best practices with MAD-based filtering and comprehensive visualizations. Use when users request QC analysis, fi…
- **start**: Set up your bio-research environment and explore available tools. Use when first getting oriented with the plugin, checking which literature, drug-discovery, or visualization MCP servers are connected…
