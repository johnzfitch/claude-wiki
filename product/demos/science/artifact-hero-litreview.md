---
title: "Literature review — Claude Science"
source_url: https://assets.claude.ai/brand/artifacts/product/science/artifact-hero-litreview.html
description: "Demo shown on “Claude Science (beta)”"
updated: 2026-12-28
---

# Literature review — Claude Science

Claude Science  
Beta  
Literature review  
New  
Customize  
Files  
Active

Cross-species scRNA-s…

Cross-species scRNA-seq Integration…

Write a literature review on cross-species single-cell RNA-seq integration. Pull the primary methods papers and recent benchmarks. Output the report as a LaTeX doc and a compiled PDF.

Ran 4 searches, loaded 2 skills, managed environments, +2 more 10 steps

```
search  pubmed  "cross-species scRNA-seq integration"  → 38 hits
search  biorxiv  "orthology-free single-cell embedding"  → 12 hits
skill   load  literature-synthesis@1.4  ok
skill   load  latex-report-builder@0.9  ok
env     create  cellxgene-census (py3.11)  ready
env     mount   /work/refs  rw
```

Dispatching five parallel literature-retrieval tracks — PubMed primary methods, bioRxiv preprints, OpenAlex citation counts, CELLxGENE multi-species atlas inventory, and orthology-free embedding methods.

Dispatching PubMed bioRxiv OpenAlex CELLxGENE sub-agents 142 lines of output

```
pubmed-agent    → 24 primary-methods papers  (2018–2025)
biorxiv-agent   → 9 preprints, 3 with matched benchmarks
openalex-agent  → citation counts resolved for 21/24
cellxgene-agent → 15 species pairs, 6 benchmarked atlases
merge           → deduped to 24 refs, wrote refs.csv  ✓
```

Reviewer · 1 finding

Warn PMID 31178118 assigned to both LIGER and Seurat v3 integration in the plan

In the generate_plan PubMed delegation step the agent writes "LIGER (31178118), Seurat v3 integration (31178118)" — the same PMID for two distinct primary methods papers. The same plan's OpenAlex step assigns them different DOIs (Seurat v3 10.1016/j.cell.2019.05.031, LIGER 10.1016/j.cell.2019.05.006), so the plan is internally inconsistent and at least one PMID is wrong. None of the PMIDs or DOIs in msg[10] trace to any in-window tool output — no PubMed/CrossRef/OpenAlex lookup has run (exec-log rows 04449b53, 57baea0a, 254f1378 are the two skill kernel.py auto-loads and the env-filter bash; msg[4] tool_results are skill-catalog listings only).

The agent reads these findings and self-corrects in its next message.

Acknowledged — the plan listed PMID 31178118 for both; the PubMed sub-agent caught the swap and the saved CSV carries the corrected pair (LIGER 31178122, Seurat v3 31178118).

all 5 agents done  
Reviewing  
review.pdf
