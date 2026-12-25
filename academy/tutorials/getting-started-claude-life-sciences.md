---
title: "Getting Started with Claude for Life Sciences"
source_url: https://academy.claude.com/tutorials/getting-started-with-claude-for-life-sciences
description: "Learn what Claude for Life Sciences offers and how to access the connectors and tools that support research, clinical operations, and regulatory workflows."
---

# Getting Started with Claude for Life Sciences

## What is Claude for Life Sciences

Claude for Life Sciences enhances Claude with specialized capabilities for life sciences researchers and organizations. It connects Claude to the data sources, tools, and systems that teams use daily across R&D, clinical operations, and regulatory affairs — eliminating the need to toggle between platforms and enabling insights that span your entire product lifecycle. The result: accelerated timelines from discovery through approval, with the rigor and traceability these workflows demand.

## How do I access life sciences tools and features?

Individuals can access Claude for Life Sciences features and tools from a [Claude Pro](../../product/pricing.md), [Claude Max](../../product/pricing.md), or [Claude Ultra](../../product/pricing.md) account, and teams can access through a [Team or Enterprise plan](../../product/pricing.md). For questions about Claude for Life Sciences for enterprise contact our [Sales team](https://claude.com/contact-sales/life-sciences).

## Connectors for the life sciences development cycle

Through Model Context Protocol (MCP) [connectors](../../help/connectors/connectors-extend-claude-capabilities.md) and [desktop extensions](../../help/desktop/local-mcp-servers-desktop.md), Claude connects directly to leading platforms and databases, enabling you to query data using natural language and receive responses with source citations.

**Scientific research & discovery**

- [**Benchling**](using-the-benchling-connector-in-claude.md) connects Claude to Benchling R&D platform data, enabling scientists to ask questions and receive clear summaries with links back to source experiments, notebooks, and structured records—all while maintaining existing access permissions.
- [**10x Genomics**](10x-genomics-extension-claude.md)\* transforms single cell and spatial analysis into a simple, conversational workflow. Biologists can easily analyze their own sequencing data, while core labs can quickly perform batch processing.
- [**PubMed**](using-the-pubmed-connector-in-claude.md) provides access to millions of biomedical research articles and clinical studies, allowing Claude to access abstracts and full papers to clarify experimental approaches, identify key findings, determine novelty and applicability, and surface specific papers for deeper exploration
- [**Synapse.org**](synapse-org-connector-claude.md) allows researchers to discover biomedical data across all of Synapse, see the structure of projects, and retrieve information on their data assets for authorized users.
- [**BioRender**](using-the-biorender-connector-in-claude.md) searches BioRender's extensive scientific figure template and icon collection for relevant content to create figures faster.
- [**Scholar Gateway by Wiley**](scholar-gateway-connector-claude.md) provides authenticated access to the most relevant snippets of scientific research papers to utilize within Claude.
- [**bioRxiv / medRxiv**](biorxiv-medrxiv-connector-claude.md) gives Claude access to bioRxiv and medRxiv preprint servers, enabling researchers to search, retrieve, and analyze non-peer-reviewed scientific manuscripts in biological and health sciences before formal journal publication.
- [**ChEMBL**](using-the-chembl-connector-in-claude.md) gives Claude access to a manually curated repository of bioactive molecules with drug-like properties, their biological targets, and quantitative activity measurements.
- [**ToolUniverse**](tooluniverse-extension-claude.md)\* gives Claude access to a library of 600+ vetted scientific tools to explore large hypothesis spaces, compare competing hypotheses, and iterate through fast-to-slow cycles of analysis.
- [**Owkin**](using-the-owkin-connector-in-claude.md) powers Pathology Explorer, an Owkin AI agent that transforms H&E pathology slides into queryable insights for drug discovery and development and clinical research.
- [**Open Targets**](open-targets-connector-claude.md) gives Claude access to the Open Targets Platform for identifying and prioritizing therapeutic drug targets based on disease associations.

**Clinical operations & regulatory**

- [**Medidata**](using-the-medidata-connector-in-claude.md), a leader in clinical trial solutions, provides the ability to connect Claude to their Medidata platform data
- [**ClinicalTrials.gov**](clinicaltrials-gov-connector-claude.md) gives Claude access to the NIH/NLM registry of 500,000+ clinical studies to search trials, analyze endpoints, and support research operations.

*\*Available as Desktop Extensions for access on Claude Desktop App ([download here](https://claude.ai/download)).*

Claude also includes connectors to other workplace and productivity platforms like Microsoft 365, Gmail, Google Drive, Box, Databricks, Slack, and many more. Explore [all available Claude connectors](https://claude.com/partners/mcp).

You can add custom connectors to connect Claude directly to the tools and data sources that matter most to your workflows. Learn more about [setting up custom connectors](../../help/connectors/get-started-custom-connectors-remote-mcp.md).

## Common research & discovery use cases

- **Advanced data analysis and hypothesis generation:** Synthesize multi-source data to accelerate discovery cycles from weeks to hours.
- **Literature synthesis with citations:** Access abstracts and full papers to clarify experimental approaches, identify key findings, determine novelty and applicability, and surface specific papers for deeper exploration.
- **Protocol optimization:** Generate optimized protocols by synthesizing literature, successful existing protocols, and experimental best practices.
- **Single-cell data processing:** Synthesize days of bioinformatics and computational analysis in minutes with automated cell population identification. Check out the [single-cell-rna-qc skill](single-cell-rna-qc-skill-claude.md) which gives Claude the ability to perform quality control on single-cell RNA-seq data using scverse best practices.
- **Sequencing analysis:** Run nf-core Nextflow pipelines for RNA-seq, variant calling, and ATAC-seq in Claude Code. Download the [nextflow-development skill (ZIP)](https://github.com/anthropics/life-sciences/releases/download/v1.1.1/nextflow-development-v1.1.1.zip) and unzip it into `~/.claude/skills/nextflow-development/`.
- **Experimental design automation:** Generate literature-informed experimental designs automatically.
- **Figure interpretation and analysis:** Accelerate figure creation and analysis with automated visualization.
